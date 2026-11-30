# ADR 0005 — Coleta por classes: streaming/CDC, micro-batch e batch

- **Status:** Aceita
- **Funcionalidades:** F04, F08, F09

## Contexto

As 10 fontes diferem em volume, mudança e forma de acesso. Pedidos, pagamentos, eventos e estoque precisam de visibilidade rápida em picos (Black Friday, volta às aulas); marketplaces e transportadoras expõem APIs com limites; o financeiro fecha por dia.

## Decisão

Escolher o padrão **por fonte**:

- **Streaming/CDC:** navegação e cadastro (P01), pedidos, itens e devoluções (P02), pagamentos (P05, com conciliação diária) e movimentos de estoque (P07).
- **Micro-batch intradiário:** marketplaces (P03), PDV (P04) e transportadoras (P06).
- **Batch diário/sob demanda:** catálogo (P02), saldo de estoque (P07), financeiro (P08), mídia (P09) e fornecedores (P10).

A mesma regra de negócio vale nos três caminhos.

## Alternativas consideradas

- **Tudo em lote:** simples, mas sem visibilidade rápida de vendas e estoque.
- **Tudo em streaming:** custo e complexidade desnecessários para fontes diárias ou limitadas por API.

## Consequências

- (+) Equilíbrio entre rapidez, custo e limites das fontes.
- (−) Três caminhos para operar; exige regras compartilhadas para não gerar valores diferentes do mesmo indicador.
