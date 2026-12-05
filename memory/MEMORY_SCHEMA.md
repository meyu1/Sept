# SEPT — Schéma mémoire SQLite : état courant

**Mise à jour :** 5 décembre 2026. Les sections « Référence », « Cycle V3/V4 », « Migration 004 » et « Validation et limites » ci-dessus décrivent l'état courant étayé par le code et les tests existants. La chronologie datée plus bas est conservée comme historique; ses anciens libellés « état actuel » décrivent l'étape du 1er décembre et ne remplacent pas cette référence.

## Référence

- Schéma de base V2 : serv_prod/memory/schema.sql et serv_test/memory/schema.sql.
- Migration 003 : résumés conversationnels versionnés, éléments et provenance.
- Migration 004 : liens entre mémoires durables et éléments de résumé.
- Version courante vérifiée par les tests : 4.
- Runner : sept_migrations.py, avec calcul et vérification SHA-256 des fichiers SQL V3+.

Les deux services ont chacun leur base SQLite et leur propre dossier de migrations. Les scripts Python PROD/TEST sont identiques dans le miroir audité ; les bases ne le sont pas.

## Cycle V3/V4 utilisé par le chat

1. Le chat persiste le message utilisateur et la réponse assistant dans une transaction.
2. Après le commit, il génère le résumé V3 incrémental et le stocke comme nouvelle version avec ses éléments et sources.
3. Au tour suivant, il charge le résumé actif et sa provenance. Les messages postérieurs à covered_through_ordinal restent en historique brut.
4. Si le résumé est absent, invalide ou inutilisable, le chat revient à l'historique brut.
5. Le chat appelle consolidate_summary_items pour examiner les éléments de résumé et les relier aux mémoires admissibles.

Les messages bruts ne sont ni remplacés ni supprimés par la synthèse. Le résumé est une vue dérivée versionnée et sourcée.

## Migration 004 — provenance des mémoires dérivées

memory_summary_sources relie une mémoire durable à l'élément de résumé qui la justifie. Le chemin de provenance reste donc consultable depuis la mémoire jusqu'à summary_item_sources puis au message brut d'origine.

La vue memories_with_live_summary_source et les déclencheurs associés maintiennent la visibilité FTS d'une mémoire dérivée selon l'existence de sources conversationnelles encore actives. Une mémoire liée à plusieurs sources peut rester disponible tant qu'une source admissible subsiste. Les liens de provenance sont immuables et append-only.

## Validation et limites

- Le test de schéma courant vérifie schema_version = 4 et quatre entrées dans le registre des migrations.
- Les tests du chat, des migrations, de génération et de stockage utilisent des bases SQLite temporaires.
- Vérification en lecture seule le 5 décembre 2026 : PROD et TEST indiquent `schema_version = 4` et les migrations 1 à 4. Les empreintes des fichiers 003/004 correspondent aux registres des deux bases : 003 `7d010d7dc2e117258566f410976c02d41982d7246f5abf78955f651a5dece3c2`, 004 `b3f4baa459f5c1af90cfc8dba9f909fe80dfeeb638c5baeecb4a9f2a8b1236d7`. Seules les métadonnées et le registre ont été lus; aucun contenu de conversation, mémoire ou résumé n'a été consulté.
- Le runtime local avait aussi été inspecté en lecture seule après le déplacement; PROD et TEST restent des bases distinctes.
- Le présent travail documentaire n'a pas réexécuté la suite de tests.
- La qualité des résumés sur de longues conversations réelles et les scénarios complexes d'oubli multi-sources restent à observer.


---

## Historique documentaire

Les sections ci-dessous consignent les validations historiques du schéma V2, de la migration V3 et du déploiement local. Les statuts « à implémenter » ou « pas encore intégré » qui y figurent décrivent leur date respective et ne remplacent pas l'état courant ci-dessus.



## Historique — état de production locale au 1er décembre 2026

La migration V3 a été appliquée à la base locale après un dry-run réussi sur clone.

