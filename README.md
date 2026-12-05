# SEPT — documentation

SEPT est un compagnon conversationnel local construit autour de GPT-OSS 20B, llama.cpp, Python et SQLite.

Ce dépôt contient uniquement la documentation du projet. Le code, les bases de données, les modèles et les environnements d'exécution restent dans le workspace local.

## Documents

- [Architecture](architecture/ARCHITECTURE.md)
- [Schéma mémoire](memory/MEMORY_SCHEMA.md)
- [Interface et contrat API](frontend/UI_PLAN.md)
- [Contrat Frontend / Backend](frontend/FRONTEND_BACKEND_CONTRACT.md)
- [Audit de l'interface](frontend/INTERFACE_ARCHITECTURE_AUDIT.md)
- [Roadmap](planning/ROADMAP.md)
- [Prochaine session](planning/NEXT_SESSION.md)

## Principes

- Exécution locale, données sous le contrôle du propriétaire.
- SQLite reste la source de vérité pour l'historique et la mémoire.
- Les tests utilisent des bases temporaires isolées.
- Aucune donnée SQLite, aucun modèle ni runtime ne sont hébergés dans ce dépôt documentaire.
