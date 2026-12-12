# Retour d’expérience — Activité Git S1

## Contexte

Mise en place du dépôt **CharteDev** (`devops-s1-mariam-kayantao`) : README sur `main`, charte sur une branche de fonctionnalité, puis fusion et vérification par clone.

## Difficultés rencontrées

La principale difficulté a été de **respecter des commits atomiques** sur `feature/charte-collaboration` alors que la charte forme un ensemble cohérent. J’ai d’abord tendance à tout valider en un seul commit, ce qui rend la relecture moins claire pour un pair ou le tuteur.

Une seconde friction concerne la **synchronisation avec le distant** : bien configurer `origin`, pousser la branche feature avant la revue, puis `main` après le merge. J’ai vérifié le suivi avec `git branch -vv` pour éviter un push sur la mauvaise référence.

## Méthodes de résolution

J’ai découpé la charte en **deux commits distincts** (conventions de branches et commits, puis revue, conflits et Definition of Done). Pour la revue, j’ai utilisé `git diff main..feature/charte-collaboration` afin de ne montrer que les ajouts utiles.

Après fusion sur `main`, j’ai effectué un **clone dans un autre répertoire** pour confirmer que `README.md`, `docs/charte-collaboration.md` et l’historique graphique étaient bien présents côté distant, sans me fier uniquement à ma copie de travail locale.

## Pratique DevOps retenue

Je retiens le triptyque **branche courte → revue → merge contrôlé** sur `main`, avec des messages de commit lisibles et une DoD qui inclut le push et le clone de contrôle. Cette discipline limite les régressions sur la documentation partagée et rend le travail **vérifiable par un tiers**, comme l’exige l’activité S1.