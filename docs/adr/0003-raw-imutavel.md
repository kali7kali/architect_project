# ADR 0003 — Camada Raw imutável (append-only)

- **Status:** Aceita
- **Funcionalidades:** F05, F09, F10

## Contexto

Dados chegam com erros, duplicidades e correções posteriores (ex.: devolução após o pedido). É preciso auditar e refazer cálculos sem nova coleta.

## Decisão

A Raw só **acrescenta** registros. Correções e eventos posteriores chegam como novos registros, nunca sobrescrevem os anteriores. Cada registro leva produtor, data/hora de coleta, lote e versão do layout.

## Alternativas consideradas

- **Sobrescrever o dado (upsert na Raw):** menor volume, mas perde histórico e auditoria.

## Consequências

- (+) Auditoria completa e reprocessamento das camadas seguintes.
- (+) Apoia a linhagem e o atendimento a direitos do titular.
- (−) Maior volume; exige política de retenção e descarte (ADR 0010).
