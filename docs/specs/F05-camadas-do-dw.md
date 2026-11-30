# F05 — Camadas do DW: Raw, Curada e Agregada

**Status:** validado pelo autor · **Onda:** 3 (semana 3) · **Prioridade:** Média · **Objetivo relacionado:** O4

## 1. Contexto

- **PRD:** [docs/prd/PRD.md](../prd/PRD.md), funcionalidade F05.
- **História:** H05 — Como engenheiro de dados, quero as camadas Raw, Curada e Agregada justificadas, para implementar o DW de forma coerente.
- **Depende de:** [F04](F04-camadas-de-arquitetura.md) (armazenamento) e [F03](F03-dados-simulados.md) (tabelas).
- **É usada por:** F06, F07, F08, F09, F10.
- **Objetivo:** O4 — Camadas do DW coerentes e justificadas.
- **Legenda:** **[Confirmado]** vem do autor; **[Proposta]** é suposição a validar.

## 2. Por que três camadas [Proposta]

| Necessidade | Como as camadas atendem |
|---|---|
| Rastreabilidade e reprocessamento | Raw guarda o original; qualquer regra pode ser refeita sem nova coleta |
| Qualidade e confiança | Curada concentra limpeza, padronização e integração entre canais |
| Desempenho e consistência de métricas | Agregada pré-calcula indicadores com definição única |
| Governança e LGPD | Dados pessoais ficam restritos ao Raw; camadas seguintes expõem dados protegidos (F10) |
| Custo | Consultas frequentes leem a Agregada, bem menor que Raw e Curada |

## 3. Visão das camadas

| | Raw | Curada | Agregada |
|---|---|---|---|
| **Objetivo** | Preservar o dado como chegou | Dado confiável e modelado | Métricas prontas para decisão |
| **Conteúdo** | Cópia fiel das 15 tabelas de F03, com metadados de carga | Tabelas fato e dimensão limpas e integradas | Tabelas resumidas por período e dimensões de análise |
| **Estrutura** | Igual à origem; acrescenta produtor, data/hora e lote da carga | Modelo dimensional (estrela) | Sumarizações de granularidade maior |
| **Alteração** | Imutável; só acrescenta | Transformações documentadas e repetíveis | Recalculada a partir da Curada |
| **Dados pessoais** | Presentes; acesso muito restrito | Mascarados/pseudonimizados | Sem dado pessoal identificável |
| **Consumidores** | Engenharia de dados e governança (C07); auditoria | Analistas, A01 (cientista de dados), Data Marts | C01–C06 via Data Marts; painéis |
| **Granularidade** | A da origem (ex.: evento, item) | Item, pedido, evento, dia | Dia, semana, mês por categoria, canal, campanha etc. |

**Estratégia de modelagem [Proposta]:** dimensional (estrela) na camada Curada, por facilitar análise por categoria, canal, período e cliente. Alternativa descartada por ora: modelo normalizado (3FN) como camada final, por ser pior para consultas analíticas.

## 4. Raw

- Guarda os dados de F03 exatamente como chegam dos produtores P01–P10.
- Acrescenta metadados: produtor, data/hora da coleta, lote, versão do layout.
- É **append-only**: correções chegam como novos registros, nunca sobrescrevem.
- Retenção: definida por tipo de dado em F10, seção 7 (valores ilustrativos aprovados).
- Acesso: restrito, por conter dados pessoais (`cliente`, `evento_navegacao`).

## 5. Curada

**Regras de transformação [Proposta]:** padronizar tipos e códigos (ex.: `canal`), deduplicar, tratar nulos, conferir integridade entre tabelas, mascarar dados pessoais, versionar mudanças de atributos.

### 5.1 Dimensões

| Dimensão | Origem | Observação |
|---|---|---|
| `dim_tempo` | calendário | Dia, semana, mês, trimestre, ano, feriados, sazonalidade (Black Friday, volta às aulas) |
| `dim_cliente` | `cliente` | Pseudonimizada; histórico de mudanças de cidade/UF |
| `dim_produto` | `produto`, `fornecedor` | Categoria, modalidade, marca; **histórico de preço e custo** para CMV correto |
| `dim_canal` | `pedido` | Site, app, marketplace (com nome) e loja física |
| `dim_campanha` | `gasto_midia`, `pedido` | Plataforma e campanha |
| `dim_transportadora` | `entrega` | Transportadora |
| `dim_deposito` | `estoque_*` | Depósito |

### 5.2 Fatos

