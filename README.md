# Spec-Kit Demo

Ce dépôt sert de démonstration pour l'utilisation de **Spec-Kit**, un outil permettant de générer automatiquement des spécifications, plans d'implémentation et listes de tâches à partir d'expressions de besoins naturels.

## Installation

Pour installer l'outil `speckit` via `uv` :

```bash
uv tool install git+https://github.com/github/spec-kit.git
```

## Étapes de la Démo

Voici le workflow complet utilisé pour générer ce projet :

### 1. Initialiser la Constitution (`speckit-constitution`)

La première étape consiste à définir les règles d'architecture, les standards de code et la stack technologique via une constitution :

```bash
# Saisie de l'utilisateur :
La constitution :
- Architecture : Feature-based (src/ features/ shared/)
- Stack : React Vite, TypeScript, TailwindCSS, React Hook Form, Zod, Axios
- Code Standards : Typé, composants réutilisables, pas de logique métier dans l'UI
- UI Rules : Afficher les erreurs, états de chargement, désactiver pendant soumission, responsive
- Performance : Éviter les re-renders inutiles
```
Cela génère le fichier `.specify/memory/constitution.md` qui dictera les règles pour tout le projet.

### 2. Créer une Spécification (`speckit-specify`)

Ensuite, nous décrivons une fonctionnalité, comme la page de connexion, à l'aide de la commande :

```bash
/speckit-specify La page de connexion permet aux utilisateurs de s'authentifier dans l'application à l'aide de leur adresse e-mail et de leur mot de passe. Elle doit être sécurisée, conviviale et responsive...
```
Cela crée un dossier `specs/001-login-page/` avec un fichier `spec.md` détaillé contenant les scénarios d'utilisation (User Stories) et les critères d'acceptation.

### 3. Planifier l'Implémentation (`speckit-plan`)

Nous définissons ensuite comment cette fonctionnalité sera implémentée techniquement, en nous basant sur la spécification et la constitution :

```bash
/speckit-plan use sonner as toast and axios for https requestes
```
Cela génère un `plan.md`, un modèle de données (`data-model.md`), des contrats d'API (`contracts/api.md`) et un guide de démarrage (`quickstart.md`).

### 4. Générer les Tâches (`speckit-tasks`)

Enfin, nous traduisons tout cela en une liste de tâches actionnables :

```bash
/speckit-tasks
```
Cela crée le fichier `tasks.md`, organisé par phases et par "User Story", prêt pour l'implémentation (`/speckit-implement`) ou pour la synchronisation avec GitHub Issues (`/speckit-taskstoissues`).

---
Démo générée automatiquement via Antigravity.
