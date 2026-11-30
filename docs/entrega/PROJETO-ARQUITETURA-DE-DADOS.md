# Projeto de Arquitetura de Dados — Atacadão dos Esportes

**Domínio:** e-commerce de artigos esportivos · **Natureza:** arquitetura de dados conceitual, sem fornecedor ou tecnologia específica · **Cenário:** fictício; todos os dados, nomes e valores são simulados.

> Este documento consolida o projeto. A fonte detalhada de cada tema está nas specs em [docs/specs/](../specs/) (referenciadas como F01 a F10) e no [PRD](../prd/PRD.md).

## Sumário

1. Resumo executivo
2. Contexto de negócio e problema
3. Direcionadores da arquitetura
4. Atores: produtores e consumidores de dados
5. Visão geral da arquitetura (diagrama e legenda)
6. Camadas de Coleta, Processamento e Armazenamento
7. Data Warehouse: camadas Raw, Curada e Agregada
8. Data Marts
9. Ciclo de vida do dado
10. Por que Data Warehouse e não apenas banco relacional
11. Governança, segurança e LGPD
12. Decisões arquiteturais
13. Dados simulados
14. Riscos, limitações e evolução
15. Mapa de temas e documentos de apoio

---

## 1. Resumo executivo

O Atacadão dos Esportes é um e-commerce de grande porte (cenário fictício) que vende artigos dos esportes mais comuns para todos os públicos, em quatro canais: site, app, marketplaces e loja física. O volume simulado é de **100 mil pedidos por mês**, no período de **janeiro a dezembro de 2025**.

Os dados nascem em dez sistemas distintos (plataforma, marketplaces, PDV, gateway de pagamento, transportadoras, ERP de estoque, ERP financeiro, mídia paga e CRM, fornecedores e clientes). Hoje isso impede uma visão única de receita, margem, estoque e cliente.

A arquitetura proposta:

- **coleta** os dados por streaming/CDC, micro-batch ou batch, conforme a necessidade de cada fonte;
- **processa** com validação, padronização, integração, mascaramento de dados pessoais, conciliação e agregação;
- **armazena** em um **Data Warehouse com três camadas** (Raw, Curada e Agregada);
- serve cada área por **quatro Data Marts** (Vendas, Marketing/Clientes, Logística/Estoque e Financeiro);
- aplica **governança e LGPD** (nível básico) em todas as camadas.

## 2. Contexto de negócio e problema

### 2.1 O negócio

| Item | Descrição |
|---|---|
| Empresa | Atacadão dos Esportes (fictícia), grande porte |
| Público | Todos os públicos |
| Categorias | Calçados, vestuário, equipamentos, acessórios, suplementos |
| Modalidades | Fitness/musculação, ciclismo, futebol, corrida, natação |
| Canais | Site, app, marketplaces, loja física/omnichannel |

### 2.2 Fluxo comercial

1. O cliente navega, compra e paga pelo canal escolhido.
2. O pagamento é processado por um gateway e a venda gera um pedido.
3. O estoque é reservado e baixado; o pedido é separado e entregue por transportadora (ou retirado em loja).
4. Devoluções, trocas e cancelamentos podem ocorrer depois.
5. O financeiro registra recebimentos, custos (mercadoria, frete, comissões) e pagamentos.
6. O marketing investe em mídia paga e CRM para atrair e reter clientes.

### 2.3 Problema de dados

| ID | Dor | Consequência |
|---|---|---|
| D01 | Vendas separadas por canal | Sem visão única de receita, ticket médio e vendas por categoria/canal |
| D02 | Custos e receitas em sistemas diferentes | Margem por pedido, Lucro Bruto e EBITDA calculados à mão e com atraso |
| D03 | Estoque e vendas sem cruzamento com a demanda sazonal (Copa, volta às aulas, verão) | Ruptura de itens de alta procura e capital preso em estoque obsoleto |
| D04 | Cliente fragmentado entre canais | CAC, LTV e recorrência pouco confiáveis |
| D05 | Consultas analíticas pesadas no banco da operação | Lentidão na loja e relatórios inconsistentes |
| D06 | Dados pessoais sem regras claras de uso e acesso | Risco de não conformidade com a LGPD |

### 2.4 Decisões de negócio que a arquitetura deve apoiar

Vendas e receita por canal/categoria; rentabilidade e custos; estoque e reposição; aquisição, retenção e valor do cliente; caixa e ciclo financeiro. Cada decisão corresponde a um Data Mart (seção 8).

## 3. Direcionadores da arquitetura

Os direcionadores abaixo orientam as decisões da seção 12. Metas numéricas (latência, disponibilidade, custo) não foram fixadas por se tratar de arquitetura conceitual: **a definir** em uma eventual fase de implementação.