| Fato | Granularidade | Origem | Medidas principais |
|---|---|---|---|
| `fato_item_pedido` | Item de pedido | `item_pedido`, `pedido`, `produto` | Quantidade, receita bruta, desconto, CMV, imposto |
| `fato_pedido` | Pedido | `pedido`, `pagamento`, `entrega`, `comissao_marketplace` | Valor total, frete cobrado, taxa de gateway, comissão, custo de frete, status |
| `fato_devolucao` | Devolução | `devolucao` | Quantidade e valor estornado |
| `fato_entrega` | Entrega | `entrega` | Prazo prometido x realizado, custo de frete |
| `fato_movimento_estoque` | Movimento | `estoque_movimento` | Entradas e saídas |
| `fato_estoque_saldo` | Produto × depósito × dia | `estoque_saldo` | Saldo, valor a custo |
| `fato_navegacao` | Evento | `evento_navegacao` | Contagem de visualizações, carrinhos e compras |
| `fato_gasto_midia` | Campanha × dia | `gasto_midia` | Investimento, impressões, cliques |
| `fato_lancamento` | Lançamento | `lancamento_financeiro` | Valor, vencimento, pagamento |
| `fato_caixa_diario` | Dia | `saldo_caixa_diario` | Fluxo operacional, saldo |

## 6. Agregada

Cada tabela agregada serve a um Data Mart (F06) e usa **definições únicas de métricas** (Receita, Ticket Médio, CAC, Valor e Giro de Estoque), documentadas em um catálogo de métricas **[Proposta]**.

| Agregada | Granularidade | Data Mart | Exemplos de métricas |
|---|---|---|---|
| `agg_vendas_dia` | Dia × categoria × modalidade × marca × canal | Vendas | Receita bruta e líquida, ticket médio, quantidade |
| `agg_marketing_dia` | Dia × campanha × canal | Marketing/Clientes | Conversão, CAC, ROAS, MER |
| `agg_cliente` | Cliente (mês) | Marketing/Clientes e Financeiro | Recorrência, LTV, LTV/CAC, receita e rentabilidade por cliente |
| `agg_logistica_dia` | Dia × transportadora | Logística/Estoque | Prazo médio, atraso, custo logístico, devolução |
| `agg_estoque_dia` | Dia × produto × depósito | Logística/Estoque e Financeiro | Giro, cobertura, ruptura, valor do estoque, obsoleto |
| `agg_margem_pedido` | Pedido | Vendas e Financeiro | Margem por pedido |
| `agg_financeiro_mes` | Mês × canal | Financeiro | Lucro bruto, margens, EBITDA, fluxo de caixa, PMR, PMP, ciclo financeiro |

As fórmulas finais de cada indicador ficam na spec F06.

**Dado pessoal na Agregada:** "sem dado pessoal identificável" significa sem identificadores diretos (nome, CPF, e-mail). `agg_cliente` usa apenas a chave pseudonimizada de `dim_cliente`; como pseudonimização ainda é tratamento de dado pessoal (LGPD), o acesso a essa tabela segue as regras da F10.

## 7. Fluxo entre camadas

Raw → (validação, padronização, integração, mascaramento) → Curada → (agregação) → Agregada → Data Marts. Data Marts também podem ler a Curada para análises mais detalhadas **[Proposta]**.

## 8. Requisitos de comportamento

- **R1:** Raw, Curada e Agregada estão definidas e justificadas.
- **R2:** cada camada informa conteúdo, regras, acesso e consumidores.
- **R3:** a estratégia de modelagem está declarada e justificada.
- **R4:** toda tabela de F03 tem destino na Curada; toda agregada tem Data Mart de destino.
- **R5:** dados pessoais estão restritos ao Raw e protegidos nas demais camadas.

## 9. Erros e casos inválidos

- Camada sem justificativa.
- Tabela de F03 sem destino na Curada.
- Agregada sem Data Mart consumidor ou sem origem na Curada.
- Dado pessoal identificável na Agregada.

## 10. Critérios de aceitação

- [ ] F05-CA01: Raw, Curada e Agregada estão definidas com justificativa (seções 2–3).
- [ ] F05-CA02: cada camada indica seu conteúdo e seus consumidores (seção 3).
- [ ] F05-CA03: a modelagem dimensional está declarada, com dimensões e fatos listados (seção 5).
- [ ] F05-CA04: toda tabela de F03 tem destino na Curada e toda agregada tem Data Mart (seções 5–6).
- [ ] F05-CA05: dados pessoais ficam restritos ao Raw e mascarados nas demais camadas (R5).

## 11. Fora do escopo

Esquemas físicos (DDL), particionamento, tecnologia de armazenamento, scripts de transformação.

## 12. Questões em aberto

Nenhuma. Modelagem dimensional na Curada, versionamento de produto e cliente e retenção por camada (F10, seção 7) aprovados.
