# Passagens e Milhas

### Passagem em dinheiro ou em milhas? A conta pronta dentro do seu ChatGPT ou Claude

> ⚠️ Serviço independente. Smiles, LATAM Pass, Azul Fidelidade, Livelo, AAdvantage, seats.aero e Kiwi.com são marcas dos seus donos, citadas só para identificar os programas e as fontes; não há vínculo nem endosso.

**Passagem em dinheiro ou em milhas? A conta pronta dentro do seu ChatGPT ou Claude.** Numa busca só, o preço em reais com link de compra e as opções em milhas por programa (Smiles, LATAM Pass, Livelo, AAdvantage e programas estrangeiros), casadas voo a voo. Diga quanto te custa o milheiro de cada programa e ele mostra a opção mais barata em reais. Dados de milhas: seats.aero. Preços em dinheiro: Kiwi.com.

- ✈️ **Dinheiro e milhas numa resposta**: preço em reais com link de compra e milhas por programa com taxas
- 🧮 **Ponto de equilíbrio do milheiro** em cada opção: abaixo dele, pagar em milhas compensa
- 💸 **O mais barato em reais**: informe o custo do milheiro de cada programa e receba o ranking
- 📅 **Calendário de milhas**: o dia mais barato numa janela de até 60 dias
- 🔗 **Links prontos**: compra em dinheiro, página do programa e a mesma busca no seats.aero
- 🔒 **Sem login e sem chave**, grátis
- 💬 **Funciona com qualquer cliente MCP**: Claude, ChatGPT, Cursor, VS Code

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `Passagens e Milhas` e **URL** `https://api.mcp.ai/p_flights_miles`.

### Cursor

[➕ Instalar Passagens e Milhas no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=flights_miles&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9mbGlnaHRzX21pbGVzIn0=)

### VS Code (Copilot Chat)

[➕ Instalar Passagens e Milhas no VS Code](vscode:mcp/install?name=flights_miles&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_flights_miles%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_flights_miles
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Quanto custa Campo Grande para São Paulo dia 26, em dinheiro e em milhas? Meu milheiro Smiles custa R$ 17,50.
Qual o dia mais barato em milhas de Guarulhos para Lisboa nas próximas semanas?
Vale usar milhas de GRU para Miami, ida e volta? Meu milheiro LATAM custa R$ 25 e AAdvantage R$ 60.
```

---

## 3 ferramentas disponíveis

| Tool | Descrição |
|---|---|
| `flights_miles_search_flights` | Busca o voo em dinheiro e em milhas numa resposta só. |
| `flights_miles_search_award_calendar` | Calendário de resgate em milhas: o menor preço por dia e por programa numa janela de até 60 dias, para achar o dia mais barato. |
| `flights_miles_search_airports` | Procura códigos de aeroporto por nome, cidade, código IATA/ICAO e/ou país. |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Grátis.

---

## Privacidade & LGPD

- **Somente leitura**, nenhuma ferramenta altera dados na origem.
- **Sub-processadores**: seats.aero, Kiwi.com, Banco Central do Brasil (PTAX), o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**De onde vêm os preços?**
Milhas: seats.aero, de cache (a resposta diz há quantas horas o dado foi coletado). Dinheiro: Kiwi.com, com o link de compra. Taxas em dólar ou euro são convertidas pela PTAX do Banco Central.

**Ele sabe quanto vale o meu milheiro?**
Não. Sem o seu custo, ele mostra o ponto de equilíbrio: o valor do milheiro abaixo do qual milhas compensam. Informando o custo (um valor ou um por programa), ele diz qual opção sai mais barata em reais.

**Cobre Azul e LATAM?**
Parcialmente. Smiles tem boa cobertura; LATAM Pass aparece mais em voos internacionais e Azul Fidelidade aparece pouco. Datas só até 60 dias à frente.

**Ele emite a passagem?**
Não. Ele busca e compara; a compra é no link da Kiwi.com e o resgate é no site do programa. Confira o preço em milhas no programa antes de emitir.

**Precisa de login ou chave?**
Não. É grátis e hospedado pela plataforma.


---

## Suporte

- 📧 [flights_miles@mcp.ai](mailto:flights_miles@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/flights_miles-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_flights_miles` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
