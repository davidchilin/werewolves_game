[🇬🇹 Español](README.es.md) | [🇩🇪 Deutsch](README.de.md) | [🇨🇳 中文](README.zh.md) |  [🇧🇷 Português](README.pt.md) | [🇨🇦 English](README.md)
<a href="https://f-droid.org/packages/io.github.davidchilin.werewolves_game/"><img src="https://fdroid.gitlab.io/artwork/badge/get-it-on-en.svg" alt="Obtenir sur F-Droid" align="right" height=60/></a>
<a href="https://apt.izzysoft.de/fdroid/index/apk/io.github.davidchilin.werewolves_game?repo=main"><img src="https://gitlab.com/IzzyOnDroid/repo/-/raw/master/assets/IzzyOnDroid.png" alt="Obtenir sur IzzyOnDroid" align="right" height=60/></a>
<a href="https://github.com/davidchilin/werewolves_game/releases"><img src="https://raw.githubusercontent.com/andOTP/andOTP/master/assets/badges/get-it-on-github.png" alt="Obtenir sur GitHub" align="right" height=60></a>
![](https://repository-images.githubusercontent.com/1001769057/79681f17-e6ca-4261-bbb5-22fa20221af8)
Un jeu de déduction sociale multijoueur auto-hébergé (une seule personne a besoin de lancer l'application)[cite: 1]. Conçu avec Python (Flask) et WebSockets, il prend en charge 24 rôles uniques[cite: 1], **aucun maître du jeu n'est nécessaire**[cite: 1], le mode mobile "Passe-Pass-le-téléphone" (Pass-and-Play)[cite: 1], plusieurs langues simultanées et la gestion automatisée des votes et des morts[cite: 1].
[Instructions d'installation](#setup-and-running-the-project) ou Télécharger l'application serveur pour
[Android (apk) et Linux (x86)](https://github.com/davidchilin/werewolves_game/releases)[cite: 1].

## **Table des matières**
- [**Description**](#--description--)
- [**Fonctionnalités principales**](#--core-features--)
- [**Phases de jeu**](#--game-phases--)
- [**Rôles**](#--roles--)
  * [🌻 Le Village](#---the-village)
  * [🐺 La Meute](#---the-pack)
  * [🎭 Neutre & Solo (Chaos)](#---neutral---solo--chaos-)
- [**Configuration et exécution**](#--setup-and-running--)
  * [Configuration du jeu (config.py)](#game-configuration--configpy-)
  * [Ajouter vos propres rôles](#add-your-own-roles)
  * [Ajouter une localisation / traduction de langue](#add-localization---language-translation)
  * [Application Android](#android-app)
  * [Licence](#license)

## **Description**

Cette application est une implémentation web du jeu de société classique _Loup-Garou_[cite: 1]. Les joueurs (minimum 4, idéalement 7+) rejoignent un salon à l'aide d'un code de jeu unique (par défaut "w")[cite: 1], se voient attribuer secrètement des rôles (Villageois, Loup, Voyante, ...), puis alternent entre les phases de "nuit" et de "jour"[cite: 1]. Pendant la nuit, les loups choisissent secrètement un joueur à éliminer, et la voyante peut enquêter sur le rôle d'un joueur[cite: 1]. Pendant le jour, les joueurs discutent et votent pour lyncher la personne qu'ils suspectent d'être un loup[cite: 1]. Le jeu prend en charge des interactions complexes : des amoureux liés par Cupidon, des morts en chaîne (Piège à miel/Chasseur), des rôles à victoire solo (Tueur en série/L'Idiot) et un "Mode Fantôme" où les joueurs morts peuvent encore influencer l'issue de la partie[cite: 1].

Le jeu est conçu pour être joué en complément d'un chat vidéo ou vocal séparé (comme _Jitsi Meet_ ou Zoom) où la discussion et la tromperie en temps réel ont lieu[cite: 1], **OU** en personne en utilisant un ou plusieurs appareils en mode **Passe-Pass-le-téléphone**[cite: 1].

## **Fonctionnalités principales**

<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/lobby.jpg" width="25%" align="right"/>

- **📱 Mode Passe-Pass-le-téléphone :** Jouez avec un seul téléphone (ou plusieurs) transmis autour de la pièce[cite: 1]. L'interface guide les joueurs pour confirmer leur identité avant d'afficher leur écran de rôle privé[cite: 1].
- **👻 Mode Fantôme :** Les joueurs morts ne sont pas de simples spectateurs[cite: 1]. S'il est activé, les fantômes ont une faible chance de participer aux phases d'accusation et de vote de lynchage[cite: 1].
- **🎭 24 rôles uniques :** Y compris des rôles complexes comme le **Loup-Garou Alpha**, la **Prostituée**, l'**Avocat** et le **Tueur en série**[cite: 1].
- シ **Multilingue** - Jouez à une même partie dans plusieurs langues simultanément[cite: 1].
- **🏆 Conditions de victoire solo :** Les rôles neutres comme le **Monstre**, **L'Idiot** ou le **Villageois Démence** peuvent gagner seuls, sans tenir compte des alliances d'équipe[cite: 1].

- **Contrôles d'administration complets :** L'administrateur est le premier joueur à rejoindre le salon OU le joueur utilisant le DEFAULT_ADMIN_CODE[cite: 1]. L'administrateur peut :
  - Exclure des joueurs du salon[cite: 1]
  - Lancer la partie une fois que suffisamment de joueurs ont rejoint (minimum 4)[cite: 1]
  - Définir des durées de minuterie personnalisées (en secondes) pour les phases de Nuit, d'Accusation et de Vote de lynchage[cite: 1]
  - Définir un nouveau code de jeu[cite: 1]
  - Activer un chat réservé aux administrateurs[cite: 1]
  - Activer le mode **Passe-Pass-le-téléphone**, le **Mode Fantôme** et les **Victoires Solo**[cite: 1]
  - Transférer le statut d'**administrateur**[cite: 1]
- **Sessions persistanes :** Les joueurs peuvent rafraîchir leur navigateur ou se déconnecter momentanément sans perdre leur place dans la partie (bien que la minuterie puisse être inexacte)[cite: 1].
- **Mises à jour en direct et Chat :** L'interface utilisateur se met à jour en temps réel pour tous les joueurs via WebSockets, affichant les changements de phase, le statut des joueurs, le chat et le journal des événements[cite: 1].
- **Attribution dynamique des rôles :** Au début de la partie, les rôles sont attribués aléatoirement et secrètement aux joueurs[cite: 1].
  - Le bouton "Rôles aléatoires" calcule une configuration équilibrée basée sur la valeur des rôles (positive pour les villageois, négative pour les loups)[cite: 1].
- **Boucle de jeu automatisée & conditions de victoire :** Le jeu alterne automatiquement entre les phases[cite: 1]. Après chaque mort (suite à une attaque de loup ou un vote de lynchage), le système vérifie les conditions de victoire[cite: 1] :
  - **Victoire des Villageois :** Lorsque tous les loups ont été éliminés[cite: 1].
  - **Victoire des Loups :** Lorsque le nombre de loups vivants est supérieur ou égal au nombre de non-loups vivants[cite: 1].
  - **🏆 Conditions de victoire solo :** Les rôles neutres comme le **Monstre**, **L'Idiot** ou le **Villageois Démence** peuvent gagner seuls, sans tenir compte des alliances d'équipe[cite: 1].
  - Lorsqu'une condition de victoire est remplie, un écran "Fin de partie" s'affiche pour tous les joueurs, indiquant l'équipe gagnante, la raison de la victoire et la liste de tous les joueurs avec leurs rôles finaux[cite: 1].

## **Phases de jeu**

<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/game_over.png" width="50%" align="right"/>

- **Phase de Nuit :**

  - La phase se termine lorsque la minuterie expire OU lorsque tous les Loups et la Voyante ont exécuté leurs actions[cite: 1].
  - Après l'exécution des actions nocturnes, le jeu vérifie si une condition de victoire a été atteinte avant de passer à la phase d'accusation[cite: 1].

- **Phase d'Accusation :**

  - La phase se termine lorsque la minuterie expire OU lorsque tous les joueurs vivants ont fait une accusation[cite: 1].
  - Les joueurs vivants votent pour accuser une personne[cite: 1].
  - Les fantômes ont 25 % de chances de pouvoir accuser[cite: 1].
  - Un décompte en direct des accusations est affiché à côté du nom de chaque joueur[cite: 1].
  - Logique de départage : S'il y a égalité pour le joueur le plus accusé :
    - Si l'égalité concerne seulement deux joueurs, aucun vote de lynchage n'a lieu[cite: 1].
    - Si l'égalité concerne plus de deux joueurs, la phase d'accusation est relancée une fois[cite: 1]. Une seconde égalité entraîne l'annulation du vote de lynchage[cite: 1].

- **Phase de Vote de Lynchage :**

  - Si un seul joueur obtient le plus d'accusations, un procès commence[cite: 1].
  - La phase se termine lorsque la minuterie expire OU lorsque tous les joueurs vivants ont voté[cite: 1].
  - Les joueurs vivants votent "Oui" ou "Non" pour lyncher l'accusé[cite: 1]. Une majorité de votes "Oui" est requise[cite: 1]. Les fantômes ont 10 % de chances de voter lors du vote de lynchage[cite: 1].
  - Si la minuterie expire, tout joueur n'ayant pas voté est comptabilisé comme un vote "Non" par défaut[cite: 1].
  - Un résumé détaillé des personnes ayant voté "Oui" et "Non" s'affiche dans le journal de jeu[cite: 1].
  - Après le vote, le jeu vérifie si une condition de victoire a été atteinte avant de passer à la nuit[cite: 1].

- **Actions générales de la phase de Jour :** Les joueurs vivants peuvent discuter pour identifier le loup et peuvent voter pour terminer la phase de jour plus tôt (minimum 30 secondes) afin de lancer le processus d'accusation[cite: 1]. Les Loups-Garous doivent se coordonner ouvertement pendant la journée sans paraître trop suspects[cite: 1]. Si une majorité choisit de dormir, le jeu passe à la nuit[cite: 1].

## **Rôles**

Le jeu prend désormais en charge **24 rôles uniques**[cite: 1] :

### 🌻 Le Village

- **Villageois :** Aucun pouvoir[cite: 1]. Doit travailler en équipe pour trouver et éliminer tous les Loups-Garous[cite: 1].
- **Voyante / Voyante Aléatoire :** Enquête sur le rôle d'un joueur chaque nuit[cite: 1].
- **Garde du corps :** Protège un joueur de la mort pendant la nuit[cite: 1].
- **Sorcière :** Possède une potion de **Guérison** et une potion de **Poison**[cite: 1].
- **Chasseur :** S'il est tué, élimine une cible de son choix[cite: 1].
- **Cupidon :** Lie deux amoureux[cite: 1]. Si l'un meurt, l'autre meurt aussi[cite: 1].
- **Maire :** Son vote sert à départager les égalités[cite: 1]. Peut désigner un successeur[cite: 1].
- **Prostituée :** Bloque la capacité d'un joueur en lui rendant visite[cite: 1].
- **Avocat :** Rend un client immunisé contre le lynchage pour le jour suivant[cite: 1].
- **Révélateur :** Peut tuer instantanément un Loup, mais meurt s'il révèle un Villageois[cite: 1].
- **Martyr :** Accorde une "2nde Vie" (bouclier) à quelqu'un lors de sa mort[cite: 1].
- **Villageois Résistant :** Survit à la première tentative d'assassinat à son encontre[cite: 1].
- **Enfant Sauvage :** Choisit un modèle[cite: 1]. Si le modèle meurt, l'enfant devient un Loup-Garou[cite: 1].

### 🐺 La Meute

- **Loup-Garou :** Doit collaborer avec les autres loups pour éliminer les villageois jusqu'à obtenir la majorité[cite: 1].
- **Loup-Garou Alpha :** Ne gagne que s'il est le dernier loup vivant[cite: 1].
- **Loup-Garou Représailles :** Un loup qui agit comme un Chasseur lorsqu'il est tué[cite: 1].
- **Loup-Garou Résistant :** Un loup doté d'une protection (survit à une attaque)[cite: 1].
- **Sorcier :** Travaille avec les loups[cite: 1]. Peut repérer les Voyantes/Sorcières mais ne peut pas tuer[cite: 1].

### 🎭 Neutre & Solo (Chaos)

- **Tueur en série :** Tue chaque nuit[cite: 1]. Gagne s'il est le dernier survivant[cite: 1].
- **L'Idiot :** Gagne s'il réussit à se faire lyncher[cite: 1].
- **Villageois Démence :** Semble gentil, mais gagne si le village est détruit[cite: 1].
- **Monstre :** Immunisé contre les attaques de loups[cite: 1]. Gagne s'il se retrouve seul avec 1 Loup[cite: 1].
- **Piège à miel :** S'il est tué, son assassin meurt également (Représailles)[cite: 1].

<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/game_screen.png" width="80%" align="center"/>

## **Configuration et exécution**

Pour exécuter ce projet localement, suivez ces étapes[cite: 1] :

1.  **Cloner le dépôt :**

    ```bash
    git clone [https://github.com/davidchilin/werewolves_game.git](https://github.com/davidchilin/werewolves_game.git)
    cd werewolves_game
    ```

    ou téléchargez le fichier `werewolves_game-master.zip` et décompressez-le dans le dossier `werewolves_game`[cite: 1].

2.  **Modifier** le fichier `.env.werewolves`[cite: 1]. Changez _FLASK_SECRET_KEY_ par _quelque_chose_de_long_et_aleatoire_, et _CORS_ALLOWED_ORIGINS_ par l'adresse web souhaitée pour le jeu[cite: 1], par exemple :
    `http://127.0.0.1:5000,http://votre.ip.ici:5000,https://votre.site.ici:5000`
    OU laissez vide pour désactiver CORS et autoriser n'importe quel site[cite: 1].

3.  **SOIT** exécuter via le Dockerfile (étapes 3A & 5) **SOIT** via docker-compose (étapes 3B & 5) **SOIT** installer et exécuter localement (étapes 3C-5)[cite: 1].

    A. Construire docker et exécuter[cite: 1]. Vous pouvez changer le port utilisé dans le navigateur par 8080 par exemple : `-p 8080:5000`[cite: 1].

    ```bash
    docker build -t werewolves_game -f dockerfiles/Dockerfile .
    docker run -p 5000:5000 --name werewolves_game werewolves_game
    ```

    B. Construire avec docker compose et exécuter[cite: 1].

    ```bash
    docker compose -f dockerfiles/docker-compose.yml up --build
    docker compose -f dockerfiles/docker-compose.yml up
    ```

    Pour la version docker compose nginx : modifiez le fichier `.env.werewolves` : NGINX_PORT avec le port désiré (par défaut 5000) et server_name dans `nginx.conf`[cite: 1].

    ```bash
    docker compose -f dockerfiles/docker-compose-nginx.yml up --build
    docker compose -f dockerfiles/docker-compose-nginx.yml up
    ```

    C. Créer et activer un environnement virtuel[cite: 1] :

    - Windows :

      ```bash
      python -m venv venv
      .\venv\Scripts\activate
      ```

    - macOS / Linux :
      ```bash
      python3 -m venv venv
      source venv/bin/activate
      ```

4.  **Installer les dépendances :**

    ```bash
    pip install Flask Flask-SocketIO python-dotenv
    ```

5.  **Lancer l'application :**

    ```bash
    FLASK_APP=app.py flask run -h 0.0.0.0
    ```

    OU alternativement, pour de meilleures performances et une meilleure sécurité, lancez l'application Flask via votre GAME_PORT préféré et gunicorn[cite: 1] :

    ```bash
    pip install gunicorn gevent
    export GAME_PORT=5001
    gunicorn --worker-class gevent -w 1 -b 0.0.0.0:$GAME_PORT app:app
    ```

    ET si vous utilisez LetsEncrypt pour SSL, vous pouvez déployer gunicorn avec SSL, copier vos certificats avec `deploy_certs.sh`, et mettre à jour `.env.werewolves` USE_HTTPS=true[cite: 1] :

    ```bash
    sudo ./deploy_certs.sh cpu_user_name mon.site.com
    export GAME_PORT=5001
    gunicorn --worker-class gevent -w 1 -b 0.0.0.0:$GAME_PORT   --certfile=./ssl_certs/fullchain.pem   --keyfile=./ssl_certs/privkey.pem   app:app
    ```

6.  **Accéder au jeu :** Ouvrez votre navigateur web et rendez-vous à l'adresse et au port définis dans `.env.werewolves CORS_ALLOWED_ORIGINS`[cite: 1]. Par défaut : `http://127.0.0.1:5000`[cite: 1]. Ouvrez plusieurs onglets ou navigateurs pour simuler la connexion de différents joueurs[cite: 1]. Le code de jeu initial est `W` et le premier joueur à rejoindre devient l'**Administrateur**, ou le code Admin initial est `BLM`[cite: 1].

### Configuration du jeu (config.py)

- DEFAULT_CODE : Définit le code de jeu par défaut initial, normalement `W`, insensible à la casse[cite: 1].
- DEFAULT_ADMIN_CODE : Code administrateur par défaut, normalement `BLM`, insensible à la casse[cite: 1].
- DEFAULT_LANGUAGE : Définir sur "es" ou "de" pour changer la langue par défaut du serveur[cite: 1].
- TIME_NIGHT / TIME_ACCUSATION : Modifier les durées par défaut (en secondes)[cite: 1].
- PAUSE_DURATION : Secondes de pause entre les phases (pour lire le texte)[cite: 1].
- DEFAULT_ROLES : Rôles automatiquement sélectionnés lors d'un nouveau démarrage[cite: 1].

### Ajouter vos propres rôles

1. roles.py : Créez une classe héritant de Role[cite: 1]. Définissez l'équipe (team), l'action de nuit (night_action), etc[cite: 1].
2. app.py : Importez votre nouveau rôle et ajoutez-le au dictionnaire AVAILABLE_ROLES[cite: 1].
3. static/game.js : Ajoutez la clé du rôle (const) et mettez à jour les couleurs/icônes de updateRoleTooltip[cite: 1].
4. static/en.json (et autres) : Ajoutez le nom et la description dans l'objet "roles"[cite: 1].

### Ajouter une localisation / traduction de langue

<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/android.jpg" width="30%" align="right"/>

Pour ajouter votre langue, vous devez ajouter/modifier des fichiers de langue, par exemple static/de.json pour l'allemand, modifier templates/index.html (ajouter `option value` et `loginTranslations`), et ajouter "de" dans app.py `for lang in ["en", "es", "de"]:`[cite: 1]. Bonus : ajoutez la documentation fastlane pour F-Droid[cite: 1].

### Application Android

Découvrez-la dans les [Releases](https://github.com/davidchilin/werewolves_game/releases), générée automatiquement via GitHub Actions[cite: 1] ! Assurez-vous simplement que tous les joueurs sont sur le même réseau Wi-Fi[cite: 1]. Tous les fichiers pour la compilation dans Android Studio se trouvent dans le dossier **android**[cite: 1]. Déplacez les dossiers python, static, templates et img de werewolves_game vers `android/app/src/main/python/`[cite: 1].

### Licence

Distribué sous la licence GNU GPL v3[cite: 1]. Consultez [LICENSE](LICENSE) pour plus d'informations[cite: 1].
