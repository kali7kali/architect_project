# F03 — Simulação de dados coletados

**Status:** validado pelo autor (imposto por `aliquota_imposto` aceito ao aprovar as fórmulas da F06) · **Onda:** 2 (semana 2) · **Prioridade:** Média · **Objetivos relacionados:** O1, O3, O5 e O6

## 1. Contexto

- **PRD:** [docs/prd/PRD.md](../prd/PRD.md), funcionalidade F03.
- **História:** H03 — Como leitor técnico, quero ver exemplos de dados simulados, para confirmar que a arquitetura sustenta dados reais.
- **Depende de:** [F01](F01-negocio-e-cenario.md) (cenário, canais, categorias) e [F02](F02-atores.md) (produtores P01–P10).
- **É usada por:** F04 (coleta), F05 (camadas), F06 (Data Marts e indicadores), F09 (ciclo de vida), F10 (dados pessoais).
- **Legenda:** **[Confirmado]** vem do autor; **[Proposta]** é suposição a validar.
- Todos os dados são **fictícios**. Nomes, CPFs e e-mails são inventados (`example.com`).

## 2. Premissas de escala

| Premissa | Valor | Status |
|---|---|---|
| Pedidos por mês | **100.000** (≈ 1,2 milhão em 2025) | [Confirmado] |
| Período simulado | jan–dez 2025 | [Confirmado] |
| Formato | tabelas Markdown com poucas linhas (amostras) | [Confirmado] |
| Mix de canais por pedido | site 40%, app 30%, marketplaces 20%, loja física 10% | [Proposta] |
| Itens por pedido (média) | ≈ 2,2 → ≈ 220 mil itens/mês | [Proposta] |
| Devoluções | ≈ 5% dos pedidos → ≈ 5 mil/mês | [Proposta] |
| Eventos de navegação | ordem de 10 milhões/mês | [Proposta] |
| Sazonalidade | picos em Black Friday/novembro, dezembro e volta às aulas; média mensal mantida em 100 mil | [Proposta] |

Ordens de grandeza derivadas servem para justificar a arquitetura (F04/F05/F07); as tabelas abaixo mostram apenas amostras.

## 3. Modelo de dados simulado

Convenção: `snake_case` em português; **PK** = chave primária; **FK→tabela** = chave estrangeira; tipos: inteiro, texto, decimal, data, data_hora.

```mermaid
erDiagram
    cliente ||--o{ pedido : faz
    pedido ||--|{ item_pedido : contem
    produto ||--o{ item_pedido : vendido_em
    fornecedor ||--o{ produto : abastece
    pedido ||--o{ pagamento : paga
    pedido ||--o| entrega : entregue_por
    pedido ||--o| comissao_marketplace : gera
    item_pedido ||--o{ devolucao : devolvido_em
    produto ||--o{ estoque_movimento : movimenta
    produto ||--o{ estoque_saldo : saldo
    cliente ||--o{ evento_navegacao : gera
    produto ||--o{ evento_navegacao : visto
```

As tabelas `gasto_midia`, `lancamento_financeiro` e `saldo_caixa_diario` não têm FK direta obrigatória: relacionam-se por `id_campanha`, `id_referencia` e datas.

## 4. Mapa produtor → tabelas

| Produtor (F02) | Tabelas |
|---|---|
| P01 Cliente | `cliente`, `evento_navegacao` |
| P02 Plataforma de e-commerce | `produto`, `pedido`, `item_pedido`, `devolucao` |
| P03 Marketplaces | `pedido` (canal marketplace), `comissao_marketplace` |
| P04 PDV loja física | `pedido`, `item_pedido` (canal loja_fisica) |
| P05 Gateway de pagamento | `pagamento` |
| P06 Transportadoras | `entrega` |
| P07 ERP de estoque/WMS | `estoque_movimento`, `estoque_saldo`, `produto.custo_unitario` |
| P08 ERP financeiro | `lancamento_financeiro`, `saldo_caixa_diario` |
| P09 Mídia paga e CRM | `gasto_midia`, `pedido.id_campanha` |
| P10 Fornecedores | `fornecedor` |

