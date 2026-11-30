# F06 — Data Marts

**Status:** validado pelo autor · **Onda:** 4 (semana 4) · **Prioridade:** Média · **Objetivo relacionado:** O5

## 1. Contexto

- **PRD:** [docs/prd/PRD.md](../prd/PRD.md), funcionalidade F06.
- **História:** H06 — Como gestor de área, quero um Data Mart focado na minha necessidade, para consultar indicadores sem depender do DW completo.
- **Depende de:** [F05](F05-camadas-do-dw.md) (fatos, dimensões e agregadas), [F02](F02-atores.md) (consumidores) e [F03](F03-dados-simulados.md) (tabelas de origem).
- **É usada por:** F08, F09.
- **Objetivo:** O5 — Data Marts relevantes e bem definidos.
- **Legenda:** **[Confirmado]** vem do autor; **[Proposta]** é suposição a validar.

## 2. Visão geral

Quatro Data Marts **[Confirmado]**, cada um com foco, consumidores e indicadores próprios. Eles são alimentados pelas camadas Curada e Agregada (F05) e não duplicam dado: reaproveitam fatos, dimensões e métricas.

| Data Mart | Foco | Consumidores (F02) | Atualização (F04) |
|---|---|---|---|
| **Vendas** | O que, onde e quanto vendemos | C01 Comercial, C06 Diretoria | Intradiária |
| **Marketing/Clientes** | Aquisição, conversão e valor do cliente | C02 Marketing, C06, A01 | Intradiária (eventos) e diária (mídia) |
| **Logística/Estoque** | Entrega, disponibilidade e capital em estoque | C03 Logística, C04 Compras/Estoque, C06 | Intradiária (entregas e movimentos) e diária (saldo) |
| **Financeiro** | Rentabilidade, custos, caixa e saúde financeira | C05 Financeiro, C06 | Diária (D+1) |

### 2.1 Regra de definição única de métricas [Proposta]

Uma métrica que aparece em mais de um Data Mart tem **um dono** e **uma fórmula**, no catálogo de métricas da camada Agregada. Os demais Data Marts a reutilizam.

| Métrica compartilhada | Dono | Reutilizada por |
|---|---|---|
| Receita Bruta/Líquida, Ticket Médio, Receita por categoria/marca/canal | Vendas | Financeiro, Marketing/Clientes |
| CAC, ROAS, MER, LTV | Marketing/Clientes | Financeiro |
| Valor do Estoque, Giro, Cobertura, Estoque Obsoleto | Logística/Estoque | Financeiro |
| Taxa de Devolução, Taxa de Cancelamento | Vendas | Logística/Estoque, Financeiro |
| Margem por pedido, Lucro Bruto, EBITDA, Caixa | Financeiro | Diretoria |

## 3. Convenções de cálculo [Proposta]

- **Pedidos válidos:** pedidos com `status` diferente de `cancelado`. Cancelados entram só na Taxa de Cancelamento.
- **Receita de mercadoria:** exclui `frete_cobrado`, tratado como receita de frete separada.
- **Competência:** receitas e custos por data do pedido/emissão; caixa por data de pagamento.
- **Custo e imposto:** `custo_unitario` e `aliquota_imposto` vigentes na data da venda (histórico versionado em `dim_produto`, F05).
- **Novo cliente:** cliente cujo primeiro pedido válido ocorre no período.
- **Limiares [Confirmado]:** estoque obsoleto = sem venda há **180 dias**; cobertura excessiva = acima de **90 dias**.
- Valores em R$; períodos: dia, semana, mês, trimestre e ano via `dim_tempo`.

## 4. Data Mart Vendas

**Foco:** desempenho comercial por categoria, modalidade, marca e canal. **Perguntas de negócio [Proposta]:** quais categorias e canais mais vendem? Como a sazonalidade (Black Friday, volta às aulas) muda o mix? Qual o ticket por canal?

**Estrutura:** fatos `fato_item_pedido`, `fato_pedido`, `fato_devolucao`; dimensões `dim_tempo`, `dim_produto`, `dim_canal`, `dim_cliente`; agregada `agg_vendas_dia`.