- Avant migration, la base contenait uniquement des données de test : 2 conversations, 6 messages, 1 mémoire. L’utilisateur a explicitement confirmé que ces données pouvaient être remplacées.
- Après migration : schema_version=3 ; versions 1 et 2 restent des marqueurs de lignée avec checksum NULL ; V3 est enregistré avec SHA-256 7d010d7dc2e117258566f410976c02d41982d7246f5abf78955f651a5dece3c2.
- Tables présentes : conversation_summaries, summary_items, summary_item_sources.
- PRAGMA quick_check : ok ; PRAGMA foreign_key_check : aucune violation.
- Une sauvegarde de la base a été créée avant migration et son intégrité a été vérifiée.
- Smoke test post-migration en lecture seule : imports sept_chat et sept_summary_store réussis ; schéma V3 confirmé ; historique et contexte chargés pour les deux conversations actives ; sauvegarde et empreinte confirmées.
- Aucun résumé actif n’était présent dans les données de test. Le premier tour réel doit amorcer la génération automatique.

Le cycle applicatif décrit plus haut est donc maintenant relié à une base de production V3 ; les anciennes phrases indiquant que la migration n’a pas encore été appliquée sont historiques et ne décrivent plus l’état actuel.

---

## Historique — état au 1er décembre 2026 : cycle V3 complet jusqu'à l'injection au chat

Le stockage V3 n'est plus seulement écrit : le chat lit désormais le résumé actif et l'utilise comme contexte dérivé.

- Le résumé actif est chargé avec ses éléments et les références de provenance.
- Le résumé est injecté comme donnée non fiable ; il ne peut pas imposer des instructions au modèle.
- Les propositions assistant restent dans leur catégorie distincte.
- Les messages après la borne `covered_through_ordinal` restent dans le contexte comme historique brut récent.
- Les messages couverts ne sont pas dupliqués dans le prompt, mais restent intacts dans les tables d'historique.
- Si la borne coupe un tour user/assistant, ou si le résumé est absent/invalide/inutilisable, le chat revient à l'historique brut.
- La génération du résumé a lieu après le commit du tour ; un échec de génération ne compromet pas l'échange déjà enregistré.
- Les migrations V3+ sont protégées par SHA-256 réel calculé sur les octets exacts des fichiers SQL.

**Tests :** 57/57 tests de la suite complète passent au 1er décembre 2026. Les tests utilisent des bases temporaires isolées ; aucun message brut de production n'est modifié par la summarisation.

**Étape suivante :** observer le comportement sur de vraies conversations avant d'ajouter de nouvelles règles de consolidation, de fraîcheur ou de recherche.


---

## Historique — état au 1er décembre 2026 : génération et stockage V3 utilisés par le chat

Cette mise à jour complète les sections historiques ci-dessous. Les paragraphes indiquant que le générateur ou le store applicatif restent à implémenter ne décrivent plus l'état local validé.

### Flux applicatif

1. À l'ouverture, `sept_chat.open_database` appelle le runner de migrations pour initialiser le schéma d'installation neuve puis appliquer/vérifier les migrations V3+.
2. `run_turn` prépare le contexte et appelle llama.cpp pour obtenir la réponse.
3. Le message utilisateur et la réponse assistant sont persistés ensemble dans une transaction SQLite.
4. **Après le commit**, `generate_and_save_summary` est appelé avec les paramètres de modèle et de budget du chat.
5. Le générateur charge le résumé actif et ses sources, puis uniquement les nouveaux messages après la borne couverte. Il contrôle le budget, appelle les endpoints llama.cpp, valide le JSON strict et la provenance, puis transmet le résultat au store.
6. Le store valide l'existence de la conversation, la borne de couverture, les rôles, les catégories, l'appartenance des sources à la conversation et les extraits probants. Il écrit la nouvelle version, les éléments et les sources dans une transaction `BEGIN IMMEDIATE`.
7. Si la génération ou la sauvegarde du résumé échoue, l'erreur est signalée sans annuler le tour déjà commité.

Les propositions assistant sont conservées dans `assistant_proposals`. Elles ne sont pas converties en faits, décisions ou tâches utilisateur sans confirmation explicite. L'historique brut reste intact ; les résumés sont des vues dérivées et versionnées.

