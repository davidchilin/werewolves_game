[🇬🇹 Español](README.es.md) | [🇩🇪 Deutsch](README.de.md) | [🇨🇳 中文](README.zh.md) | [🇧🇷 Português](README.pt.md) | [🇫🇷 Français](README.fr.md) | [🇨🇦 English](README.md)
<a href="https://f-droid.org/packages/io.github.davidchilin.werewolves_game/"><img src="https://fdroid.gitlab.io/artwork/badge/get-it-on-en.svg" alt="Scaricalo da F-Droid" align="right" height=60/></a>
<a href="https://apt.izzysoft.de/fdroid/index/apk/io.github.davidchilin.werewolves_game?repo=main"><img src="https://gitlab.com/IzzyOnDroid/repo/-/raw/master/assets/IzzyOnDroid.png" alt="Scaricalo da IzzyOnDroid" align="right" height=60/></a>
<a href="https://github.com/davidchilin/werewolves_game/releases"><img src="https://raw.githubusercontent.com/andOTP/andOTP/master/assets/badges/get-it-on-github.png" alt="Scaricalo da GitHub" align="right" height=60></a>
![](https://repository-images.githubusercontent.com/1001769057/79681f17-e6ca-4261-bbb5-22fa20221af8)
Un gioco di deduzione sociale multiplayer auto-ospitato (serve una sola persona
per avviare l'applicazione). Realizzato con Python (Flask) e WebSocket; include
24 ruoli unici, **nessun Narratore necessario**, supporto mobile "Pass-and-Play",
più lingue simultanee e logica automatizzata per i voti e le eliminazioni.
[Istruzioni di installazione](#setup-and-running-the-project) oppure scarica l'applicazione
server per
[Android (apk) e Linux (x86)](https://github.com/davidchilin/werewolves_game/releases).

## **Indice**
- [**Descrizione**](#--description--)
- [**Funzionalità principali**](#--core-features--)
- [**Fasi del gioco**](#--game-phases--)
- [**Ruoli**](#--roles--)
  * [🌻 Il Villaggio](#---the-village)
  * [🐺 Il Branco](#---the-pack)
  * [🎭 Neutri e Solitari (Caos)](#---neutral---solo--chaos-)
- [**Installazione ed esecuzione**](#--setup-and-running--)
  * [Configurazione del gioco (config.py)](#game-configuration--configpy-)
  * [Aggiungere ruoli personalizzati](#add-your-own-roles)
  * [Aggiungere localizzazione o traduzioni](#add-localization---language-translation)
  * [App Android](#android-app)
  * [Licenza](#license)

## **Descrizione**

Questa applicazione è l'implementazione web del classico gioco di società
_Werewolves_. I giocatori (minimo 4, idealmente più di 7) entrano in una stanza
usando un codice partita univoco (per impostazione predefinita "w"), ricevono
segrettamente un ruolo (Villico, Lupo, Veggente, ...), quindi alternano le fasi
di "notte" e "giorno". Durante la notte i lupi scelgono segretamente un
giocatore da eliminare e il veggente può indagare sul ruolo di un giocatore.
Durante il giorno i giocatori discutono e votano per linciare chi sospettano
sia un lupo. Il gioco supporta interazioni complesse: innamorati legati da
Cupido, morti a catena (Vaso di miele/Cacciatore), ruoli con vittoria solitaria
(Serial Killer/Matto) e la "Modalità fantasma", in cui i giocatori morti possono
ancora influenzare l'esito della partita.

Il gioco è pensato per essere giocato insieme a una chat vocale o video separata
(come _Jitsi Meet_ o Zoom), nella quale avvengono in tempo reale discussioni e
inganni, **oppure** di persona usando uno o più dispositivi in modalità
**Pass-and-Play**.

## **Funzionalità principali**

<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/lobby.jpg" width="25%" align="right"/>

- **📱 Modalità Pass-and-Play:** Gioca con un solo telefono (o più dispositivi)
  fatti passare tra i partecipanti. L'interfaccia guida i giocatori a
  confermare la propria identità prima di mostrare la schermata privata del
  ruolo.
- **👻 Modalità fantasma:** I giocatori morti non sono semplici spettatori. Se
  abilitata, i fantasmi hanno una piccola probabilità di partecipare alla fase
  delle accuse e alla votazione del linciaggio.
- **🎭 24 ruoli unici:** Include ruoli complessi come il **Lupo alfa**,
  la **Prostituta**, l'**Avvocato** e il **Serial Killer**.
- シ **Lingue multiple:** Gioca a una partita in più lingue contemporaneamente.
- **🏆 Condizioni di vittoria solitaria:** Ruoli neutrali come il **Mostro**,
  il **Matto** o il **Villico demente** possono vincere da soli,
  ignorando le alleanze di squadra.

- **Controlli amministratore affidabili:** L'amministratore è il primo
  giocatore ad entrare nella stanza oppure il giocatore che usa il
  DEFAULT_ADMIN_CODE. L'amministratore può:
  - Espellere i giocatori dalla stanza
  - Avviare la partita una volta raggiunto un numero sufficiente di giocatori
    (minimo 4)
  - Impostare durate personalizzate dei timer (in secondi) per le fasi Notte,
    Accusa e Voto di linciaggio
  - Impostare un nuovo codice partita
  - Impostare una chat riservata all'amministratore
  - Attivare **Pass-and-Play**, **Modalità fantasma** e **Vittorie solitarie**
  - Trasferire lo stato di **amministratore**
- **Sessioni persistenti:** I giocatori possono aggiornare il browser o
  disconnettersi momentaneamente senza perdere il posto nella partita
  (anche se il timer potrebbe essere impreciso).
- **Aggiornamenti live e chat:** L'interfaccia si aggiorna in tempo reale per
  tutti i giocatori tramite WebSocket, mostrando cambi di fase, stato dei
  giocatori, chat di gioco ed eventi del registro.
- **Assegnazione dinamica dei ruoli:** All'inizio della partita i ruoli vengono
  assegnati casualmente e in segreto ai giocatori.
  - Il pulsante "Random Roles" calcola una configurazione equilibrata in base ai
    pesi dei ruoli (positivi per i villici, negativi per i lupi).
- **Ciclo di gioco automatizzato e condizioni di vittoria:** Il gioco alterna
  automaticamente le fasi. Dopo ogni morte (causata da un lupo o dal voto di
  linciaggio), il sistema verifica le condizioni di vittoria:
  - **Vittoria dei villici:** Quando tutti i lupi sono stati eliminati.
  - **Vittoria dei lupi:** Quando il numero di lupi vivi è uguale o superiore
    al numero dei non lupi vivi.
  - **🏆 Condizioni di vittoria solitaria:** Ruoli neutrali come il **Mostro**,
    il **Matto** o il **Villico demente** possono vincere da soli,
    ignorando le alleanze di squadra.
  - Quando viene raggiunta una condizione di vittoria, a tutti i giocatori
    viene mostrata una schermata "Game Over" con la squadra vincente, il motivo
    della vittoria e l'elenco di tutti i giocatori con i loro ruoli finali.

## **Fasi del gioco**

<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/game_over.png" width="50%" align="right"/>

- **Fase notturna:**

  - La fase termina quando il timer scade oppure tutti i lupi e il Veggente
    hanno inviato le loro azioni.
  - Dopo aver completato le azioni notturne, il gioco verifica se è stata
    raggiunta una condizione di vittoria prima di passare alla fase delle
    accuse.

- **Fase delle accuse:**

  - La fase termina quando il timer scade oppure tutti i giocatori vivi hanno
    formulato un'accusa.
  - I giocatori vivi votano per accusare una persona.
  - I fantasmi hanno il 25% di probabilità di formulare un'accusa.
  - Accanto al nome di ciascun giocatore viene mostrato un conteggio live delle
    accuse.
  - Logica di spareggio: se il maggior numero di accuse è condiviso:
    - Se sono coinvolti solo due giocatori, non si svolge alcun voto di
      linciaggio.
    - Se sono coinvolti più di due giocatori, la fase delle accuse viene
      riavviata una volta. In caso di ulteriore pareggio non si svolge alcun
      voto di linciaggio.

- **Fase del voto di linciaggio:**

  - Se un solo giocatore ha ricevuto il maggior numero di accuse, ha luogo il
    processo.
  - La fase termina quando il timer scade oppure tutti i giocatori vivi hanno
    votato.
  - I giocatori vivi votano "Yes" o "No" per linciare il giocatore accusato.
    È richiesta una maggioranza di voti "Yes". I fantasmi hanno il 10% di
    probabilità di votare durante il linciaggio.
  - Se il timer scade, ogni giocatore che non ha votato vota automaticamente
    "No".
  - Nel registro di gioco viene mostrato un riepilogo dettagliato di chi ha
    votato "Yes" e chi "No".
  - Dopo il voto, il gioco verifica se è stata raggiunta una condizione di
    vittoria prima di passare alla notte.

- **Azioni generali della fase diurna:** I giocatori vivi possono discutere su
  chi sia il lupo e votare per terminare anticipatamente la fase diurna
  (minimo 30 secondi) e avviare il processo delle accuse. I Lupi mannari devono
  coordinarsi apertamente durante la fase diurna e non sembrare troppo sospetti.
  Se la maggioranza sceglie di dormire, il gioco passa alla notte.

## **Ruoli**

Il gioco supporta ora **24 ruoli unici**:

### 🌻 Il Villaggio

- **Villico:** Nessun potere. Deve collaborare con gli altri per trovare ed
  eliminare tutti i Lupi mannari.
- **Veggente / Veggente casuale:** Ogni notte indaga sul ruolo di un giocatore.
- **Guardiano:** Protegge un giocatore dalla morte durante la notte.
- **Strega:** Possiede una pozione di **Guarigione** e una pozione di
  **Veleno**.
- **Cacciatore:** Se viene ucciso, colpisce un bersaglio a sua scelta.
- **Cupido:** Lega due innamorati. Se uno muore, muore anche l'altro.
- **Sindaco:** Il suo voto vale come spareggio. Può nominare un successore.
- **Prostituta:** Blocca l'abilità di un giocatore visitandolo.
- **Avvocato:** Rende un cliente immune al linciaggio il giorno successivo.
- **Rivelatore:** Può uccidere istantaneamente un Lupo, ma muore se rivela un
  Villico.
- **Martire:** Conferisce una "Seconda vita" (armatura) a qualcuno al momento
  della propria morte.
- **Villico tenace:** Sopravvive al primo tentativo di ucciderlo.
- **Ragazzo selvaggio:** Sceglie un modello da seguire. Se il modello muore,
  diventa un Lupo mannaro.

### 🐺 Il Branco

- **Lupo mannaro:** Deve collaborare con gli altri lupi per eliminare i villici
  fino ad ottenere la maggioranza.
- **Lupo alfa:** Vince solo se è l'ultimo lupo rimasto.
- **Lupo di ritorsione:** Un lupo che, se ucciso, agisce come un Cacciatore.
- **Lupo tenace:** Un lupo con armatura (sopravvive a un colpo).
- **Stregone:** Collabora con i lupi. Può trovare Veggenti/Streghe, ma non può
  uccidere.

### 🎭 Neutri e Solitari (Caos)

- **Serial Killer:** Uccide ogni notte. Vince se è l'unico superstite.
- **Matto:** Vince se viene linciato da solo.
- **Villico demente:** Appare innocuo, ma vince se il villaggio viene distrutto.
- **Mostro:** Immune agli attacchi dei lupi. Vince se resta da solo con 1 lupo.
- **Vaso di miele:** Se viene ucciso, muore anche il suo assassino
  (Ritorsione).

<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/game_screen.png" width="80%" align="center"/>

## **Installazione ed esecuzione**

Per eseguire il progetto in locale, seguire questi passaggi:

1.  **Clona il repository:**

    ```bash
    git clone https://github.com/davidchilin/werewolves_game.git
    cd werewolves_game
    ```

    oppure scarica `werewolves_game-master.zip` ed estrailo nella cartella
    `werewolves_game`.

2.  **Modifica** il file `.env.werewolves`. Cambia _FLASK_SECRET_KEY_ in
    _qualcosa_di_lungo_e_casuale_ e _CORS_ALLOWED_ORIGINS_ nell'indirizzo web
    desiderato della partita, per esempio:
    http://127.0.0.1:5000,http://your.ip.here:5000,https://your.site.here:5000
    oppure lascialo vuoto per disabilitare CORS e usare qualsiasi sito.

3.  **OPPURE** esegui tramite Dockerfile (passaggi 3A e 5) **oppure** tramite
    docker-compose (passaggi 3B e 5) **oppure** installa ed esegui in locale
    (passaggi 3C-5).

    A. Compila l'immagine Docker ed avviala. Puoi cambiare la porta usata dal
    browser, per esempio 8080, con `-p 8080:5000`.

    ```bash
    docker build -t werewolves_game -f dockerfiles/Dockerfile .
    docker run -p 5000:5000 --name werewolves_game werewolves_game
    ```

    B. Compila ed avvia Docker Compose.

    ```bash
    docker compose -f dockerfiles/docker-compose.yml up --build
    docker compose -f dockerfiles/docker-compose.yml up
    ```

    Per la versione Docker Compose con nginx: modifica il file
    `.env.werewolves`, impostando `NGINX_PORT` sulla porta desiderata (per
    impostazione predefinita 5000) e `server_name` in nginx.conf.

    ```bash
    docker compose -f dockerfiles/docker-compose-nginx.yml up --build
    docker compose -f dockerfiles/docker-compose-nginx.yml up
    ```

    C. Crea e attiva un ambiente virtuale:

    - Windows:

      ```bash
      python -m venv venv
      .\venv\Scripts\activate
      ```

    - macOS / Linux:
      ```bash
      python3 -m venv venv
      source venv/bin/activate
      ```

4.  **Installa le dipendenze:**

    ```bash
    pip install Flask Flask-SocketIO python-dotenv
    ```

5.  **Avvia l'applicazione:**

    ```bash
    FLASK_APP=app.py flask run -h 0.0.0.0
    ```

    In alternativa, per prestazioni e sicurezza migliori, esegui l'applicazione
    Flask tramite la porta desiderata, indicata da `GAME_PORT`, con gunicorn:

    ```bash
    pip install gunicorn gevent
    export GAME_PORT=5001
    gunicorn --worker-class gevent -w 1 -b 0.0.0.0:$GAME_PORT app:app
    ```

    Se utilizzi LetsEncrypt per SSL, puoi distribuire gunicorn con SSL e
    copiare i certificati con `deploy_certs.sh`; aggiorna inoltre
    `.env.werewolves` impostando `USE_HTTPS=true`:

    ```bash
    sudo ./deploy_certs.sh cpu_user_name my.site.com
    export GAME_PORT=5001
    gunicorn --worker-class gevent -w 1 -b 0.0.0.0:$GAME_PORT   --certfile=./ssl_certs/fullchain.pem   --keyfile=./ssl_certs/privkey.pem   app:app
    ```

6.  **Accedi alla partita:** Apri il browser e vai all'indirizzo web e alla
    porta della partita impostati in
    `.env.werewolves CORS_ALLOWED_ORIGINS`. Impostazioni predefinite:
    `http://127.0.0.1:5000`. Apri più schede o browser per simulare l'ingresso
    di diversi giocatori. Il codice partita iniziale è `W` e il primo giocatore
    ad entrare è l'**Amministratore**, oppure il codice amministratore iniziale
    è `BLM`.

### Configurazione del gioco (config.py)

- DEFAULT_CODE: Imposta il game_code iniziale predefinito, normalmente `W`,
  senza distinzione tra maiuscole e minuscole.
- DEFAULT_ADMIN_CODE: Imposta il game_admin_code iniziale predefinito,
  normalmente `BLM`, senza distinzione tra maiuscole e minuscole.
- DEFAULT_LANGUAGE: Impostare su "es" o "de" per cambiare la lingua predefinita
  del server.
- TIME_NIGHT / TIME_ACCUSATION: Cambia le durate predefinite (in secondi).
- PAUSE_DURATION: Secondi di pausa tra una fase e l'altra (per leggere il
  testo).
- DEFAULT_ROLES: I ruoli selezionati automaticamente al primo avvio.

### Aggiungere ruoli personalizzati

1. roles.py: Crea una classe che eredita da Role. Definisci team, night_action,
   ecc.
2. app.py: Importa il nuovo ruolo e aggiungilo al dizionario AVAILABLE_ROLES.
3. static/game.js: Aggiungi la chiave del ruolo (const) e aggiorna i colori e le
   icone di updateRoleTooltip.
4. static/en.json (e gli altri file): Aggiungi nome e descrizione nell'oggetto
   "roles".

### Aggiungere localizzazione o traduzioni

<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/android.jpg" width="30%" align="right"/>

Per aggiungere la propria lingua, è necessario aggiungere o modificare i file
della lingua, per esempio `static/de.json` per il tedesco, **e** modificare
`templates/index.html` (aggiungere `option value` e `loginTranslations`), **e**
aggiungere "de" in app.py a
`for lang in ["en", "es", "de"]:`. Come bonus, aggiungere la documentazione
fastlane per F-Droid.

### App Android

Consulta la pagina
[Releases](https://github.com/davidchilin/werewolves_game/releases),
creata automaticamente tramite GitHub Actions. Assicurati soltanto che tutti i
giocatori siano connessi alla stessa rete Wi-Fi. Tutti i file necessari per la
compilazione in Android Studio sono nella cartella **android**. Sposta i file
Python, static, templates e img di werewolves_game in
`android/app/src/main/python/`.

### Licenza

Distribuito con licenza GNU GPL v3. Consulta [LICENSE](LICENSE) per ulteriori
informazioni.
