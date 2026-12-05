# SEPT — Audit technique préalable à l’interface et au cockpit d’inspection

**Date :** 3 décembre 2026  
**Racine auditée :** `C:\Users\Seb\Documents\Codex\SEPT`  
**Nature :** audit statique, sans lancement de serveur ni test applicatif.

## Synthèse exécutive

Le CLI et son orchestration sont séparés dans une certaine mesure : `sept_chat.py:run_turn()` regroupe le chargement du contexte, l’appel au modèle et la persistance. Une API pourrait donc réutiliser cette fonction sans recopier l’orchestration. En revanche, il s’agit aujourd’hui d’un parcours synchrone, qui ouvre une connexion SQLite modifiable et appelle la génération bloquante. Les fonctions d’ouverture initialisent le schéma et appliquent les migrations. Réutiliser telles quelles ces fonctions pour une inspection HTTP en GET ne garantit donc ni lecture seule ni absence de migration.

Les bases PROD et TEST présentes ont toutes deux un registre jusqu’à la migration 4 (schéma déclaré version 4); les sommes SHA-256 des migrations 003 et 004 du checkout correspondent à celles enregistrées. Leur contenu métier n’a pas été lu. Les fonctions de recherche de mémoire interrogent FTS5, mais le CLI ne conserve pas de trace par génération du contexte sélectionné, des exclusions, du prompt final ou de la réponse brute du moteur. Les diagnostics rétrospectifs exacts sont donc limités.

**Décisions provisoires, à valider avant implémentation :** (1) garder SQLite SEPT comme autorité; (2) créer un adaptateur HTTP mince qui appelle le cœur existant; (3) choisir ExternalStoreRuntime si le frontend doit refléter strictement les conversations et leur état canoniques côté SEPT; (4) préférer FastAPI si validation/OpenAPI et conventions sont utiles, sinon Starlette suffit pour une petite API; (5) commencer plus tard par une API locale à requêtes/réponses et inspection SQLite `mode=ro`, sans streaming ni instrumentation intrusive.

### Note de périmètre et de provenance

Le travail d’audit après la reformulation s’est limité à `C:\Users\Seb\Documents\Codex\SEPT`. Je ne peux pas confirmer l’énoncé « D:\SEPT n’a pas été utilisé » au sens de toute l’historique de cette conversation : une tentative antérieure, interrompue avant cette reformulation, avait listé des éléments dans `D:\SEPT` et lu `bridge/sept_bridge.py` ainsi que `agent_state.json`. Ces informations n’ont pas été utilisées pour les conclusions ci-dessous. Depuis la reformulation, aucun fichier de D: n’a servi de source. Les chemins D: trouvés dans le checkout C: sont signalés comme du contenu actif du dépôt, mais n’ont pas été suivis ni exécutés.

## 1. Périmètre, méthode et limites

Inspection statique du code Python, SQL, migrations et fichiers de démarrage dans `Sept/serv_prod`, `Sept/serv_test`, `Sept/tests` et `Sept/temp`; état Git; inventaire des paquets visibles dans l’environnement local; inspection SQLite en ouverture URI `mode=ro`, `PRAGMA query_only=ON`, limitée à `sqlite_master`, au registre des migrations et à `schema_metadata`. Les contenus de conversations, messages et souvenirs n’ont pas été sélectionnés. Aucun serveur, processus llama.cpp ni test n’a été lancé. Aucune dépendance n’a été installée.

Le checkout était déjà sale au début de l’audit : modifications locales de deux fichiers de migrations (003/004) dans PROD et TEST, de `Sept/serv_prod/memory/sept.sqlite`, et de fichiers `.pyc` sous TEST; `docs/` était absent. Ces éléments n’ont pas été corrigés. Le rapport est l’unique fichier créé par cet audit. Le dépôt utilise un sparse checkout qui masque plusieurs fichiers Markdown suivis; ils n’ont donc pas été pris comme preuve d’implémentation. Les tests n’ont pas été exécutés. La présence effective des paquets FastAPI/Starlette dans l’environnement local n’a pas pu être confirmée par l’inventaire effectué.

Les constats ci-dessous sont étiquetés **Vérifié**, **Déduction**, ou **À vérifier**. Les lignes sont celles du checkout au moment de la lecture; elles peuvent évoluer.

## 2. Architecture actuelle et parcours d’un message

### Point d’entrée et frontières

- **Vérifié —** `Sept/serv_prod/scripts/sept_chat.py:585–643` contient `main(argv)` et le CLI; les arguments choisissent notamment la base et la conversation. Le code `run_turn()` est défini dans le même module (`452–582`), plutôt que dans un service métier indépendant du CLI.
- **Vérifié —** les modules réutilisables comprennent `sept_memory.py` (ouverture DB, recherche, oubli/persistance), `sept_summary_store.py` (lecture/persistance/validation des résumés), `sept_migrations.py` (initialisation/migrations). `sept_chat.py` importe et orchestre ces fonctions, mais inclut aussi l’interface terminale, l’appel HTTP et le formatage du prompt.
- **Conséquence —** une API peut appeler `run_turn()` comme façade d’orchestration, mais devra respecter sa sémantique actuelle : elle est synchrone, gère elle-même la persistance du tour, et peut ensuite attendre les opérations de résumé/mémoire. Une API d’inspection devrait appeler d’autres fonctions/connexions, pas `open_database()` avec ses effets d’initialisation.

