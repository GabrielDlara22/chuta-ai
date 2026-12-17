# Chuta Aí 🟧

Jogo de adivinhar palavras em português. É uma palavra nova a cada partida, e você tem 6 chutes pra acertar.

**▶ Jogar:** https://gabrieldlara22.github.io/chuta-ai/

## Como jogar

- Descubra a palavra de 5 letras em até 6 chutes. Acentos e Ç não contam.
- 🟧 **Laranja:** letra certa no lugar certo.
- ⬚ **Tracejado com ponto:** a letra existe, mas em outro lugar.
- ⬛ **Apagada:** a letra não está na palavra.

## O que tem

- Palavra aleatória a cada partida, sem limite de jogos por dia.
- Teclado na tela (funciona no celular) e teclado físico, com ou sem acento.
- Só aceita chutes que existem no dicionário (8.612 palavras de 5 letras).
- Seus números: jogos, % de acertos, sequência e em qual chute você costuma acertar. Ficam salvos no seu navegador.
- **Copiar resultado**, pra mandar os quadradinhos no grupo.
- **Desafiar um amigo:** gera um link com a mesma palavra, sem revelar qual é.

## Técnico

- Uma página só (`index.html`), sem dependências, sem rastreamento e sem conexões externas.
- A CSP bloqueia qualquer acesso à rede.

## Créditos

A lista de palavras válidas foi gerada a partir do projeto [pythonprobr/palavras](https://github.com/pythonprobr/palavras), que é baseado no dicionário br.ispell.
