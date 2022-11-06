Nous avons choisi de protéger la branche Main (pas possible de commit sur cette branche) car cette dernière sera utilisée par la suite pour le déploiement automatique. Afin d'amener nos modifications sur Main, nous devons passer par des Pull Request.

Nous avons ensuite la branche Dev. Cette branche n'est protégée, mais nous essayons d'y faire très peu de commit. En effet, les rares commit sur cette branche seront des petits fix ne nécessitant pas la création d'une branche dédiée.

Nous avons une liste d'[issue](https://github.com/AMT-TEAM07/PictureLabelizer/issues) et pour chaque issue, nous créons une branche afin de la résoudre.
A la création de la branche, nous créons une Pull Request en draft vers la branche Dev. Une fois l'issue résolue, nous mergeons cette Pull Request dans la branche Dev.

Lorsqu'un certains nombre d'issue ont été résolues et merge dans Dev et que la branche Dev est stable, nous faisons une Pull Request pour la branche main. 