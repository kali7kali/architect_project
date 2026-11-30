# ADR 0004 — Modelo dimensional (estrela) na camada Curada

- **Status:** Aceita
- **Funcionalidades:** F05, F06

## Contexto

As análises cruzam período, categoria, modalidade, marca, canal, campanha e cliente, sobre milhões de linhas.

## Decisão

Modelar a Curada em **esquema estrela**: 7 dimensões (`dim_tempo`, `dim_cliente`, `dim_produto`, `dim_canal`, `dim_campanha`, `dim_transportadora`, `dim_deposito`) e 10 fatos (item de pedido, pedido, devolução, entrega, movimento de estoque, saldo de estoque, navegação, gasto de mídia, lançamento e caixa diário).

## Alternativas consideradas

- **Modelo normalizado (3FN) como camada final:** reflete as origens, mas exige muitos joins nas consultas analíticas.
- **Tabela larga única:** simples, porém redundante e difícil de manter.

## Consequências

- (+) Consultas analíticas simples e eficientes; base natural para os Data Marts.
- (−) Exige modelagem cuidadosa e tratamento de dimensões que mudam (ADR 0009).
