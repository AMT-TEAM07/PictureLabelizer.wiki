Voici nos choix technologiques !

Notre projet est développé en Java, le langage imposé pour notre laboratoire. Nous avons choisi la version [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/) car il s'agit de la version LTS (Long Term Support), nous assurant une bonne compatibilité avec les providers que nous utilisons.
De plus, nous utilisons [Maven 3.8](https://maven.apache.org/download.cgi afin de pouvoir facilement gérer nos dépendances. Nous sommes partis sur Maven plutôt que Gradle parce que nous sommes familiers avec cet outil build que nous avons utilisé à plusieurs reprises dans d'autres laboratoires.

Nous implémentons nos micro-services avec le cloud AWS mais notre code permet de changer facilement de Cloud Provider.
Nous avons donc inclu le [SDK d'Amazon](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/home.html) dans nos dépendances. Nous avons pris la version 2 du SDK bien que la version 1 ne soit pas dépréciée. En effet, cela ne faisait pas sens de partir sur une ancienne version quand la nouvelle est disponible et marche parfaitement.

Pour les tests, nous avons choisi la librairie [JUnit](https://junit.org/junit5/docs/current/user-guide/) dans sa version 5. Nous avons choisi cette technologie car c'est l'une des plus connue et pratique parmi celles proposées. De plus nous avons l'habitude de travailler avec cette librairie aussi.

Finalement, pour gérer nos identifiants et nos secrets, nous utilisons un fichier `.env`. Nous avons privilégié ce format par rapport à un éventuel fichier `.properties` car il s'agit d'un fichier populaire et pratique pour les types de déploiements que nous voulons faire. 

Pour utiliser ce fichier `.env` avec nos programmes Java, nous avons rajouté la librairie [dotenv](https://github.com/cdimascio/dotenv-java) qui gère très facilement nos variables d'environnement. Nous avons choisi cette librairie en particulier pour sa simplicitié et sa relative popularité par rapport aux autres solutions explorées.