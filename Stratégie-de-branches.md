Nous avons choisi de protéger notre branche `main` car cette dernière sera utilisée par la suite pour le déploiement automatique. Afin d'amener nos fonctionnalités sur `main`, nous devons passer par des Pull Request.

Nous avons ensuite la branche `dev`. Cette branche n'est pas protégée, mais nous essayons d'y faire très peu de commits directement. En effet, les rares commits sur cette branche seront des petits fix ne nécessitant pas la création d'une branche dédiée.

Nous avons une liste d'[issues](https://github.com/AMT-TEAM07/PictureLabelizer/issues) et pour chaque issue (ou groupe d'issues si ces dernières peuvent se résoudre ensemble), nous créons une feature branch.

A la création de la branche, nous créons une Pull Request en draft vers la branche `dev`. Une fois l'issue résolue, nous mergeons cette Pull Request dans la branche `dev`.

Lorsqu'un certain nombre d'issues ont été résolues et mergées dans `dev` et que la branche `dev` est stable, nous faisons une Pull Request pour la branche main et lui apportons les dernières fonctionnalités.