| Direcionador | Origem | Como a arquitetura responde |
|---|---|---|
| Escala: 100 mil pedidos/mês (≈ 1,2 milhão/ano, ≈ 2,6 milhões de itens/ano, ≈ 10 milhões de eventos de navegação/mês) | Premissa do cenário | Armazenamento em camadas e agregação prévia para consultas frequentes |
| Integração de 10 fontes heterogêneas | D01, D02, D04 | Camada de coleta por padrões e modelo dimensional único na Curada |
| Visibilidade rápida de vendas e estoque, sobretudo em picos (Black Friday, volta às aulas) | D03 | Streaming/CDC para pedidos, pagamentos, eventos e estoque |
| Uma única definição de cada indicador | D01, D02 | Catálogo de métricas com dono e fórmula únicos na camada Agregada |
| Histórico confiável | D02, D03 | Raw imutável e dimensões versionadas (produto, cliente) |
| Isolamento da operação | D05 | DW separado dos sistemas transacionais |
| Proteção de dados pessoais | D06 | Mascaramento, acesso por perfil, retenção e auditoria |
| Independência de fornecedor | Escopo | Padrões e componentes descritos de forma conceitual |

**Princípios:** preservar o dado original; transformar sempre de forma documentada e repetível; definir cada métrica uma vez; menor privilégio de acesso; mesma regra de negócio para fluxo contínuo e lote.

## 4. Atores: produtores e consumidores de dados

### 4.1 Produtores

| ID | Ator | Função | Dados que produz |
|---|---|---|---|
| P01 | Cliente (site/app/loja) | Navega, cadastra-se, compra e devolve | Cadastro, endereços, eventos de navegação |
| P02 | Plataforma de e-commerce | Opera loja online, carrinho e checkout | Pedidos, itens, catálogo, preços, devoluções |
| P03 | Marketplaces | Vendem em canais de terceiros | Pedidos, comissões, tarifas |
| P04 | PDV da loja física | Registra vendas presenciais | Vendas em loja, itens, formas de pagamento |
| P05 | Gateway de pagamento | Processa pagamentos e estornos | Transações, status, taxas |
| P06 | Transportadoras/logística | Entregam pedidos | Fretes, rastreio, prazos, status |
| P07 | ERP de estoque/WMS | Controla armazenagem | Saldo, movimentações, custo do produto |
| P08 | ERP financeiro/contabilidade | Registra custos, contas e caixa | Contas a pagar/receber, fluxo e saldo de caixa |
| P09 | Mídia paga e CRM | Executam campanhas e comunicação | Gasto de mídia, cliques, campanhas |
| P10 | Fornecedores | Abastecem produtos | Prazos e dados de abastecimento |

### 4.2 Consumidores

| ID | Ator | Função | Data Mart principal |
|---|---|---|---|
| C01 | Comercial/analista de vendas | Acompanha vendas, preço e sortimento | Vendas |
| C02 | Marketing | Planeja campanhas e retenção | Marketing/Clientes |
| C03 | Logística | Gerencia entregas e transportadoras | Logística/Estoque |
| C04 | Compras/Estoque | Faz reposição e controla ruptura | Logística/Estoque |
| C05 | Financeiro/controladoria | Controla rentabilidade e caixa | Financeiro |
| C06 | Diretoria/executivos | Decide estratégia | Todos |
| C07 | Engenharia de dados e governança/DPO | Mantém dados, qualidade, acessos e LGPD | Todos (metadados) |

### 4.3 Ator que produz e consome

| ID | Ator | Consome | Produz |
|---|---|---|---|
| A01 | Cientista de dados | Dados curados e agregados | Previsões de demanda e escores de cliente, devolvidos ao DW |

## 5. Visão geral da arquitetura

### 5.1 Diagrama

Versões em imagem (em [docs/diagramas/](../diagramas/)): [arquitetura.png](../diagramas/arquitetura.png) e [arquitetura.svg](../diagramas/arquitetura.svg) (vetorial). Também: [ciclo-de-vida.png](../diagramas/ciclo-de-vida.png), [consumidor-data-mart.png](../diagramas/consumidor-data-mart.png) e [modelo-dados-simulado.png](../diagramas/modelo-dados-simulado.png). O código-fonte Mermaid está nos arquivos `.mmd` da mesma pasta.

![Arquitetura de dados do Atacadão dos Esportes](../diagramas/arquitetura.png)

