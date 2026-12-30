# Integração Godot + Nakama (GDScript)

> Projeto prático da série sobre **integração da Godot Engine com o servidor open-source [Nakama](https://heroiclabs.com/nakama/) usando GDScript**, cobrindo autenticação, lobby completo (matchmaking, chat, amigos, grupos, placar, notificações, storage e trocas) e partida multiplayer 2D.

**Versão do Godot:** Godot 4.8 (`Forward Plus`)

![Lobby conectado ao Nakama — Match Finder](docs/media/lobby-matchfinder.png)

## Capturas de tela

| Autenticação (Login / Registro) | Chat em tempo real |
|---|---|
| ![Login e Registro](docs/media/main-menu.png) | ![Chat no Lobby](docs/media/lobby-chat.png) |
| **Grupos (*Party*)** | **Placar (*Leaderboard*)** |
| ![Party no Lobby](docs/media/lobby-party.png) | ![Leaderboard no Lobby](docs/media/lobby-leaderboard.png) |

## O que você vai encontrar aqui

- **Servidor local pronto via Docker ([`docker-compose.yml`](docker-compose.yml)):** sobe **PostgreSQL + Nakama** (`127.0.0.1:7350`, console admin em `http://127.0.0.1:7351`, `server_key: defaultkey`) com um único comando.
- **Gerenciador Nakama ([`Nakama/`](Nakama/)):**
  - Autoload [`NakamaManager.tscn`](Nakama/NakamaManager.tscn) ([`NakamaManager.gd`](Nakama/NakamaManager.gd)) integrado ao SDK oficial [`addons/com.heroiclabs.nakama/`](addons/com.heroiclabs.nakama/).
- **Menu Principal e Autenticação ([`MainMenu/`](MainMenu/)):**
  - [`MainMenu/MainMenu.tscn`](MainMenu/MainMenu.tscn) · [`MainMenu.gd`](MainMenu/MainMenu.gd)
  - Login e Registro de contas em [`MainMenu/Authentication/`](MainMenu/Authentication/) ([`LoginPanel.tscn`](MainMenu/Authentication/LoginPanel/LoginPanel.tscn), [`RegisterPanel.tscn`](MainMenu/Authentication/RegisterPanel/RegisterPanel.tscn))
- **Lobby Multiplayer ([`MainMenu/Lobby/`](MainMenu/Lobby/)):**
  - [`MatchFinder/`](MainMenu/Lobby/MatchFinder/) — criação de sala e matchmaking
  - [`Chat/`](MainMenu/Lobby/Chat/) — chat em tempo real
  - [`Party/`](MainMenu/Lobby/Party/) — sistema de grupos (*party*)
  - [`Leaderboard/`](MainMenu/Lobby/Leaderboard/) — placar por mapa
  - [`Friends/`](MainMenu/Lobby/Friends/) — lista de amigos e pedidos de amizade
  - [`Notifications/`](MainMenu/Lobby/Notifications/) e [`NotificationContainer/`](NotificationContainer/) — notificações em tempo real
  - [`UserInformationDisplay/`](MainMenu/Lobby/UserInformationDisplay/) — exibição de perfil do jogador
- **Jogo 2D Multiplayer ([`Game/`](Game/)):**
  - [`Game/GameManager/game_manager.tscn`](Game/GameManager/game_manager.tscn) ([`GameManager.gd`](Game/GameManager/GameManager.gd))
  - [`Game/Player/player.tscn`](Game/Player/player.tscn) ([`Player.gd`](Game/Player/Player.gd))
  - [`Game/Maps/Test1/Test1.tscn`](Game/Maps/Test1/Test1.tscn) ([`MapTemplate.gd`](Game/Maps/MapTemplate.gd))

## Pré-requisitos e Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/GuaraProductions/Nakama-Integration-Tutorial-Guara.git
   cd Nakama-Integration-Tutorial-Guara
   ```
2. Suba o servidor **Nakama** localmente com Docker:
   ```bash
   docker compose up -d
   ```
   *(Aguarde alguns segundos até o Nakama ficar pronto em `127.0.0.1:7350`; o painel admin fica em `http://127.0.0.1:7351`.)*
3. Abra o **Godot 4.8**, clique em **Importar** e selecione o arquivo [`project.godot`](project.godot).
4. Abra [`MainMenu/MainMenu.tscn`](MainMenu/MainMenu.tscn) e pressione `F6` (ou defina-a como cena principal e pressione `F5`).
5. Crie uma conta na aba **Register** ou faça login na aba **Login** para acessar o Lobby.

## Licença

Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.
