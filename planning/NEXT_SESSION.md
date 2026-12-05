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