```mermaid
flowchart LR
    subgraph PROD["PRODUTORES DE DADOS (F02)"]
        direction TB
        P01["P01 Cliente"]
        P02["P02 Plataforma e-commerce"]
        P03["P03 Marketplaces"]
        P04["P04 PDV loja fisica"]
        P05["P05 Gateway de pagamento"]
        P06["P06 Transportadoras"]
        P07["P07 ERP estoque/WMS"]
        P08["P08 ERP financeiro"]
        P09["P09 Midia paga e CRM"]
        P10["P10 Fornecedores"]
    end

    subgraph COL["1. COLETA (F04)"]
        direction TB
        CS["Streaming / CDC"]
        CM["Micro-batch intradiario"]
        CB["Batch diario / sob demanda"]
    end

    subgraph PROC["2. PROCESSAMENTO (F04)"]
        direction TB
        V["Validacao e deduplicacao"]
        T["Padronizacao e integracao"]
        MK["Mascaramento / pseudonimizacao"]
        CC["Conciliacao"]
        AG["Calculo de agregados"]
    end

    subgraph ARM["3. ARMAZENAMENTO - DATA WAREHOUSE (F05)"]
        direction TB
        RAW[("RAW<br/>dado original, imutavel")]
        CUR[("CURADA<br/>modelo dimensional")]
        AGR[("AGREGADA<br/>metricas prontas")]
    end

    subgraph DM["DATA MARTS (F06)"]
        direction TB
        DMV["Vendas"]
        DMM["Marketing/Clientes"]
        DML["Logistica/Estoque"]
        DMF["Financeiro"]
    end

    subgraph CONS["CONSUMIDORES (F02)"]
        direction TB
        C01["C01 Comercial"]
        C02["C02 Marketing"]
        C03["C03 Logistica"]
        C04["C04 Compras/Estoque"]
        C05["C05 Financeiro"]
        C06["C06 Diretoria"]
        A01["A01 Cientista de dados"]
    end

    GOV["GOVERNANCA E LGPD (F10)<br/>catalogo, linhagem, qualidade, acesso, retencao<br/>C07 Engenharia de dados e DPO"]

    P01 & P02 & P05 & P07 ==> CS
    P03 & P04 & P06 ==> CM
    P08 & P09 & P10 ==> CB
    P02 & P07 -.->|"catalogo e saldo diario"| CB

    CS & CM & CB ==> RAW
    RAW --> V --> T --> MK --> CUR
    T --> CC
    CC --> CUR
    CUR --> AG --> AGR
    CUR --> DM
    AGR --> DM

    DMV --> C01
    DMM --> C02
    DML --> C03 & C04
    DMF --> C05
    DM --> C06
    CUR -->|"leitura mascarada"| A01
    AGR --> A01
    A01 -.->|"previsoes e escores"| AGR

    GOV -.- PROC
    GOV -.- ARM
    GOV -.- DM

    classDef prod fill:#e3f2fd,stroke:#1565c0,color:#000
    classDef col fill:#fff3e0,stroke:#ef6c00,color:#000
    classDef proc fill:#f3e5f5,stroke:#6a1b9a,color:#000
    classDef raw fill:#efebe9,stroke:#4e342e,color:#000
    classDef cur fill:#e8f5e9,stroke:#2e7d32,color:#000
    classDef agr fill:#fffde7,stroke:#f9a825,color:#000
    classDef dm fill:#e0f7fa,stroke:#00838f,color:#000
    classDef cons fill:#fce4ec,stroke:#c2185b,color:#000
    classDef gov fill:#eceff1,stroke:#455a64,stroke-dasharray:4 3,color:#000
    class P01,P02,P03,P04,P05,P06,P07,P08,P09,P10 prod
    class CS,CM,CB col
    class V,T,MK,CC,AG proc
    class RAW raw
    class CUR cur
    class AGR agr
    class DMV,DMM,DML,DMF dm
    class C01,C02,C03,C04,C05,C06,A01 cons
    class GOV gov
```

### 5.2 Legenda

| Símbolo / cor | Significado |
|---|---|
| Azul | Produtores de dados (P01–P10) |
| Laranja | Camada 1: Coleta |
| Roxo | Camada 2: Processamento |
| Marrom, verde, amarelo (cilindros) | Camadas do DW: Raw, Curada, Agregada |
| Ciano | Data Marts |
| Rosa | Consumidores (C01–C06 e A01) |
| Cinza tracejado | Governança e LGPD (F10), sob responsabilidade de C07 |
| Seta grossa `==>` | Fluxo de coleta (origem até a Raw) |
| Seta fina `-->` | Fluxo interno de dados |
| Seta tracejada com seta `-.->` | Fluxo complementar ou de retorno |
| Linha tracejada sem seta `-.-` | Controle de governança (não é fluxo de dado) |

### 5.3 Leitura rápida: consumidor e Data Mart

```mermaid
flowchart LR
    C01["C01 Comercial"] --> DMV["DM Vendas"]
    C02["C02 Marketing"] --> DMM["DM Marketing/Clientes"]
    C03["C03 Logistica"] --> DML["DM Logistica/Estoque"]
    C04["C04 Compras/Estoque"] --> DML
    C05["C05 Financeiro"] --> DMF["DM Financeiro"]
    C06["C06 Diretoria"] --> DMV & DMM & DML & DMF
```

## 6. Camadas de Coleta, Processamento e Armazenamento

### 6.1 Coleta

Traz o dado da origem sem transformá-lo, registrando produtor, data/hora e lote. Falha de coleta não perde dado: a carga é reprocessável a partir da origem.

| Padrão | Quando usar | Fontes (tabelas) |
|---|---|---|
| **Streaming / CDC** | Dado que exige visibilidade rápida ou tem alto volume | P01 (`evento_navegacao`, `cliente`), P02 (`pedido`, `item_pedido`, `devolucao`), P05 (`pagamento`, eventos de status com conciliação diária), P07 (`estoque_movimento`) |
| **Micro-batch intradiário** | APIs e arquivos que mudam várias vezes ao dia | P03 (`pedido`, `comissao_marketplace`), P04 (`pedido`, `item_pedido`), P06 (`entrega`) |
| **Batch diário / sob demanda** | Fotos diárias, fechamentos e fontes de baixa mudança | P02 (`produto`), P07 (`estoque_saldo`), P08 (`lancamento_financeiro`, `saldo_caixa_diario`), P09 (`gasto_midia`), P10 (`fornecedor`, sob demanda) |