### Parcours observé

```text
CLI main / arguments
  → open_database(path) [connexion RW + initialize_database/migrations]
  → run_turn(conn, conversation_id, texte utilisateur, …)
      → charger historique (si conversation existante)
      → dériver une requête à partir des 3 derniers prompts utilisateur
      → rechercher souvenirs actifs pertinents (FTS5)
      → charger résumé actif et couverture admissible
      → assembler messages système résumé/mémoire + tours récents + prompt courant
      → /apply-template puis /tokenize pour compter le contexte formaté
      → POST /v1/chat/completions (stream=false)
      → après réponse réussie : transaction qui crée éventuellement la conversation,
        puis insère le message utilisateur et la réponse assistant
      → génération/persistance résumé et consolidation mémoire (best effort)
  → afficher réponse dans le CLI
```

Références : `sept_chat.py:35–63` ouverture DB; `66–94` historique; `133–216` comptage et ajustement; `219–265` appel modèle; `267–449` mémoire/résumé; `452–582` orchestration; `585–643` CLI.

**Important :** l’ordre « réponse puis enregistrement des deux messages » signifie qu’un échec du modèle ne persiste pas le prompt comme un tour incomplet. Les traitements de résumé/mémoire après génération ne sont pas un journal d’événements complet. Un appel API peut réutiliser `run_turn()` sans réimplémenter cette séquence, mais le contrat de retour n’est que `(conversation_id, answer)`; aucun run-id ni objet diagnostic structuré n’est produit.

## 3. SQLite, environnements et initialisation

### Bases et chemins

**Vérifié :** `sept_chat.py:26–32` et `sept_memory.py:13–14` définissent comme valeur par défaut `PROJECT_ROOT / "memory" / "sept.sqlite"` dans le dossier du service. Le checkout contient des bases `Sept/serv_prod/memory/sept.sqlite` et `Sept/serv_test/memory/sept.sqlite`, ainsi que des fichiers auxiliaires/backup/test tels que `sept.pre_v3.backup.sqlite`, `sept_persistence_test.sqlite` et `sept_runtime_test.sqlite`. La sélection PROD/TEST dépend du répertoire/script ou du chemin fourni; aucun gestionnaire d’environnements central n’a été identifié dans les fichiers inspectés.

Les deux bases principales ont été ouvertes uniquement en lecture. Elles déclarent `schema_version = 4` et les migrations 1 à 4. Les migrations locales 003/004 ont été hachées et comparées aux registres : correspondance constatée pour les fichiers des deux services. Cela prouve l’alignement de ces fichiers avec leurs registres, pas la santé complète de chaque ligne métier ni l’absence d’autres modifications locales.

### Effets d’ouverture et routes d’inspection

- **Vérifié —** `sept_chat.py:35–63` et `sept_memory.py:17–39` ouvrent SQLite par `sqlite3.connect` standard (donc création possible si chemin absent), configurent la connexion puis appellent `initialize_database()`.
- **Vérifié —** `sept_migrations.py:99–166` applique les migrations manquantes sous transaction `BEGIN IMMEDIATE`; l’initialisation peut créer le schéma/registre sur une base vide.
- **Déduction —** un GET qui utilise ces fonctions pourrait créer le fichier DB ou écrire des métadonnées/migrations; il n’est pas sûr par simple convention HTTP.
- **Recommandation —** les routes d’inspection doivent avoir une factory distincte : URI SQLite `file:…?mode=ro`, `uri=True`, `PRAGMA query_only=ON`, sans appel à `initialize_database`, sans migration, et avec validation du chemin provenant d’une configuration serveur fixe. Le mode `ro` bloque l’ouverture en écriture/création; `query_only` ajoute une barrière aux requêtes d’écriture. Ce mode a été éprouvé en lecture sur les deux bases pendant l’audit.

### Imports et processus de démarrage

Les imports des modules métier ont été lus statiquement, sans import dynamique. Le plus grand risque d’effets de bord explicites se situe dans `Sept/serv_prod/scripts/start_llama_server.py` et son équivalent TEST : le code au niveau module crée des dossiers runtime/log, inspecte PID/port, peut supprimer un PID périmé, démarre un processus détaché, écrit un PID et ouvre un log. Il ne faut pas importer ce module depuis une API. En outre, les deux scripts contiennent `root = Path(r"D:\SEPT")` (ligne 6), malgré la racine officielle C:. Ils utilisent loopback `127.0.0.1:9931`, contexte `65536`, et `-np 1` (dans ce fichier). Le lanceur n’a pas été exécuté. `Sept/temp/production_migration_audit.py` et `production_preflight_readonly.py` contiennent également des références littérales à D:; aucun n’a été lancé.

