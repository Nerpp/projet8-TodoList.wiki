Le GardAuthenticator de Symfony récupére le mot de passe du formulaire HTML qu'il reçoit, et l'username grâce à la fonction authenticate(Request $request): PassportInterface dans le fichier src\Security\EmailVerifier.php .

`return new Passport(
            new UserBadge($username),
            new PasswordCredentials($request->request->get('password', '')),
            [
                new CsrfTokenBadge('authenticate', $request->get('_csrf_token')),
            ]

        );`

On Observe que symfony va traiter un tableau, il récupère bien le password et l'username, L'username est différend du nom d'affichage, c'est juste la détermination d'un tableau multidimensionnel.

L'email est utilisé dans le code TODO-List pour authentifié l'utilisateur, en remplacement du nom d'utilisateur pour des questions de sécurité.

Dans cette version il suffit de se rendre dans le fichier config\packages\security.yaml afin de changer la property de l'entity dans app_use_provider ligne 36, pour déterminer la property de doctrine qui sera utiliser pour aller rechercher le mot de passe de l'utilisateur.

` providers:
        # used to reload user from session & other features (e.g. switch_user)
        app_user_provider:
            entity:
                class: App\Entity\User
                property: email`