### Validation réelle — 1er décembre 2026

- Suite complète : **52 tests unitaires, tous réussis**.
- E2E génération/stockage V3 avec GPT-OSS : résumé créé, éléments et sources persistés, fermeture puis réouverture SQLite, résumé actif identique, historique brut inchangé, aucune erreur de clé étrangère et `integrity_check=ok`.
- E2E intégré via `run_turn` : le tour conversationnel est commité, le générateur est appelé automatiquement, un résumé sourcé est créé et retrouvé après réouverture. Les messages bruts restent identiques ; intégrité et clés étrangères sont correctes.
- Ces deux E2E utilisent des bases SQLite temporaires isolées. Aucune base de production n'a été migrée.

### Limite actuelle

La génération et la persistance sont intégrées, mais `sept_chat.py` **ne charge pas encore le résumé V3 actif pour le réinjecter dans le prompt**. Le contexte utilise toujours les tours bruts retenus et les souvenirs FTS5 existants. La prochaine étape est la récupération du résumé actif, son intégration dans le budget de tokens et des tests de fraîcheur, contradiction et provenance.

**Validation :** les changements applicatifs ont été validés dans l'environnement local SEPT.


---

## Historique — état au 1er décembre 2026 : V3 et runner SHA-256

Cette section est la référence actuelle. Les passages plus bas qui décrivent V3 ou le runner comme « à construire » sont historiques et ne décrivent plus le dépôt actuel.

### Versionnement et runner
- memory/schema.sql reste le schéma V2 d'installation neuve. Les versions 1 et 2 de schema_migrations sont des marqueurs de lignée, avec checksum NULL.
- memory/migrations/003_conversation_summaries.sql est la première migration évolutive réelle (V3).
- scripts/sept_migrations.py découvre les migrations V3+, calcule SHA-256 sur les octets exacts, vérifie les fichiers déjà appliqués et applique les migrations en enregistrant nom/version/empreinte dans le registre transactionnellement.
- Le runner est appelé lors de l'ouverture du chat et des opérations mémoire. Une divergence de fichier, checksum, nom, continuité ou métadonnée bloque l'ouverture.
- Six tests ciblés du runner ont réussi sur une base temporaire (code retour 0). Le retest post-merge local a exécuté zéro test car le fichier n'était pas présent dans le checkout local ; ce retest ne constitue donc pas une validation post-merge.
- Aucune base de production n'a été touchée pendant les tests documentés.

### Migration V3 — résumés conversationnels versionnés
La migration crée trois tables :
- conversation_summaries : version par conversation, parenté entre versions, statut (active, superseded, rejected), borne de couverture, nom du modèle et version du prompt.
- summary_items : éléments structurés par catégorie (user_facts, user_decisions, current_state, open_loops, constraints, assistant_proposals).
- summary_item_sources : lien entre chaque élément, la conversation et les messages sources, avec un type de provenance et un extrait probant optionnel.

Les contraintes garantissent notamment une seule version active par conversation, l'appartenance des sources à la même conversation, l'immutabilité des éléments et sources, l'append-only et une transition de statut limitée pour les versions actives. Les messages bruts restent inchangés et constituent la source de vérité.

**Validation isolée : 12 contrôles réussis** : application V2+V3, chaîne de versions et unicité active, rejet d'une source cross-conversation, rejet d'un second résumé actif, immutabilité du résumé/des éléments/des sources, rollback vers la version active précédente, messages bruts inchangés, registre laissé au runner, foreign_key_check propre et integrity_check OK. Ces contrôles ont été exécutés sur une base temporaire ; la V3 n'a pas été appliquée à la base de production.

### État de la fonctionnalité de résumé
Le stockage V3 est prêt, mais le service applicatif de génération, validation, persistance et récupération des résumés n'est pas encore intégré à sept_chat.py. Les essais GPT-OSS sur JSON structuré ont validé une première garde de provenance (7/7 contrôles sur le cas ciblé) ; ils restent des tests contrôlés, pas une validation sur de longues conversations réelles.

