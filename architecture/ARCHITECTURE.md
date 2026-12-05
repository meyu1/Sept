# SEPT — architecture opérationnelle

**Mise à jour :** 5 décembre 2026  
**Dépôt :** `meyu1/Sept`, branche `main` (SHA courant sur GitHub)

Ce document décrit le code présent et les validations locales rapportées. Il distingue le workspace actif du runtime llama.cpp, dont le lanceur contient encore un ancien chemin absolu.

## 1. Workspace actif

```text
C:\Users\Seb\Documents\Codex\SEPT\
├── env\
│   └── sept\                 environnement Conda partagé
└── Sept\                     racine du code applicatif
    ├── serv_prod\
    │   ├── scripts\
    │   └── memory\
    │       ├── schema.sql
    │       ├── migrations\
    │       └── sept.sqlite
    ├── serv_test\
    │   ├── scripts\
    │   └── memory\
    │       ├── schema.sql
    │       ├── migrations\
    │       └── sept.sqlite
    ├── tests\
    └── temp\
```

Le modèle GGUF, les binaires llama.cpp et les données runtime sont des ressources locales non incluses dans une installation GitHub autonome.

## 2. Séparation PROD / TEST

Chaque service possède ses scripts et sa base SQLite. Le code calcule `PROJECT_ROOT` à partir de l'emplacement de son propre `sept_chat.py`, et construit les chemins par défaut relativement à ce service.

- PROD : `Sept/serv_prod/memory/sept.sqlite`
- TEST : `Sept/serv_test/memory/sept.sqlite`

Le paramètre CLI `--db` permet de fournir un chemin différent. Les deux services partagent l'environnement Conda, le modèle et le serveur d'inférence, mais ne partagent pas leur base.

## 3. Moteur d'inférence

Le client SEPT utilise par défaut :

- API : `http://127.0.0.1:9931`
- Modèle API : `gpt-oss-20b`
- Contexte : 65 536 tokens
- Réserve de réponse : 4 096 tokens
- Marge : 1 024 tokens