| Indicador | Fórmula | Origem (F03) |
|---|---|---|
| Receita Bruta | Σ (`quantidade` × `preco_unitario`) dos pedidos válidos | `item_pedido`, `pedido` |
| Descontos | Σ `desconto_item` | `item_pedido` |
| Devoluções | Σ `valor_estornado` | `devolucao` |
| Impostos | (Receita Bruta − Descontos − Devoluções) × `aliquota_imposto` | `produto` |
| **Receita Líquida** | Receita Bruta − Descontos − Devoluções − Impostos | derivadas |
| Ticket Médio | Σ `valor_itens` dos pedidos válidos ÷ nº de pedidos válidos | `pedido` |
| Receita por categoria, marca, canal | Receita Líquida agrupada pela dimensão | `produto`, `pedido` |
| Quantidade vendida | Σ `quantidade` dos pedidos válidos | `item_pedido` |
| Taxa de Devolução | Σ quantidade devolvida ÷ Σ quantidade vendida | `devolucao`, `item_pedido` |
| Taxa de Cancelamento | Pedidos cancelados ÷ total de pedidos | `pedido` |

## 5. Data Mart Marketing/Clientes

**Foco:** aquisição, conversão e valor dos clientes. **Perguntas [Proposta]:** quanto custa conquistar um cliente? Quais campanhas retornam mais? Quem volta a comprar?

**Estrutura:** fatos `fato_gasto_midia`, `fato_navegacao`, `fato_pedido`; dimensões `dim_campanha`, `dim_cliente`, `dim_canal`, `dim_tempo`; agregadas `agg_marketing_dia`, `agg_cliente`.

| Indicador | Fórmula | Origem (F03) |
|---|---|---|
| Conversão | Sessões com evento `comprou` ÷ total de sessões (site e app) | `evento_navegacao` |
| **CAC** | Σ `gasto_midia.valor` ÷ nº de novos clientes no período | `gasto_midia`, `pedido` |
| **ROAS** | Σ `valor_itens` dos pedidos válidos da campanha ÷ gasto da campanha | `pedido.id_campanha`, `gasto_midia` |
| **MER** | Σ `valor_itens` de todos os pedidos válidos ÷ gasto total de mídia | `pedido`, `gasto_midia` |
| Recorrência | Clientes com 2 ou mais pedidos válidos em 12 meses ÷ clientes com ao menos 1 | `pedido` |
| **LTV** | Σ margem por pedido de todos os pedidos válidos do cliente (histórico, não preditivo) | `agg_margem_pedido` |
| LTV/CAC | LTV médio dos clientes adquiridos no período ÷ CAC do período | derivadas |

Limitação **[Proposta]**: CAC considera apenas mídia paga (sem equipe ou ferramentas de marketing).

## 6. Data Mart Logística/Estoque

**Foco:** cumprimento de entregas e disponibilidade de produtos. **Perguntas [Proposta]:** entregamos no prazo? Quais itens estão em ruptura ou parados? Quanto capital está preso em estoque?

**Estrutura:** fatos `fato_entrega`, `fato_movimento_estoque`, `fato_estoque_saldo`; dimensões `dim_transportadora`, `dim_deposito`, `dim_produto`, `dim_tempo`; agregadas `agg_logistica_dia`, `agg_estoque_dia`.

| Indicador | Fórmula | Origem (F03) |
|---|---|---|
| Prazo médio de entrega | Média de (`data_entrega` − `data_envio`) das entregas concluídas | `entrega` |
| Taxa de atraso | Entregas com `data_entrega` > `data_prevista` ÷ entregas concluídas | `entrega` |
| Custo logístico por pedido | Σ `custo_frete` ÷ pedidos entregues | `entrega` |
| **Valor do Estoque** | Σ (`quantidade` de `estoque_saldo` × `custo_unitario`) no fim do período | `estoque_saldo`, `produto` |
| **Giro de Estoque** | CMV do período ÷ valor médio do estoque no período | `item_pedido`, `estoque_saldo` |
| Cobertura (dias) | Saldo atual (unid.) ÷ média diária de saídas de venda dos últimos 30 dias | `estoque_saldo`, `estoque_movimento` |
| Ruptura | Produtos-dia com saldo = 0 ÷ produtos-dia ativos | `estoque_saldo` |
| **Estoque Obsoleto** | Valor do estoque de produtos sem saída de venda há 180 dias | `estoque_movimento`, `estoque_saldo` |
| **Capital Empatado** | Valor do estoque de itens com cobertura acima de 90 dias + Estoque Obsoleto | derivadas |