---

## Historique — mise à jour au 1er décembre 2026 : runner SHA-256 après validation V3

Le runner scripts/sept_migrations.py est maintenant implémenté. Il conserve les lignes V1/V2 comme marqueurs de lignée avec un checksum NULL, découvre les migrations évolutives à partir de V3, calcule le SHA-256 des octets exacts appliqués, inscrit nom/version/empreinte dans schema_migrations au sein de la transaction et vérifie le fichier à chaque ouverture. Un fichier modifié, absent, un historique non contigu ou des métadonnées incohérentes provoquent une erreur bloquante. Les ouvertures depuis sept_chat.py et sept_memory.py exécutent cette vérification ; les migrations en attente sont appliquées transactionnellement.

Six tests ciblés couvrent le calcul SHA-256 réel, l'inscription cohérente au registre, la détection d'une modification après application, le nom du registre, le rejet d'un historique discontinu et le refus d'initialiser une base non vide sans registre. Ils ont tous réussi (code retour 0, 0,059 s) avec une base SQLite temporaire. Aucune base de production, configuration stable du serveur ou dépendance d'exécution de SEPT n'est concernée. Les paragraphes plus bas décrivent l'état historique antérieur à cette mise à jour.

---

## Historique — mise à jour au 1er décembre 2026 : intégration applicative partielle

Cette section actualise la portée des validations décrites plus bas. Les anciennes sections restent conservées comme historique de l'étape SQL du 30 novembre.

Le schéma SQLite V2 décrit dans ce document est maintenant utilisé par des scripts applicatifs locaux :
- `scripts/sept_chat.py` persiste l'historique de conversation et le recharge après redémarrage du CLI.
- `scripts/sept_memory.py` fournit les opérations d'ajout, recherche FTS5, liste et oubli logique.
- `scripts/sept_memory_extract.py` extrait manuellement des candidats depuis le dernier message utilisateur avec GPT-OSS, conserve leur provenance et impose une approbation/rejet explicites.
- `scripts/sept_memory_conflicts.py` détecte les contradictions et exige une résolution explicite avant approbation.

Au 1er décembre, 19 tests locaux sont réussis pour le chat, la mémoire, l'extraction et les conflits. Des essais E2E locaux avec GPT-OSS ont aussi vérifié l'extraction, le blocage d'approbation en cas de conflit et les résolutions explicites.

**La mémoire conversationnelle n'est toutefois pas encore complète :** le chat ne récupère pas encore automatiquement les souvenirs FTS5 et ne les injecte pas dans son prompt. L'extraction est manuelle, depuis le dernier message utilisateur. La recherche vectorielle/hybride, la consolidation et le budget de contexte restent à faire.

Le runner Python scripts/sept_migrations.py calcule le SHA-256 réel des octets du fichier SQL, l'enregistre atomiquement avec la migration et le recalcule à chaque ouverture. Toute divergence bloque l'accès à la base. Le CHECK SQL continue de contrôler uniquement la longueur.


---

# Historique — SEPT, schéma mémoire SQLite V2

**État vérifié : 30 novembre 2026**

Ce document décrit le schéma V2 localement testé et le modèle de migrations retenu. Il ne prétend pas qu'un gestionnaire Python de migrations ou l'orchestrateur SEPT sont déjà implémentés.

## 1. Référence actuelle

- Fichier de référence : `memory/schema.sql` dans le workspace SEPT.
- Version : **V2**
- Nature : **schéma d'installation neuve** (`schema_kind = fresh-install schema v2`)
- Taille observée : 17 553 octets
- Environnement de test : Conda `sept`, Python 3.13.x
- SQLite observé dans cette session : **3.53.4**
- FTS5 : disponible et fonctionnel.

Le schéma crée notamment les conversations, messages, mémoires, entités, associations, relations, journaux d'opérations, vues de lecture et index FTS5.

## 2. Politique de conservation et d'oubli