Frequências exatas em minutos ou horas não são definidas (arquitetura conceitual).

### 6.2 Processamento

| Etapa | O que faz |
|---|---|
| Validação e qualidade | Confere formato, obrigatoriedade, domínios e integridade; separa registros rejeitados |
| Deduplicação | Remove eventos repetidos (ex.: pedido reenviado) |
| Padronização | Unifica tipos, datas, moeda e códigos entre canais |
| Integração | Cruza pedido, pagamento, entrega e custo; liga o cliente entre canais |
| Mascaramento/pseudonimização | Protege dados pessoais antes das camadas de consumo |
| Conciliação | Compara pagamentos e lançamentos financeiros com pedidos |
| Cálculo de agregados | Gera métricas com definição única |
| Orquestração e monitoramento | Agenda cargas, controla dependências e alerta falhas |

Fluxo contínuo e lote seguem as mesmas regras de negócio, para que um indicador tenha o mesmo valor nos dois caminhos.

### 6.3 Armazenamento e consumo

Armazenamento: DW (Raw, Curada, Agregada), Data Marts e catálogo/metadados. Consumo: painéis e relatórios (C01–C06), consultas livres e acesso do cientista de dados (A01) às camadas Curada e Agregada, com retorno de previsões ao DW.

## 7. Data Warehouse: camadas Raw, Curada e Agregada

### 7.1 Por que três camadas

| Necessidade | Como as camadas atendem |
|---|---|
| Rastreabilidade e reprocessamento | A Raw guarda o original; qualquer regra pode ser refeita sem nova coleta |
| Qualidade e confiança | A Curada concentra limpeza, padronização e integração entre canais |
| Desempenho e consistência | A Agregada pré-calcula indicadores com definição única |
| Governança e LGPD | Dados pessoais identificáveis ficam restritos à Raw |
| Custo | Consultas frequentes leem a Agregada, bem menor que Raw e Curada |

### 7.2 Comparação

| | Raw | Curada | Agregada |
|---|---|---|---|
| Objetivo | Preservar o dado como chegou | Dado confiável e modelado | Métricas prontas para decisão |
| Conteúdo | Cópia fiel das 15 tabelas, com metadados de carga | Fatos e dimensões limpos e integrados | Tabelas resumidas por período e dimensões |
| Estrutura | Igual à origem + produtor, data/hora e lote | Modelo dimensional (estrela) | Sumarizações de granularidade maior |
| Alteração | Imutável (só acrescenta) | Transformações documentadas e repetíveis | Recalculada a partir da Curada |
| Dados pessoais | Presentes; acesso muito restrito | Mascarados/pseudonimizados | Sem identificadores diretos |
| Consumidores | C07; auditoria | Analistas, A01, Data Marts | C01–C06 via Data Marts |

### 7.3 Modelo dimensional da Curada

- **Dimensões:** `dim_tempo`, `dim_cliente` (pseudonimizada, com histórico), `dim_produto` (com histórico de preço e custo, para CMV correto), `dim_canal`, `dim_campanha`, `dim_transportadora`, `dim_deposito`.
- **Fatos:** `fato_item_pedido`, `fato_pedido`, `fato_devolucao`, `fato_entrega`, `fato_movimento_estoque`, `fato_estoque_saldo`, `fato_navegacao`, `fato_gasto_midia`, `fato_lancamento`, `fato_caixa_diario`.

### 7.4 Tabelas agregadas

| Agregada | Granularidade | Data Mart |
|---|---|---|
| `agg_vendas_dia` | Dia × categoria × modalidade × marca × canal | Vendas |
| `agg_marketing_dia` | Dia × campanha × canal | Marketing/Clientes |
| `agg_cliente` | Cliente (mês), por chave pseudonimizada | Marketing/Clientes e Financeiro |
| `agg_logistica_dia` | Dia × transportadora | Logística/Estoque |
| `agg_estoque_dia` | Dia × produto × depósito | Logística/Estoque e Financeiro |
| `agg_margem_pedido` | Pedido | Vendas e Financeiro |
| `agg_financeiro_mes` | Mês × canal | Financeiro |

## 8. Data Marts

Quatro Data Marts, alimentados pelas camadas Curada e Agregada. Métricas compartilhadas têm um dono e uma fórmula única.

| Data Mart | Foco | Consumidores | Perguntas de negócio |
|---|---|---|---|
| **Vendas** | O que, onde e quanto vendemos | C01, C06 | Quais categorias e canais mais vendem? Como a sazonalidade muda o mix? |
| **Marketing/Clientes** | Aquisição, conversão e valor do cliente | C02, C06, A01 | Quanto custa conquistar um cliente? Quais campanhas retornam mais? |
| **Logística/Estoque** | Entrega, disponibilidade e capital em estoque | C03, C04, C06 | Entregamos no prazo? Quais itens estão em ruptura ou parados? |
| **Financeiro** | Rentabilidade, custos, caixa e saúde financeira | C05, C06 | O negócio é rentável por canal e por pedido? Quanto caixa temos? |

### 8.1 Indicadores principais

