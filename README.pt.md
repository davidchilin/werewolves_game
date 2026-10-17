[🇪🇸 Español](README.es.md) | [🇩🇪 Deutsch](README.de.md) | [🇨🇳 中文](README.zh.md) | [🇫🇷 Français](README.fr.md) | [🇨🇦 English](README.md)
<a href="https://f-droid.org/packages/io.github.davidchilin.werewolves_game/"><img src="https://fdroid.gitlab.io/artwork/badge/get-it-on-en.svg" alt="Baixe no F-Droid" align="right" height=60/></a>
<a href="https://apt.izzysoft.de/fdroid/index/apk/io.github.davidchilin.werewolves_game?repo=main"><img src="https://gitlab.com/IzzyOnDroid/repo/-/raw/master/assets/IzzyOnDroid.png" alt="Baixe no IzzyOnDroid" align="right" height=60/></a>
<a href="https://github.com/davidchilin/werewolves_game/releases"><img src="https://raw.githubusercontent.com/andOTP/andOTP/master/assets/badges/get-it-on-github.png" alt="Baixe no GitHub" align="right" height=60></a>
![](https://repository-images.githubusercontent.com/1001769057/79681f17-e6ca-4261-bbb5-22fa20221af8)
Um jogo multiplayer auto-hospedado de dedução social (apenas uma pessoa precisa executar o aplicativo). Desenvolvido com Python (Flask) e WebSockets, oferecendo suporte a 24 papéis únicos, **sem necessidade de Narrador**, suporte a "Passe e Jogue" em dispositivos móveis, múltiplos idiomas simultâneos e lógica automatizada de votação e morte.
[Instruções de Instalação](#configuração-e-execução) ou Baixe o aplicativo de servidor para
[Android(apk) e Linux(x86)](https://github.com/davidchilin/werewolves_game/releases).

## **Índice**
- [**Descrição**](#--descrição--)
- [**Recursos Principais**](#--recursos-principais--)
- [**Fases do Jogo**](#--fases-do-jogo--)
- [**Papéis**](#--papéis--)
  * [🌻 A Aldeia](#---a-aldeia)
  * [🐺 A Alcateia](#---a-alcateia)
  * [🎭 Neutros e Solo (Caos)](#---neutros-e-solo-caos-)
- [**Configuração e Execução**](#--configuração-e-execução--)
  * [Configuração do Jogo (config.py)](#configuração-do-jogo-configpy-)
  * [Adicionar Seus Próprios Papéis](#adicionar-seus-próprios-papéis)
  * [Adicionar Localização / Tradução de Idioma](#adicionar-localização---tradução-de-idioma)
  * [Aplicativo Android](#aplicativo-android)
  * [Licença](#licença)

## **Descrição**

Esta aplicação é uma implementação baseada em web do clássico jogo de festa _Lobisomem_ (Werewolves). Os jogadores (mínimo de 4, idealmente 7+) entram no lobby usando um código de jogo único (padrão "w"), recebem papéis secretos (Aldeão, Lobisomem, Vidente, ...) e passam por fases de "noite" e "dia". Durante a noite, os lobos escolhem secretamente um jogador para eliminar, e a vidente pode investigar o papel de um jogador. Durante o dia, os jogadores discutem e votam para linchar quem suspeitam ser um lobo. O jogo suporta interações complexas: amantes vinculados pelo Cúpido, mortes em reação em cadeia (Isca/Caçador), papéis de vitória solo (Assassino em Série/Tolo) e "Modo Fantasma", onde jogadores mortos ainda podem influenciar o resultado do jogo.

O jogo foi projetado para ser jogado junto com um bate-papo por vídeo ou voz separado (como _Jitsi Meet_ ou Zoom), onde ocorrem a discussão em tempo real e o engano, **OU** presencialmente usando um ou vários dispositivos no modo **Passe e Jogue**.

## **Recursos Principais**

<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/lobby.jpg" width="25%" align="right"/>

- **📱 Modo Passe e Jogue:** Jogue com um único celular (ou vários) sendo passado pela sala. A interface guia os jogadores a confirmarem sua identidade antes de revelar a tela do seu papel privado.
- **👻 Modo Fantasma:** Jogadores mortos não são apenas espectadores. Se ativado, os fantasmas têm uma pequena chance de participar durante as fases de acusação e votação de linchamento.
- **🎭 24 Papéis Únicos:** Incluindo papéis complexos como o **Lobisomem Alpha**, **Prostituta**, **Advogado** e **Assassino em Série**.
- **🌐 Múltiplos Idiomas:** Jogue uma única partida em vários idiomas simultaneamente.
- **🏆 Condições de Vitória Solo:** Papéis neutros como o **Monstro**, **Tolo** ou **Aldeão Perturbado** podem vencer sozinhos, ignorando alianças de equipe.

- **Controles de Administrador Robustos:** O admin é o primeiro jogador a entrar no lobby OU o jogador que usar o DEFAULT_ADMIN_CODE. O admin tem a capacidade de:
  - Excluir jogadores do lobby
  - Iniciar o jogo assim que houver jogadores suficientes (mínimo de 4)
  - Definir durações personalizadas do temporizador (em segundos) para as fases de Noite, Acusação e Votação de Linchamento
  - Definir um novo código de jogo
  - Definir bate-papo exclusivo para administradores
  - Ativar **Passe e Jogue**, **Modo Fantasma**, **Vitórias Solo**
  - Transferir status de **admin**
- **Sessões Persistentes:** Os jogadores podem atualizar o navegador ou se desconectar momentaneamente sem perder seu lugar no jogo (embora o temporizador possa ficar incorreto).
- **Atualizações do Jogo e Chat ao Vivo:** A interface é atualizada em tempo real para todos os jogadores usando WebSockets, exibindo mudanças de fase, status dos jogadores, chat do jogo e eventos do log.
- **Atribuição Dinâmica de Papéis:** No início do jogo, os jogadores recebem papéis secretos atribuídos aleatoriamente.
  - O botão "Papéis Aleatórios" calcula uma configuração equilibrada com base no peso dos papéis (positivo para aldeões, negativo para lobos).
- **Ciclo Automatizado do Jogo e Condições de Vitória:** O jogo alterna automaticamente entre as fases. Após cada morte (por ataque de lobo ou votação de linchamento), o sistema verifica as condições de vitória:
  - **Vitória dos Aldeões:** Quando todos os lobos forem eliminados.
  - **Vitória dos Lobos:** Quando o número de lobos vivos for igual ou maior que o número de não-lobos vivos.
  - **🏆 Condições de Vitória Solo:** Papéis neutros como o **Monstro**, **Tolo** ou **Aldeão Perturbado** podem vencer sozinhos, ignorando alianças de equipe.
  - Quando uma condição de vitória é atingida, uma tela de "Fim de Jogo" é exibida para todos os jogadores, mostrando a equipe vencedora, o motivo da vitória e uma lista de todos os jogadores e seus papéis finais.

## **Fases do Jogo**

<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/game_over.png" width="50%" align="right"/>

- **Fase Noturna:**

  - A fase termina quando o tempo se esgota OU quando todos os Lobos e a Vidente enviarem suas ações.
  - Após concluir as ações da noite, o jogo verifica se uma condição de vitória foi atingida antes de prosseguir para a fase de acusação.

- **Fase de Acusação:**

  - A fase termina quando o tempo se esgota OU quando todos os jogadores vivos tiverem feito uma acusação.
  - Os jogadores vivos votam para acusar uma pessoa.
  - Fantasmas têm 25% de chance de acusar.
  - Uma contagem em tempo real das acusações é exibida ao lado do nome de cada jogador.
  - Lógica de Desempate: Se houver empate no maior número de acusações:
    - Se o empate for entre apenas dois jogadores, nenhuma votação de linchamento ocorre.
    - Se o empate for entre mais de dois jogadores, a fase de acusação é reiniciada uma vez. Um segundo empate resulta em nenhuma votação de linchamento.

- **Fase de Votação de Linchamento:**

  - Se um único jogador tiver a maioria das acusações, o julgamento começa.
  - A fase termina quando o tempo se esgota OU quando todos os jogadores vivos tiverem votado.
  - Os jogadores vivos votam "Sim" ou "Não" para linchar o acusado. É necessária a maioria de votos "Sim". Fantasmas têm 10% de chance de votar no linchamento.
  - Se o tempo expirar, qualquer jogador que não votou terá seu voto padronizado para "Não".
  - Um resumo detalhado de quem votou "Sim" e "Não" é exibido no log do jogo.
  - Após a votação, o jogo verifica se uma condição de vitória foi atingida antes de prosseguir para a noite.

- **Ações Gerais da Fase Diurna:** Jogadores vivos podem discutir quem é o lobo e podem votar para encerrar a fase diurna antecipadamente (mínimo de 30 segundos) e iniciar o processo de acusação. Os Lobisomens devem se coordenar abertamente durante o dia sem parecerem suspeitos. Se a maioria escolher dormir, o jogo transita para a noite.

## **Papéis**

O jogo agora suporta **24 papéis únicos**:

### 🌻 A Aldeia

- **Aldeão:** Sem poderes. Devem trabalhar juntos para encontrar e eliminar todos os Lobisomens.
- **Vidente / Vidente Aleatória:** Investiga o papel de um jogador a cada noite.
- **Segurança:** Protege um jogador da morte durante a noite.
- **Bruxa:** Possui uma poção de **Cura** e uma poção de **Veneno**.
- **Caçador:** Se morto, dispara um tiro no alvo de sua escolha.
- **Cúpido:** Vincula dois amantes. Se um morrer, o outro morre.
- **Prefeito:** Seu voto serve como desempate. Pode nomear um sucessor.
- **Prostituta:** Bloqueia a habilidade de um jogador ao visitá-lo.
- **Advogado:** Torna um cliente imune ao Linchamento no dia seguinte.
- **Revelador:** Pode matar instantaneamente um Lobo, mas morre se revelar um Aldeão.
- **Mártir:** Concede uma "2ª Vida" (armadura) para alguém ao morrer.
- **Aldeão Resistente:** Sobrevive à primeira tentativa contra sua vida.
- **Criança Selvagem:** Escolhe um modelo a seguir. Se o modelo morrer, torna-se um Lobisomem.

### 🐺 A Alcateia

- **Lobisomem:** Deve trabalhar com outros lobos para eliminar os aldeões até obterem a maioria.
- **Lobisomem Alpha:** Vence apenas se for o último lobo restante.
- **Lobisomem Vingativo:** Um Lobo que age como um Caçador se for morto.
- **Lobisomem Resistente:** Um Lobo com armadura (sobrevive a um golpe).
- **Feiticeiro:** Trabalha com os lobos. Pode encontrar Videntes/Bruxas, mas não pode matar.

### 🎭 Neutros e Solo (Caos)

- **Assassino em Série:** Mata todas as noites. Vence se for o último sobrevivente.
- **Tolo:** Vence se conseguir ser Linchado pela aldeia.
- **Aldeão Perturbado:** Parecer ser do bem, mas vence se a aldeia for destruída.
- **Monstro:** Imune a ataques de Lobos. Vence se ficar a sós com 1 Lobo.
- **Isca:** Se for morto, o assassino morre (Retaliação).

<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/game_screen.png" width="80%" align="center"/>

## **Configuração e Execução**

Para executar este projeto localmente, siga estes passos:

1.  **Clonar o repositório:**

    ```bash
    git clone [https://github.com/davidchilin/werewolves_game.git](https://github.com/davidchilin/werewolves_game.git)
    cd werewolves_game
    ```

    ou baixe o arquivo werewolves_game-master.zip e descompacte na pasta werewolves_game.

2.  **Editar** o arquivo `.env.werewolves`. Altere _FLASK_SECRET_KEY_ para
    _algo_longo_e_aleatório_, CORS_ALLOWED_ORIGINS para o endereço web do jogo desejado, como:
    http://127.0.0.1:5000,http://seu.ip.aqui:5000,https://seu.site.aqui:5000
    OU deixe em branco para desativar o CORS e usar qualquer site.

3.  **OU** execute via Dockerfile (passos 3A e 5) **OU** através do docker-compose
    (passos 3B e 5) **OU** instale e execute localmente (passos 3C-5).

    A. Construir imagem docker e executar. Você pode alterar a porta usada no navegador para 8080 por exemplo: -p 8080:5000.

    ```bash
    docker build -t werewolves_game -f dockerfiles/Dockerfile .
    docker run -p 5000:5000 --name werewolves_game werewolves_game
    ```

    B. Construir docker compose e executar.

    ```bash
    docker compose -f dockerfiles/docker-compose.yml up --build
    docker compose -f dockerfiles/docker-compose.yml up
    ```

    Para a versão docker compose com nginx: edite o arquivo `.env.werewolves`: NGINX_PORT para a porta desejada (padrão 5000) e server_name no arquivo nginx.conf

    ```bash
    docker compose -f dockerfiles/docker-compose-nginx.yml up --build
    docker compose -f dockerfiles/docker-compose-nginx.yml up
    ```

    C. Criar e ativar um ambiente virtual:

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

4.  **Instalar Dependências:**

    ```bash
    pip install Flask Flask-SocketIO python-dotenv
    ```

5.  **Executar a Aplicação:**

    ```bash
    FLASK_APP=app.py flask run -h 0.0.0.0
    ```

    OU, alternativamente, para melhor desempenho e segurança, execute o app Flask através da sua GAME_PORT preferida e do gunicorn:

    ```bash
    pip install gunicorn gevent
    export GAME_PORT=5001
    gunicorn --worker-class gevent -w 1 -b 0.0.0.0:$GAME_PORT app:app
    ```

    E se você usar o LetsEncrypt para SSL, pode implantar o gunicorn com SSL e copiar seus certificados com `deploy_certs.sh`, além de atualizar `.env.werewolves` com USE_HTTPS=true:

    ```bash
    sudo ./deploy_certs.sh cpu_user_name meu.site.com
    export GAME_PORT=5001
    gunicorn --worker-class gevent -w 1 -b 0.0.0.0:$GAME_PORT   --certfile=./ssl_certs/fullchain.pem   --keyfile=./ssl_certs/privkey.pem   app:app
    ```

6.  **Acessar o jogo:** Abra seu navegador da web e vá para o endereço web e porta definidos em `.env.werewolves CORS_ALLOWED_ORIGINS`. Padrão:
    `http://127.0.0.1:5000`. Abra várias abas ou navegadores para simular diferentes jogadores entrando no jogo. O Código de Jogo Inicial é `W` e o primeiro jogador a entrar será o **Admin**, ou o Código de Admin Inicial é `BLM`.

### Configuração do Jogo (config.py)

- DEFAULT_CODE: Define o game_code padrão inicial, normalmente `W`, insensível a maiúsculas/minúsculas.
- DEFAULT_ADMIN_CODE: game_admin_code padrão, normalmente `BLM`, insensível a maiúsculas/minúsculas.
- DEFAULT_LANGUAGE: Defina como "pt", "es" ou "de" para alterar o padrão do servidor.
- TIME_NIGHT / TIME_ACCUSATION: Altera as durações padrão (em segundos).
- PAUSE_DURATION: Segundos de pausa entre as fases (para leitura de textos).
- DEFAULT_ROLES: Quais papéis são selecionados automaticamente em uma nova inicialização.

### Adicionar Seus Próprios Papéis

1. roles.py: Crie uma classe herdando de Role. Defina equipe, night_action, etc.
2. app.py: Importe seu novo papel e adicione-o ao dicionário AVAILABLE_ROLES.
3. static/game.js: Adicione a chave do papel (const) e atualize as cores/ícones de updateRoleTooltip.
4. static/pt.json (e outros): Adicione nome/descrição ao objeto "roles".

### Adicionar Localização / Tradução de Idioma

<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/android.jpg" width="30%" align="right"/>

Para adicionar o seu idioma, você deve adicionar/editar arquivos de idioma, por exemplo, static/pt.json para Português E editar templates/index.html (adicionar `option value` e `loginTranslations`) E adicionar "pt" no app.py em `for lang in ["en", "es", "de", "pt"]:`. Bônus: adicione documentação fastlane para F-Droid.

### Aplicativo Android

Confira nas [Releases](https://github.com/davidchilin/werewolves_game/releases), compilação automática usando github actions! Apenas certifique-se de que todos os jogadores estejam no mesmo Wi-Fi. Todos os arquivos para compilar no Android Studio estão na pasta **android**. Mova os arquivos python, static, templates e img de werewolves_game para `android/app/src/main/python/`.

### Licença

Distribuído sob a Licença GNU GPL v3. Veja [LICENSE](LICENSE) para mais informações.
