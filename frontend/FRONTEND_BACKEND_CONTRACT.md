# SEPT — contrat Frontend / Backend V1

**Version :** 1.0 — contrat de l'implémentation locale TEST  
**Mise à jour :** 5 décembre 2026  
**Dépôt :** `meyu1/Sept`, branche `main`  
**Statut :** routes et frontend implémentés localement pour TEST; premier échange réel validé le 4 décembre 2026. La validation complète reste partielle : rechargement du navigateur, essais multi-conversations, timeout/déconnexion et revue Host/Origin restent ouverts. Le frontend Vite, le proxy /api, Uvicorn et llama.cpp ont fonctionné ensemble; un second message a poursuivi le même fil. Le dépôt de documentation ne contient pas le code API/frontend. Le rechargement navigateur, la relecture complète après rechargement, les tests de déconnexion/timeout et la revue Host/Origin/CORS restent à valider.

> Ce document définit la frontière entre le frontend React/assistant-ui et le backend SEPT. Le contrat correspond à une implémentation locale TEST des trois routes dans `api_server.py`; le premier parcours réel frontend/API/moteur a été validé depuis le navigateur. L'implémentation applicative n'est pas hébergée dans ce dépôt documentaire. `run_turn()` reste la référence pour les comportements métier.

## 1. Objectif et principes

Le frontend est une interface de présentation et d'interaction. SEPT reste l'unique autorité durable pour les conversations, les messages, la mémoire, les résumés, la construction du contexte et l'orchestration du modèle.

Principes obligatoires :

1. SQLite et les services métier SEPT sont la source de vérité.
2. Le navigateur ne lit jamais SQLite et n'appelle jamais llama.cpp.
3. Le frontend ne construit ni ne modifie le contexte envoyé au modèle.
4. Les identifiants persistants sont attribués par SEPT.
5. L'état conservé dans React/assistant-ui est temporaire et reconstructible depuis l'API.
6. La V1 est locale, synchrone et non-streaming.
7. Aucun changement de schéma SQLite n'est requis par ce contrat.
8. Les opérations de lecture ne doivent jamais initialiser, migrer ou modifier une base.

## 2. État réel du backend servant de base au contrat

Le code actuel de `Sept/serv_test/scripts/sept_chat.py` et son équivalent PROD expose `run_turn(db_path, schema_path, prompt, conversation_id=None, ...)`.

Comportements observés dans le code :

- sans `conversation_id`, `run_turn()` génère un identifiant de conversation;
- avec un identifiant, il charge l'historique correspondant;
- après obtention de la réponse du modèle, il insère la conversation si elle est nouvelle et persiste le message utilisateur et la réponse assistant dans une même transaction;
- il retourne actuellement `(conversation_id, answer)`;
- la génération et les appels llama.cpp sont synchrones et non-streaming;
- la génération du résumé et la consolidation mémoire interviennent après le commit et leurs erreurs sont traitées comme des avertissements, sans annuler le tour déjà persisté.

Le schéma SQLite contient un `message_id` entier stable, un `ordinal`, un `role`, un `content` et un `created_at` UTC pour chaque message. La conversation expose notamment `conversation_id`, `title`, `started_at`, `ended_at` et `forgotten_at`. Il n'existe pas de colonne `updated_at` sur la conversation dans le schéma de référence inspecté. L'API TEST dérive sa base et son schéma de l'emplacement de `api_server.py`; ses valeurs llama.cpp sont `http://127.0.0.1:9931`, modèle `gpt-oss-20b`, contexte 65 536, sortie 4 096, marge 1 024 et timeout 300 secondes.

Ces éléments sont des constats du code et du schéma. Les trois routes et les DTO correspondants sont implémentés localement pour TEST; un premier parcours HTTP réel via Uvicorn, Vite et llama.cpp a été observé le 4 décembre. Cela ne valide pas toutes les branches d'erreur ni les cas de rechargement.

## 3. Décision de création d'une conversation

La conversation est créée **implicitement au premier message**, et non par un endpoint séparé.

