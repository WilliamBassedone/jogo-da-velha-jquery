# Jogo da Velha — jQuery

Jogo da velha para dois jogadores, alternando entre X e O. O jogo detecta automaticamente o vencedor verificando todas as combinações vencedoras.

## Tecnologias

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat&logo=jquery&logoColor=white)

## Como funciona

O tabuleiro é composto por 9 divs clicáveis. Ao clicar, a imagem do jogador atual (X ou Y) é inserida na célula via jQuery. Após cada jogada, uma função verifica todas as combinações vencedoras (linhas, colunas e diagonais) usando atributos `data-marcado`. O placar indica de quem é a vez.

## Estrutura

```
Jogo_da_Velha_jQuery/
├── index.html
├── script.js
├── jquery-3.1.0.min.js
├── x.jpg
└── o.jpg
```

## Como visualizar

```bash
git clone https://github.com/WilliamBassedone/jogo-da-velha-jquery.git
cd jogo-da-velha-jquery
```

Abra o `index.html` no navegador. Nenhuma dependência externa necessária.
