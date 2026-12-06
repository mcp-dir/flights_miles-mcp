---
name: flights_miles-mcp
description: Skill da REST API do Passagens e Milhas na MCP.AI: 3 endpoints em /api/flights_miles. **Passagem em dinheiro ou em milhas? A conta pronta dentro do seu ChatGPT ou Claude.** Numa busca só, o preço em reais com link de compra e as opções em milhas por programa (Smiles, LATAM Pass, Livelo, AAdvantage e programas estrangeiros), casadas voo a voo. Diga quanto te custa o milheiro de cada programa e ele mostra a opção mais barata em reais. Dados de milhas: seats.aero. Preços em dinheiro: Kiwi.com. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Passagens e Milhas — REST API skill

Você tem acesso à **Passagens e Milhas** REST API na MCP.AI.

> **Passagem em dinheiro ou em milhas? A conta pronta dentro do seu ChatGPT ou Claude.** Numa busca só, o preço em reais com link de compra e as opções em milhas por programa (Smiles, LATAM Pass, Livelo, AAdvantage e programas estrangeiros), casadas voo a voo. Diga quanto te custa o milheiro de cada programa e ele mostra a opção mais barata em reais. Dados de milhas: seats.aero. Preços em dinheiro: Kiwi.com.

## Base URL

```
https://api.mcp.ai/api/flights_miles
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/flights_miles/search/airports \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/flights_miles/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (3)

#### `flights_miles_search_airports`

Procura códigos de aeroporto por nome, cidade, código IATA/ICAO e/ou país, incluindo códigos de região que agrupam vários aeroportos (ex.: SAO). _(POST /api/flights_miles/search/airports)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `query` | string | Não | Texto: cidade, aeroporto ou código (ex.: Lisboa, Guarulhos, SBGR). |
| `country` | string | Não | País, nome ou ISO de 2 letras (ex.: BR, Portugal). |
| `limit` | integer | Não | Máximo de aeroportos (padrão 10). |

#### `flights_miles_search_award_calendar`

Calendário de resgate: menor preço em milhas por dia e por programa numa janela de até 60 dias, para achar o dia mais barato. _(POST /api/flights_miles/search/award/calendar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `origin` | string | Sim | Origem: código IATA (ex.: GRU, CGR) ou nome da cidade (ex.: Lisboa). |
| `destination` | string | Sim | Destino: código IATA (ex.: GRU, CGR) ou nome da cidade (ex.: Lisboa). |
| `start_date` | string | Sim | Início da janela no formato AAAA-MM-DD. |
| `end_date` | string | Sim | Fim da janela (até 60 dias depois do início) no formato AAAA-MM-DD. |
| `programs` | string[] | Não | Programas para filtrar, ex.: ["smiles", "latam", "azul", "american", "qatar"]. |
| `cabin` | string | Não | Cabine: economy (padrão), premium, business ou first. (economy, premium, business, first) |
| `max_stops` | integer | Não | Máximo de escalas (padrão 2). |

#### `flights_miles_search_flights`

Busca o voo em dinheiro (Kiwi.com, em BRL, com link de compra) e em milhas (seats.aero, por programa) numa resposta só, e compara voo a voo: breakeven_brl_per_1000_miles é o custo do milheiro abaixo do qual milhas com… _(POST /api/flights_miles/search/flights)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `origin` | string | Sim | Origem: código IATA (ex.: GRU, CGR) ou nome da cidade (ex.: Lisboa). |
| `destination` | string | Sim | Destino: código IATA (ex.: GRU, CGR) ou nome da cidade (ex.: Lisboa). |
| `departure_date` | string | Sim | Data da ida no formato AAAA-MM-DD. |
| `return_date` | string | Não | Data da volta (opcional, só ida se omitida) no formato AAAA-MM-DD. |
| `adults` | integer | Não | Adultos (1 a 9; padrão 1). |
| `cabin` | string | Não | Cabine: economy (padrão), premium, business ou first. (economy, premium, business, first) |
| `max_stops` | integer | Não | Máximo de escalas (0 = só direto). |
| `my_cost_per_1000_miles_brl` | number|object | Não | Quanto você paga por 1.000 milhas, em R$. Um número vale para todos os programas (ex.: 17.5) ou um mapa por programa (ex.: {"smiles": 17, "latam": 25, "american": 60, "default": 20}). Liga verdict, economia, cheapest e price_ranking. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_flights_miles` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