| Data Mart | Indicadores |
|---|---|
| Vendas | Receita Bruta e Líquida, Ticket Médio, receita por categoria/marca/canal, Taxa de Devolução, Taxa de Cancelamento |
| Marketing/Clientes | Conversão, CAC, ROAS, MER, Recorrência, LTV, LTV/CAC |
| Logística/Estoque | Prazo médio de entrega, taxa de atraso, custo logístico por pedido, Valor do Estoque, Giro, Cobertura, Ruptura, Estoque Obsoleto, Capital Empatado |
| Financeiro | Lucro Bruto, Margem Bruta, EBITDA, Margem EBITDA, CMV, CAC, custos logísticos, comissões de marketplace, margem por pedido, Fluxo de Caixa Operacional, Saldo de Caixa, PMR, PMP, Ciclo Financeiro, LTV, LTV/CAC, receita e rentabilidade por cliente, indicadores de estoque e de e-commerce (devolução, cancelamento, ROAS, MER) |

Fórmulas completas e origem por tabela estão na [F06](../specs/F06-data-marts.md).

### 8.2 Exemplo de cálculo (amostras da seção 13)

Pedidos válidos 1000001, 1000002 e 1000004 (o 1000003 foi cancelado):

| Indicador | Resultado |
|---|---|
| Receita Bruta | R$ 939,50 |
| Receita Líquida (após descontos, devolução e 18% de imposto) | R$ 631,07 |
| CMV | R$ 414,00 |
| Lucro Bruto / Margem Bruta | R$ 217,07 / 34,4% |
| Ticket Médio | R$ 299,83 |
| Taxa de Cancelamento | 25% |
| Margem do pedido 1000001 | R$ 97,49 |

## 9. Ciclo de vida do dado

### 9.1 Etapas

| # | Etapa | O que acontece |
|---|---|---|
| 1 | Geração | Produtores criam o dado ao operar o negócio |
| 2 | Coleta | O dado chega por streaming/CDC, micro-batch ou batch, com origem, hora e lote |
| 3 | Armazenamento bruto | Guardado sem alteração na Raw |
| 4 | Processamento | Validação, deduplicação, padronização, integração, mascaramento e conciliação |
| 5 | Armazenamento curado | Dado limpo e modelado na Curada |
| 6 | Agregação | Métricas pré-calculadas na Agregada |
| 7 | Disponibilização | Data Marts servem cada área |
| 8 | Consumo | Painéis, relatórios, análises e modelos |
| 9 | Retorno | Previsões e escores do A01 voltam ao DW |
| 10 | Retenção e descarte | Mantido pelo prazo definido; depois eliminado ou anonimizado |

```mermaid
flowchart LR
    A["1 Geracao"] --> B["2 Coleta"] --> C["3 Raw"] --> D["4 Processamento"] --> E["5 Curada"] --> F["6 Agregada"] --> G["7 Data Marts"] --> H["8 Consumo"]
    H -.->|"9 retorno de previsoes"| F
    C --> R["10 Retencao e descarte"]
    E --> R
    F --> R
```

### 9.2 Regras de passagem entre etapas

| Transição | Regra | Se falhar |
|---|---|---|
| Coleta → Raw | Carga com produtor, hora e lote | Reprocessar a partir da origem |
| Raw → Curada | Passa na validação (formato, domínio, integridade) | Registro rejeitado vai para tratamento, sem bloquear o restante |
| Curada → Agregada | Métrica calculada pela definição única do catálogo | Recalcular a partir da Curada |
| Agregada → Data Mart | Sem identificadores diretos de pessoa | Bloquear publicação e acionar a governança |

### 9.3 Exemplo: o pedido 1000001

Pedido do cliente 501, pelo app, em 15/03/2025 às 10:42.

| Etapa | O que acontece | Resultado |
|---|---|---|
| Geração | O cliente navega e compra (P01, P02); o gateway aprova (P05); a transportadora despacha em 16/03 (P06); o WMS baixa o estoque (P07); o financeiro registra lançamentos (P08); a campanha C-LIQ-MAR gerou gasto de mídia (P09) | Registros em `evento_navegacao`, `pedido`, `item_pedido`, `pagamento`, `entrega`, `estoque_movimento`, `lancamento_financeiro`, `gasto_midia` |
| Coleta | Pedido e itens por streaming/CDC; pagamento por eventos de status; entrega por micro-batch; lançamentos e mídia no batch diário | Cada carga com produtor, hora e lote |
| Raw | Cópia fiel, inclusive nome, CPF e e-mail do cliente 501 | Original preservado, acesso restrito |
| Processamento | Valida: total 639,60 = itens 619,70 + frete 19,90. Padroniza `canal = app`. Integra pedido, pagamento, entrega e custo. Mascara o cliente. Concilia o pagamento de 639,60 com o lançamento de 621,05 (639,60 − taxa de gateway 18,55) | Dado confiável, sem identificação direta |
| Curada | `fato_item_pedido`, `fato_pedido` ligados a `dim_cliente` (pseudonimizada), `dim_produto` (custo da época), `dim_canal`, `dim_campanha`, `dim_tempo` | CMV e imposto calculáveis |
| Agregada | Entra em `agg_vendas_dia`, `agg_margem_pedido` (margem 97,49, já com a devolução) e `agg_marketing_dia` | Sem identificadores diretos |
| Data Marts | Vendas (receita), Marketing/Clientes (ROAS da campanha, LTV) e Financeiro (margem, EBITDA, PMR de 31 dias) | Visões por área |
| Consumo | C01 vê a receita do app por categoria; C02, o retorno da campanha; C05, a margem do canal; C06, o consolidado | Ajuste de mix e de mídia |
| Retorno | A01 usa o histórico do cliente para estimar propensão de recompra e grava o escore | Escore disponível ao Marketing |
| Retenção e descarte | Dado fiscal por 5 anos (valor ilustrativo); navegação identificada por 6 meses; depois, eliminação ou anonimização em todas as camadas | Ciclo encerrado |