## 5. Dicionário de dados e amostras

### 5.1 `cliente` — P01 · **dados pessoais (F10)**

| Campo | Tipo | Descrição |
|---|---|---|
| id_cliente (PK) | inteiro | Identificador do cliente |
| nome | texto | Nome completo — pessoal |
| cpf | texto | CPF — pessoal |
| email | texto | E-mail — pessoal |
| cidade, uf | texto | Localização — pessoal |
| data_cadastro | data | Data do cadastro |
| canal_cadastro | texto | site, app, marketplace ou loja_fisica |

| id_cliente | nome | cpf | email | cidade | uf | data_cadastro | canal_cadastro |
|---|---|---|---|---|---|---|---|
| 501 | Marina Alves | 000.000.501-00 | marina.alves501@example.com | São Paulo | SP | 2024-11-20 | app |
| 502 | Rafael Costa | 000.000.502-00 | rafael.costa502@example.com | Belo Horizonte | MG | 2025-03-15 | marketplace |
| 503 | Beatriz Lima | 000.000.503-00 | beatriz.lima503@example.com | Curitiba | PR | 2025-02-02 | site |

### 5.2 `fornecedor` — P10

| Campo | Tipo | Descrição |
|---|---|---|
| id_fornecedor (PK) | inteiro | Identificador |
| razao_social | texto | Nome do fornecedor (fictício) |
| prazo_entrega_dias | inteiro | Prazo médio de abastecimento |

| id_fornecedor | razao_social | prazo_entrega_dias |
|---|---|---|
| 301 | Velox Calçados S.A. | 20 |
| 302 | ForçaMax Nutrição Ltda. | 10 |
| 303 | Torcida Esportes Ltda. | 15 |

### 5.3 `produto` — P02 (catálogo), custo vindo de P07

| Campo | Tipo | Descrição |
|---|---|---|
| id_produto (PK) | inteiro | Identificador |
| sku | texto | Código do item |
| nome | texto | Nome comercial |
| categoria | texto | Calçados, vestuário, equipamentos, acessórios ou suplementos |
| modalidade | texto | Corrida, futebol, fitness/musculação, ciclismo ou natação |
| marca | texto | Marca |
| id_fornecedor (FK→fornecedor) | inteiro | Fornecedor |
| preco_lista | decimal | Preço de tabela (R$) |
| custo_unitario | decimal | Custo da mercadoria (R$), base do CMV |
| aliquota_imposto | decimal | Alíquota simulada para receita líquida (0,18 = 18%) |

| id_produto | sku | nome | categoria | modalidade | marca | id_fornecedor | preco_lista | custo_unitario | aliquota_imposto |
|---|---|---|---|---|---|---|---|---|---|
| 1001 | TEN-COR-001 | Tênis de corrida Velox 2 | Calçados | Corrida | Velox | 301 | 399,90 | 210,00 | 0,18 |
| 2001 | CAM-FUT-010 | Camisa de futebol Torcida 25 | Vestuário | Futebol | Torcida | 303 | 149,90 | 62,00 | 0,18 |
| 3001 | SUP-WHE-900 | Whey Protein 900 g | Suplementos | Fitness/musculação | ForçaMax | 302 | 129,90 | 71,00 | 0,18 |

### 5.4 `pedido` — P02, P03, P04

| Campo | Tipo | Descrição |
|---|---|---|
| id_pedido (PK) | inteiro | Identificador |
| id_cliente (FK→cliente) | inteiro | Cliente |
| canal | texto | site, app, marketplace ou loja_fisica |
| marketplace | texto | Nome do marketplace (nulo nos demais canais) |
| id_campanha | texto | Campanha atribuída (nulo se orgânico) |
| data_hora_pedido | data_hora | Momento do pedido |
| status | texto | criado, pago, enviado, entregue ou cancelado |
| valor_itens | decimal | Soma dos itens após descontos (R$) |
| frete_cobrado | decimal | Frete cobrado do cliente (R$) |
| valor_total | decimal | valor_itens + frete_cobrado (R$) |

