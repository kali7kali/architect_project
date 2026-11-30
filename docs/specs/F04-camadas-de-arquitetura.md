# F04 — Camadas de arquitetura: Coleta, Processamento e Armazenamento

**Status:** validado pelo autor · **Onda:** 3 (semana 3) · **Prioridade:** Média · **Objetivos relacionados:** O2 e O6

## 1. Contexto

- **PRD:** [docs/prd/PRD.md](../prd/PRD.md), funcionalidade F04.
- **História:** H04 — Como leitor técnico, quero ver as camadas de coleta, processamento e armazenamento, para entender como o dado é tratado.
- **Depende de:** [F02](F02-atores.md) (produtores) e [F03](F03-dados-simulados.md) (tabelas e volume).
- **É usada por:** F05, F06, F08, F09.
- Arquitetura **conceitual, sem fornecedor ou tecnologia específica [Confirmado]**. Termos como "CDC" e "streaming" descrevem padrões, não produtos.
- **Legenda:** **[Confirmado]** vem do autor; **[Proposta]** é suposição a validar.

## 2. Visão geral das camadas

As três camadas são obrigatórias **[Confirmado]**. Duas camadas transversais completam o desenho **[Proposta]**: **Consumo** e **Governança/segurança** (detalhada em F10).

```mermaid
flowchart LR
    subgraph PROD[Produtores - F02]
        P[P01 a P10]
    end
    subgraph COL[1. Coleta]
        C1[Streaming / CDC]
        C2[Micro-batch intradiario]
        C3[Batch diario]
    end
    subgraph PROC[2. Processamento]
        V[Validacao e deduplicacao]
        T[Padronizacao e mascaramento]
        K[Calculo de agregados]
    end
    subgraph ARM[3. Armazenamento - DW]
        R[(Raw)]
        U[(Curada)]
        G[(Agregada)]
        M[Data Marts]
    end
    subgraph CON[Consumo]
        X[C01 a C07 e A01]
    end
    P --> C1 & C2 & C3
    C1 & C2 & C3 --> R
    R --> V --> T --> U
    U --> K --> G
    U --> M
    G --> M
    M --> X
```

Este desenho é um rascunho conceitual; o diagrama final com legenda é a F08.

## 3. Camada 1 — Coleta

**Responsabilidade:** trazer o dado dos produtores para o armazenamento sem alterá-lo, registrando origem e momento de chegada.

**Padrões de coleta [Proposta]:**

| Padrão | Descrição | Quando usar |
|---|---|---|
| Streaming / CDC | Captura de eventos e de mudanças dos sistemas de origem, em fluxo contínuo | Dado que precisa de visibilidade rápida |
| Micro-batch intradiário | Cargas pequenas e frequentes ao longo do dia | Fontes por API ou arquivo que mudam várias vezes ao dia |
| Batch diário | Carga completa ou incremental uma vez ao dia | Dados financeiros, fotos diárias e fontes sem necessidade de rapidez |

**Regras da coleta:**
- Toda carga registra produtor, data/hora de coleta e identificador do lote (rastreabilidade).
- Falha de coleta não perde dado: a carga é reprocessável a partir da origem.
- Nenhuma transformação de negócio ocorre na coleta; isso é feito no processamento.

### 3.1 Método e frequência por fonte (F04-CA02)

| Produtor (F02) | Tabelas (F03) | Padrão | Justificativa |
|---|---|---|---|
| P01 Cliente | `evento_navegacao` | Streaming | Volume alto (≈ 10 mi/mês); apoia conversão e campanhas com baixa latência |
| P01 Cliente | `cliente` | Streaming / CDC | Cadastro novo precisa aparecer no cruzamento com pedidos |
| P02 E-commerce | `pedido`, `item_pedido`, `devolucao` | Streaming / CDC | Visibilidade de vendas durante picos (Black Friday) |
| P02 E-commerce | `produto` | Batch diário | Catálogo muda pouco; preço/custo versionados por dia |
| P03 Marketplaces | `pedido`, `comissao_marketplace` | Micro-batch intradiário | Acesso por API do terceiro, com limites de consulta |
| P04 PDV loja física | `pedido`, `item_pedido` | Micro-batch intradiário | Lojas enviam vendas em lotes |
| P05 Gateway | `pagamento` | Streaming (eventos de status) + conciliação diária | Status muda após o pedido; conciliação corrige divergências |
| P06 Transportadoras | `entrega` | Micro-batch intradiário | Rastreio atualizado várias vezes ao dia |
| P07 ERP estoque/WMS | `estoque_movimento` | Streaming / CDC | Ruptura precisa ser detectada cedo |
| P07 ERP estoque/WMS | `estoque_saldo` | Batch diário | É uma foto de fim de dia |
| P08 ERP financeiro | `lancamento_financeiro`, `saldo_caixa_diario` | Batch diário | Fechamento diário basta para caixa e contas |
| P09 Mídia paga e CRM | `gasto_midia` | Batch diário | Plataformas consolidam gasto por dia |
| P10 Fornecedores | `fornecedor` | Batch sob demanda | Muda raramente |