Ces références sont des problèmes vérifiés dans le checkout à traiter avant toute utilisation des lanceurs. Elles ne démontrent pas que le runtime actuellement lancé utilise ces valeurs.

## 4. Modèle de données réellement présent

Le schéma de base est défini dans `Sept/serv_prod/memory/schema.sql` (tables et vues, surtout lignes 23–335); les changements versionnés sont `Sept/serv_prod/memory/migrations/003_conversation_summaries.sql` et `004_memory_summary_sources.sql` (mêmes chemins relatifs sous `serv_test`). Les objets ont été inventoriés dans SQLite sans lire les enregistrements applicatifs.

| Domaine | Objets attestés | Relations / usage applicatif |
|---|---|---|
| Migrations et métadonnées | `schema_migrations`, `schema_metadata` | Registre versionné et vérifié par `sept_migrations.py`; métadonnées lues pendant initialisation. |
| Conversations et messages | `conversations`, `messages`, vue `searchable_messages`, index `messages_fts` | Messages rattachés aux conversations par clé étrangère; historiques chargés par `load_history`; FTS maintenu par triggers. |
| Souvenirs | `memories`, `memories_fts`, vue `active_memories` | Recherche via `sept_memory.search_active_memories`; création/oubli via `add_memory`, `forget_memory`. |
| Entités/relations | `entities`, `memory_entities`, `entity_relations` et vues `active_*` | Présents dans le schéma, mais aucune utilisation par le parcours `run_turn`/construction du contexte n’a été trouvée. |
| Journal d’opérations | `operation_log` | Écrit par opérations mémoire/conflit/admission; aucun événement de génération complet (début, payload, durée, annulation) n’y est consigné par `run_turn`. |
| Résumés versionnés | tables de résumés, éléments et sources définies par migration 003 | Chargement/persistance via `sept_summary_store.py`; version, couverture, références de source; migration 004 ajoute provenance liée aux souvenirs et une vue de sources encore vivantes. |

Pour les clés exactes, contraintes et cascades, voir les définitions SQL indiquées : conversations/messages `schema.sql:59–102`; souvenirs `103–149`; entités/associations `150–210`; journal `211–238`; FTS et triggers `239–302`; vues `303–331`; résumés et sources dans les deux migrations. La définition exacte est vérifiée dans le fichier, mais le contenu métier des lignes n’a pas été parcouru.

Les registres des bases ont été lus : migrations 1–4 et métadonnée version 4 dans PROD et TEST. Aucun contenu de conversation, de mémoire, de résumé ou de source n’a été lu. Le statut Git contient des modifications préexistantes, notamment sur le fichier DB PROD et migrations 003/004; l’audit n’a pas tenté de les expliquer ou de les réparer.

## 5. Contexte envoyé au modèle

### Historique, mémoire et résumé

- `load_history()` (`sept_chat.py:66–94`) lit les messages recherchables d’une conversation, vérifie l’état d’oubli, ordonne l’historique, et rejette un rôle outil inattendu.
- `run_turn()` (`452–582`) construit la requête de recherche mémoire avec jusqu’aux trois derniers prompts utilisateur, puis récupère souvenirs et résumé.
- `search_active_memories()` (`sept_memory.py:116–190`) normalise/casefold le texte, filtre des mots vides et retient jusqu’à huit tokens uniques (avec traitement du nom/identité), construit une expression FTS5 en OR, cherche des souvenirs actifs à provenance encore valide, trie par BM25 puis tier et date, et limite les résultats (défaut 5). La fonction SQL de recherche retourne des lignes; l’interface de contexte ne conserve pas de journal des candidats exclus ni leurs motifs.
- `build_memory_message()` (`sept_chat.py:267–321`) rend au plus cinq souvenirs et limite le texte total à 1200 caractères. Les identifiants/provenances ne sont pas conservés dans le texte système final. En cas d’erreur SQLite, il avertit et poursuit sans mémoire.
- `load_summary_context()` (`405–449`) vérifie résumé actif, couverture et frontière d’assistant complète; `build_summary_message()` (`334–402`) injecte jusqu’à 10000 caractères avec références de provenance. Le résumé est omis s’il ne satisfait pas les règles de couverture.
- `fit_context_messages()` (`161–216`) compte les tokens et retire des tours anciens complets jusqu’à entrer dans le budget. La requête courante reste présente. Il y a un chemin de repli quand le résumé ne convient pas, qui peut utiliser l’historique brut.

### Ordre de construction

Les messages préfixes sont assemblés comme résumé puis mémoire, suivis des tours récents et du prompt utilisateur courant. Si le résumé est absent/invalide, seul le préfixe mémoire reste; si la mémoire est vide, seul le résumé peut rester; sans les deux, l’historique récent plus le prompt est utilisé. Le payload de `request_completion()` transmet `model`, `messages`, `stream: false` et `max_tokens`; les autres paramètres implicites restent dépendants du serveur.

