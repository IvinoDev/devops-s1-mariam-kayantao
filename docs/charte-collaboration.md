# Charte de collaboration — CharteDev

Règles partagées pour travailler sur le dépôt `devops-s1-mariam-kayantao` (GitHub : IvinoDev).

## 1. Convention de nommage des branches

| Type | Format | Exemple |
|------|--------|---------|
| Branche principale | `main` | `main` |
| Fonctionnalité | `feature/<sujet-court>` | `feature/charte-collaboration` |
| Correction | `fix/<sujet-court>` | `fix/readme-lien-distant` |
| Documentation | `docs/<sujet-court>` | `docs/retour-experience` |

Règles :

- Une tâche = une branche dédiée.
- Pas de développement direct sur `main` (intégration uniquement après revue).
- Noms en minuscules, mots séparés par des tirets.

## 2. Règles de commits

- Messages **explicites** : une personne qui lit l’historique doit comprendre l’intention.
- Format conseillé : `type(scope): description courte`  
  Types : `feat`, `fix`, `docs`, `chore`, `refactor`, `test`.
- **Un commit = une modification logique** (commit atomique).
- Éviter : `wip`, `fix`, `update` sans contexte.

Exemples :

- `docs(charte): définir le nommage des branches`
- `docs(charte): ajouter revue, conflits et definition of done`
- `Initialisation du README avec prérequis et commandes de démarrage`