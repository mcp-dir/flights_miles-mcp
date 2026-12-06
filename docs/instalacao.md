# Instalação detalhada

Passagens e Milhas é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_flights_miles`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_flights_miles` | nenhuma (grátis) |
| Cursor | `https://api.mcp.ai/p_flights_miles` | nenhuma |
| VS Code (Copilot) | `https://api.mcp.ai/p_flights_miles` | nenhuma |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

Remova o bloco `mcpServers.flights_miles` (ou `servers.flights_miles` no VS Code) do config do cliente e reinicie.
