# Omnifisco plugin

Omnifisco looks up Brazilian tax codes (NCM, CEST, CFOP, CSOSN, CST, cClassTrib, CNAE), the IBS and CBS rules of the tax reform, tax laws and official acts. It connects an AI to the public MCP server at `https://omnifisco.com.br/mcp`. Every tool only reads. ChatGPT and Claude need no account. From 3 January 2027, other programs sign in with a free Omnifisco account or send a key.

## What to ask

- Qual o NCM de escova de dentes? Ela tem redução na CBS e no IBS?
- Quais CEST podem servir para o NCM 8708.29.99?
- Qual CFOP uso para revender mercadoria a uma empresa de outro estado?
- Quais atos do Diário Oficial falam de importação?

## Install

- Claude, Cursor, Grok Build and VS Code: use the buttons at <https://omnifisco.com.br/conectar-ia>.
- ChatGPT, Grok and other AIs: add `https://omnifisco.com.br/mcp` as a remote MCP server. Choose no authentication in ChatGPT. The others sign in, or send a [key](https://app.omnifisco.com.br/agentes/chave), from 3 January 2027.

## Privacy

The server receives only what the AI sends to a tool, such as a code or a word. It keeps an answer in memory for up to an hour, without who asked, and counts the calls. See <https://omnifisco.com.br/privacidade>.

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