### Ce qui est observable et ce qui ne l’est pas

| Étape | Disponibilité actuelle |
|---|---|
| Données candidates | Recalculables à partir de la DB actuelle et de l’algorithme; pas historisées pour chaque run. |
| Éléments sélectionnés | Pendant l’appel, les objets en mémoire existent; le texte mémoire est tronqué et perd IDs/provenance dans le prompt. Rien ne relie ces choix à un run persistant. |
| Messages après ajustement du budget | Construits transitoirement; non sauvegardés comme snapshot. |
| Corps HTTP transmis | Le code assemble et poste le JSON, mais ne sauvegarde pas le payload exact ni les en-têtes/version serveur. |
| Contexte vu par le template llama | Le template est interrogé pour compter; le résultat formaté exact n’est pas journalisé. |
| Réponse moteur | Seul le texte assistant est utilisé et persisté; usage de tokens, timings et métadonnées de complétion ne sont pas conservés par `run_turn`. |

**Conclusion :** le contexte exact d’une génération passée n’est pas reconstructible de manière fiable. Les DB actuelles, l’algorithme et les mêmes modèles peuvent avoir changé entre-temps; les recherches peuvent donner d’autres candidats. Conserver un contexte d’audit exige au minimum un run-id, un snapshot ordonné après troncature, les identifiants et versions/sources des éléments sélectionnés, les paramètres d’appel, et idéalement la réponse JSON brute/usage du moteur, avec décision explicite de rétention et de protection des données.

## 6. Mémoire, FTS5 et provenance

`schema.sql:239–302` crée les FTS externes et triggers pour messages et souvenirs. La recherche d’historique/conversation n’utilise pas `messages_fts MATCH` dans le chemin chat trouvé; l’index `memories_fts` est interrogé par `search_memories()` et surtout `search_active_memories()`. Le parcours chat utilise cette dernière.

Le score BM25 influence l’ordre des souvenirs. Il ne faut pas le présenter comme probabilité ou qualité, et il n’est pas inclus dans le message injecté. Les critères observés sont tokens extraits, expression OR, statut actif, validité de provenance, limite, BM25, tier et date. Il n’existe pas de justificatif par souvenir écarté (token absent, statut, provenance, limite ou rang) archivé par run. La fonction de requête générique et la variante active ont des filtres différents; une UI doit refléter l’appel effectivement effectué, pas une explication inventée.

`add_memory()` écrit les souvenirs et les traces d’opération; `forget_memory()` réalise l’oubli logique et enregistre la raison (voir `sept_memory.py:41–88`, `206–230`). La provenance de certains souvenirs est reliée aux sources de résumé via migration 004 et sa vue; elle n’est pas automatiquement une provenance d’exécution. L’oubli ne constitue pas un journal complet de tout ce qui fut injecté.

**Instrumentation nécessaire pour un panneau fiable :** identifiant et texte normalisé de requête; tokens et expression FTS réellement envoyés; IDs candidats ordonnés et scores bruts; critères de statut/provenance/rang; ID et texte tronqué final; version d’algorithme; résumé ID/version et sources valides; événements d’échec. Ces données peuvent révéler du contenu sensible : minimisation, contrôle d’accès, durée de conservation et option de désactivation à trancher.

## 7. Résumés versionnés

La logique est dans `sept_summary_store.py`: `validate_summary_payload()` (`92–186`) valide les données structurées, limites et rôles de source; `load_active_summary()` (`190–265`) sélectionne un résumé admissible et retourne version/couverture/métadonnées/éléments; `save_summary()` (`268+`) persiste transactionnellement. Les constantes de validation incluent des maxima pour éléments, texte, sources et extraits (`42–46`). Migration 003 introduit les versions, éléments et relations de sources; ses déclencheurs protègent l’immuabilité/append-only des sources. Migration 004 relie les souvenirs aux sources de résumés et fournit une vue des sources encore actives.

Le chat utilise le résumé seulement si sa couverture et sa frontière de messages sont jugées complètes; le texte est alors construit par `build_summary_message()`. **On ne peut pas savoir après coup quelle version précise a été utilisée pour un run**, car ni l’ID du résumé ni son texte final ne sont liés à un événement de génération. On peut inspecter le résumé actuellement actif en lecture seule, mais cela ne prouve pas qu’il était celui d’un run passé.

## 8. Budget de tokens

Les valeurs par défaut de `sept_chat.py:28–32` sont bien présentes dans le checkout : URL `http://127.0.0.1:9931`, modèle `gpt-oss-20b`, contexte 65 536, sortie maximale 4 096 et marge de sécurité 1 024. Le calcul arithmétique `65 536 − 4 096 − 1 024 = 60 416` est correct; c’est un budget applicatif disponible pour le prompt, pas un décompte de tokens utilisé par le modèle.

