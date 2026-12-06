# Ferramentas

Passagens e Milhas expõe 3 ferramentas (todas somente leitura).

### 1. `flights_miles_search_flights`
**Input**: `origin`, `destination`, `departure_date`, `return_date` (opcional), `adults` (opcional), `cabin` (opcional), `max_stops` (opcional), `my_cost_per_1000_miles_brl` (opcional)

Busca o voo em dinheiro e em milhas numa resposta só.

### 2. `flights_miles_search_award_calendar`
**Input**: `origin`, `destination`, `start_date`, `end_date`, `programs` (opcional), `cabin` (opcional), `max_stops` (opcional)

Calendário de resgate em milhas: o menor preço por dia e por programa numa janela de até 60 dias, para achar o dia mais barato.

### 3. `flights_miles_search_airports`
**Input**: `query` (opcional), `country` (opcional), `limit` (opcional)

Procura códigos de aeroporto por nome, cidade, código IATA/ICAO e/ou país.

## Prompts de exemplo

```
Quanto custa Campo Grande para São Paulo dia 26, em dinheiro e em milhas? Meu milheiro Smiles custa R$ 17,50.
Qual o dia mais barato em milhas de Guarulhos para Lisboa nas próximas semanas?
Vale usar milhas de GRU para Miami, ida e volta? Meu milheiro LATAM custa R$ 25 e AAdvantage R$ 60.
```
