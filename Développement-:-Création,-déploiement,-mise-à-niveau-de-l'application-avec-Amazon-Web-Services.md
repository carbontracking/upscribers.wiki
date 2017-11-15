# Amazon Web Services

Amazon Web Services (AWS) est une plateforme de services de cloud sécurisée qui fournit un grand nombre de services d'infrastructure, comme de la puissance de calcul, des options de stockage, des fonctions de mise en réseau et des bases de données.
Le stockage de fichiers, de base de données, ainsi que le déploiement du site web est réalisé avec les services que AWS propose.

## Création d'un utilisateur Identity Access Management (IAM) et mise en préparation de la sécurité
[h3 pour stratégie, rôle, utilisateur ?]
[...]

## Création d'une instance avec Amazon Elastic Beanstalk
[h3 pour Création, utilisation, déploiement ?]

Le site web monté par Carbontracking se veut être une application que l'utilisateur peut utiliser via le navigateur. A la recherche d'une mise en place rapide compatible avec la technologie NodeJS, Elastic Beanstalk (EB) est un service AWS qui répond à ce besoin.

La création d'une instance se fait à partir de la console AWS, en allant sur le service Elastic Beanstalk : 
 - Sur la barre de menu Elastic Beanstalk, cliquer sur "Créer une nouvelle application", puis remplir les champs "Nom" et "Description" avant de "Créer".
 - Dans la liste déroulante "Actions" apparu avec l'application, choisir "Créer un environnement", puis choisir "Environnement de serveur web" avant de "Sélectionner".
 - Une nouvelle page avec plusieurs champs à remplir apparait : 
   - Dans la zone "Informations sur l'environnement", des champs de textes sont disponibles afin de nommer l'application, la décrire, ainsi que générer une partie de son nom de domaine.
   - Dans la zone "Configuration de base", la plateforme doit être choisi (ici NodeJS). Il est possible de laisser un code d'exemple à la création de l'instance pour le tester directement, ou bien mettre un travail déjà réalisé à partir d'un fichier ZIP ou d'un déploiement antérieur du projet.
   - Il est possible de configurer en profondeur (Le type de serveur, la taille disponible, la sécurité AWS utilisée, etc...) avec le bouton "configurer plus d'options". Ce champs est important pour : 
     - Créer une base de données. La technologie utilisée est mySQL.
     - [Préciser sécurité maintenant ?]

Note : Le seul système d'exploitation proposé et utilisé actuellement pour une configuration utilisant NodeJS est "Amazon Linux".

La validation de la page va créer le nouvel environnement configuré. Sa création et son accès peut prendre un certain temps (10 minutes au maximum).

## Accéder à l'instance de l'application avec Secure Shell (SSH)
[...]

## Création d'un Bucket avec Amazon Simple Storage Service (S3) et application
[...]

## AWS CLI et AWS EB, l'interface en ligne de commande
[...]

## Utilisation de la base de données avec Amazon Relational Database Service (RDS)
[...]