`count_chat_tokens()` appelle `/apply-template` puis `/tokenize` (`133–159`) et `fit_context_messages()` réajuste le contexte selon ce compte. C’est plus fidèle qu’un compteur de caractères, mais cela dépend du serveur et de son template/tokenizer. Le code indique un compte avant envoi sur stderr; il n’en persiste pas un relevé de run. Ce que le runtime renvoie réellement comme prompt/eval tokens n’est pas intégré au résultat métier.

Le script de lancement de C: mentionne aussi contexte 65 536 et `-np 1`, mais pointe sur `D:\SEPT`. Comme il n’a pas été exécuté et qu’aucun état du serveur courant n’a été interrogé, **la configuration effective de llama.cpp n’est pas confirmée**. Les trois premières valeurs sont des défauts côté client vérifiés; elles ne certifient pas le contexte actif du serveur.

## 9. llama.cpp : transport, erreurs, streaming et concurrence

`request_completion()` (`sept_chat.py:97–131, 219–265`) envoie une requête HTTP JSON à l’API compatible OpenAI `/v1/chat/completions`, avec `stream=false`. Le calcul du template et la tokenisation passent par endpoints distincts. La réponse consommée est le texte du message; l’usage/performance du moteur n’est pas ramené dans une trace SEPT. Les erreurs HTTP et URL sont interceptées à la frontière de requête, puis les erreurs remontent jusqu’au CLI où `main()` les traite.

Le serveur llama.cpp expose habituellement le mode SSE en plus du mode non-streaming (documentation amont citée en références); cela ne signifie pas que le code SEPT l’utilise. Aucun chemin de streaming, de propagation de déconnexion ou d’annulation n’a été trouvé dans le parcours actuel. Une déconnexion navigateur à travers une future API n’arrêtera donc pas automatiquement la requête llama. L’annulation nécessiterait un mécanisme explicite et vérifié dans la version serveur embarquée.

`-np 1` n’est qu’une valeur dans le lanceur du checkout, elle-même liée au chemin D:. La concurrence réellement acceptée par le serveur n’est pas connue. Dans le code métier, aucune file, limite de génération, verrou par conversation, run-id ou stratégie de retry idempotente n’a été identifiée. Deux appels simultanés sur une même conversation peuvent charger le même historique et tenter d’insérer un ordinal identique; cela risque de conflit sur les contraintes uniques. Une API doit sérialiser au moins par conversation et borner les générations globales, jusqu’à décision/test ciblé.

## 10. Faisabilité d’une API locale

Le cœur s’exécute en Python et effectue des opérations synchrones : SQLite, tokenisation HTTP, complétion HTTP, traitements après génération. FastAPI et Starlette peuvent héberger des routes ASGI, mais leurs handlers `async def` ne doivent pas appeler directement `run_turn()` bloquant. Il faut soit des handlers synchrones correctement délégués au pool de threads, soit un worker explicite; les générations doivent être bornées car la concurrence CPU/GPU et la limite runtime ne sont pas établies.

FastAPI apporte validation de requêtes/réponses et OpenAPI pratiques si l’API a plusieurs clients ou doit évoluer. Starlette seule est raisonnable si les routes restent minimes et l’équipe accepte d’écrire explicitement validation/sérialisation. Les deux reposent sur ASGI; le choix ne résout ni migration automatique, ni annulation, ni isolation SQLite. Inventaire local : aucun répertoire de package FastAPI, Starlette ou Uvicorn trouvé dans l’emplacement `env\sept\Lib\site-packages` inspecté; aucun manifeste standard de dépendances n’a été trouvé dans le sparse checkout. Donc l’installation/gestion des dépendances reste à décider; aucune installation n’a eu lieu.

**Frontière API recommandée, sans implémenter ici :**

- adapter `run_turn()` à une route de génération, avec erreurs et réponse typées; ne pas déplacer la logique prompt/mémoire dans le contrôleur;
- fournir une factory de connexion RW pour les commandes métier et une factory strictement RO distincte pour inspection;
- sélectionner PROD/TEST via configuration serveur explicite, jamais par chemin client;
- ne jamais importer/exécuter le script de lancement llama au chargement de l’application;
- limiter les générations simultanées, verrouiller l’écriture par conversation, définir arrêt propre et comportement à la fermeture;
- convertir les erreurs internes en réponses API contrôlées sans exposer prompts, secrets, chemins locaux ou traces SQLite.

Un démarrage sous Windows demanderait un point d’entrée ASGI documenté et un superviseur/processus utilisateur fiable. Il ne faut pas faire démarrer llama.cpp implicitement au démarrage de l’API : responsabilités et cycle de vie doivent rester explicites.

## 11. Compatibilité assistant-ui

La documentation officielle d’assistant-ui décrit deux approches pertinentes. L’évaluation ci-dessous est une comparaison d’architecture, pas une preuve d’intégration testée; assistant-ui n’est pas installé.

