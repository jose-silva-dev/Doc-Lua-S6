# Genesys Lua API - S6

Documentacao da API Lua do Genesys Season 6.

Use estes arquivos para consultar funcoes, bridges, parametros e exemplos.

## Estrutura

```text
Doc-Lua-S6
|-- Server
|   |-- Bridges.md
|   `-- Functions.md
`-- Client
    |-- Bridges.md
    `-- Functions.md
```

## Server Side

Scripts executados pelo GameServer.

- `Server\Functions.md` — funcoes globais (mensagens, jogador, itens, monstros, party, timer, sistema, packets).
- `Server\Bridges.md` — eventos/callbacks chamados pelo GameServer (entrada de personagem, combate, itens, NPC, trade, chaos box, chat, etc.).

## Client Side

Scripts executados pelo Main (cliente).

- `Client\Functions.md` — funcoes (render, input, inventario, personagem, equipamento, efeitos, utils).
- `Client\Bridges.md` — callbacks do cliente (loops principais, input, render 3D, tooltip de item, chaos machine genesis, network).