Raison : `run_turn()` prend déjà `conversation_id=None`, crée l'identifiant et insère la conversation dans la même transaction que le premier échange. Ajouter un endpoint `POST /threads` nécessiterait un nouveau chemin d'écriture qui n'est pas nécessaire au parcours actuel.

Conséquences côté frontend :

- « Nouvelle conversation » crée un fil brouillon local, sans identifiant persistant;
- le premier envoi appelle l'API avec `thread_id: null`;
- SEPT renvoie le véritable identifiant après le tour;
- le frontend associe alors le fil brouillon à cet identifiant et recharge/actualise la liste;
- si l'utilisateur quitte un brouillon sans envoyer de message, aucune conversation n'est créée dans SQLite.

Le frontend ne fabrique jamais un identifiant de conversation permanent.

## 4. Surface HTTP V1

Préfixe : `/api/v1`  
Transport : HTTP local, JSON UTF-8.  
Écoute observée : `127.0.0.1:8000` lors de l'essai réel du 4 décembre. Le module expose l'application FastAPI sans démarrage automatique; Uvicorn l'a servie sur loopback.

| Méthode | Route | Fonction | État |
|---|---|---|---|
| GET | `/api/v1/threads` | Lister les conversations visibles | Implémenté localement (TEST), échange réel via l'interface effectué |
| GET | `/api/v1/threads/{thread_id}` | Charger une conversation et ses messages visibles | Implémenté localement (TEST), tests isolés |
| POST | `/api/v1/turns` | Envoyer un message et attendre le tour complet | Implémenté localement (TEST), premier tour réel via l'interface effectué |

Il n'y a pas de route `POST /threads` en V1. La création est déclenchée par le premier `POST /turns` avec `thread_id: null`.

Il n'y a pas non plus de route V1 pour renommer, archiver, supprimer, éditer ou régénérer un message.

### 4.1 Liste des conversations

Requête :

```http
GET /api/v1/threads
```

Réponse proposée :

```json
{
  "threads": [
    {
      "id": "conversation-uuid",
      "title": "Premier message de la conversation",
      "started_at": "2026-12-03T10:00:00Z",
      "ended_at": null,
      "last_message_at": "2026-12-03T10:05:00Z"
    }
  ]
}
```

Règles :

- `id` correspond à `conversations.conversation_id`;
- `started_at` et `ended_at` proviennent de la conversation;
- `last_message_at` est calculé par `MAX(messages.created_at)` pour les conversations ayant des messages; les conversations oubliées sont exclues et une conversation sans message n'est pas listée par l'implémentation actuelle. La création V1 n'intervient qu'au premier tour persisté;
- `title` peut être nul si la donnée l'est réellement; le frontend peut afficher un libellé de remplacement sans l'écrire en base;
- les conversations oubliées ne sont pas exposées;
- ordre recommandé : activité la plus récente en premier, puis date de démarrage;
- les routes GET utilisent une connexion SQLite strictement en lecture seule (`mode=ro`, `uri=True`, `PRAGMA query_only=ON`) et ne lancent ni initialisation ni migration.

### 4.2 Détail d'une conversation

Requête :

```http
GET /api/v1/threads/{thread_id}
```

Réponse proposée :

```json
{
  "thread": {
    "id": "conversation-uuid",
    "title": "Premier message de la conversation",
    "started_at": "2026-12-03T10:00:00Z",
    "ended_at": null,
    "last_message_at": "2026-12-03T10:05:00Z"
  },
  "messages": [
    {
      "id": "101",
      "role": "user",
      "content": "Bonjour SEPT",
      "created_at": "2026-12-03T10:00:00Z"
    },
    {
      "id": "102",
      "role": "assistant",
      "content": "Bonjour !",
      "created_at": "2026-12-03T10:00:05Z"
    }
  ]
}
```

Règles :

- messages triés par `ordinal ASC`;
- seules les données conversationnelles visibles sont exposées; les conversations oubliées sont masquées conformément aux vues/politiques existantes;
- `id` est la représentation chaîne de `messages.message_id`, entier stable attribué par SQLite. Ce n'est pas un nouvel UUID généré par le frontend;
- `created_at` est le timestamp UTC du message;
- les rôles affichés en V1 sont `user` et `assistant`;
- le contenu est un texte brut; le rendu Markdown relève du frontend;
- une conversation inconnue ou non visible retourne `404 THREAD_NOT_FOUND`.

