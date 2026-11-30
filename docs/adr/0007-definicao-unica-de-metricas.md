# ADR 0007 — Definição única de métricas, com dono

- **Status:** Aceita
- **Funcionalidades:** F06, F05, F07

## Contexto

Receita, Ticket Médio, CAC, ROAS, MER, LTV, Valor e Giro de Estoque aparecem em mais de um Data Mart. Cada área calculando por conta própria produziria números diferentes (dores D01 e D02).

## Decisão

Cada métrica compartilhada tem **um dono e uma fórmula**, registrada em um catálogo na camada Agregada; os demais Data Marts a reutilizam. Donos: Vendas (receita, ticket, devoluções, cancelamentos), Marketing/Clientes (CAC, ROAS, MER, LTV), Logística/Estoque (estoque), Financeiro (margens, EBITDA, caixa). Mudanças de fórmula passam pela governança.

## Alternativas consideradas

- **Cada mart calcula a sua versão:** mais autonomia, porém resultados divergentes.

## Consequências

- (+) Uma versão da verdade.
- (−) Mudar uma fórmula exige coordenação entre áreas.