## 7. Data Mart Financeiro

**Foco:** rentabilidade, custos, caixa, clientes e estoque sob a ótica financeira **[Confirmado: indicadores informados pelo autor]**. **Perguntas [Proposta]:** o negócio é rentável por canal e por pedido? Quanto custa vender? Quanto caixa temos e por quanto tempo financiamos o ciclo?

**Estrutura:** fatos `fato_item_pedido`, `fato_pedido`, `fato_lancamento`, `fato_caixa_diario`, `fato_estoque_saldo`, `fato_gasto_midia`; dimensões `dim_tempo`, `dim_canal`, `dim_produto`, `dim_cliente`; agregadas `agg_financeiro_mes`, `agg_margem_pedido`, `agg_cliente`.

| Grupo | Indicador | Fórmula | Origem (F03) |
|---|---|---|---|
| Receita | Receita Bruta, Receita Líquida, Ticket Médio, Receita por categoria/marca/canal | Reutiliza as definições do Data Mart Vendas | ver seção 4 |
| Rentabilidade | **Lucro Bruto** | Receita Líquida − CMV | derivadas |
| | **Margem Bruta** | Lucro Bruto ÷ Receita Líquida | derivadas |
| | **EBITDA** | Lucro Bruto + frete cobrado − custos logísticos − taxas de gateway − comissões de marketplace − gasto de mídia − despesas operacionais | `pedido`, `entrega`, `pagamento`, `comissao_marketplace`, `gasto_midia`, `lancamento_financeiro` |
| | **Margem EBITDA** | EBITDA ÷ Receita Líquida | derivadas |
| Custos | **CMV** | Σ (quantidade vendida − quantidade devolvida) × `custo_unitario` | `item_pedido`, `devolucao`, `produto` |
| | CAC | Reutiliza Marketing/Clientes | seção 5 |
| | Custos logísticos | Σ `entrega.custo_frete` | `entrega` |
| | Comissões de marketplace | Σ `valor_comissao` | `comissao_marketplace` |
| | **Margem por pedido** | Receita Líquida do pedido + frete cobrado − CMV − custo de frete − taxa de gateway − comissão | várias |
| Caixa | **Fluxo de Caixa Operacional** | Σ recebimentos efetivos − Σ pagamentos efetivos no período (por `data_pagamento`) | `lancamento_financeiro`, `saldo_caixa_diario` |
| | Saldo de Caixa | `saldo_final` do último dia do período | `saldo_caixa_diario` |
| | **PMR** | Média ponderada pelo valor de (`data_pagamento` − `data_emissao`) dos lançamentos `receber` | `lancamento_financeiro` |
| | **PMP** | Idem, para lançamentos `pagar` da categoria `mercadoria` | `lancamento_financeiro` |
| | **Ciclo Financeiro** | PME + PMR − PMP, onde PME = estoque médio a custo ÷ CMV × dias do período | derivadas |
| Clientes | LTV, LTV/CAC | Reutiliza Marketing/Clientes | seção 5 |
| | Receita e rentabilidade por cliente | Σ Receita Líquida e Σ margem por pedido do cliente | `pedido`, `cliente` |
| Estoque | Valor do Estoque, Giro, Cobertura, Capital Empatado, Estoque Obsoleto | Reutiliza Logística/Estoque | seção 6 |
| E-commerce | Taxa de Devolução, Taxa de Cancelamento | Reutiliza Vendas | seção 4 |
| | ROAS, MER | Reutiliza Marketing/Clientes | seção 5 |

