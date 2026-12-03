# ConsoleLancher

**Console Launcher** is a Windows 11 game launcher operated entirely with a game controller, made for a PC connected to a TV. It
shows your installed and owned games from Steam and Epic Games, opens and installs them, and offers a side menu over the running
game, an FPS overlay and an optional console mode.

![Console Launcher home screen](docs/capturas/inicio.webp)

## Screenshots

| | |
|---|---|
| ![Game page](docs/capturas/pagina-do-jogo.webp) | ![Full library](docs/capturas/biblioteca.webp) |
| Game page: play, install, language, controller support | Full library with tabs, search, filters and sort order |
| ![Downloads](docs/capturas/downloads.webp) | ![Settings with live preview](docs/capturas/configuracoes.webp) |
| Download queue with speed and finish time | Settings with a live preview of each change |
| ![Guide menu](docs/capturas/menu-do-guia.webp) | ![FPS counter](docs/capturas/contador-de-fps.webp) |
| Guide button menu, shown over the running game | Optional FPS counter (enlarged) |

More screenshots, described in Portuguese: [docs/CAPTURAS.md](docs/CAPTURAS.md). The screenshots use the demo library of the
browser build; game names and covers belong to their owners.

## Download

Installers are on the [releases page](https://github.com/DesenvSouza/ConsoleLancher/releases). They are not code signed yet: an
application to the SignPath Foundation is being prepared, see the [Code signing policy](docs/CODE_SIGNING.md).

[Code signing policy](docs/CODE_SIGNING.md) ·
[Privacy](docs/PRIVACY.md) · [Media and third-party material](docs/ASSETS.md) · Uninstall: Windows Settings › Apps › Console Launcher

Licensed under the [GNU General Public License, version 3](LICENSE).

## Em português

Launcher de jogos para PC ligado na TV, controlado **100% por joystick**, feito para substituir o
Steam Big Picture (e, no fim, a área de trabalho do Windows 11).

**Stack:** Tauri 2 (Rust) + React 19 + TypeScript + Vite + Zustand.
Interface sem mouse: toda navegação é espacial (D-pad/analógico) e o cursor fica escondido.

## O que ele faz

Veja as telas em [docs/CAPTURAS.md](docs/CAPTURAS.md).

- **Biblioteca da Steam e da Epic Games**: jogos instalados e da conta, capas, tempo de jogo, progresso de download e o jogo
  em execução. Abre, instala, atualiza e desinstala; a Epic é explicada em [docs/EPIC.md](docs/EPIC.md).
- **Início** com o jogo em foco e fileiras configuráveis (Continuar jogando, Favoritos, Instalados...).
- **Biblioteca completa** (**X** no Início): abas configuráveis com filtros (instalação, favoritos, jogados, tempo, tamanho,
  **coleções da Steam**, nome), busca, ordem e selo "Instalar".
- **Página do jogo**: idioma disponível, suporte a controle, avaliações, tempo de jogo e tamanho. **Start** abre as opções do
  jogo em foco em qualquer tela.
- **Downloads**: fila com velocidade, tempo restante, horário previsto e desligamento do PC ao terminar.
- **Menu do Guia** por cima do jogo: voltar, fechar o jogo, Início, Biblioteca, volume, saída de áudio, contador de FPS,
  área de trabalho e energia.
- **Contador de FPS** opcional ([docs/DESEMPENHO.md](docs/DESEMPENHO.md)).
- **Aparência**: 5 temas, cor de destaque, plano de fundo, tamanho da interface, cantos e brilho, com prévia ao vivo.
- **Assistente de configuração** na primeira abertura, com todas as configurações.
- **Modo console** opcional: o launcher no lugar da área de trabalho ([docs/MODO-CONSOLE.md](docs/MODO-CONSOLE.md)).
- **Atualizações automáticas** pelas publicações deste repositório.
- Interface em português, inglês e espanhol ([docs/TRADUCAO.md](docs/TRADUCAO.md)).
- **Select** abre as Configurações. Controle (XInput e Gamepad API) e teclado geram as mesmas ações.
- **No navegador** (`npm run dev`) a biblioteca é de demonstração (`src/lib/mock.ts`), para desenvolver a interface.

## Como rodar

Instale o Node.js 22.12 ou superior e use o `package-lock.json` para instalar as dependências:

```powershell
npm ci
```

Só a interface, no navegador (não precisa de Rust):

```powershell
npm run dev        # http://localhost:1420
```

Teclado para testar sem controle: setas, `Enter` = A, `Esc` = B, `X`, `C` = Y, `Q`/`E` = LB/RB, `Tab` = Start.

No app desktop, `F11` alterna a tela cheia. Em tela cheia, o launcher fica por cima de tudo e **nenhuma janela da Steam** (botão Guia, ofertas, avisos, login) vem para a frente: elas são minimizadas assim que aparecem. Se a Steam estiver fechada ao jogar ou instalar, o launcher a abre em silêncio e espera ficar pronta. Nada é alterado nas configurações da Steam. Ao sair da tela cheia ou fechar o launcher, a janela principal da Steam que ele minimizou volta ao normal.

App desktop completo (precisa do Rust + Visual Studio Build Tools, veja abaixo):

```powershell
npm run tauri dev
npm run tauri build   # gera o instalador NSIS em src-tauri/target/release/bundle
```

### Pré-requisitos do app desktop
1. **Rust** (`rustup`, toolchain `stable-x86_64-pc-windows-msvc`).
2. **Visual Studio Build Tools 2022** com a carga "Desenvolvimento para desktop com C++".
3. **WebView2** (já vem no Windows 11).

## Validação

Execute na raiz do projeto:

```powershell
npm run typecheck
npm run build
cargo test --locked --manifest-path src-tauri/Cargo.toml
```

Os testes Rust cobrem o parser VDF, o scanner e os dados da conta. Os testes que interagem com a Steam local ficam ignorados na execução padrão.

## Atualizações automáticas

O launcher instalado procura versões novas nas publicações deste repositório e instala quando o jogador confirma. Como
criar a chave de assinatura e publicar uma versão: [docs/PUBLICAR.md](docs/PUBLICAR.md).

## Estrutura

```
src/
  components/   Focusable (item/grupo navegável), GameCard, ConfirmDialog, Chrome (topo/legendas)
  input/        actions.ts (barramento de ações + teclado), gamepad.ts (polling do controle)
  screens/      Home, GameDetail, Settings
  store/        library (jogos), ui (navegação)
  theme/        themes.ts (paletas), themeStore.ts (ajustes do usuário → variáveis CSS)
  lib/          api.ts (ponte com o Rust), types.ts, mock.ts
src-tauri/      backend Rust: comandos steam_run / steam_install / steam_uninstall / exit_to_desktop
docs/PLANO.md   plano completo, integração com a Steam e marcos
```

## Segurança ao usar como shell do Windows

Só faça isso no marco M6, e **sempre** com uma segunda conta de administrador mantendo o Explorer.
Veja `docs/PLANO.md` (seção "Modo shell") para o passo a passo e o script de recuperação.
