Nous avons choisi de protéger la branche Main (pas possible de commit sur cette branche) car cette dernière sera utilisée par la suite pour le déploiement automatique. Afin d'amener nos modifications sur Main, nous devons passer par des Pull Request.

Nous avons ensuite la branche Dev. Cette branche est également protégée, nous ne pourrons donc la modifier que via des Pull Request. 

Nous avons une (liste d'issue)[https://github.com/AMT-TEAM07/PictureLabelizer/issues] et pour chaque issue, nous créons une branche afin de la résoudre.
A la création de la branche, nous créons une Pull Request en draft vers la branche Dev. Une fois l'issue résolue, nous mergeons cette Pull Request dans la branche Dev.

Lorsqu'un certains nombre d'issue ont été résolue, merge dans Dev et que cette dernière est stable, nous faisons une Pull Request pour la branche main. 