Simplificações **[Proposta]**: a taxa de gateway não é estornada em devoluções; o frete cobrado compensa o custo de frete na margem por pedido.

## 8. Exemplo de verificação com as amostras de F03

Período 15–25/03/2025, pedidos válidos 1000001, 1000002 e 1000004 (o 1000003 foi cancelado).

| Indicador | Cálculo | Resultado |
|---|---|---|
| Receita Bruta | 399,90 + 259,80 + 149,90 + 129,90 | **939,50** |
| Descontos | item 1 | **40,00** |
| Devoluções | devolução 8001 | **129,90** |
| Impostos (18%) | (939,50 − 40,00 − 129,90) × 0,18 = 769,60 × 0,18 | **138,53** |
| Receita Líquida | 769,60 − 138,53 | **631,07** |
| CMV | 210,00 + (2 − 1) × 71,00 + 62,00 + 71,00 | **414,00** |
| Lucro Bruto | 631,07 − 414,00 | **217,07** |
| Margem Bruta | 217,07 ÷ 631,07 | **34,4%** |
| Ticket Médio | (619,70 + 149,90 + 129,90) ÷ 3 | **299,83** |
| Taxa de Cancelamento | 1 ÷ 4 pedidos | **25%** |
| Taxa de Devolução | 1 ÷ 5 unidades vendidas | **20%** |
| PMR (lançamento 4001) | 15/03 → 15/04 | **31 dias** |
| PMP (lançamento 4002) | 01/03 → 02/04 | **32 dias** |
| **Margem por pedido 1000001** | Receita líquida do pedido 401,64 + frete cobrado 19,90 − CMV 281,00 − frete pago 24,50 − taxa gateway 18,55 | **97,49** |

Para a margem do pedido 1000001: bruta 659,70 − desconto 40,00 − devolução 129,90 = 489,80; imposto de 18% = 88,16; Receita Líquida do pedido = 401,64.

As amostras são pequenas: razões como ROAS, MER, CAC e Giro não são calculadas aqui por não serem representativas.

## 9. Requisitos de comportamento

- **R1:** os 4 Data Marts têm foco, consumidores, perguntas de negócio, estrutura e indicadores.
- **R2:** cada Data Mart é alimentado pelas camadas Curada e Agregada.
- **R3:** o Data Mart Financeiro contém todos os indicadores informados pelo autor.
- **R4:** métricas compartilhadas têm dono e definição única.
- **R5:** cada indicador tem fórmula e origem rastreável a F03.
- **R6:** os limiares e simplificações estão explícitos (seção 3).

## 10. Erros e casos inválidos

- Data Mart genérico, sem consumidor ou indicador definido.
- Indicador sem fórmula ou sem tabela de origem.
- Mesma métrica com fórmulas diferentes em Data Marts distintos.
- Consumidor de F02 sem Data Mart, ou Data Mart sem consumidor.

## 11. Critérios de aceitação

- [ ] F06-CA01: há 4 Data Marts (Vendas, Marketing/Clientes, Logística/Estoque, Financeiro).
- [ ] F06-CA02: cada Data Mart traz foco, consumidores, indicadores e entidades.
- [ ] F06-CA03: cada Data Mart é alimentado pela camada Agregada/Curada, conforme F05.
- [ ] F06-CA04: o Financeiro contém todos os indicadores informados pelo autor (receita, rentabilidade, custos, caixa, clientes, estoque, e-commerce).
- [ ] F06-CA05: cada indicador compartilhado tem uma única definição, referenciada pelos demais (seção 2.1).
- [ ] F06-CA06: cada indicador tem fórmula e fonte rastreável a F03.
- [ ] F06-CA07: os resultados do exemplo da seção 8 conferem com as amostras de F03.

## 12. Fora do escopo

Painéis, SQL, esquemas físicos, metas numéricas de cada indicador, modelos preditivos de LTV.

## 13. Questões em aberto

Nenhuma. Fórmulas e convenções (seção 3) e limiares aprovados: estoque obsoleto = 180 dias sem venda; cobertura excessiva = 90 dias.
