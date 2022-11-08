Voici nos conventions de nommages :

## Code

Nous utilisons la convention de nommage Java de [Oracle](https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html). La documentation est en français et tout le reste est en anglais.

## AWS

Nous nous sommes inspirés de la [convention de nommage des buckets AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html).

Pour les images qui seront stockées dans S3 ainsi que les analyses au format JSON, c'est l'utilisateur qui choisit le nom de ces fichiers (exemple: *montreux.jpeg* pour une photo de Montreux. Le fichier json sera nommé *montreux.jpeg.json*). Pour des raisons pratiques nous allons probablement changer cela dans un futur proche et mettre des uid en tant que nom de fichier.

## Commit
Nous suivons les recommandations de [Conventionnal Commits](https://www.conventionalcommits.org/en/v1.0.0/) avec des commits en anglais.

Voici un exemple de commit: `feat: created commands to use AWS Rekognition`.

## Branches 

Nous avons choisi de nommer nos branches en anglais. De plus, le nom doit être concis et expliquer l'intérêt de la branche.
Les branches liées à des pull requests mergées ne sont pas supprimées.

Exemple: C'est sur la branche `labelDetector` que nous allons implémenter les fonctionnalités liées à l'analyse d'image.