Frequências exatas em minutos/horas: não serão definidas (arquitetura conceitual, por classes) **[Confirmado]**.

## 4. Camada 2 — Processamento

**Responsabilidade:** transformar o dado bruto em dado confiável e pronto para análise.

| Etapa | O que faz | Ligação |
|---|---|---|
| Validação e qualidade | Confere formato, obrigatoriedade, domínios (ex.: status válidos) e integridade entre tabelas; separa registros rejeitados | F10 (qualidade) |
| Deduplicação | Remove eventos repetidos (ex.: pedido reenviado) | — |
| Padronização | Unifica tipos, datas, moeda e códigos entre canais (ex.: valores de `canal`) | F05 |
| Integração | Cruza fontes (pedido + pagamento + entrega + custo) e liga o cliente entre canais | D01, D02, D04 (F01) |
| Mascaramento/pseudonimização | Protege dados pessoais antes de chegar às camadas de consumo | F10, D06 |
| Cálculo de agregados | Gera as métricas pré-calculadas com definição única | F05, F06 |
| Conciliação | Compara pagamentos do gateway e lançamentos financeiros com pedidos | P05, P08 |
| Orquestração e monitoramento | Agenda cargas, controla dependências, alerta falhas e atrasos | — |

Processamento de **fluxo** (eventos) e **lote** compartilha as mesmas regras de negócio, para que o mesmo indicador tenha o mesmo valor nos dois caminhos **[Proposta]**.

## 5. Camada 3 — Armazenamento

**Responsabilidade:** guardar o dado em camadas de qualidade crescente e servi-lo aos consumidores.

| Componente | Conteúdo | Detalhe |
|---|---|---|
| DW — Raw | Dado original, sem alteração | F05 |
| DW — Curada | Dado limpo, padronizado e modelado | F05 |
| DW — Agregada | Métricas pré-calculadas | F05 |
| Data Marts | Visões por área: Vendas, Marketing/Clientes, Logística/Estoque, Financeiro | F06 |
| Catálogo e metadados | Dicionário, linhagem, classificação e donos dos dados | F10 |

## 6. Consumo e governança (camadas transversais) [Proposta]

- **Consumo:** painéis e relatórios para C01–C06, consultas livres para analistas, e acesso de A01 (cientista de dados) à camada Curada/Agregada; A01 devolve previsões e escores ao DW.
- **Governança e segurança:** acesso por perfil, mascaramento, retenção, auditoria e catálogo (F10), aplicados em todas as camadas.

## 7. Requisitos de comportamento

- **R1:** descrever as camadas Coleta, Processamento e Armazenamento com responsabilidades.
- **R2:** cada fonte de F03 tem caminho de coleta (padrão, frequência e justificativa) até o armazenamento.
- **R3:** descrever as etapas de processamento, incluindo qualidade, mascaramento e conciliação.
- **R4:** manter a arquitetura conceitual, sem citar fornecedor ou produto.
- **R5:** citar os padrões batch e streaming com critério de escolha por fonte.

## 8. Erros e casos inválidos

- Fonte de F03 sem caminho de coleta é inconsistente.
- Camada sem responsabilidade clara.
- Dado pessoal sem etapa de mascaramento antes das camadas de consumo.
- Citação de fornecedor ou ferramenta específica.

## 9. Critérios de aceitação

- [ ] F04-CA01: as camadas Coleta, Processamento e Armazenamento estão descritas (R1).
- [ ] F04-CA02: toda fonte de F03 tem caminho de coleta até o armazenamento (R2, seção 3.1).
- [ ] F04-CA03: cada fonte traz padrão (streaming, micro-batch ou batch) com justificativa (R5).
- [ ] F04-CA04: o processamento descreve validação, mascaramento, conciliação e agregação (R3).
- [ ] F04-CA05: nenhum fornecedor ou tecnologia específica é citado (R4).

## 10. Fora do escopo

Escolha de ferramentas, nuvem, dimensionamento de infraestrutura, código de pipelines.

## 11. Questões em aberto

Nenhuma. Padrão por fonte (seção 3.1) aprovado; frequências ficam conceituais, por classes: streaming, intradiário e diário.