### 4.3 Envoyer un tour

Requête :

```http
POST /api/v1/turns
Content-Type: application/json
```

Corps :

```json
{
  "thread_id": null,
  "content": "Explique-moi le fonctionnement de SEPT."
}
```

Pour une conversation existante, `thread_id` contient son identifiant. Pour une nouvelle conversation, il vaut explicitement `null`.

Réponse proposée après réussite complète :

```json
{
  "thread_id": "conversation-uuid",
  "user_message": {
    "id": "103",
    "role": "user",
    "content": "Explique-moi le fonctionnement de SEPT.",
    "created_at": "2026-12-03T10:10:00Z"
  },
  "assistant_message": {
    "id": "104",
    "role": "assistant",
    "content": "SEPT fonctionne...",
    "created_at": "2026-12-03T10:10:05Z"
  },
  "status": "completed"
}
```

Règles :

- `content` doit être une chaîne non vide après trim;
- `thread_id` est soit une chaîne, soit `null`; il ne peut pas être un chemin ou un paramètre de sélection PROD/TEST;
- l'API appelle la façade métier `run_turn()`; elle ne recopie ni recherche mémoire, ni sélection du résumé, ni calcul du budget, ni persistance;
- l'API récupère les deux lignes persistées après le retour de `run_turn()` pour renvoyer leurs IDs et timestamps réels;
- les deux messages sont renvoyés ensemble, après la fin du tour;
- aucun contenu utilisateur ou assistant n'est considéré comme persisté avant le commit réalisé par SEPT;
- une erreur de génération avant ce commit ne doit pas laisser un message utilisateur isolé;
- une erreur de synthèse/consolidation mémoire après le commit ne transforme pas un tour réussi en échec HTTP, conformément au comportement best-effort actuel de `run_turn()`.

## 5. Modèle de données API

Les DTO HTTP sont indépendants du schéma SQLite et du type interne assistant-ui.

### Thread DTO

| Champ | Type | Origine / règle |
|---|---|---|
| `id` | string | `conversation_id` |
| `title` | string ou null | `conversations.title` |
| `started_at` | string UTC | `conversations.started_at` |
| `ended_at` | string UTC ou null | `conversations.ended_at` |
| `last_message_at` | string UTC | Calculé depuis les messages visibles |

### Message DTO

| Champ | Type | Origine / règle |
|---|---|---|
| `id` | string | `String(messages.message_id)` |
| `role` | `user` ou `assistant` | Rôle affichable en V1 |
| `content` | string | Contenu du message |
| `created_at` | string UTC | `messages.created_at` |

Convention temporelle : UTC au format ISO 8601 utilisé par le schéma (`YYYY-MM-DDTHH:MM:SSZ`). Les DTO n'exposent pas de champs inventés comme `updated_at` pour une conversation.

Les noms JSON sont en `snake_case`. Les IDs sont opaques pour le frontend : celui-ci ne les parse pas et ne leur attribue aucune sémantique métier.

## 6. Erreurs HTTP

Format commun proposé :

```json
{
  "error": {
    "code": "THREAD_NOT_FOUND",
    "message": "Cette conversation est indisponible."
  }
}
```

Codes initiaux :

| HTTP | Code | Cas |
|---|---|---|
| 400 | `INVALID_REQUEST` | JSON invalide ou structure de requête incorrecte |
| 404 | `THREAD_NOT_FOUND` | Conversation inconnue ou non visible |
| 409 | `GENERATION_BUSY` | Une génération incompatible est déjà en cours |
| 400 | `EMPTY_MESSAGE` | Contenu vide ou composé d'espaces |
| 503 | `INFERENCE_UNAVAILABLE` | llama.cpp indisponible |
| 504 | `INFERENCE_TIMEOUT` | Délai d'inférence dépassé |
| 500 | `INTERNAL_ERROR` | Erreur interne non classée |