### LocalRuntime

Un `ChatModelAdapter` personnalisé peut appeler l’API SEPT et adapter sa réponse. C’est le chemin le plus simple pour un premier chat local. Il faut toutefois fournir/adapter le chargement d’historique, les fils de conversation, les IDs, les états d’erreur et le rafraîchissement après persistance canonique. Éviter que le runtime garde une copie durable concurrente des messages : le serveur SEPT doit rester la source de vérité. Le streaming futur demande une adaptation de l’adapter au protocole incrémental; le backend SEPT actuel répond en bloc.

### ExternalStoreRuntime

Le store externe permet à l’application de contrôler explicitement messages, threads, chargement, persistance, flux et callbacks d’envoi/annulation. Il est plus cohérent si l’exigence centrale est que SEPT demeure maître de l’état. Le client devra maintenir les IDs stables, synchroniser `currentThreadId`, éviter les courses entre sélection de thread et réponses tardives, et représenter les erreurs/annulations. Cela demande plus de code UI et de contrat API. Un appel de génération doit toujours passer par SEPT, pas directement au serveur llama.

### Décision

**ExternalStoreRuntime est le meilleur alignement conceptuel** avec l’autorité SEPT sur conversations/messages et un cockpit qui lit l’état serveur. **LocalRuntime est un choix acceptable de prototype UI ultérieur** si l’API fournit explicitement l’historique et que sa persistance n’est jamais dupliquée côté runtime. L’absence de fonctionnalités cloud est compatible avec les deux : une API locale et un modèle local suffisent; ne pas activer un backend hébergé par défaut.

## 12. Sécurité et garanties lecture seule

Protections/contraintes déjà observées : client llama configuré par défaut sur loopback; SQL applique les politiques d’oubli dans les vues et index FTS; les routes d’inspection peuvent ouvrir la DB en `mode=ro` et l’audit l’a fait sans lire les contenus.

À mettre en place avant exposition HTTP :

1. binder l’API exclusivement à `127.0.0.1`; côté navigateur, appeler l’API locale et ne jamais appeler llama.cpp directement;
2. contrôler `Host` (protection contre DNS rebinding) et autoriser une origine UI précise; ne pas activer CORS wildcard avec credentials;
3. séparer routes de lecture et opérations d’écriture; routes GET en connexion `mode=ro` + `query_only`, sans migration ni initialiseur;
4. rendre PROD/TEST et chemins de DB explicites côté serveur; ne pas accepter de path arbitraire depuis le navigateur;
5. garder les opérations sensibles (oubli, mémoire, changement de DB) hors du cockpit de lecture seule, ou leur imposer une confirmation/API distincte;
6. ne pas journaliser par défaut le prompt complet, les souvenirs ni le payload brut dans les logs web; limiter ce que les erreurs renvoient;
7. imposer des délais/limites de taille et une politique de concurrence, et définir l’état d’un run après déconnexion.

La liaison loopback du client llama est observée dans la configuration SEPT; le lien effectif du processus serveur n’a pas été vérifié. Aucun contrôle Host/Origin d’une future API n’existe à auditer. « Local » ne suffit pas à lui seul pour protéger un serveur HTTP accessible par le navigateur.

## 13. Faisabilité du cockpit d’inspection

| Panneau / donnée | Classe | Peut-on l’afficher aujourd’hui ? | Limite principale |
|---|---|---|---|
| Versions de schéma, tables, état accessible DB | **Observée** | Oui en inspection RO | Pas de contenu métier requis; éviter d’exécuter migrations. |
| Conversation et messages sauvegardés | **Observée** | Oui par lecture RO et politique d’oubli | Pas d’endpoint API existant; attention au contenu sensible. |
| Résumé actuellement actif | **Observée** | Oui via store en lecture RO | Ne prouve pas l’usage dans une génération passée. |
| Sources liées à la version actuelle | **Observée** | Oui selon relations/vues | Provenance d’un résumé, pas trace complète du run. |
| Requête mémoire et candidats actuels | **Calculable** | Recalcul possible | Peut différer du run historique; doit être étiqueté comme simulation/instantané courant. |
| Budget applicatif et tokens formatés | **Calculable** | Le serveur peut refaire comptage/tokenize | Pas de résultat exact historisé; dépend du serveur et template. |
| Texte complet transmis lors d’un run antérieur | **Indisponible** | Non | Aucun snapshot/run store. |
| IDs/scores des souvenirs inclus dans un run antérieur | **Indisponible** | Non | Pas de relation run↔sélection persistée. |
| Raisons d’exclusion par souvenir | **Indisponible** | Non | Aucun journal explicatif par run. |
| Temps, tokens réels, chunks, annulation, erreurs structurées d’un run | **Indisponible** | Non, hors stderr/erreur ponctuelle | Pas d’instrumentation de génération persistée. |
| Opérations mémoire | **Observée** partiellement | Lire `operation_log` | Ne constitue pas un journal de génération complet. |
| Entités/relations | **Observée** dans le schéma | Oui comme données si l’API les expose | Elles ne sont pas utilisées par le contexte chat vérifié. |