| id_pedido | id_cliente | canal | marketplace | id_campanha | data_hora_pedido | status | valor_itens | frete_cobrado | valor_total |
|---|---|---|---|---|---|---|---|---|---|
| 1000001 | 501 | app | — | C-LIQ-MAR | 2025-03-15 10:42 | entregue | 619,70 | 19,90 | 639,60 |
| 1000002 | 502 | marketplace | MarketLivre | — | 2025-03-15 14:05 | entregue | 149,90 | 12,90 | 162,80 |
| 1000003 | 503 | site | — | — | 2025-03-16 09:10 | cancelado | 299,80 | 15,90 | 315,70 |
| 1000004 | 503 | loja_fisica | — | — | 2025-03-16 11:20 | entregue | 129,90 | 0,00 | 129,90 |

### 5.5 `item_pedido` — P02, P03, P04

| Campo | Tipo | Descrição |
|---|---|---|
| id_item (PK) | inteiro | Identificador |
| id_pedido (FK→pedido) | inteiro | Pedido |
| id_produto (FK→produto) | inteiro | Produto |
| quantidade | inteiro | Unidades |
| preco_unitario | decimal | Preço praticado (R$) |
| desconto_item | decimal | Desconto total do item (R$) |

| id_item | id_pedido | id_produto | quantidade | preco_unitario | desconto_item |
|---|---|---|---|---|---|
| 1 | 1000001 | 1001 | 1 | 399,90 | 40,00 |
| 2 | 1000001 | 3001 | 2 | 129,90 | 0,00 |
| 3 | 1000002 | 2001 | 1 | 149,90 | 0,00 |
| 4 | 1000003 | 2001 | 2 | 149,90 | 0,00 |
| 5 | 1000004 | 3001 | 1 | 129,90 | 0,00 |

### 5.6 `pagamento` — P05

| Campo | Tipo | Descrição |
|---|---|---|
| id_pagamento (PK) | inteiro | Identificador |
| id_pedido (FK→pedido) | inteiro | Pedido |
| meio | texto | cartao_credito, cartao_debito, pix ou boleto |
| parcelas | inteiro | Número de parcelas |
| valor | decimal | Valor (R$) |
| taxa_gateway | decimal | Taxa cobrada pelo gateway (R$) |
| status | texto | aprovado, recusado ou estornado |
| data_hora | data_hora | Momento da transação |

| id_pagamento | id_pedido | meio | parcelas | valor | taxa_gateway | status | data_hora |
|---|---|---|---|---|---|---|---|
| 9001 | 1000001 | cartao_credito | 3 | 639,60 | 18,55 | aprovado | 2025-03-15 10:43 |
| 9002 | 1000003 | pix | 1 | 315,70 | 0,00 | estornado | 2025-03-16 09:12 |
| 9003 | 1000004 | cartao_debito | 1 | 129,90 | 1,30 | aprovado | 2025-03-16 11:21 |

Pedidos de marketplace não passam pelo gateway: o repasse vem em `comissao_marketplace`.

### 5.7 `comissao_marketplace` — P03

| Campo | Tipo | Descrição |
|---|---|---|
| id_pedido (PK, FK→pedido) | inteiro | Pedido de marketplace |
| marketplace | texto | Nome |
| percentual | decimal | Percentual de comissão |
| valor_comissao | decimal | Comissão sobre valor_itens (R$) |

| id_pedido | marketplace | percentual | valor_comissao |
|---|---|---|---|
| 1000002 | MarketLivre | 0,16 | 23,98 |

### 5.8 `entrega` — P06

| Campo | Tipo | Descrição |
|---|---|---|
| id_entrega (PK) | inteiro | Identificador |
| id_pedido (FK→pedido) | inteiro | Pedido |
| transportadora | texto | Transportadora (fictícia) |
| custo_frete | decimal | Custo pago à transportadora (R$) |
| data_envio | data | Despacho |
| data_prevista | data | Prazo prometido |
| data_entrega | data | Entrega efetiva (nulo se não entregue) |
| status | texto | em_transito, entregue ou extraviado |

