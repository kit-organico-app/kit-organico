# Kit Organico

Plugin do Kit Organico para o Claude. Ele liga o conector do kit (servidor MCP remoto) e traz a skill de
boas-vindas que confere a conexao.

Nesta etapa o conector so tem 2 ferramentas de teste, sem dado real: `quem_sou_eu` e `ping`.

## Instalar

**App do Claude ou claude.ai:** abra o link de instalacao que voce recebeu de quem te convidou e confirme.

**Claude Code (terminal):**

```bash
claude plugin marketplace add kit-organico-app/kit-organico
claude plugin install kit-organico@kit-organico
claude mcp login plugin:kit-organico:kit
```

## Entrar

O conector pede um login proprio, com um **convite de uso unico** que voce recebe de quem te convidou. Na tela
"Conectar o Kit Organico", confira para onde vai o acesso (`claude.ai` no app, `localhost` no Claude Code), cole o
codigo e clique em **Conectar**.

- O convite vale uma vez so e tem prazo. Usado ou vencido, peca um novo.
- So continue na tela se foi voce que acabou de clicar para conectar.
- Nunca mande o codigo para outra pessoa nem cole em outro site.

Depois, numa conversa: "testa o kit".

## Remover

App: Personalizar > Plugins > Kit Organico > remover. Claude Code: `claude plugin uninstall kit-organico@kit-organico`.
