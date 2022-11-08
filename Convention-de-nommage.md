Voici nos conventions de nommages :

## AWS

Nous nous sommes inspiré de la [convention de nommage des buckets AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html).

Pour les images qui seront stockées dans S3 ainsi que les analyses au format JSON, c'est l'utilisateur qui choisit le nom de ces fichiers (exemple: *montreux.jpeg* pour une photo de Montreux. Le fichier json sera nommé *montreux.jpeg.json*). Pour des raisons pratiques nous allons probablement changer cela dans un futur proche et mettre des uid en tant que nom de fichier.

## Commit
Nos commis sont inspiré des [Conventionnal Commits](https://www.conventionalcommits.org/en/v1.0.0/). Nous utilisons toujours un préfix (`fix:` pour un fix, `feat:` pour une nouvelle feature, `chore:` si nous ajoutons des fichiers, `test:` pour les tests et `refactor:` pour les refactors) puis nous ajoutons la description du commit en anglais.

Voici un exemple de commit: `feat: created commands to use AWS Rekognition`.

## Branches 

Nous avons choisi de nommer nos branches en anglais. De plus, le nom doit être concis et expliquer l'intérêt de la branche.

Exemple: C'est sur la branche `labelDetector` que nous allons implémenter les fonctionnalités liées à l'analyse d'image.