Ces codes et statuts correspondent au mapping présent dans l'implémentation locale TEST. Ils n'ont pas encore été vérifiés via une requête HTTP réelle.

Les réponses ne doivent jamais divulguer de traceback, chemin local, SQL, prompt interne, contenu mémoire privé ou configuration sensible. Les détails techniques restent dans des journaux locaux contrôlés et minimisés.

## 7. Cycle de vie d'un tour

1. L'utilisateur envoie un texte dans assistant-ui.
2. Le frontend appelle `POST /api/v1/turns` avec `thread_id` courant ou `null`.
3. L'API valide la requête; l'implémentation locale fixe les chemins du service TEST. Le navigateur ne choisit jamais de base ni de chemin.
4. L'API empêche les générations concurrentes non supportées et exécute le parcours synchrone bloquant hors du thread UI.
5. `run_turn()` construit le contexte et appelle llama.cpp via le cœur SEPT.
6. Après réponse, SEPT persiste le couple user/assistant dans une transaction.
7. L'API lit les deux messages persistés et renvoie leurs IDs et timestamps.
8. Le frontend remplace son état provisoire par les messages canoniques reçus, met à jour le thread actif et actualise la liste.
9. Si l'appel échoue, le frontend relit l'état canonique au lieu de supposer qu'un message provisoire a été sauvegardé.

### Timeout et nouvelle tentative

La V1 ne définit pas encore de clé d'idempotence durable. Si le navigateur perd la réponse ou expire, il ne doit pas renvoyer automatiquement le même tour : le serveur peut avoir terminé et commité le tour sans que la réponse ait été reçue.

Le frontend doit d'abord recharger la liste et/ou le détail de la conversation pour déterminer si le tour est présent. Pour une nouvelle conversation, la liste permet de retrouver le fil créé. Une stratégie d'idempotence pourra être ajoutée ultérieurement, avec une décision dédiée et sans supposer qu'un simple identifiant client suffit.

La déconnexion du navigateur ne constitue pas une annulation de génération. La V1 ne promet aucune annulation; le comportement de la requête en cours doit rester contrôlé côté serveur jusqu'à sa fin ou son timeout configuré.

## 8. Concurrence et exécution

- L'implémentation locale utilise un verrou non bloquant global au processus; une seconde génération reçoit `409 GENERATION_BUSY`.
- Ce verrou ne couvre qu'un seul processus Python. Le lancement doit rester à un seul worker tant qu'une coordination interprocessus n'est pas ajoutée.
- La protection par conversation est ainsi couverte dans ce mode à génération globale unique.
- Les limites doivent être appliquées côté serveur, pas seulement par désactivation du bouton dans React.
- Le code bloquant de `run_turn()` ne doit pas bloquer la boucle d'événements HTTP.
- Le timeout HTTP doit tenir compte du timeout d'inférence configuré et du travail post-commit; il ne doit pas provoquer une annulation supposée du thread Python.
- Aucun retry automatique de génération en V1.

Cette limite globale de concurrence est une précaution de départ, pas une affirmation sur la capacité maximale réelle de llama.cpp.

## 9. Adaptation assistant-ui

Le frontend utilise `useExternalStoreRuntime` avec un `ExternalStoreAdapter` fourni par l'application.

| Élément assistant-ui | Contrat d'intégration V1 |
|---|---|
| `messages` | Messages canoniques chargés depuis l'API et maintenus dans l'état React temporaire |
| `convertMessage` | Conversion du DTO SEPT en `ThreadMessageLike`; ID string stable, rôle et contenu |
| `onNew` | Appel asynchrone de `POST /api/v1/turns`; remplacement de l'état par les deux messages persistés |
| `isLoading` | Chargement d'un thread ou de son historique |
| `isRunning` | Tour de génération en cours |
| `isSendDisabled` | Empêche un second envoi pendant le tour V1 |
| `adapters.threadList` | Liste et navigation entre conversations; nouveau thread = brouillon local |
| `onRefetchThread` | Recharge le thread depuis `GET /api/v1/threads/{id}` |