| id_entrega | id_pedido | transportadora | custo_frete | data_envio | data_prevista | data_entrega | status |
|---|---|---|---|---|---|---|---|
| 7001 | 1000001 | TransRápida | 24,50 | 2025-03-16 | 2025-03-21 | 2025-03-20 | entregue |
| 7002 | 1000002 | LogMais | 18,00 | 2025-03-16 | 2025-03-22 | 2025-03-22 | entregue |

Pedido 1000004 (loja física) é retirada: sem registro de entrega.

### 5.9 `devolucao` — P02

| Campo | Tipo | Descrição |
|---|---|---|
| id_devolucao (PK) | inteiro | Identificador |
| id_item (FK→item_pedido) | inteiro | Item devolvido |
| quantidade | inteiro | Unidades devolvidas |
| motivo | texto | Motivo informado |
| data_devolucao | data | Data da solicitação |
| valor_estornado | decimal | Valor devolvido (R$) |

| id_devolucao | id_item | quantidade | motivo | data_devolucao | valor_estornado |
|---|---|---|---|---|---|
| 8001 | 2 | 1 | produto avariado | 2025-03-25 | 129,90 |

### 5.10 `estoque_movimento` — P07

| Campo | Tipo | Descrição |
|---|---|---|
| id_movimento (PK) | inteiro | Identificador |
| id_produto (FK→produto) | inteiro | Produto |
| id_deposito | texto | Depósito (ex.: CD-SP) |
| tipo | texto | entrada_compra, saida_venda, entrada_devolucao ou ajuste |
| quantidade | inteiro | Positiva (entrada) ou negativa (saída) |
| data_hora | data_hora | Momento |

| id_movimento | id_produto | id_deposito | tipo | quantidade | data_hora |
|---|---|---|---|---|---|
| 6001 | 1001 | CD-SP | entrada_compra | 200 | 2025-03-01 08:00 |
| 6002 | 1001 | CD-SP | saida_venda | -1 | 2025-03-16 08:30 |
| 6003 | 3001 | CD-SP | saida_venda | -2 | 2025-03-16 08:30 |

### 5.11 `estoque_saldo` — P07 (foto diária)

| Campo | Tipo | Descrição |
|---|---|---|
| data (PK) | data | Dia da foto |
| id_produto (PK, FK→produto) | inteiro | Produto |
| id_deposito (PK) | texto | Depósito |
| quantidade | inteiro | Saldo ao fim do dia |

| data | id_produto | id_deposito | quantidade |
|---|---|---|---|
| 2025-03-31 | 1001 | CD-SP | 185 |
| 2025-03-31 | 2001 | CD-SP | 40 |
| 2025-03-31 | 3001 | CD-SP | 0 |

O saldo zero do produto 3001 exemplifica uma ruptura.

### 5.12 `evento_navegacao` — P01 · **dados pessoais quando há id_cliente (F10)**

| Campo | Tipo | Descrição |
|---|---|---|
| id_evento (PK) | inteiro | Identificador |
| id_sessao | texto | Sessão de navegação |
| id_cliente (FK→cliente) | inteiro | Cliente logado (nulo se anônimo) |
| canal | texto | site ou app |
| tipo_evento | texto | visualizou_produto, adicionou_carrinho ou comprou |
| id_produto (FK→produto) | inteiro | Produto relacionado |
| id_campanha | texto | Campanha de origem (nulo se orgânico) |
| data_hora | data_hora | Momento |

| id_evento | id_sessao | id_cliente | canal | tipo_evento | id_produto | id_campanha | data_hora |
|---|---|---|---|---|---|---|---|
| 1 | S9001 | 501 | app | visualizou_produto | 1001 | C-LIQ-MAR | 2025-03-15 10:31 |
| 2 | S9001 | 501 | app | adicionou_carrinho | 1001 | C-LIQ-MAR | 2025-03-15 10:35 |
| 3 | S9001 | 501 | app | comprou | 1001 | C-LIQ-MAR | 2025-03-15 10:42 |

### 5.13 `gasto_midia` — P09

