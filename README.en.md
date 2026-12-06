# Flights & Miles (cash vs. award)

### Cash fare or miles? The math done inside your ChatGPT or Claude

> ⚠️ Independent service. Smiles, LATAM Pass, Azul Fidelidade, Livelo, AAdvantage, seats.aero and Kiwi.com are trademarks of their owners, named only to identify the programs and sources; no affiliation or endorsement.

**Cash fare or miles? The math done inside your ChatGPT or Claude.** In one search, the cash fare with a booking link and the award options per program (Smiles, LATAM Pass, Livelo, AAdvantage and foreign programs), matched flight by flight. Tell it what 1,000 miles cost you in each program and it shows the cheapest option in BRL. Award data: seats.aero. Cash fares: Kiwi.com.

- ✈️ **Cash and miles in one answer**: BRL fare with booking link and award price per program with taxes
- 🧮 **Break-even price per 1,000 miles** on every option: below it, miles pay off
- 💸 **Cheapest in BRL**: give your cost per 1,000 miles for each program and get the ranking
- 📅 **Award calendar**: the cheapest day over a window of up to 60 days
- 🔗 **Ready links**: cash booking, the program's page and the same search on seats.aero
- 🔒 **No login, no key**, free
- 💬 **Works with any MCP client**: Claude, ChatGPT, Cursor, VS Code

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `Passagens e Milhas` and **URL** `https://api.mcp.ai/p_flights_miles`.

### Cursor

[➕ Install Passagens e Milhas in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=flights_miles&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9mbGlnaHRzX21pbGVzIn0=)

### VS Code (Copilot Chat)

[➕ Install Passagens e Milhas in VS Code](vscode:mcp/install?name=flights_miles&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_flights_miles%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_flights_miles
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
How much is São Paulo to Lisbon on the 20th, cash vs. miles? My Smiles miles cost R$ 17.50 per thousand.
Which is the cheapest award day from GRU to Miami in the next weeks?
Is it worth using miles from GRU to Salvador next week?
```

---

## 3 tools available

| Tool | Description |
|---|---|
| `flights_miles_search_flights` | Busca o voo em dinheiro e em milhas numa resposta só. |
| `flights_miles_search_award_calendar` | Calendário de resgate em milhas: o menor preço por dia e por programa numa janela de até 60 dias, para achar o dia mais barato. |
| `flights_miles_search_airports` | Procura códigos de aeroporto por nome, cidade, código IATA/ICAO e/ou país. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Free.

---

## Privacy & data protection

- **Read-only**, no tool changes data at the source.
- **Sub-processors**: seats.aero, Kiwi.com, Banco Central do Brasil (PTAX), the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Where do the prices come from?**
Miles: seats.aero, cached (the answer says how many hours old the data is). Cash: Kiwi.com, with the booking link. Taxes in USD or EUR are converted with Banco Central do Brasil's PTAX rate.

**Does it know what my miles are worth?**
No. Without your cost it shows the break-even: the price per 1,000 miles below which miles pay off. With your cost (one value or one per program), it tells which option is cheapest in BRL.

**Does it cover Azul and LATAM?**
Partially. Smiles is well covered; LATAM Pass shows up mostly on international flights and Azul Fidelidade rarely. Dates only up to 60 days ahead.

**Does it book the ticket?**
No. It searches and compares; you buy through the Kiwi.com link and redeem on the program's site. Check the award price with the program before redeeming.

**Do I need a login or key?**
No. It's free and hosted by the platform.


---

## Support

- 📧 [flights_miles@mcp.ai](mailto:flights_miles@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/flights_miles-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_flights_miles` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