En V1, l'adaptateur ne fournit pas `setMessages`, `onEdit`, `onDelete`, `onReload`, `onCancel`, `onResume` ou les callbacks d'outils. Ces opérations ne sont pas exposées par l'API cible.

`onRefetchThread` signifie relire l'état sauvegardé; il ne doit pas être confondu avec `onReload`, qui correspond à une régénération.

Le frontend met à jour le tableau `messages` fourni au runtime à partir des réponses API. Il ne transforme pas une modification locale optimiste en écriture persistante. Le build rapporté valide la compilation TypeScript et Vite avec `@assistant-ui/react@0.15.38`; le rechargement navigateur et la navigation répétée entre plusieurs fils restent à vérifier.

### État d'implémentation — 4 décembre 2026

Les premières briques de typage, d'adaptation et de transport HTTP ont été créées dans `Sept/frontend` :

- `src/api/types.ts` définit les DTO de thread et de message, les réponses de liste/détail, la requête/réponse d'envoi d'un tour et le format d'erreur API;
- `src/lib/assistant-ui.ts` exporte `toAssistantMessage()`, qui convertit un `MessageDto` en `ThreadMessageLike` en conservant l'ID chaîne, le rôle et le contenu, en convertissant `created_at` en `Date` et en marquant les messages assistant comme terminés;
- `ThreadMessageLike` est importé depuis l'export public `@assistant-ui/core`, et non depuis un chemin interne;
- `src/api/client.ts` expose `getThreads()`, `getThread(threadId)` et `sendTurn(threadId, content)`, conformément aux trois routes HTTP du contrat;
- le client utilise un helper `request<T>()` commun, une base relative `/api/v1`, les en-têtes JSON, l'encodage du corps de `POST /turns` et une classe `ApiClientError` qui conserve le code métier et le statut HTTP;
- le client traite les erreurs réseau, les réponses JSON invalides et les erreurs HTTP structurées au format `{ error: { code, message } }`. Les données de succès sont typées côté TypeScript, sans validation runtime du schéma JSON;
- `npm run build` (`tsc -b && vite build`) a réussi après l'ajout du client HTTP, après correction de la déclaration des propriétés de `ApiClientError` pour respecter l'option TypeScript `erasableSyntaxOnly`.

Le build valide la compilation TypeScript et la construction Vite. Les essais backend unitaires séparés ont appelé directement les handlers sur une base temporaire et simulé `run_turn()`. En complément, le 4 décembre, un premier échange réel a été effectué depuis l'interface : le message a traversé Vite, Uvicorn, l'API TEST et llama.cpp; la réponse a été affichée dans SeptGPT. Un second message a poursuivi le même fil. Le rechargement navigateur et la relecture complète de l'historique restent à vérifier.

## 10. Sécurité et séparation PROD/TEST

- L'application FastAPI est définie, mais aucun serveur n'est démarré par le module; l'adresse loopback doit être imposée dans la commande de lancement.
- Contrôle de `Host` et `Origin` à ajouter/vérifier avant un lancement HTTP; aucune configuration CORS permissive n'est revendiquée.
- Le frontend appelle uniquement l'API SEPT.
- L'implémentation présente cible uniquement TEST avec les chemins calculés depuis `api_server.py`; aucun paramètre de sélection PROD/TEST ni chemin arbitraire n'est accepté du navigateur.
- Les routes GET ouvrent une connexion SQLite distincte en `mode=ro`, `uri=True` et `PRAGMA query_only=ON`.
- Les routes GET ne lancent ni `initialize_database()`, ni migration.
- La génération passe par le service métier SEPT et son chemin d'écriture existant.
- L'implémentation présente ne sait utiliser que TEST. PROD n'est ni sélectionnable ni validé.
- Les tests automatisés utilisent des bases temporaires isolées, jamais les bases PROD/TEST persistantes.
- L'API ne démarre pas llama.cpp implicitement et n'importe pas le lanceur qui contient des effets de bord.

## 11. Hors périmètre V1