| Campo | Tipo | Descrição |
|---|---|---|
| id_gasto (PK) | inteiro | Identificador |
| data | data | Dia |
| plataforma | texto | Busca paga, rede social etc. |
| id_campanha | texto | Campanha |
| valor | decimal | Investimento (R$) |
| impressoes | inteiro | Impressões |
| cliques | inteiro | Cliques |

| id_gasto | data | plataforma | id_campanha | valor | impressoes | cliques |
|---|---|---|---|---|---|---|
| 5001 | 2025-03-15 | Busca paga | C-LIQ-MAR | 12.500,00 | 480000 | 9600 |

### 5.14 `lancamento_financeiro` — P08

| Campo | Tipo | Descrição |
|---|---|---|
| id_lancamento (PK) | inteiro | Identificador |
| tipo | texto | receber ou pagar |
| categoria | texto | venda, mercadoria, frete, midia ou despesa_operacional |
| id_referencia | texto | Pedido, fornecedor, campanha ou descrição ligada |
| valor | decimal | Valor (R$) |
| data_emissao | data | Emissão |
| data_vencimento | data | Vencimento |
| data_pagamento | data | Pagamento/recebimento efetivo (nulo se em aberto) |

| id_lancamento | tipo | categoria | id_referencia | valor | data_emissao | data_vencimento | data_pagamento |
|---|---|---|---|---|---|---|---|
| 4001 | receber | venda | pedido 1000001 | 621,05 | 2025-03-15 | 2025-04-15 | 2025-04-15 |
| 4002 | pagar | mercadoria | fornecedor 301 | 42.000,00 | 2025-03-01 | 2025-03-31 | 2025-04-02 |
| 4003 | pagar | midia | campanha C-LIQ-MAR | 12.500,00 | 2025-03-15 | 2025-03-30 | 2025-03-30 |
| 4004 | pagar | frete | pedido 1000001 | 24,50 | 2025-03-16 | 2025-04-05 | 2025-04-05 |
| 4005 | pagar | despesa_operacional | folha e estrutura (simulado) | 1.250.000,00 | 2025-03-05 | 2025-03-05 | 2025-03-05 |

O valor 621,05 do lançamento 4001 é 639,60 menos a taxa de gateway de 18,55.

### 5.15 `saldo_caixa_diario` — P08

| Campo | Tipo | Descrição |
|---|---|---|
| data (PK) | data | Dia |
| fluxo_operacional | decimal | Fluxo de caixa operacional do dia (R$) |
| saldo_final | decimal | Saldo de caixa ao fim do dia (R$) |

| data | fluxo_operacional | saldo_final |
|---|---|---|
| 2025-03-29 | 310.200,00 | 11.820.450,30 |
| 2025-03-30 | 164.649,80 | 11.985.100,10 |
| 2025-03-31 | 417.230,45 | 12.402.330,55 |

## 6. Rastreabilidade dos indicadores do Data Mart Financeiro (F06)

Cada indicador deve poder ser calculado com as tabelas indicadas; fórmulas finais ficam para a spec F06.

| Indicador | Tabelas de origem |
|---|---|
| Receita Bruta | `item_pedido` (quantidade × preço_unitario) |
| Receita Líquida | `item_pedido`, `produto.aliquota_imposto`, `devolucao`, `pedido.status` |
| Ticket Médio | `pedido` |
| Receita por categoria, marca, canal | `item_pedido`, `produto`, `pedido` |
| Lucro Bruto, Margem Bruta | Receita líquida menos CMV |
| EBITDA, Margem EBITDA | Lucro bruto menos despesas em `lancamento_financeiro` (frete, mídia, despesa_operacional) e `comissao_marketplace` |
| CMV | `item_pedido` × `produto.custo_unitario` |
| CAC | `gasto_midia` e `cliente.data_cadastro` (novos clientes) |
| Custos logísticos | `entrega.custo_frete` |
| Comissões de marketplace | `comissao_marketplace` |
| Margem por pedido | `pedido`, `item_pedido`, `produto`, `pagamento`, `entrega`, `comissao_marketplace` |
| Fluxo de Caixa Operacional, Saldo de Caixa | `saldo_caixa_diario`, `lancamento_financeiro` |
| PMR, PMP | datas de `lancamento_financeiro` (receber/pagar) |
| Ciclo Financeiro | PMR e PMP, mais prazo médio de estoque (`estoque_saldo`, `estoque_movimento`) |
| LTV, LTV/CAC, receita e rentabilidade por cliente | `pedido`, `cliente`, `gasto_midia` |
| Valor do Estoque, Capital Empatado | `estoque_saldo` × `produto.custo_unitario` |
| Giro, Cobertura, Estoque Obsoleto | `estoque_saldo`, `estoque_movimento` (saídas, última movimentação) |
| Taxa de Devolução | `devolucao`, `item_pedido` |
| Taxa de Cancelamento | `pedido.status` |
| ROAS | `pedido.id_campanha`, `gasto_midia` |
| MER | receita total (`pedido`) e gasto total em `gasto_midia` |