**Evento posterior:** em 25/03, a devolução 8001 (1 unidade do item 2, estorno de R$ 129,90) entra por streaming/CDC. A Raw acrescenta um novo registro, sem apagar o anterior; Curada e Agregada são recalculadas e refletem a devolução.

**Exceção:** o pedido 1000003, cancelado, percorre o mesmo caminho até a Curada, mas não conta nas receitas; entra apenas na Taxa de Cancelamento.

## 10. Por que Data Warehouse e não apenas banco relacional

O banco relacional operacional (OLTP) **continua necessário**, como fonte do DW. Ele registra transações rápidas de um sistema; o DW integra muitas fontes, guarda histórico e responde a perguntas analíticas sem competir com a operação.

| Aspecto | Banco relacional (OLTP) | Data Warehouse |
|---|---|---|
| Objetivo | Registrar transações do dia a dia | Analisar o negócio e apoiar decisões |
| Fonte | Um sistema | Muitos sistemas integrados |
| Modelo | Normalizado, otimizado para escrita | Dimensional, otimizado para leitura e agregação |
| Dados | Estado atual | Histórico preservado e versionado |
| Consultas | Curtas, por registro | Longas, sobre muitos registros |
| Impacto | Consulta pesada pode atrasar a operação | Isolado da operação |

### 10.1 Argumentos ligados ao cenário

| # | Argumento | Dor | Como o DW resolve |
|---|---|---|---|
| A1 | Integração de fontes: vendas em 4 canais e custos em ERP, gateway e transportadoras | D01, D02 | Modelo único na Curada; receita e margem calculadas em um só lugar |
| A2 | Visão única do cliente entre canais | D04 | `dim_cliente` integra o cliente; CAC, LTV e recorrência confiáveis |
| A3 | Histórico: preço e custo mudam e o relacional guarda só o valor atual | D02, D03 | `dim_produto` versionada permite CMV e margem do período correto |
| A4 | Desempenho e isolamento: ≈ 1,2 milhão de pedidos, ≈ 2,6 milhões de itens e ≈ 120 milhões de eventos por ano | D05 | Consultas leem a Agregada; a operação fica livre, inclusive em picos |
| A5 | Uma versão da verdade para cada indicador | D01, D02 | Catálogo de métricas com fórmula única |
| A6 | Qualidade e governança | D06 | Processamento valida e mascara; acesso e LGPD centralizados |
| A7 | Dados que não cabem no modelo transacional (navegação, mídia) | D04 | Coleta por streaming e camada Raw |

### 10.2 Limites do DW

Mais componentes, cargas a operar e equipe de dados; latência entre o dado na origem e no DW (mitigada com streaming para vendas e estoque). Uma loja pequena, com um canal e poucas perguntas analíticas, poderia usar relatórios do próprio banco operacional. Para 100 mil pedidos/mês, 4 canais e 10 fontes, os ganhos superam esses custos.

## 11. Governança, segurança e LGPD

Nível básico, com base na Lei nº 13.709/2018 (LGPD) e em práticas de mercado. **Não é parecer jurídico.**

### 11.1 Papéis

| Papel | Quem | Responsabilidade |
|---|---|---|
| Controlador | Atacadão dos Esportes | Decide finalidades e meios do tratamento |
| Operadores | Gateway, transportadoras, marketplaces, mídia/CRM | Tratam dados sob contrato |
| Encarregado (DPO) | Dentro de C07 | Canal com titulares e com a autoridade |
| Dono do dado | Gestor da área de origem | Significado e uso do dado |
| Guardião técnico | Engenharia de dados (C07) | Qualidade, acesso, catálogo e retenção |

### 11.2 Classificação e tratamento

| Dados | Classificação | Tratamento |
|---|---|---|
| `cliente` (nome, CPF, e-mail, cidade, UF) | Pessoal identificável | Mascarar/pseudonimizar na Curada; sem identificadores diretos na Agregada |
| `evento_navegacao` com `id_cliente` | Pessoal | Pseudonimizar; retenção curta |
| `pedido`, `pagamento`, `entrega`, `devolucao` | Pessoal indireto (vínculo ao cliente) | Pseudonimizar o vínculo; acesso restrito |
| Dados de cartão | — | Não armazenar dados completos |
| Produto, fornecedor, estoque, mídia, financeiro | Não pessoal (confidencial de negócio) | Acesso por perfil |

