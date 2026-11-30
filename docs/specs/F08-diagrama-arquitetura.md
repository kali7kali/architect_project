# F08 — Diagrama da arquitetura com legenda

**Status:** validado pelo autor · **Onda:** 5 (semana 5) · **Prioridade:** Alta · **Objetivo relacionado:** O2

## 1. Contexto

- **PRD:** [docs/prd/PRD.md](../prd/PRD.md), funcionalidade F08.
- **História:** H08 — Como leitor técnico, quero um diagrama legível com legenda, para ver o caminho coleta → armazenamento → consumo.
- **Depende de:** [F02](F02-atores.md), [F04](F04-camadas-de-arquitetura.md), [F05](F05-camadas-do-dw.md), [F06](F06-data-marts.md).
- **Formato [Confirmado]:** Mermaid, versionado no repositório. Exportação em imagem: **[Proposta]**.
- **Objetivo:** O2 — Diagrama completo, legível e coerente.

## 2. Diagrama principal

IDs e nomes dos atores seguem F02; padrões de coleta seguem F04 (seção 3.1); camadas e tabelas seguem F05; Data Marts seguem F06.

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

## 3. Legenda

| Símbolo / cor | Significado |
|---|---|
| Caixa `PRODUTORES DE DADOS` | Atores que geram dados (P01–P10) |
| Caixa `COLETA` | Camada 1: traz o dado da origem sem transformá-lo |
| Caixa `PROCESSAMENTO` | Camada 2: valida, padroniza, integra, mascara, concilia e agrega |
| Caixa `ARMAZENAMENTO` | Camada 3: DW em Raw, Curada e Agregada |
| Cilindro | Repositório de dados (camada do DW) |
| Caixa `DATA MARTS` | Visões por área de negócio |
| Caixa `CONSUMIDORES` | Atores que usam os dados (C01–C06 e A01) |
| Seta grossa `==>` | Fluxo de coleta (origem até a camada Raw) |
| Seta fina `-->` | Fluxo interno de dados (processamento, armazenamento e consumo) |
| Seta tracejada `-.->` | Fluxo complementar ou de retorno (ex.: previsões do A01 de volta ao DW; fontes que também têm carga diária) |
| Linha tracejada sem seta `-.-` | Governança aplicada à camada (controle, não fluxo de dado) |
| Caixa `GOVERNANCA E LGPD` | Controles transversais (F10), sob responsabilidade de C07 |

Cores **[Confirmado]**, uma por camada/grupo:

| Cor | Elemento |
|---|---|
| Azul | Produtores (P01–P10) |
| Laranja | Coleta |
| Roxo | Processamento |
| Marrom | Raw |
| Verde | Curada |
| Amarelo | Agregada |
| Ciano | Data Marts |
| Rosa | Consumidores (C01–C06, A01) |
| Cinza tracejado | Governança e LGPD |

## 4. Rastreabilidade com as demais specs

| Elemento do diagrama | Fonte |
|---|---|
| P01–P10 | F02, seção 2.1 |
| C01–C06, A01 | F02, seções 2.2 e 2.3 |
| C07 (Engenharia de dados e DPO) | F02; aparece como responsável pela caixa de Governança |
| Padrão de coleta por produtor | F04, seção 3.1 |
| Etapas de processamento | F04, seção 4 |
| Raw, Curada, Agregada | F05, seções 4 a 6 |
| Data Marts e consumidores | F06, seção 2 |
| Governança, mascaramento e acesso | F10, seções 5 e 6 |

## 5. Diagrama complementar: fluxo do consumidor ao Data Mart

Serve de leitura rápida, mostrando só o que cada consumidor enxerga.

```mermaid
flowchart LR
    C01["C01 Comercial"] --> DMV["DM Vendas"]
    C02["C02 Marketing"] --> DMM["DM Marketing/Clientes"]
    C03["C03 Logistica"] --> DML["DM Logistica/Estoque"]
    C04["C04 Compras/Estoque"] --> DML
    C05["C05 Financeiro"] --> DMF["DM Financeiro"]
    C06["C06 Diretoria"] --> DMV & DMM & DML & DMF
```

## 6. Requisitos de comportamento

- **R1:** mostrar o caminho produtores → coleta → processamento → armazenamento (Raw, Curada, Agregada) → Data Marts → consumidores.
- **R2:** todo ator de F02 aparece com o mesmo ID e nome; C07 aparece na governança.
- **R3:** os 4 Data Marts de F06 aparecem.
- **R4:** toda seta tem direção e todo símbolo está na legenda.
- **R5:** cada produtor chega à coleta pelo padrão definido em F04.
- **R6:** nenhum fornecedor ou tecnologia específica é citado.
- **R7:** o diagrama deve ser renderizável como Mermaid válido.

## 7. Erros e casos inválidos

- Ator ou Data Mart ausente, ou com nome diferente da spec de origem.
- Fluxo sem direção ou símbolo sem legenda.
- Produtor sem caminho até o armazenamento.
- Consumidor ligado ao Raw (viola F10).

## 8. Critérios de aceitação

- [ ] F08-CA01: o diagrama mostra coleta → armazenamento → consumo, com setas de direção.
- [ ] F08-CA02: há legenda para todos os símbolos e linhas.
- [ ] F08-CA03: o diagrama mostra o DW com 3 camadas e os 4 Data Marts.
- [ ] F08-CA04: todos os atores de F02 aparecem com o mesmo ID e nome.
- [ ] F08-CA05: cada produtor chega à coleta pelo padrão definido em F04.
- [ ] F08-CA06: o Mermaid renderiza sem erros.

## 9. Fora do escopo

Exportação para ferramentas gráficas, estilo visual avançado, diagramas físicos de infraestrutura.

## 10. Questões em aberto

Nenhuma. Desenho (principal + complementar) e cores por camada aprovados.
