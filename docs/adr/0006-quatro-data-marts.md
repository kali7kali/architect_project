# ADR 0006 — Quatro Data Marts por área de negócio

- **Status:** Aceita
- **Funcionalidades:** F06, F02, F08
- **Origem:** decisão do autor do projeto (Vendas, Marketing/Clientes, Logística/Estoque e Financeiro)

## Contexto

Seis perfis de consumidores (C01 a C06) têm perguntas e vocabulários distintos. Um único modelo exposto a todos geraria confusão e acesso excessivo.

## Decisão

Criar **quatro Data Marts**: Vendas, Marketing/Clientes, Logística/Estoque e Financeiro, cada um com foco, consumidores, indicadores e entidades próprios, alimentados pelas camadas Curada e Agregada.

## Alternativas consideradas

- **Um único mart:** simples, mas genérico e com acesso amplo.
- **Marts por canal:** reforçaria a fragmentação (dor D01).

## Consequências

- (+) Cada área enxerga só o que precisa, com linguagem própria.
- (−) Risco de divergência de métricas compartilhadas; tratado no ADR 0007.
