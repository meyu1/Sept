# SEPT — interface graphique locale

**Mise à jour :** 5 décembre 2026  
**Statut :** jalon interface SeptGPT terminé : frontend, API locale TEST et moteur llama.cpp raccordés; premier échange réel depuis l'interface réussi et second message poursuivi dans le même fil. Application synchrone/non-streaming; rechargement/persistance graphique, identité, mémoire et instrumentation de latence restent à valider. Code API TEST et frontend versionnés sur GitHub `main` depuis le commit `b158bef`.  
**Références :** [Contrat Frontend / Backend V1](FRONTEND_BACKEND_CONTRACT.md) · [Audit architecture interface et cockpit](INTERFACE_ARCHITECTURE_AUDIT.md)

## 1. Décisions retenues

- **Interface :** assistant-ui.
- **Runtime frontend :** ExternalStoreRuntime.
- **Application :** frontend React/TypeScript local.
- **Backend :** API HTTP locale appartenant à SEPT.
- **Autorité des données :** SQLite et les services métier SEPT; aucune persistance durable concurrente côté frontend.
- **Moteur :** GPT-OSS via llama.cpp, appelé uniquement par le cœur SEPT.
- **Mode initial :** génération synchrone, réponse en bloc, sans streaming.
- **Création d'un fil :** implicite au premier message; le frontend garde un brouillon local et envoie `thread_id: null`.
- **Contrat API :** `GET /api/v1/threads`, `GET /api/v1/threads/{thread_id}`, `POST /api/v1/turns`; voir le document de contrat.
- **Déploiement :** entièrement local, sans cloud ni API externe.

Le framework retenu localement est FastAPI 0.165.1 dans l'environnement `env\sept`. L'application FastAPI existe dans `Sept/serv_test/scripts/api_server.py`; son lancement HTTP n'est pas encore configuré.

## 2. Répartition des responsabilités

### Frontend assistant-ui

- afficher la liste des conversations et le fil sélectionné;
- charger et afficher l'historique fourni par SEPT;
- envoyer le texte utilisateur et présenter la réponse;
- gérer les états visuels d'attente, d'erreur et de sélection;
- afficher correctement Markdown et blocs de code;
- conserver uniquement l'état d'affichage temporaire nécessaire à ExternalStoreRuntime.

Le frontend ne lit pas SQLite, ne reconstruit pas le contexte, ne recherche pas les souvenirs et ne contacte jamais llama.cpp directement.

### API et cœur SEPT

- exposer les opérations nécessaires au frontend;
- appeler `run_turn()` pour la génération, sans recopier l'orchestration;
- fournir l'historique et les listes depuis SQLite;
- garder la sélection PROD/TEST et les chemins de base sous contrôle serveur;
- traduire les erreurs internes en réponses API maîtrisées.

### SQLite

- reste la source de vérité pour conversations, messages, souvenirs et résumés;
- les routes GET utilisent une connexion distincte en URI `mode=ro`, `uri=True`, avec `PRAGMA query_only=ON`;
- aucune route de lecture ne doit appeler `initialize_database()` ni appliquer de migration.

## 3. Carnet de route d'implémentation

### Phase 0 — Préparation contrôlée

- [ ] Vérifier l'état réel du dépôt actif et les fichiers non suivis/modifiés avant toute modification.
- [x] Vérifier les outils et versions Node.js/npm ainsi que les dépendances déjà présentes dans le workspace SEPT.
- [x] Déterminer le dossier frontend et la méthode d'installation isolée, sans installation globale ni modification du PATH.
- [x] Créer le scaffold Vite React/TypeScript local et installer `@assistant-ui/react@0.15.38` (non encore intégré au runtime).
- [ ] Ne pas importer le lanceur llama.cpp depuis l'API : ses effets de bord sont documentés dans l'audit.

### Phase 1 — API locale en lecture seule

- [x] Ajouter `api_server.py` et vérifier son import sans démarrage implicite du serveur.
- [x] Exposer la liste et le détail des conversations selon les DTO V1; tests directs sur SQLite temporaire.
- [x] Utiliser une connexion de lecture SQLite `mode=ro` avec `PRAGMA query_only=ON`; filtrer les conversations oubliées.
- [x] Lancer localement Uvicorn sur `127.0.0.1:8000` pour les essais SeptGPT; revue Host/Origin/CORS à finaliser avant tout usage réseau.
- [ ] Exposer progressivement les informations de cockpit déjà disponibles : résumé actif, sources et opérations mémoire.

### Phase 2 — Génération SEPT

