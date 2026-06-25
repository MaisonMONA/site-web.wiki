
**NOTE:** Pour que ceci fonctionne, il faut avoir un accès SSH configuré au serveur picasso (celui du MONA).

### 1. Se connecter au serveur
* Établir la connexion à distance avec le serveur de production.
`ssh picasso` + se connecter avec ses identifiants du DIRO.


### 2. Naviguer vers le dossier racine web
* Se déplacer dans le répertoire public-html.
`cd public-html/`

### 3. Accéder au dossier du projet
* Se déplacer dans le dossier spécifique au projet mona-web.
`cd mona-web/`

### 4. Récupérer les dernières modifications
* Télécharger et intégrer les derniers changements depuis le dépôt Git distant.
`git pull`

