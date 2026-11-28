---
name: kit-boas-vindas
description: Boas-vindas ao Kit Organico. Confere se o conector do kit esta ligado (chama quem_sou_eu e ping) e, se ainda nao estiver, explica como entrar com o convite de uso unico. Use quando a pessoa disser "instalei o kit", "testar o kit", "o kit esta funcionando?", "conectar o kit", "boas-vindas do kit" ou colar o codigo de convite no chat.
---

# Boas-vindas ao Kit Organico

O kit fala com o Claude por um conector (servidor MCP) chamado `kit`. Nesta etapa ele so tem 2 ferramentas de teste,
sem dado real: `quem_sou_eu` e `ping`. Nenhuma das duas aceita argumento.

## Passo 1: conferir a conexao

1. Chame `quem_sou_eu` sem argumentos. Diga em 1 linha quem a pessoa e no kit (o campo `abrev` e o `tipo`).
2. Chame `ping` sem argumentos. Mostre `ok` e a `hora` que voltaram.
3. Se as duas responderem, diga que o kit esta ligado e pare aqui.

Nunca passe argumento (abreviacao, codigo, id) para essas ferramentas: o kit descobre quem e a pessoa pelo login, e
qualquer argumento e recusado de proposito.

## Passo 2: se as ferramentas do kit nao aparecerem ou pedirem login

O conector pede um login proprio, com um CONVITE de uso unico que a pessoa recebeu de quem a convidou. Explique assim:

- **Claude Code (terminal):** digite `/mcp`, escolha o servidor do kit (`plugin:kit-organico:kit`) e clique em
  autenticar. Fora da sessao, o comando e `claude mcp login plugin:kit-organico:kit`. O navegador abre a tela
  "Conectar o Kit Organico".
- **App ou claude.ai:** Personalizar > Plugins > Kit Organico > aba Conectores > Conectar. Abre a mesma tela.
- Na tela: conferir para onde vai o acesso (no Claude Code aparece `localhost`; no app, `claude.ai`), colar o codigo
  do convite e clicar em **Conectar**. Depois, voltar aqui e pedir de novo "testa o kit".

Regras do convite que a pessoa precisa saber:
- Vale uma vez so e tem prazo. Usado ou vencido, ela pede um novo a quem a convidou.
- So continue na tela se foi VOCE que acabou de clicar para conectar. Se a tela abriu sem voce pedir, feche.
- Errou um caractere? Corrija na mesma tela. Cada erro conta, e depois de 5 erros em 15 minutos a tela trava um tempo.
- Nunca mande o codigo para outra pessoa nem cole em site que nao seja essa tela. Nao precisa colar o codigo no chat.

Se a pessoa colou o codigo no chat, nao use o codigo para nada: avise que ele vai na tela de conectar, nao aqui.