Panneaux faisables sans modifier le cœur métier : état DB RO, liste/détail de conversations selon autorisation, résumé actif actuel, sources enregistrées actuelles, opérations métier déjà journalisées. Pour un diagnostic par génération fiable (contexte exact, décisions mémoire, budget mesuré, événements et annulation), une instrumentation du cœur sera nécessaire; une route qui recalcule ne doit pas se présenter comme trace historique.

## 14. Risques, points bloquants et recommandations

### Principaux risques

1. **Lecture HTTP qui écrit sans le savoir :** les factories existantes initialisent DB et migrations; un GET peut créer ou muter une base si mal câblé.
2. **Divergence entre chemin officiel et scripts :** les scripts de lancement du checkout pointent vers D:, qui est abandonné; la configuration effective du serveur n’est pas établie.
3. **Pas de traçabilité de génération et courses concurrentes :** cockpit exact impossible rétrospectivement; des générations concurrentes peuvent entrer en conflit sur l’historique/ordinal, et streaming/annulation ne sont pas traités.

Autres décisions requises : versions d’exécution et dépendances ASGI; contrat de thread/message; stratégie de verrouillage/queue; politique de données sensibles dans les snapshots; modèle de démarrage/arrêt Windows; maintien PROD/TEST réellement séparés; gestion de déconnexion et d’idempotence.

### Recommandations argumentées

1. **Aucune implémentation ne doit dépendre des chemins D: trouvés dans les scripts.** Avant usage opérationnel, valider le chemin/config de lancement dans la seule racine C: et l’état du serveur séparément, sans démarrer de processus pour cet audit.
2. **Garder `run_turn()` comme façade métier** au premier incrément, derrière un adaptateur HTTP mince. Éviter de recopier la recherche mémoire, le budget ou la persistance dans l’API.
3. **Créer des connexions d’inspection indépendantes en RO**, explicitement sans `initialize_database()`; sélection d’environnement fixe et contrôlée par le serveur.
4. **Commencer par une UI sans streaming** et des routes de génération bloc, car c’est le seul mode du parcours actuel. Ajouter ensuite les runs/événements d’inspection après conception de rétention et données sensibles.
5. **Choisir ExternalStoreRuntime** si l’objectif est le cockpit fidèle à SEPT; LocalRuntime reste plus simple pour l’affichage du chat à condition que l’API demeure autorité et fournisse les threads/historiques.
6. **Choisir FastAPI sous réserve de confirmer dépendances et version** si OpenAPI/validation sont utiles; Starlette est suffisante pour quelques routes contrôlées. Ni l’une ni l’autre n’est justifiée uniquement par popularité.
7. **Ne pas présenter une reconstruction courante comme une trace historique.** Étiqueter diagnostics recalculés comme tels; réserver « contexte exact » à une instrumentation capturée au moment de génération.

### Premier incrément minimal et réversible (à titre d’architecture)

Après décisions et autorisation d’implémentation distinctes : API localhost avec endpoints GET d’état et de lecture conversation/résumé, reposant sur des connexions `mode=ro`; puis route POST qui appelle `run_turn()` existant avec concurrence strictement bornée. Pas de streaming, pas de lancement automatique llama, pas de modifications de schéma, pas de snapshot de prompt dans cette étape. Cela établit l’intégration sans transformer le cœur; l’instrumentation devient une décision séparée.

## 15. Conclusion décisionnelle

1. **Peut-on ajouter une interface sans modifier le cœur métier ?** Oui pour une interface initiale synchrone qui appelle `run_turn()` et des vues lecture seule séparées. Pas pour les diagnostics exacts, streaming et annulation complets sans instrumentation/adaptation ultérieure.
2. **SEPT peut-il rester l’unique autorité ?** Oui. Le serveur SEPT peut posséder threads/messages; le client ne garde que l’état d’affichage temporaire.
3. **Peut-on exposer les diagnostics sans modifier PROD ?** Oui pour diagnostics structurels et lectures existantes en `mode=ro` + `query_only`, sans migration. Les diagnostics d’une génération historique exacte ne sont pas présents.
4. **LocalRuntime ou ExternalStoreRuntime ?** ExternalStoreRuntime correspond le mieux à la synchronisation serveur et au cockpit; LocalRuntime est plus simple pour un premier chat si l’API conserve la maîtrise des données.
5. **FastAPI ou ASGI plus léger ?** FastAPI si validation/OpenAPI/contrats évolutifs sont voulus; Starlette si surface très petite. Inventaire de dépendances insuffisant pour figer le choix.
6. **Quelles données cockpit sont disponibles immédiatement ?** Schéma et versions, conversations/messages sauvegardés, résumé et provenance actuels, opérations mémoire existantes, configuration client codée et résultats de recherche recalculables (ces derniers ne sont pas une trace historique).
7. **Instrumentation indispensable ?** Run-id, start/end/error/cancel, contexte final ordonné après troncature, sources/IDs mémoire et résumé, compteurs/tokenizer/template, paramètres effectifs et métadonnées/usage renvoyées par le moteur, latences; politique de minimisation associée.
8. **Trois risques principaux ?** Initialisation/migrations au GET; scripts pointant vers le chemin D: abandonné/config runtime inconnue; absence de trace par génération et contrôle des accès concurrents.
9. **Premier incrément minimal et réversible ?** API locale avec inspection DB RO puis génération bloc appelant `run_turn()`, concurrency bornée, sans streaming ni changement de schéma.
10. **Décisions avant implémentation ?** Configuration/racine d’exécution réelle; matrice PROD/TEST et autorisations; endpoints/contrat de threads; choix ASGI et gestion des dépendances; sérialisation des générations; politiques de logs et rétention des prompts; besoins de streaming/annulation; mode de lancement et arrêt sous Windows.