Dados sensíveis não são coletados. Menores de idade: ponto de atenção (a loja atende todos os públicos); campo de data de nascimento não incluído no cenário.

### 11.3 Acesso por perfil (menor privilégio)

| Perfil | Raw | Curada | Agregada | Data Marts |
|---|---|---|---|---|
| C01 Comercial | — | — | Leitura | Vendas |
| C02 Marketing | — | — | Leitura | Marketing/Clientes (pseudonimizado) |
| C03, C04 Logística, Compras | — | — | Leitura | Logística/Estoque |
| C05 Financeiro | — | Leitura (mascarada) | Leitura | Financeiro |
| C06 Diretoria | — | — | Leitura | Todos |
| A01 Cientista de dados | — | Leitura (mascarada) | Leitura | Todos; escreve modelos e escores |
| C07 Engenharia/DPO | Leitura e administração, justificada e auditada | Administração | Administração | Administração e catálogo |

### 11.4 Finalidade, retenção e direitos do titular

- **Finalidade e base legal:** execução de contrato (pedido, pagamento, entrega); obrigação legal (dados fiscais); legítimo interesse (análises com dados pseudonimizados); consentimento ou legítimo interesse (marketing); consentimento (navegação e rastreamento).
- **Retenção ilustrativa:** pedidos, pagamentos e lançamentos por 5 anos; navegação identificada por 6 meses; agregadas sem dado pessoal, longo prazo; descarte (eliminação ou anonimização) em todas as camadas, inclusive Data Marts.
- **Direitos do titular:** o DPO localiza o titular na Raw, usa a linhagem para achar todas as camadas, propaga correção ou eliminação (exceções legais registradas) e mantém trilha de auditoria.
- **Documentação básica:** registro das operações de tratamento, relatório de impacto quando exigido, plano de resposta a incidentes e contratos com operadores.

### 11.5 Governança de dados

Catálogo e dicionário (dono, definição e classificação); linhagem do produtor ao consumidor; regras de qualidade (completude, unicidade, domínio e consistência); gestão de mudanças de layout e de fórmula; auditoria de acessos.

## 12. Decisões arquiteturais

Cada decisão está detalhada em um ADR em [docs/adr/](../adr/README.md): DA1 → ADR 0001; DA2 → 0002; DA3 → 0003; DA4 → 0004; DA5 → 0005; DA6 → 0006; DA7 → 0007; DA8 → 0008; DA9 → 0009; DA10 → 0010.

| # | Decisão | Alternativas consideradas | Justificativa | Consequência |
|---|---|---|---|---|
| DA1 | Arquitetura conceitual, sem fornecedor | Escolher plataforma específica | O objetivo é o desenho e a justificativa, não a ferramenta | Implementação exige escolher tecnologias depois |
| DA2 | DW em três camadas (Raw, Curada, Agregada) | Duas camadas; camada única | Separa preservação, qualidade e desempenho | Mais armazenamento e etapas de carga |
| DA3 | Raw imutável (append-only) | Sobrescrever o dado | Rastreabilidade, auditoria e reprocessamento | Correções chegam como novos registros |
| DA4 | Modelo dimensional (estrela) na Curada | Normalizado (3FN) como camada final | Melhor para análise por categoria, canal, período e cliente | Exige modelagem e versionamento de dimensões |
| DA5 | Coleta por classes: streaming/CDC, micro-batch e batch, escolhidas por fonte | Tudo em lote; tudo em streaming | Equilibra visibilidade rápida, volume, limites das APIs e custo | Mesma regra de negócio nos dois caminhos |
| DA6 | Quatro Data Marts por área | Um único mart; marts por canal | Cada área vê só o que precisa, com consumidores claros | Exige catálogo de métricas para evitar divergências |
| DA7 | Definição única de métricas, com dono | Cada mart calcula a própria | Uma versão da verdade | Mudança de fórmula passa por governança |
| DA8 | Mascaramento na passagem Raw → Curada | Mascarar só na visualização | Reduz exposição e simplifica o controle de acesso | Reidentificação só no Raw, justificada e auditada |
| DA9 | Dimensões versionadas (produto, cliente) | Manter só o estado atual | CMV e margem corretos ao longo do tempo | Mais complexidade de carga |
| DA10 | Governança e LGPD como camada transversal | Tratar ao final | Conformidade por desenho | Controles em todas as etapas |

## 13. Dados simulados

Cenário fictício. Nomes, CPFs e e-mails são inventados. Período: jan–dez 2025, 100 mil pedidos/mês. Dicionário completo, outras tabelas e chaves estão na [F03](../specs/F03-dados-simulados.md).

### 13.1 Modelo de dados simulado (15 tabelas)

`cliente`, `fornecedor`, `produto`, `pedido`, `item_pedido`, `pagamento`, `comissao_marketplace`, `entrega`, `devolucao`, `estoque_movimento`, `estoque_saldo`, `evento_navegacao`, `gasto_midia`, `lancamento_financeiro`, `saldo_caixa_diario`.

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

### 13.2 Amostras

**`produto`**