Indicadores dos demais Data Marts: conversão (`evento_navegacao`), recorrência (`pedido`, `cliente`), prazo de entrega (`entrega`) e ruptura (`estoque_saldo`).

## 7. Exemplo rastreável: o pedido 1000001

Será usado em F09 (ciclo de vida). Verificações aritméticas:

- Itens: (399,90 − 40,00) + 2 × 129,90 = 359,90 + 259,80 = **619,70**.
- Total: 619,70 + 19,90 de frete = **639,60**.
- Taxa do gateway: 18,55 (≈ 2,9% de 639,60). Valor a receber: 639,60 − 18,55 = **621,05** (lançamento 4001).
- CMV: 210,00 + 2 × 71,00 = 352,00.
- Frete pago à transportadora: 24,50 (lançamento 4004).
- Devolução 8001: 1 unidade do item 2, estorno de 129,90.

## 8. Requisitos de comportamento

- **R1:** existem dados simulados de vendas (`pedido`, `item_pedido`) e produtos (`produto`).
- **R2:** toda tabela tem dicionário (campo, tipo, descrição) e chaves de relacionamento.
- **R3:** toda tabela se liga a um produtor de F02 (seção 4).
- **R4:** a escala declarada reflete 100 mil pedidos/mês e o período jan–dez 2025.
- **R5:** cada indicador do Data Mart Financeiro é rastreável a tabelas (seção 6).
- **R6:** campos com dados pessoais estão sinalizados para F10 (`cliente`, `evento_navegacao`).
- **R7:** amostras são consistentes entre tabelas (chaves existentes, valores que fecham).

## 9. Erros e casos inválidos

- Tabela sem chave ou com campo sem descrição no dicionário.
- Produtor de F02 sem tabela correspondente, ou tabela sem produtor.
- Chave estrangeira apontando para registro inexistente nas amostras.
- Total de pedido que não bate com itens e frete.
- Indicador do Financeiro sem tabela de origem.

## 10. Critérios de aceitação

- [ ] F03-CA01: existem dados simulados de vendas e produtos (R1).
- [ ] F03-CA02: cada conjunto tem dicionário de dados e chaves de relacionamento (R2).
- [ ] F03-CA03: todo conjunto simulado se liga a um produtor de F02 (R3).
- [ ] F03-CA04: a escala de 100 mil pedidos/mês e o período jan–dez 2025 estão declarados (R4).
- [ ] F03-CA05: cada indicador listado em F06 para o Data Mart Financeiro aponta para tabelas de origem (R5).
- [ ] F03-CA06: `cliente` e `evento_navegacao` estão sinalizados como dados pessoais (R6).
- [ ] F03-CA07: as chaves das amostras são consistentes e os cálculos do pedido 1000001 fecham (R7).

## 11. Fora do escopo

Geração real de milhões de linhas, arquivos CSV/JSON, scripts e SQL; dados reais ou de pessoas reais.

## 12. Questões em aberto

Validados pelo autor: as 15 tabelas, a taxonomia categoria + modalidade, o mix de canais (40/30/20/10) e a devolução de 5%.

Imposto simplificado como `aliquota_imposto` por produto: aceito, por ter sido aprovado nas fórmulas da F06. Nenhuma questão em aberto.
