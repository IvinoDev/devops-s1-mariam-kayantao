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

## 3. Critères de revue

Avant toute fusion vers `main`, le changement est relu (Pull Request sur GitHub ou `git diff main..feature/<branche>` en local).

La revue vérifie :

- [ ] Le diff correspond au sujet de la branche.
- [ ] Les commits sont atomiques et bien nommés.
- [ ] La documentation est lisible (Markdown, liens valides).
- [ ] Aucun secret (token, mot de passe, `.env`) dans les fichiers ou captures.
- [ ] Cohérence avec le README et le reste du dépôt.

Au moins **une relecture** par un pair ou le tuteur avant merge.

## 4. Traitement des conflits

1. Mettre à jour la branche avec `main` avant fusion :
   ```bash
   git fetch origin
   git switch feature/<branche>
   git rebase origin/main
   ```
   (Alternative équipe : `git merge origin/main`.)

2. Ouvrir les fichiers marqués en conflit, choisir ou fusionner le contenu manuellement.

3. Valider : `git add <fichiers>` puis `git rebase --continue` ou finaliser le merge.

4. Si blocage : partager le message d’erreur Git et le nom du fichier concerné pour aide.

Ne pas fusionner sur `main` tant qu’un conflit n’est pas résolu et relu.

## 5. Definition of Done (DoD)

Une livraison est **terminée** lorsque :

- [ ] Le travail est sur une branche `feature/*` (ou `docs/*` / `fix/*`) et poussé sur `origin`.
- [ ] Au moins **deux commits atomiques** lorsque la consigne le demande (ex. charte).
- [ ] Revue effectuée et remarques traitées.
- [ ] Branche fusionnée dans `main` avec merge explicite (`git merge --no-ff` recommandé).
- [ ] `main` poussée sur le dépôt distant.
- [ ] Clone de vérification : fichiers présents et historique cohérent (`git log --graph`).
- [ ] Preuves à jour dans `preuves/` pour la remise Moodle si applicable.

## 6. Dépôt distant et synchronisation

- Remote : `origin` → `https://github.com/IvinoDev/devops-s1-mariam-kayantao.git`
- Publier une branche : `git push -u origin <nom-branche>`
- Publier `main` après merge : `git push origin main`