## 16. Questions restantes / limites de vérification

- Quel exécutable/version/build llama.cpp est actuellement utilisé, et quelles options/concurrence effectives? Non vérifié : aucun processus interrogé ni lancé.
- Où se trouve le point de démarrage officiel voulu sous C: et comment PROD/TEST y sont-ils sélectionnés? Les scripts observés contiennent un chemin D:.
- Quels sont les versions exactes des dépendances Python et leur gestion? Manifestes absents du checkout sparse et packages non trouvés dans l’environnement inspecté.
- Quels formats d’IDs, routes de liste de conversations, opérations d’oubli et niveaux d’accès la future UI doit-elle exposer? Il n’y a pas d’API HTTP actuelle observée.
- Faut-il conserver les snapshots de contexte, réponse brute ou événements d’exécution, et pendant combien de temps? Décision produit/confidentialité nécessaire.
- Quel comportement est attendu si un navigateur se déconnecte, si le processus s’arrête pendant un tour ou si deux requêtes visent le même fil? Non défini dans l’implémentation actuelle.
- Quels tests ciblés non destructifs/DB temporaire sont autorisés lors d’une phase d’implémentation? Aucun test n’a été exécuté dans le présent audit.

## 17. Fichiers inspectés et références

Fichiers applicatifs examinés (chemins relatifs à la racine C:) :

- `Sept/serv_prod/scripts/sept_chat.py`, `sept_memory.py`, `sept_migrations.py`, `sept_summary_store.py`;
- fichiers homologues nécessaires sous `Sept/serv_test/scripts`;
- `Sept/serv_prod/memory/schema.sql`, migrations 003/004 sous `Sept/serv_prod/memory/migrations` et versions TEST;
- `Sept/serv_prod/scripts/start_llama_server.py`, équivalent TEST; les scripts sous `Sept/temp` mentionnés plus haut ont été recherchés en texte, non exécutés;
- inventaire Git et noms des fichiers SQLite PROD/TEST. Les DB principales ont été interrogées en lecture seule uniquement pour `sqlite_master`, registre de migration et version de schéma.

Sources techniques officielles pour les capacités comparées (consultées pour l’architecture; ne prouvent pas l’intégration locale) :

- [assistant-ui — LocalRuntime](https://www.assistant-ui.com/docs/runtimes/custom/local-runtime), [ExternalStoreRuntime](https://www.assistant-ui.com/docs/runtimes/custom/external-store), [Own Backend](https://www.assistant-ui.com/docs/recipes/own-backend), [choisir un runtime](https://www.assistant-ui.com/docs/runtimes/pick-a-runtime).
- [FastAPI — async](https://fastapi.tiangolo.com/async/) et [Server-Sent Events](https://fastapi.tiangolo.com/tutorial/server-sent-events/); [Starlette — thread pool](https://www.starlette.dev/threadpool/) et [middleware](https://www.starlette.io/middleware/).
- [Python `sqlite3` — URI et connexion](https://docs.python.org/3/library/sqlite3.html); [llama.cpp server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md).
- [MDN — CORS](https://developer.mozilla.org/en-US/docs/Web/Security/Practical_implementation_guides/CORS); [FastAPI — TrustedHostMiddleware](https://fastapi.tiangolo.com/advanced/middleware/#trustedhostmiddleware).

## Compte rendu de réalisation

Seul le nouveau rapport `frontend/INTERFACE_ARCHITECTURE_AUDIT.md` a été créé/modifié pour cette tâche. Aucun code métier, aucune base, migration, configuration ou dépendance n’a été modifié par l’audit; aucun serveur ni test n’a été exécuté. Les fichiers déjà modifiés listés dans l’état Git au début étaient préexistants. `D:\SEPT` a été consulté lors de la tentative interrompue antérieure décrite dans la note de provenance; il n’a pas été utilisé comme source de cet audit après la reformulation. Les vérifications non faites sont indiquées ci-dessus.

