# NEXT_SESSION — reprise SEPT

**Mise à jour :** 5 décembre 2026  
**Dépôt :** `meyu1/Sept`, branche `main`  
**Workspace actif unique :** workspace local SEPT
**Code :** sous-dossier applicatif local `Sept/`

## État actuel — 4 décembre 2026

Le socle CLI/mémoire reste présent : services PROD/TEST séparés, schéma V4, résumés V3, provenance V4 et migrations protégées par SHA-256. Vérification en lecture seule le 5 décembre : les deux bases indiquent V4, leurs registres 1–4 correspondent aux fichiers 003/004; aucun contenu métier SQLite n'a été lu. Le dernier résultat de tests rapporté (69 tests réussis le 2 décembre) est récapitulé dans [ROADMAP.md](ROADMAP.md), section 2; aucun nouveau test n'a été exécuté pour cette mise à jour documentaire.

### Interface SeptGPT — jalon terminé

- Frontend local React 19 / TypeScript / Vite avec assistant-ui 0.15.38 et ExternalStoreRuntime.
- Interface claire et minimaliste avec logo SEPT, sidebar, historique, sélection de conversation, nouveau fil, messages et compositeur.
- API FastAPI locale TEST dans Sept/serv_test/scripts/api_server.py, servie par Uvicorn sur 127.0.0.1:8000.
- Vite sert le frontend sur le port 5173 et relaie /api vers l'API locale.
- llama.cpp est actif sur 127.0.0.1:9931, modèle GPT-OSS 20B, contexte 65 536.
- Premier échange réel effectué depuis l'interface : SEPT a reçu le message, appelé son moteur local, persisté le tour et affiché la réponse.
- Un second message a été envoyé dans le même fil; la conversation existante a été poursuivie sans création d'un nouveau fil.
- Dans une nouvelle conversation, SEPT a répondu « Seb » à la question du prénom, contrairement à un essai précédent dans un ancien fil. L'origine exacte de cette information reste à vérifier.
- L'interface fonctionne en mode synchrone/non-streaming : la réponse apparaît après la fin complète du tour.
- Le rechargement navigateur et la relecture du fil après rechargement restent à valider explicitement.
- Le code API TEST et le frontend sont conservés dans le workspace applicatif local. Le dépôt GitHub `meyu1/Sept` sert uniquement à la documentation.

### Observations de performance

Les logs llama.cpp fournis le 4 décembre montrent environ 215–225 tokens/s en génération, cohérent avec le régime normal rapporté par l'utilisateur. Les durées total time visibles sont courtes pour les tâches échantillonnées. La latence ressentie dans SEPT existait déjà avant l'API graphique : ne pas l'attribuer à FastAPI sans mesure. Les temps hors moteur (préparation du contexte, mémoire/historique, orchestration, attente HTTP et affichage) ne sont pas instrumentés. Aucune cause définitive n'est établie.

## Prochaine session — ordre d'exécution

### PRIORITÉ 0 — Remettre SEPT à plat avant toute nouvelle évolution

Objectif : repartir d'une compréhension simple et vérifiable du projet. L'utilisateur est encore en phase de découverte de SEPT : éviter de multiplier les versions techniques, les migrations et les changements simultanés. Expliquer les opérations progressivement, une étape à la fois.

- Faire l'inventaire des seuls fichiers Python réellement actifs et développés pour SEPT. Pour chacun : rôle, responsabilités, appels entrants/sortants et statut (actif, expérimental, ancien/inutilisé). Ne pas confondre fichiers présents et code réellement exécuté.
- Reconstituer le parcours réel du chat et de la mémoire à partir du code, sans se contenter des résumés documentaires. Garder une vue d'ensemble courte : quelles briques interviennent, dans quel ordre et pourquoi.
- Clarifier les numérotations : V3 désigne le moteur/révision du résumé de conversation; V4 désigne la version du schéma SQLite et ses migrations. Ce ne sont pas deux versions concurrentes de SEPT. Éviter d'introduire une nouvelle numérotation tant qu'une convention simple n'est pas décidée.
- Examiner les bases TEST et PROD en lecture seule : schéma réellement présent, migrations enregistrées, tables de liaison, données de test, souvenirs injectés manuellement et traces issues des conversations. Ne pas les qualifier de « vides » ou de « fonctionnelles » sans vérification directe. Ne rien supprimer, réinitialiser, migrer ni modifier pendant cet inventaire.
- Établir ce qui fonctionne réellement, ce qui est seulement intégré dans le code, ce qui a été testé et ce qui reste hypothétique. Séparer clairement ces quatre états.
- À partir de cet état des lieux, définir une base de code de référence cohérente et compréhensible. La proposition d'une nouvelle version de travail (par exemple V5) puis d'une première base stable officielle (V1) reste une convention à décider, pas une migration à lancer d'office. Préserver l'historique et les mécanismes validés; ne pas reconstruire pour le simple plaisir de repartir de zéro.
- Garder comme test fonctionnel central la mémorisation autonome d'une préférence personnelle communiquée naturellement (ex. « je préfère le chocolat le matin »), sans demande explicite de mémorisation, puis son rappel dans une conversation indépendante.
- Travailler lentement : une modification à la fois, expliquer son effet avant de l'appliquer, tester avant de poursuivre. Pas de grand nettoyage ni de pull/changement global non compris.

