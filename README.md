# Viagem-App

## Comanda do Rodízio (`rodizio/`)

App de página única para pedir em rodízio japonês sem precisar falar o pedido ao garçom.

Você monta a quantidade de cada peça com os botões `−` / `+` e toca em **Mostrar ao garçom**:
o app gera uma tela em letra grande, agrupada por **seção** (ex.: *Niguiri Exótico*) com o
**número de peças** de cada item e o subtotal da seção.

### Recursos

- Cardápio do Sunsaki já preenchido, **totalmente editável dentro do app**
  (renomear, adicionar e remover seções e peças).
- Busca rápida de peça e barra de atalhos para pular direto para uma seção.
- Tela-comanda em tela cheia, contraste alto, pensada para ser lida do outro lado da mesa.
- Rodadas: ao confirmar **Pedido anotado**, a rodada é arquivada, os contadores zeram e o
  total da refeição continua somando.
- Tudo é salvo em `localStorage` — fica no aparelho, sem servidor e sem cadastro.
- Tema claro e escuro conforme a preferência do sistema.

### Como usar

Abra `rodizio/index.html` em qualquer navegador. Não há build nem dependências.

### Cardápio

O cardápio que vem por padrão é o do rodízio do Sunsaki (18 seções, 97 itens).
Toque em **Editar** para ajustá-lo a qualquer outra casa.
