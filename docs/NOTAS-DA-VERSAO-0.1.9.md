# Console Launcher 0.1.9 — notas da versão

Publicada em 03/12/2026. O texto curto que o jogador lê no aviso de atualização está em
[NOVIDADES.md](NOVIDADES.md).

## Jogo que não abre: aviso da Steam escondido

**Sintoma:** ao abrir o Clair Obscur: Expedition 33, a tela ficava em "Preparando para abrir" e o jogo não abria.

**Causa:** a Steam parou na etapa de avisos antes de abrir (`ShowInterstitials`), esperando uma resposta do jogador numa
janela dela. Em tela cheia, o launcher minimiza as janelas da Steam, e essa etapa era ignorada de propósito: em quase toda
abertura a Steam marca "esperando resposta" ali por um instante e segue sozinha. Quando o aviso era de verdade, ninguém o via.

**Correção:**

- Parada nessa etapa por mais de 5 segundos, a tela mostra "A Steam mostra um aviso antes de abrir o jogo" e traz a janela da
  Steam para a frente sozinha, com o controle funcionando como mouse (`src/lib/launch.ts`, `src/components/LaunchOverlay.tsx`).
- Fora do contrato do jogo, as janelas de diálogo da Steam ficam por cima da principal, na ordem em que a Steam as deixou. No
  contrato, que é desenhado dentro da janela principal, nada muda (`src-tauri/src/hide.rs`, `src-tauri/src/lib.rs`).
- A dica do controle só fala do botão "Aceitar" no caso do contrato.

## Documentação

README com imagem do Início, galeria de capturas e o resumo atualizado do que o launcher faz;
[CAPTURAS.md](CAPTURAS.md) descreve cada tela.

## Testes

- `npx tsc -b --noEmit`, `npm run build` sem erros e `cargo test --lib` com os testes novos da ordem das janelas.
- No navegador, com a Steam simulada parada nos avisos: aos 3 segundos a tela continua em "Preparando para abrir"; aos
  7 segundos mostra o aviso e pede a janela da Steam.
- Ainda não testado com o jogo de verdade: não foi confirmado em qual janela da Steam o aviso do Clair Obscur aparece. Se for
  dentro da janela principal, ela pode ficar atrás das de diálogo.
