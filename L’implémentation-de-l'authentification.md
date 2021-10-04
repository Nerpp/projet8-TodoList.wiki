#  Création de l'authentification

Le formulaire de connexion à été amorcé par la commande make:auth du bundlede MakerBundle.

`symfony console make:auth`

les élément générés automatiquement : 

1. Routes et contrôleur de connexion/déconnexion

Le fichier src/Controller/SecurityController.php il contrôlera les informations envoyé, si aucune information envoyé il génèrera un formulaire HTML vide.

2. Un modèle qui affiche le formulaire de connexion

Le modèle a très peu à voir avec la sécurité : il génère un formulaire HTML traditionnel qui se soumet à /login, le path dans le code templates\security\login.html.twig .

3. Une classe d'authentificateur Guard

Dans le fichier src/Security/LoginFormAuthenticator.php, il traite le formulaire complété.

4. Le fichier de configuration

Dans le fichier config/packages/security.yaml, on active l'authentificateur Guard et configurer la route de déconnexion.


## La vérification de connections de l'utilisateur

Une fois que le GardAUthenticateur à été exécuté, on peut ajouter des paramètres de vérification supplémentaire en créant manuellement le fichier Userchecker.php path : src\Security\UserChecker.php .

Dans le code TODO-List on vérifiera que l'utilisateur à bien vérifier l'email de son compte et on interdira a un utilisateur qui utilisera l'adresse email anonyme@gmail.com de se connecter.








