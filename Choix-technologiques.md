Voici nos choix technologiques !

Notre projet est en java car c'est le langage conseillé/imposé pour ce laboratoire. Nous avons choisi la version [Java 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html) car c'est la Long Term Support et nous n'avons aucun utilité à partir sur une version plus récente.
De plus, nous sommes parti sur un projet [Maven](https://maven.apache.org/download.cgi) afin de pouvoir facilement gérer nos dépendances. Nous sommes sur la version 3.8 de Maven car c'est la version la plus récente.

Nous travaillons actuellement avec le cloud AWS mais notre code permet de facilement changer de cloud Provider.
Nous avons donc inclus le [SDK d'Amazon](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/home.html) dans nos dépendances. Nous avons pris la version 2 du SDK bien que la version 1 ne soit pas dépréciée. En effet, cela ne faisait pas sens de partir sur une ancienne version quand la nouvelle est disponible et marche parfaitement.

Pour les tests, nous avons choisi la librairie [Junit](https://junit.org/junit5/docs/current/user-guide/) dans sa version 5. Nous avons choisi cette technologie car c'est l'une des plus connue et pratique parmi celle proposée. De plus nous avons l'habitude de travailler avec cette librairie.

Nous utilisons la librairie [dotenv](https://github.com/cdimascio/dotenv-java) afin de gérer nos variables d'environnement. Nous l'avons choisie car elle permet de gérer des fichier .env très facilement. De plus c'est une librairie opensource qui a environ ~200 stars.