- [x] Ajouter `POST /api/v1/turns` en réutilisant `run_turn()` et renvoyer les IDs/timestamps relus depuis SQLite; succès testé avec `run_turn()` simulé.
- [x] Valider le contenu vide, les threads absents/oubliés et le verrou occupé par tests isolés; les classifications timeout/connexion ont été exercées dans des tests unitaires directs, sans validation HTTP/ASGI.
- [x] Sérialiser une génération globale par verrou non bloquant au niveau du processus.
- [ ] Garder Uvicorn à un seul worker ou ajouter une coordination interprocessus avant d'en utiliser plusieurs.
- [x] Valider un premier cycle HTTP réel depuis le frontend jusqu'à llama.cpp et retour d'une réponse réelle. Les tests dédiés timeout/déconnexion ASGI restent à faire.
- [x] Garder le lancement llama.cpp hors de l'API et ne pas ajouter de streaming dans cette phase.

### Phase 3 — Frontend assistant-ui

- [x] Créer le scaffold frontend Vite React/TypeScript et installer assistant-ui dans l'environnement local.
- [x] Créer les DTO frontend, la conversion `MessageDto` vers `ThreadMessageLike` et le client HTTP correspondant aux routes du contrat; build TypeScript/Vite et premier échange HTTP réel via l'interface réussis.
- [x] Intégrer `useExternalStoreRuntime` dans `SeptRuntimeProvider` et exposer le store aux composants avec `useSeptUiStore()`.
- [x] Construire la première interface claire SeptGPT : logo, sidebar, création/sélection de conversations, fil, saisie et états de chargement/erreur.
- [x] Vérifier le build le 3 décembre 2026 : `tsc -b && vite build` réussi; avertissement Vite non bloquant sur un chunk JavaScript >500 Ko minifié.
- [x] Versionner le frontend local sur GitHub après revue ciblée (commit `b158bef`).
- [ ] Ajouter le rendu Markdown et code.
- [ ] Vérifier les changements de conversation et les réponses tardives sans mélanger les fils.
- [x] Valider un premier échange réel depuis SeptGPT via l'API TEST et llama.cpp; un second message a poursuivi le même fil.

### Phase 4 — Validation TEST puis activation PROD

- [x] Effectuer le premier échange réel via le service TEST; poursuivre la validation sur TEST.
- [ ] Utiliser uniquement des bases temporaires isolées pour les tests automatisés.
- [ ] Ne jamais lancer un test sur une base persistante réelle.
- [ ] N'activer PROD qu'après validation et sélection explicite.
- [ ] Ne modifier aucun schéma SQLite sans besoin démontré et décision séparée.

### Phase 5 — Cockpit d'inspection

- [ ] Afficher les informations structurelles de la base et la version du schéma.
- [ ] Afficher le résumé actif et ses sources actuelles.
- [ ] Afficher les opérations mémoire disponibles.
- [ ] Étiqueter les recherches ou diagnostics recalculés comme instantanés, jamais comme traces historiques.
- [ ] Concevoir séparément l'instrumentation par génération (run-id, contexte final, éléments mémoire/sources, tokens, durées, erreurs) et sa politique de rétention avant de la présenter comme disponible.

### Phase 6 — Évolutions ultérieures

- [ ] Étudier le streaming après validation du flux synchrone.
- [ ] Étudier annulation et reprise de génération avec le runtime llama.cpp réellement utilisé.
- [ ] Ajouter les diagnostics détaillés uniquement après instrumentation et règles de confidentialité.

## 4. Contrat et état d'implémentation

Le contrat [FRONTEND_BACKEND_CONTRACT.md](FRONTEND_BACKEND_CONTRACT.md) correspond à l'API FastAPI TEST dans `Sept/serv_test/scripts/api_server.py`. Le premier échange réel depuis SeptGPT a été effectué le 4 décembre 2026 via Uvicorn, Vite et llama.cpp. Un second message a poursuivi le même fil. Les tests directs sur base temporaire et `run_turn()` simulé restent des validations unitaires distinctes de ce premier test réel.

Le frontend et l'API sont versionnés sur GitHub `main`; les versions locales observées sont : Vite 8.4.1, React 19.3.1, TypeScript 7.0.2 et `@assistant-ui/react@0.15.38`. Le rechargement navigateur et la relecture complète du fil restent à vérifier.

## 5. Garde-fous non négociables

- Racine active unique : `C:\\Users\\Seb\\Documents\\Codex\\SEPT`.
- `D:\\SEPT` est abandonné et ne doit jamais être utilisé.
- Pas de cloud, de backend hébergé ni d'appel direct du navigateur vers llama.cpp.
- Pas d'accès SQLite depuis le frontend.
- Pas de migration ou d'écriture via les routes GET.
- Pas de test sur les bases PROD/TEST persistantes.
- Pas de changement de schéma, suppression de données ou nettoyage Git implicite.
- Pas d'installation globale, de pollution du PATH ou de modification d'autres environnements.

## 6. Relation avec l'audit

`INTERFACE_ARCHITECTURE_AUDIT.md` conserve les constats techniques, les limites et les risques observés au 3 décembre 2026. Ce document reste le carnet de route et la source de justification technique. `UI_PLAN.md` suit les décisions retenues et l'avancement des phases; il ne remplace pas l'audit.