| id_produto | sku | nome | categoria | modalidade | marca | preco_lista | custo_unitario |
|---|---|---|---|---|---|---|---|
| 1001 | TEN-COR-001 | Tênis de corrida Velox 2 | Calçados | Corrida | Velox | 399,90 | 210,00 |
| 2001 | CAM-FUT-010 | Camisa de futebol Torcida 25 | Vestuário | Futebol | Torcida | 149,90 | 62,00 |
| 3001 | SUP-WHE-900 | Whey Protein 900 g | Suplementos | Fitness/musculação | ForçaMax | 129,90 | 71,00 |

**`pedido`**

| id_pedido | id_cliente | canal | id_campanha | data_hora_pedido | status | valor_itens | frete_cobrado | valor_total |
|---|---|---|---|---|---|---|---|---|
| 1000001 | 501 | app | C-LIQ-MAR | 2025-03-15 10:42 | entregue | 619,70 | 19,90 | 639,60 |
| 1000002 | 502 | marketplace | — | 2025-03-15 14:05 | entregue | 149,90 | 12,90 | 162,80 |
| 1000003 | 503 | site | — | 2025-03-16 09:10 | cancelado | 299,80 | 15,90 | 315,70 |
| 1000004 | 503 | loja_fisica | — | 2025-03-16 11:20 | entregue | 129,90 | 0,00 | 129,90 |

**`item_pedido`**

| id_item | id_pedido | id_produto | quantidade | preco_unitario | desconto_item |
|---|---|---|---|---|---|
| 1 | 1000001 | 1001 | 1 | 399,90 | 40,00 |
| 2 | 1000001 | 3001 | 2 | 129,90 | 0,00 |
| 3 | 1000002 | 2001 | 1 | 149,90 | 0,00 |
| 4 | 1000003 | 2001 | 2 | 149,90 | 0,00 |
| 5 | 1000004 | 3001 | 1 | 129,90 | 0,00 |

**`pagamento`, `entrega` e `devolucao` (pedido 1000001)**

| Tabela | Registro |
|---|---|
| `pagamento` | 9001 · cartão de crédito, 3 parcelas · R$ 639,60 · taxa do gateway R$ 18,55 · aprovado |
| `entrega` | 7001 · TransRápida · custo de frete R$ 24,50 · envio 16/03 · previsto 21/03 · entregue 20/03 |
| `devolucao` | 8001 · item 2 · 1 unidade · "produto avariado" · 25/03 · estorno R$ 129,90 |

**Origem dos indicadores:** cada indicador do Data Mart Financeiro é rastreável a tabelas simuladas (matriz na F03, seção 6).

## 14. Riscos, limitações e evolução

| Risco ou limitação | Tratamento |
|---|---|
| Divergência de definição de métricas entre áreas | Catálogo com dono e fórmula únicos; gestão de mudanças |
| Atraso ou falha de coleta | Cargas reprocessáveis; monitoramento; conciliação diária |
| Exposição de dados pessoais | Mascaramento, acesso por perfil, auditoria, retenção |
| Custo e complexidade do DW | Camada Agregada reduz consultas caras; implantação por Data Mart, em etapas |
| CAC considera apenas mídia paga | Limitação declarada; pode ser ampliado |
| LTV é histórico, não preditivo | Modelos preditivos ficam como evolução com o A01 |
| Premissas de mix de canais, devolução e retenção são ilustrativas | Marcadas como simuladas; revisar com dados reais |

**Fora do escopo:** fornecedores e tecnologias específicas, código, pipelines e SQL, painéis, aprofundamento jurídico da LGPD e metas numéricas dos indicadores.

**Evoluções possíveis:** modelos preditivos de demanda e LTV, ampliação do CAC, novos Data Marts, metas de desempenho e disponibilidade, escolha de tecnologias.

## 15. Mapa de temas e documentos de apoio

### 15.1 Onde encontrar cada tema

| Tema | Seção |
|---|---|
| Negócio, cenário e problema de dados | 1, 2 e 3 |
| Atores (produtores e consumidores) | 4 |
| Diagrama da arquitetura, com legenda | 5 |
| Coleta, processamento e armazenamento | 6 |
| Camadas do DW (Raw, Curada, Agregada) | 7 |
| Data Marts e indicadores | 8 |
| Ciclo de vida do dado | 9 |
| Justificativa do DW frente ao banco relacional | 10 |
| Governança, segurança e LGPD | 11 |
| Decisões arquiteturais (ADRs) | 12 |
| Dados simulados | 13 |
| Riscos, limitações e evolução | 14 |

### 15.2 Documentos de apoio

- [PRD](../prd/PRD.md)
- [ADRs](../adr/README.md) (0001 a 0010)
- Diagramas em imagem e código-fonte: [docs/diagramas/](../diagramas/)
- Specs: [F01](../specs/F01-negocio-e-cenario.md), [F02](../specs/F02-atores.md), [F03](../specs/F03-dados-simulados.md), [F04](../specs/F04-camadas-de-arquitetura.md), [F05](../specs/F05-camadas-do-dw.md), [F06](../specs/F06-data-marts.md), [F07](../specs/F07-justificativa-dw-vs-relacional.md), [F08](../specs/F08-diagrama-arquitetura.md), [F09](../specs/F09-ciclo-de-vida-do-dado.md), [F10](../specs/F10-governanca-e-lgpd.md)