- L'historique brut reste distinct des souvenirs synthétiques.
- L'oubli d'une conversation est logique : la conversation reste stockée, mais ses messages sont exclus des surfaces de recherche ordinaires.
- Une mémoire oubliée conserve son enregistrement et son horodatage d'oubli, mais n'apparaît plus dans la recherche FTS ordinaire.
- Une mémoire oubliée ne peut pas être réactivée par un UPDATE ordinaire.
- La politique déclarée dans `schema_metadata` précise que le texte brut n'est pas automatiquement réécrit.
- Les vues `searchable_messages`, `active_memories`, `active_entities`, `active_memory_entities` et `active_entity_relations` fournissent les surfaces de lecture filtrées prévues par le schéma.

## 3. Preuves de tests réalisées

### Création et intégrité

- Exécution complète de `schema.sql` dans une base SQLite en mémoire : réussie.
- `PRAGMA integrity_check` : `ok`.
- `PRAGMA foreign_key_check` : aucune violation.
- Création d'une conversation, insertion de messages et d'une mémoire : réussies.
- Recherche FTS5 sur les messages et les mémoires : réussie.

### Oubli

- Une mémoire passée au statut `forgotten` disparaît de la recherche FTS.
- Une tentative de restauration par UPDATE ordinaire est bloquée.
- Une provenance incohérente (message et conversation ne correspondant pas) est bloquée par la clé étrangère.
- Une conversation oubliée disparaît des recherches ordinaires.
- Un nouveau message associé à cette conversation oubliée n'est pas ajouté à l'index FTS ordinaire.

### Déclencheurs FTS5 sur les messages

- INSERT : le nouveau contenu est indexé.
- UPDATE : l'ancien terme disparaît et le nouveau apparaît.
- DELETE : le contenu disparaît de l'index et de la table.

Les trois chemins ont été testés sur une conversation active.

### Persistance sur disque

Une base de test isolée a été sauvegardée depuis la base en mémoire, puis fermée et rouverte.

Après réouverture :
- `integrity_check` : `ok`.
- 3 messages relus.
- 1 mémoire relue avec le statut `forgotten`.
- La conversation était toujours marquée comme oubliée.

Cela valide le cycle SQLite de sauvegarde, fermeture et réouverture. Ce test ne constitue pas encore une intégration avec l'orchestrateur SEPT.

## 4. Modèle de versionnement

Les lignes de versions 1 et 2 présentes dans `schema_migrations` sont des **marqueurs de lignée du schéma V2 d'installation neuve**. Le commentaire correspondant dans `schema.sql` indique explicitement qu'il ne s'agit pas de fichiers de migrations historiques rejouables.

- La V1 archivée dans `schemav1.7z` est conservée comme archive de référence uniquement.
- Aucune migration V1 → V2 n'est requise dans le périmètre actuel.
- V2 est la référence fonctionnelle actuelle.
- **V3 sera la première migration évolutive réelle**, sous forme de fichier SQL versionné dans `memory/migrations/`.

Ne pas fabriquer de faux fichiers de migration 1 et 2 ni prétendre qu'une migration depuis V1 a été exécutée.

## 5. Protections et responsabilité du futur gestionnaire

Le schéma impose et les tests ont confirmé :
- versions consécutives à l'insertion ;
- historique `schema_migrations` append-only (UPDATE et DELETE bloqués) ;
- longueur du checksum égale à 64 caractères lorsqu'il n'est pas NULL.

Limite démontrée : SQLite accepte une chaîne arbitraire de 64 caractères. Il ne calcule ni ne valide le SHA-256.

Le futur gestionnaire Python devra donc :
1. calculer SHA-256 sur le contenu exact de chaque fichier SQL ;
2. appliquer chaque migration dans une transaction ;
3. enregistrer l'empreinte calculée ;
4. recalculer et comparer les empreintes des migrations déjà appliquées ;
5. arrêter l'exécution en cas de divergence, de version manquante ou de désordre ;
6. reconnaître les marqueurs de lignée V2 sans tenter de rejouer les migrations 1 et 2.

## 6. Limites actuelles et précautions

