# SEPT — roadmap

**Mise à jour :** 5 décembre 2026  
**Dépôt :** `meyu1/Sept`, branche `main` (SHA courant sur GitHub)

## 1. Socle livré

- [x] Chat CLI local relié à llama.cpp via API compatible OpenAI.
- [x] Persistance de l'historique conversationnel dans SQLite.
- [x] Séparation des services PROD et TEST, avec bases par défaut indépendantes.
- [x] Schéma de base V2 et migrations évolutives V3/V4.
- [x] Recherche de souvenirs actifs via FTS5.
- [x] Extraction de candidats mémoire, provenance, contrôle des conflits et approbation/rejet.
- [x] Génération et stockage incrémental des résumés conversationnels V3 après commit du tour.
- [x] Réinjection du résumé actif et des messages récents, avec fallback vers l'historique brut.
- [x] Consolidation des éléments admissibles du résumé vers la mémoire durable.
- [x] Vérification SHA-256 exacte des migrations V3+ à chaque ouverture.
- [x] Tests unitaires et E2E locaux sur bases temporaires isolées.
- [x] Règle Git `.gitattributes` pour imposer LF aux fichiers SQL.
- [x] Correction locale des fins de ligne des migrations 003/004 en PROD et TEST.
- [x] Smoke test CLI réussi après le déplacement : SEPT retrouve le prénom Seb.

## 2. Validation rapportée

- L'utilisateur a rapporté `Ran 69 tests in 8.476s — OK` le 2 décembre 2026.
- Le smoke test récent a consommé 191 tokens sur un budget d'entrée de 60 416 tokens.
- Vérification en lecture seule le 5 décembre : schéma V4 et registre migrations 1–4 dans PROD et TEST; les SHA-256 des fichiers 003/004 correspondent aux deux registres.
- Aucun test n'a été relancé pendant l'audit documentaire.
- Les migrations 003/004 des deux services sont en LF dans le working tree.

Ces validations sont locales et rapportées. Aucun workflow GitHub Actions n'est présent sur main ; aucun résultat CI courant ne doit être revendiqué.

## 3. Interface SeptGPT — jalon opérationnel atteint

**État au 4 décembre 2026 :** l'interface graphique locale est construite et raccordée au cœur SEPT. Un premier échange réel a été effectué depuis le navigateur, puis un second message a poursuivi la même conversation.

- [x] Choisir assistant-ui avec ExternalStoreRuntime et construire le frontend React/TypeScript local.
- [x] Créer l'interface claire et minimaliste SeptGPT : logo, sidebar, historique, nouvelle discussion, fil et compositeur.
- [x] Créer les DTO, la conversion des messages et le client HTTP frontend.
- [x] Implémenter localement l'API FastAPI TEST avec les trois routes du contrat V1.
- [x] Raccorder le proxy Vite et le client frontend à l'API locale.
- [x] Démarrer Uvicorn sur loopback, Vite en serveur de développement et llama.cpp sur son endpoint local.
- [x] Réaliser un premier échange réel depuis SeptGPT jusqu'au moteur local et afficher la réponse.
- [x] Envoyer un second message dans le même fil sans recréer de conversation.
- [ ] Recharger la page et vérifier la relecture complète de l'historique depuis SQLite.
- [ ] Vérifier plusieurs conversations indépendantes et l'absence de mélange.
- [x] Valider localement le parcours frontend → API TEST → moteur.
- [ ] Vérifier Host/Origin/CORS et les limites de lancement avant tout usage au-delà de la machine locale.
- [ ] Définir l'identité et la personnalité de SEPT, distinctes de celles du modèle.
- [ ] Vérifier la provenance des informations personnelles retrouvées dans une nouvelle conversation.
- [ ] Concevoir la mémorisation explicite depuis le chat, avec confirmation après écriture persistante réelle.
- [ ] Instrumenter la latence autour de llama.cpp. Les logs fournis montrent environ 215–225 tokens/s en génération; la latence ressentie existait déjà avant l'API et sa cause n'est pas encore identifiée.
- [ ] Étudier le streaming après instrumentation et validation du parcours synchrone.

Le contrat d'échange est [FRONTEND_BACKEND_CONTRACT.md](../frontend/FRONTEND_BACKEND_CONTRACT.md); le suivi détaillé est [UI_PLAN.md](../frontend/UI_PLAN.md); l'état opérationnel et la prochaine reprise sont décrits dans [NEXT_SESSION.md](NEXT_SESSION.md) et [ARCHITECTURE.md](../architecture/ARCHITECTURE.md). Le code de l'API et du frontend est conservé dans le workspace applicatif local. Le jalon interface fonctionnelle est terminé; les validations de persistance après rechargement, identité, mémoire, sécurité et instrumentation restent ouvertes.
## 4. Dettes techniques avant ou pendant le chantier GUI

- [ ] Vérifier que le lanceur llama.cpp résout ses chemins depuis la configuration du workspace actif.
- [x] Maintenir les bases SQLite et les artefacts runtime hors du dépôt documentaire.
- [x] Maintenir les caches et dépendances d'exécution hors du dépôt documentaire.
- [ ] Définir une procédure de sauvegarde/restauration et de promotion TEST vers PROD.

## 5. Hors périmètre actuel

- Streaming SSE.
- Tool calling et boucle agentique.
- Reconstruction complète de tous les détails Harmony.
- Accès réseau distant ou hébergement cloud.
- Embeddings et recherche vectorielle tant qu'un besoin mesuré ne les justifie pas.

## Règle de mise à jour

Une case cochée doit correspondre à un fichier présent sur main ou à une validation locale clairement identifiée. Toujours distinguer code versionné, tests exécutés, smoke tests réels et état de production.
