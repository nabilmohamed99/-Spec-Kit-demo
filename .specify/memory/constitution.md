<!--
Sync Impact Report:
- Version change: 1.0.0 -> 1.1.0 (or initial to 1.0.0)
- List of modified principles:
  - Architecture (Feature-based)
  - Technology Stack
  - Code Standards
  - UI Rules
  - Performance
- Added sections: None (Mapped directly to Core Principles)
- Removed sections: SECTION_2, SECTION_3
- Templates requiring updates: ⚠ pending (.specify/templates/plan-template.md, .specify/templates/spec-template.md, .specify/templates/tasks-template.md)
- Follow-up TODOs: None
-->
# Spec-kit Constitution

## Core Principles

### I. Architecture (Feature-based)
Le projet suit une "feature-based architecture". Le code MUST être organisé par fonctionnalité plutôt que par couche technique (e.g., `src/`, `app/`, `features/`, `shared/`). Chaque fonctionnalité MUST contenir ses propres composants, hooks, services, validation et types. Les fonctionnalités MUST être indépendantes et ne pas importer directement d'autres fonctionnalités. La logique partagée MUST aller dans `shared/`.

### II. Technology Stack
- **Framework** : React Vite
- **Langage** : TypeScript
- **Styling** : TailwindCSS
- **Forms** : React Hook Form
- **Validation** : Zod
- **API Communication** : Axios

### III. Code Standards
- Tout le code MUST utiliser TypeScript.
- Les composants MUST être petits et réutilisables.
- La logique métier ne MUST PAS se trouver à l'intérieur des composants UI.
- Les appels API MUST être à l'intérieur des fichiers de service.
- La validation MUST être séparée des composants.

### IV. UI Rules
Tous les formulaires MUST :
- Afficher les erreurs de validation.
- Inclure des états de chargement.
- Désactiver la soumission pendant les requêtes.

L'interface utilisateur MUST être responsive pour mobile et desktop.

### V. Performance
- Éviter les re-renders inutiles.
- Utiliser le "lazy loading" pour les composants lourds.

## Governance

- All code reviews MUST verify compliance with these Core Principles.
- Amendments to this constitution require updating this document and adjusting project templates to reflect new rules.

**Version**: 1.0.0 | **Ratified**: 2026-05-08 | **Last Amended**: 2026-05-08