- Streaming SSE ou WebSocket.
- Annulation et reprise de génération.
- Régénération, édition, suppression et renommage.
- Archivage de conversations.
- Pièces jointes, voix, dictée et multimodalité.
- Tool calling et exécution d'outils.
- Pagination de l'historique.
- Multi-client et accès réseau distant.
- Idempotence durable des requêtes.
- Instrumentation historique complète d'un run (prompt final, souvenirs sélectionnés, tokens, durées et événements).

Ces éléments feront l'objet de décisions et de contrats complémentaires lorsqu'un besoin concret sera établi.

## 12. Critères d'acceptation V1

L'implémentation existe localement pour TEST, mais le jalon de validation complète n'est pas atteint. Les points ci-dessous distinguent l'état démontré et les validations restantes :

1. La liste et le détail des conversations ne modifient aucune base.
2. Les conversations oubliées ne sont pas exposées par les routes ordinaires.
3. Le frontend peut ouvrir un fil existant et afficher les messages dans l'ordre.
4. Un nouveau fil reste localement brouillon jusqu'au premier envoi.
5. Un premier envoi avec `thread_id: null` crée une conversation par le chemin métier existant.
6. Un envoi dans un fil existant poursuit ce fil sans en créer un autre.
7. Les IDs de messages renvoyés sont stables et correspondent aux lignes persistées.
8. Le tour réussi renvoie exactement le message utilisateur et la réponse assistant persistés.
9. Une erreur avant commit ne laisse pas un message utilisateur orphelin.
10. Un timeout ou une déconnexion ne déclenche pas de retry automatique.
11. Les générations concurrentes sont bloquées conformément à la limite V1.
12. Le frontend n'accède ni à SQLite ni à llama.cpp.
13. Les essais utilisent exclusivement TEST ou des bases temporaires isolées.
14. Les callbacks assistant-ui sont validés avec la version réellement installée.

## 13. Points explicitement non validés

- Le fichier `api_server.py` et le frontend ne sont pas hébergés dans le dépôt documentaire GitHub; ils existent dans le workspace applicatif local.
- L'intégration frontend/API/moteur a été exercée en HTTP réel via Uvicorn/Vite; le rechargement navigateur et la relecture du fil après rechargement restent à valider.
- La séparation de plusieurs conversations indépendantes n'a pas été vérifiée systématiquement.
- La configuration Host/Origin, les limites d'exposition et les essais HTTP des branches d'erreur restent à valider avant tout usage au-delà de la machine locale.
- Timeout, déconnexion et comportement d'une requête qui termine côté serveur après perte de la réponse n'ont pas fait l'objet d'une validation d'intégration documentée.
- Les tests backend cités ici portent sur des bases temporaires et `run_turn()` simulé; ils ne remplacent pas les validations HTTP réelles ni les tests encore ouverts.

## 14. Références de projet

- [Architecture opérationnelle](../architecture/ARCHITECTURE.md)
- [Plan de l'interface](UI_PLAN.md)
- [Audit de l'architecture interface](INTERFACE_ARCHITECTURE_AUDIT.md)
- Les décisions retenues sont résumées dans [UI_PLAN.md](UI_PLAN.md); aucun fichier séparé de décisions ne fait partie de la structure documentaire actuelle.
- Code de référence : `Sept/serv_test/scripts/sept_chat.py` et `Sept/serv_prod/scripts/sept_chat.py`
- Schéma de référence : `Sept/serv_test/memory/schema.sql` et schéma homologue PROD


## 15. Validation réelle du 4 décembre 2026

- Interface SeptGPT locale ouverte dans le navigateur, avec frontend Vite et API Uvicorn actifs.
- llama.cpp répondait sur 127.0.0.1:9931; GPT-OSS 20B a généré des réponses réelles.
- Un premier message a créé une conversation et reçu une réponse affichée dans l'interface.
- Un second message envoyé dans le même fil a poursuivi la conversation existante sans créer de nouveau fil.
- Le flux reste synchrone/non-streaming : l'interface affiche la réponse après la fin du tour.
- Le rechargement de page et la relecture de l'historique restent à tester explicitement.
- Les logs moteur fournis montrent environ 215–225 tokens/s en génération. La latence ressentie dans SEPT était déjà présente avant l'API graphique; le temps hors moteur n'est pas instrumenté et sa cause reste ouverte.