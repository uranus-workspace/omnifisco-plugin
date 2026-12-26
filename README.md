# Omnifisco plugin

Omnifisco looks up Brazilian tax codes (NCM, CEST, cClassTrib), the IBS and CBS rules of the tax reform and official acts. It connects an AI to the public MCP server at `https://omnifisco.com.br/mcp`. Every tool only reads, and no account is needed.

## What to ask

- Qual o NCM de escova de dentes? Ela tem redução na CBS e no IBS?
- Quais CEST podem servir para o NCM 8708.29.99?
- Quais atos do Diário Oficial falam de importação?

## Install

- Claude, Cursor, Grok Build and VS Code: use the buttons at <https://omnifisco.com.br/conectar-ia>.
- ChatGPT, Grok and other AIs: add `https://omnifisco.com.br/mcp` as a remote MCP server, with no authentication.

## Privacy

The server receives only what the AI sends to a tool, such as a code or a word, and does not keep it. See <https://omnifisco.com.br/privacidade>.

Omnifisco is a product of [Uranus](https://uranus.com.br), a technology company from Curitiba, Brazil.

## Support

<https://omnifisco.com.br/contato?assunto=suporte>

## Files

| File                         | Who reads it                                    |
| ---------------------------- | ----------------------------------------------- |
| `plugin.json`, `mcp.json`    | ChatGPT and Codex, with the texts of the listing |
| `.claude-plugin/`, `.mcp.json` | Claude                                        |
| `.cursor-plugin/`            | Cursor and Grok Build                           |
| `server.json`                | The official MCP Registry                       |
| `skills/`                    | All of them                                     |
