# Jogo de Adivinhação

Jogo interativo de adivinhação desenvolvido em **HTML, CSS e JavaScript** em um único arquivo ([index.html](https://github.com/pablo-felipe-reis/Jogo-de-palpite-/commit/0e3067442c02e4c9664fcb7cd724c91a81cedac2#diff-0eb547304658805aad788d320f10bf1f292797b5e6d745a3bf617584da017051)), no qual o jogador tenta descobrir um número secreto entre **1 e 100** dentro de um limite de tentativas.

## Como funciona o jogo

- **Número secreto:** sorteado aleatoriamente entre **1** e **100** ao carregar a página (`Math.floor(Math.random() * 100) + 1`).
- **Tentativas:** o jogador começa com **5 tentativas** restantes.
- **Dicas a cada palpite:**
  - **Muito Baixo!** — quando o palpite é menor que o número secreto.
  - **Muito Alto!** — quando o palpite é maior que o número secreto.
  - **Parabéns, Você Acertou!!!** — quando o palpite corresponde ao número secreto (bloqueando o campo de entrada).
- **Validação:** verifica se o valor digitado é um número válido entre **1 e 100**.
- **Fim de jogo:** se as **5 tentativas** terminarem sem acerto, exibe o número secreto e desativa o campo de palpite.
- **Atalho de teclado:** é possível enviar o palpite clicando no botão **Enviar** ou pressionando **Enter**.

## Estrutura do repositório

- [index.html](https://github.com/pablo-felipe-reis/Jogo-de-palpite-/commit/0e3067442c02e4c9664fcb7cd724c91a81cedac2#diff-0eb547304658805aad788d320f10bf1f292797b5e6d745a3bf617584da017051): página completa com estrutura HTML, estilos CSS e lógica JavaScript do jogo.
- `.vscode/settings.json` ([settings.json](https://github.com/pablo-felipe-reis/Jogo-de-palpite-/commit/0e3067442c02e4c9664fcb7cd724c91a81cedac2#diff-a5de3e5871ffcc383a2294845bd3df25d3eeff6c29ad46e3a396577c413bf357)): configuração de palavras personalizadas para o corretor ortográfico (`cSpell.words`) no VS Code.

## Como executar

1. Abra o arquivo [index.html](https://github.com/pablo-felipe-reis/Jogo-de-palpite-/commit/0e3067442c02e4c9664fcb7cd724c91a81cedac2#diff-0eb547304658805aad788d320f10bf1f292797b5e6d745a3bf617584da017051) diretamente em qualquer navegador moderno (Chrome, Edge, Firefox etc.), ou sirva o diretório com um servidor local.
2. Digite um número de **1 a 100** no campo **Digite seu palpite** e clique em **Enviar** (ou aperte **Enter**).
