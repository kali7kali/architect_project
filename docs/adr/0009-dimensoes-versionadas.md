# ADR 0009 — Dimensões versionadas (produto e cliente)

- **Status:** Aceita
- **Funcionalidades:** F05, F06, F07

## Contexto

Preço, custo e alíquota de um produto mudam ao longo do ano; a cidade do cliente também. O CMV e a margem precisam refletir os valores vigentes na data da venda.

## Decisão

Versionar `dim_produto` (preço, custo, alíquota de imposto) e `dim_cliente` (cidade/UF), mantendo o histórico de mudanças com vigência por período.

## Alternativas consideradas

- **Manter só o estado atual:** simples, mas recalcula o passado com valores novos e distorce CMV e margem.

## Consequências

- (+) CMV, margem e comparações sazonais corretos.
- (−) Carga mais complexa e dimensões maiores.
