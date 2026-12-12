# CharteDev — Dépôt de référence Git (Semaine 1 DevOps)

Petit dépôt de projet pour formaliser les règles de collaboration en équipe et s'entraîner au workflow Git : branche de fonctionnalité, commits atomiques, revue et fusion sur `main`.

## Prérequis

- **Git** ≥ 2.40 (`git --version`)
- Un **terminal** (Terminal sur macOS, Git Bash sur Windows)
- Un **éditeur** (VS Code, Notepad++, etc.)
- **Dépôt distant** : https://github.com/IvinoDev/devops-s1-mariam-kayantao.git

Configuration Git recommandée (une fois par machine) :

```bash
git config --global user.name "votre nom d'utilisateur"
git config --global user.email "votre adresse e-mail"
git config --global init.defaultBranch main
```

> Ne commitez jamais de mots de passe, tokens ou fichiers `.env` contenant des secrets.

## Démarrage

Cloner le dépôt et consulter la documentation :

```bash
git clone https://github.com/IvinoDev/devops-s1-mariam-kayantao.git devops-s1-mariam-kayantao
cd devops-s1-mariam-kayantao
```

Vérifier la branche et l'historique :

```bash
git branch -vv
git log --oneline --graph --decorate -10
```

Ouvrir la charte d'équipe dans votre éditeur : `docs/charte-collaboration.md`.

## Contenu du dépôt

| Fichier / dossier | Description |
|-------------------|-------------|
| `README.md` | Présentation du projet et commandes de démarrage |
| `docs/charte-collaboration.md` | Conventions branches, commits, revue, conflits, Definition of Done |
| `docs/retour-experience.md` | Retour d'expérience sur la pratique Git / DevOps |
| `preuves/` | Captures pour la remise (`git log`, branches/distant, clone de vérification) |

## Contributeurs

- **Mariam Kayantao**