Le client appelle les endpoints llama.cpp nécessaires au formatage et au comptage des tokens, puis `/v1/chat/completions`. Les requêtes de complétion sont actuellement non-streaming (`stream=False).

### Configuration du lanceur

Le lanceur llama.cpp doit résoudre les chemins du binaire, du modèle, des logs et du PID depuis la configuration du workspace actif. Il ne doit pas dépendre d'un chemin absolu historique. Son démarrage autonome n'est pas couvert par les validations décrites ici.

## 4. Cycle d'un tour conversationnel

1. Le CLI ouvre la base du service choisi.
2. Le runner initialise une base neuve depuis le schéma V2 si nécessaire, puis vérifie/applique les migrations.
3. Le chat charge l'historique, recherche les souvenirs actifs via FTS5 et, pour une conversation existante, charge le résumé V3 actif.
4. Le contexte est assemblé dans le budget mesuré avec les endpoints llama.cpp.
5. Le chat envoie une requête à `/v1/chat/completions`.
6. Après une réponse réussie, le message utilisateur et la réponse assistant sont persistés ensemble dans une transaction SQLite.
7. Après le commit, le générateur crée une nouvelle version du résumé V3. Une erreur de résumé ne doit pas annuler le tour déjà persisté.
8. Le cycle tente ensuite la consolidation des éléments admissibles du résumé vers la mémoire durable.
9. Au tour suivant, le résumé actif et ses sources sont injectés avec les messages postérieurs à la borne couverte. Si le résumé est absent ou inutilisable, le chat revient à l'historique brut.

L'historique brut reste la source de vérité. Les résumés sont des données dérivées, versionnées et sourcées.

## 5. Schéma et migrations

- Schéma de base : V2.
- Migration 003 : résumés conversationnels, éléments et sources.
- Migration 004 : liens entre mémoires durables et éléments de résumé.
- Version courante : V4.
- Le runner calcule SHA-256 sur les octets exacts des fichiers SQL et bloque si une migration déjà appliquée ne correspond plus au registre.
- Vérification en lecture seule le 5 décembre : les bases PROD et TEST indiquent `schema_version = 4` et les migrations 1 à 4; les SHA-256 des fichiers 003/004 correspondent aux registres des deux bases.
- Le fichier racine `.gitattributes` impose `*.sql text eol=lf`. Les quatre migrations 003/004 de PROD et TEST ont été normalisées en LF dans le workspace actif.

## 6. Tests

Le dépôt contient sept modules sous `Sept/tests/`. L'utilisateur a rapporté le 2 décembre un run complet de 69 tests réussi en 8,476 secondes. La mise à jour documentaire du 3 décembre n'a pas relancé les tests.

Les tests automatisés doivent continuer à utiliser des bases temporaires isolées, jamais les bases PROD ou TEST réelles.

## 7. Interface graphique — architecture retenue

Le choix est arrêté : assistant-ui avec ExternalStoreRuntime, dans un frontend React/TypeScript local. Le frontend doit communiquer avec l'API SEPT sans lire SQLite, reconstruire le contexte ou appeler llama.cpp directement.

Le module `Sept/serv_test/scripts/api_server.py`, présent dans le workspace applicatif local, crée une application FastAPI pour TEST et implémente les trois routes du contrat V1. Uvicorn l'a servi localement sur `127.0.0.1:8000` lors du premier échange réel depuis SeptGPT le 4 décembre. L'implémentation est synchrone/non-streaming et délègue la génération à `run_turn()`.

Les GET ouvrent SQLite en `mode=ro` et activent `PRAGMA query_only=ON`; les conversations oubliées sont masquées. Le POST valide le corps, utilise un verrou global non bloquant dans le processus, appelle `run_turn()` avec les valeurs par défaut de TEST et relit les messages persistés. Les erreurs de résumé et consolidation restent gérées en best-effort par `run_turn()`.

Le proxy Vite et un premier échange HTTP réel depuis le frontend jusqu'à llama.cpp ont été validés localement. Le contrôle Host/Origin, la revue CORS et la validation du rechargement navigateur restent à faire. Le verrou ne coordonne pas plusieurs processus Uvicorn; le déploiement doit rester à un seul worker jusqu'à ajout d'une coordination interprocessus. PROD n'est pas sélectionnable par cette implémentation.

Le carnet de route et les constats détaillés sont conservés dans [l'audit interface](../frontend/INTERFACE_ARCHITECTURE_AUDIT.md), [le contrat Frontend/Backend](../frontend/FRONTEND_BACKEND_CONTRACT.md) et [UI_PLAN.md](../frontend/UI_PLAN.md).

## 8. Périmètre du dépôt documentaire

Le dépôt GitHub associé à SEPT contient uniquement la documentation. Le code applicatif, les bases SQLite, les modèles, les environnements et les runtimes restent dans le workspace local. Les validations de code mentionnées ici sont des observations locales et ne signifient pas que les sources applicatives sont hébergées dans ce dépôt.

## 9. Répartition cible interface / API / cœur

```text
assistant-ui + ExternalStoreRuntime
              │
              │ HTTP loopback uniquement
              ▼
        API locale SEPT
        ├── lectures SQLite strictement RO
        └── génération via run_turn()
                    │
                    ├── historique / mémoire FTS5 / résumé
                    ├── budget et construction du contexte
                    ├── persistance SQLite
                    └── llama.cpp sur loopback
```

Le frontend détient uniquement l'état temporaire de présentation. Les IDs de conversation et de message fournis par SEPT sont stables; la persistance canonique demeure côté serveur. Les DTO V1 sont implémentés dans l'API et le frontend; un premier échange réel a validé le parcours complet, tandis que le rechargement navigateur reste à vérifier.

## 10. Principes d'implémentation de l'API

- Implémenté localement pour TEST : FastAPI, GET threads, GET détail, POST turns et réponses d'erreur selon [le contrat V1](../frontend/FRONTEND_BACKEND_CONTRACT.md).
- Les GET utilisent une connexion SQLite distincte en `mode=ro` + `query_only`; aucune initialisation ni migration n'est appelée par les routes GET.
- Le POST réutilise `run_turn()` et préserve son traitement best-effort des résumés; le verrou global de processus refuse une génération concurrente.
- Import et appels directs des handlers vérifiés avec une base temporaire; le succès POST a utilisé un `run_turn()` simulé. Aucun appel au moteur ou à une base persistante n'a eu lieu.
- Validé localement le 4 décembre : lancement Uvicorn sur loopback, proxy Vite, premier échange réel depuis SeptGPT jusqu'à llama.cpp et retour de la réponse.
- À vérifier : Host/Origin, CORS, rechargement navigateur et persistance complète du fil. Garder un seul worker tant que le verrou de génération n'est pas coordonné entre processus.
- L'API et le frontend sont conservés dans le workspace applicatif local lors de la validation locale du 4 décembre 2026.
- Ne pas importer le script `start_llama_server.py`; il contient des effets de bord et des chemins historiques à corriger séparément.
- Ne pas promettre streaming, annulation ou diagnostics historiques exacts avant implémentation et validation.