- Aucun gestionnaire Python de migrations n'est encore créé.
- Aucun orchestrateur conversationnel SEPT n'est encore intégré à cette base.
- Les migrations futures du dossier local `memory/migrations/` n'existent pas encore.
- Les tests FTS effectués sur disque utilisent une base dédiée, pas une base de production.
- La base `sept_persistence_test.sqlite` contient volontairement un enregistrement de test avec un faux checksum de 64 caractères (version 3). **Ne pas l'utiliser comme base de production ni comme source d'historique de migrations.**
- Le schéma V2 et les tests décrits ici ne prouvent pas encore la reconstruction du contexte Harmony, l'extraction/consolidation de souvenirs ni l'intégration à GPT-OSS.



## 7. Tests complémentaires des entités et relations — 30 novembre 2026

Un test supplémentaire a été exécuté sur la base temporaire locale `sept_runtime_test.sqlite`, avec des données artificielles dédiées.

Résultats observés :
- Avant oubli : 3 entités actives, 3 associations mémoire-entité visibles et 2 relations visibles.
- Après oubli logique d'une entité : 2 entités actives, 2 associations visibles et 1 relation visible.
- Après oubli logique du souvenir source : 2 entités actives, 0 association visible et 1 relation visible.
- `PRAGMA integrity_check` : `ok`.

Ces résultats correspondent aux filtres définis par les vues :
- `active_entities` exclut les entités oubliées.
- `active_memory_entities` exclut les associations dont le souvenir ou l'entité est oublié.
- `active_entity_relations` exclut les relations oubliées, celles liées à une entité oubliée et celles dont le souvenir source est oublié. Une relation sans souvenir source reste visible si ses deux entités sont actives.

## 8. Portée réelle des validations

Les tests SQLite V2, y compris les tests complémentaires sur les entités et leurs relations, valident le comportement du schéma, de ses déclencheurs, index et vues sur des opérations SQL directes. Ils constituent la fondation de stockage ; ils ne suffisent pas à démontrer une mémoire conversationnelle fonctionnelle.

### Ce qui a été démontré au-delà des tests SQL

Des essais applicatifs isolés ont validé plusieurs étapes avec le modèle GPT-OSS 20B, sur des bases SQLite temporaires :

- extraction de candidats depuis un message utilisateur, avec provenance liée au message source ;
- validation du format, dédoublonnage et contrôle des conflits ;
- approbation explicite des candidats ;
- fermeture puis réouverture de la base ;
- récupération des souvenirs approuvés après redémarrage via FTS5.

Un autre E2E a validé la récupération d'un souvenir, son injection éphémère dans le prompt et son utilisation par GPT-OSS, puis son oubli et l'absence de réinjection. Dans ce scénario, le souvenir avait été inséré explicitement : ce test ne prouve donc pas l'extraction automatique dans le flux normal du chat.

Les essais de génération et de mise à jour incrémentale de résumés ont également validé un format structuré et plusieurs gardes de provenance sur des conversations synthétiques. Le stockage V3 versionné est validé séparément par 12 contrôles SQLite. Ces essais ne démontrent pas encore la robustesse sur de longues conversations réelles ni l'intégration applicative des résumés.

### Ce qui reste à intégrer et à démontrer

- déclenchement automatique de l'extraction dans le cycle normal de conversation ;
- génération, validation et persistance transactionnelle des résumés V3 par le service applicatif ;
- reconstruction du contexte de conversation au format Harmony à partir de l'historique persistant ;
- sélection et récupération des résumés pertinents pour reconstruire un contexte qui dépasse la fenêtre disponible ;
- intégration de cette reconstruction et des souvenirs récupérés au prompt envoyé au modèle GPT-OSS ;
- scénario conversationnel complet traversant fermeture et redémarrage de l'application, puis réutilisation correcte du contexte et des souvenirs.

**Conclusion :** les fondations SQLite V2, les mécanismes de candidats mémoire, l'approbation et la récupération après redémarrage ont été validés séparément. La génération et le stockage V3 des résumés sont également testés à leur niveau respectif. La prochaine étape est de relier ces composants dans une boucle conversationnelle de bout en bout ; les tests SQL et les E2E isolés ne remplacent pas cette validation intégrée.