### Analyse V3 — constats à vérifier pendant cette remise à plat

Le fichier actuel `sept_summary_generate.py` porte la version de prompt `conversation-summary-v3-memory-balance`. Les consignes ont été élargies pour conserver aussi les progrès, blocages, résultats et objectifs de projet utiles, et pas uniquement les informations permanentes.

Le résumé V3 est incrémental : il reprend le résumé actif, les nouveaux messages depuis la borne de couverture et produit six catégories : `user_facts`, `user_decisions`, `current_state`, `open_loops`, `constraints` et `assistant_proposals`.

Les consignes restent prudentes : faits personnels, décisions, contraintes et sujets ouverts doivent être fondés sur des messages utilisateur; les éléments doivent avoir une provenance précise; les extraits doivent correspondre aux messages sources; les informations incertaines ou contradictoires sont écartées. L'élargissement récent cible surtout `current_state` et `open_loops`, sans renforcer aussi explicitement la détection des préférences personnelles.

Hypothèse à vérifier, pas conclusion : une préférence simple et durable comme le chocolat devrait pouvoir entrer dans `user_facts`, mais le prompt donne peu d'exemples de goûts, habitudes, préférences ou aversions. Il est donc possible que la sélection V3 omette ce type d'information. Il faut toutefois tracer une exécution réelle avant de modifier le prompt.

Ordre de diagnostic :
1. Vérifier que le message source a bien été inclus dans l'entrée de V3.
2. Lire le résumé V3 effectivement produit et vérifier si la préférence apparaît dans `user_facts`.
3. Si elle apparaît, suivre sa consolidation : validation des sources, détection de conflit, classification/admission et écriture SQLite.
4. Vérifier la provenance du souvenir créé, puis son rappel par FTS5 dans une conversation indépendante.

Ne pas confondre résumé V3, souvenir durable, événement, historique brut et simple réponse dans le même fil. Ne pas modifier le prompt ni le schéma avant d'avoir localisé précisément l'étape où l'information disparaît.


### 1. Continuer les essais exploratoires
- Utiliser SEPTGPT normalement et observer son identité, ses réponses, son accès aux informations utilisateur et sa continuité entre conversations.
- Distinguer les faits retrouvés dans l'historique, les souvenirs persistants et les informations éventuellement fournies par le contexte.
- Ne pas modifier le code pendant les essais exploratoires sans anomalie reproductible.

### 2. Valider la persistance graphique
- Recharger la page.
- Vérifier que la liste des fils revient depuis l'API.
- Rouvrir le fil testé et confirmer que tous les messages sont relus depuis SQLite.
- Vérifier que plusieurs fils restent indépendants.

### 3. Identité et mémoire
- Définir une identité/personnalité propre à SEPT, distincte de ChatGPT/OpenAI.
- Vérifier exactement comment le contexte système est construit et quelle date/heure, identité ou information utilisateur lui est transmise.
- Concevoir une commande de mémorisation explicite dans le chat, avec confirmation uniquement après écriture persistante réussie.

### 4. Latence et instrumentation
- Ne pas optimiser llama.cpp sur la base des logs actuels : la génération est déjà autour de 220 tokens/s.
- Mesurer séparément le temps avant l'appel modèle, le temps d'inférence, le travail post-génération et le délai jusqu'à l'affichage.
- Comparer la latence SEPT à l'utilisation directe d'OSS avec des prompts comparables.
- Étudier le streaming après instrumentation et validation du flux synchrone.

### 5. Revue après publication
- Le code API TEST et le frontend restent dans le workspace applicatif local.
- Le workspace local et le dépôt documentaire GitHub sont distincts.
- Les copies de consultation restent distinctes du workspace actif et ne sont pas modifiées pendant les travaux documentaires.
- Vérifier Host/Origin, CORS et le lancement à un seul worker avant tout usage au-delà de la machine locale.
- Conserver PROD hors ligne jusqu'à décision explicite.

### Règle documentaire
Ne mettre à jour ce document que lorsqu'une prochaine action concrète ou un état vérifié change.
## Garde-fous

- Les chemins du projet doivent être résolus depuis le workspace actif; ne pas réintroduire de chemins absolus historiques.
- Workspace actif unique : workspace local SEPT.
- Ne pas modifier les bases persistantes PROD/TEST pour les essais.
- Ne pas lancer de tests susceptibles d'écrire dans une base réelle.
- Ne pas exécuter `git reset --hard`, `git clean` ni un checkout global.
- Ne pas supprimer/remplacer les bases, sauvegardes, logs ou caches sans décision explicite.
- Pas d'installation globale, de pollution du PATH ou de modification de ComfyUI/autres environnements.
- Ne pas importer le lanceur llama.cpp depuis l'API; il contient des effets de bord.
- Les routes GET ne doivent jamais initialiser ou migrer SQLite.
- Ne pas revendiquer streaming, annulation ou traces historiques exactes avant implémentation et validation.
- PROD reste hors ligne jusqu'à une validation et une décision explicites.

## Documents de référence

1. `../frontend/INTERFACE_ARCHITECTURE_AUDIT.md` — constats et carnet de route technique.
2. `../frontend/FRONTEND_BACKEND_CONTRACT.md` — contrat d'échange V1 proposé.
3. `../frontend/UI_PLAN.md` — phases d'implémentation et cases de suivi.
4. l'état courant — état opérationnel courant.
5. `ROADMAP.md` — priorités projet.
6. [UI_PLAN.md](../frontend/UI_PLAN.md) — décisions d'interface retenues.

### 6. Étudier l'extraction autonome des souvenirs
Objectif : comprendre pourquoi certains échanges déclenchent une mémorisation (par exemple un événement lié à une question technique) alors que des informations personnelles explicites, communiquées naturellement sans demande de mémorisation (ex. préférence pour le chocolat le matin), ne produisent pas de fait persistant visible.

- Cartographier le parcours réel d'une information : message brut → déclenchement → détection/candidats → extraction et classification → validation/filtrage → écriture SQLite avec provenance → récupération en nouvelle conversation.
- Examiner les trois scripts Python impliqués et identifier précisément les responsabilités, conditions de déclenchement, critères de sélection et éventuelles pertes d'information à chaque étape.
- Distinguer les types de sorties : fait durable (`fact`), préférence, contrainte, événement (`event`), correction/évolution d'un souvenir existant et résumé V3. Ne pas supposer que ces catégories existent déjà dans le schéma : vérifier l'implémentation actuelle.
- Construire une petite matrice de tests contrôlés : question sans fait nouveau, information personnelle donnée naturellement, préférence, information répétée, correction d'un fait et information purement contextuelle.
- Pour chaque essai, vérifier les messages sources, la provenance, les lignes réellement écrites en DB et le rappel dans une conversation indépendante. Ne pas confondre présence dans l'historique brut, résumé V3, événement et souvenir durable.
- Chercher pourquoi l'extracteur sélectionne certains éléments et en ignore d'autres, puis proposer une amélioration minimale et mesurable. Ne pas réécrire l'architecture ni modifier SQLite avant d'avoir localisé le comportement.
- Critère de progression : SEPT doit pouvoir produire lui-même des faits persistants pertinents à partir de conversations ordinaires, sans insertion manuelle via `sept_memory.py add`, avec provenance vérifiable.

### 7. Pistes de recherche — environnement, identité et mémoire de soi
Étudier les approches et références avant de décider d'une évolution. Objectif : reprendre des idées utiles sans remplacer l'architecture locale existante ni intégrer un framework clé en main.

- **Conscio (LibertAI Labs)** — état interne persistant, mémoire/provenance, attention aux événements, auto-observation et traces vérifiables. Références : [README GitHub](https://github.com/Libertai/conscio/blob/main/README.md) et [présentation](https://labs.libertai.io/conscio/).
- **OpenRook** — identité évolutive, historique relationnel, mémoire inter-conversations, observations de soi et état interne consultable. Référence : [dépôt GitHub](https://github.com/balfiky/openrook).
- **Evidence for Limited Metacognition in LLMs (2025)** — examiner les limites et conditions de l'auto-évaluation des modèles.
- **What large language models know and what people think they know (2025)** — examiner la calibration de confiance et l'écart entre explication convaincante et fiabilité.

Pistes architecturales à évaluer progressivement :
1. **Self-model** : description structurée et vérifiable de SEPT et de son environnement.
2. **Observation** : capacité de consulter l'installation, les processus, fichiers et services via des outils contrôlés.
3. **Mémoire de soi** : historique des découvertes, provenance, dates et changements.
4. **Réflexion** : comparaison entre connaissances mémorisées et observations actuelles, détection des contradictions et correction traçable.

Prototype initial envisagé : permettre à SEPT de découvrir et décrire son environnement local, puis de vérifier après redémarrage si ses connaissances restent exactes. Commencer petit, avec des observations en lecture seule et des tests objectifs. Ne pas présenter ces travaux comme une recherche de conscience; viser l'observabilité, la continuité et la fiabilité.

