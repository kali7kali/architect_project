# F09 — Ciclo de vida do dado

**Status:** validado pelo autor · **Onda:** 5 (semana 5) · **Prioridade:** Média · **Objetivo relacionado:** O6

## 1. Contexto

- **PRD:** [docs/prd/PRD.md](../prd/PRD.md), funcionalidade F09.
- **História:** H09 — Como leitor técnico, quero o ciclo de vida do dado do início ao consumo final, para entender como ele circula e é usado.
- **Depende de:** [F03](F03-dados-simulados.md), [F04](F04-camadas-de-arquitetura.md), [F05](F05-camadas-do-dw.md), [F06](F06-data-marts.md), [F10](F10-governanca-e-lgpd.md).
- **Objetivo:** O6 — Fluxo de dados completo, do início ao consumo final.

## 2. Etapas do ciclo

| # | Etapa | O que acontece | Spec |
|---|---|---|---|
| 1 | Geração | Produtores (P01–P10) criam o dado ao operar o negócio | F02, F03 |
| 2 | Coleta | O dado chega por streaming/CDC, micro-batch ou batch diário, com origem, hora e lote registrados | F04 |
| 3 | Armazenamento bruto | O dado é guardado sem alteração na camada Raw | F05 |
| 4 | Processamento | Validação, deduplicação, padronização, integração, mascaramento e conciliação | F04 |
| 5 | Armazenamento curado | Dado limpo e modelado (fatos e dimensões) na Curada | F05 |
| 6 | Agregação | Métricas pré-calculadas, com definição única, na Agregada | F05, F06 |
| 7 | Disponibilização | Data Marts servem cada área | F06 |
| 8 | Consumo | Painéis, relatórios, análises e modelos (C01–C06, A01) | F02 |
| 9 | Retorno | Previsões e escores do A01 voltam ao DW | F04 |
| 10 | Retenção e descarte | Dado é mantido pelo prazo definido e depois eliminado ou anonimizado | F10 |

Governança, qualidade e auditoria (F10) atuam em todas as etapas.

## 3. Exemplo rastreável: o pedido 1000001

Pedido do cliente 501 pelo app em 15/03/2025 10:42, descrito em [F03](F03-dados-simulados.md) (seções 5 e 7).

| Etapa | O que acontece com o pedido 1000001 | Resultado |
|---|---|---|
| 1 Geração | Cliente 501 navega e compra pelo app (P01, P02). O gateway aprova o pagamento (P05). A transportadora despacha em 16/03 (P06). O WMS baixa o estoque (P07). O financeiro registra os lançamentos (P08). A campanha C-LIQ-MAR gerou o gasto de mídia (P09) | Registros em `evento_navegacao`, `pedido`, `item_pedido`, `pagamento`, `entrega`, `estoque_movimento`, `lancamento_financeiro`, `gasto_midia` |
| 2 Coleta | Pedido e itens por streaming/CDC; pagamento por eventos de status; entrega por micro-batch; lançamentos e gasto de mídia no batch diário | Cada carga com produtor, hora e lote |
| 3 Raw | Cópia fiel das linhas, inclusive nome, CPF e e-mail do cliente 501 | Dado original preservado; acesso restrito |
| 4 Processamento | Valida: total 639,60 = itens 619,70 + frete 19,90. Padroniza `canal = app`. Integra pedido, pagamento, entrega e custo. Mascara o cliente 501. Concilia pagamento 639,60 com lançamento 4001 de 621,05 (639,60 − taxa de gateway 18,55) | Dado confiável e sem identificação direta |
| 5 Curada | `fato_item_pedido` (2 itens), `fato_pedido`, ligados a `dim_cliente` (pseudonimizada), `dim_produto` (custo da época), `dim_canal`, `dim_campanha`, `dim_tempo` | CMV 352,00 e imposto calculáveis |
| 6 Agregada | Entra em `agg_vendas_dia` (15/03, categoria, canal app), `agg_margem_pedido` (margem 97,49, após a devolução) e `agg_marketing_dia` (campanha C-LIQ-MAR) | Sem dado pessoal |
| 7 Data Marts | Aparece em Vendas (receita), Marketing/Clientes (ROAS da campanha, LTV do cliente) e Financeiro (margem, EBITDA, PMR de 31 dias) | Visões por área |
| 8 Consumo | C01 vê a receita do app por categoria; C02 vê o retorno da campanha; C05 vê a margem do canal; C06 vê o consolidado | Decisões: ajuste de mix e de mídia |
| 9 Retorno | A01 usa o histórico do cliente 501 para escorar propensão de recompra e grava o escore na Agregada | Escore disponível ao Marketing |
| 10 Retenção e descarte | Dado fiscal fica 5 anos (valor ilustrativo, F10); navegação identificada, 6 meses; depois, eliminação ou anonimização em todas as camadas. Pedido de eliminação do titular é propagado via linhagem | Ciclo encerrado |

**Evento posterior:** em 25/03 a devolução 8001 (1 unidade do item 2, estorno de 129,90) entra por streaming/CDC. A Raw acrescenta um novo registro, sem apagar o anterior; a Curada e a Agregada são recalculadas e a Receita Líquida e a margem do pedido refletem a devolução.

**Contraexemplo (pedido 1000003, cancelado):** segue o mesmo caminho até a Curada, mas não conta como pedido válido nas receitas (F06, seção 3); entra apenas na Taxa de Cancelamento (25% no exemplo de F06).

## 4. Fluxo resumido

```mermaid
flowchart LR
    A["1 Geracao"] --> B["2 Coleta"] --> C["3 Raw"] --> D["4 Processamento"] --> E["5 Curada"] --> F["6 Agregada"] --> G["7 Data Marts"] --> H["8 Consumo"]
    H -.->|"9 retorno de previsoes"| F
    C --> R["10 Retencao e descarte"]
    E --> R
    F --> R
```

## 5. Qualidade e transições

Cada transição tem uma regra verificável:

| Transição | Regra de passagem | Se falhar |
|---|---|---|
| Coleta → Raw | Carga com produtor, hora e lote | Reprocessar a partir da origem |
| Raw → Curada | Passa na validação (formato, domínio, integridade) | Registro rejeitado vai para tratamento; não bloqueia o restante |
| Curada → Agregada | Métrica calculada pela definição única do catálogo | Recalcular a partir da Curada |
| Agregada → Data Mart | Sem dado pessoal identificável | Bloquear publicação e acionar governança |

## 6. Requisitos de comportamento

- **R1:** cobrir todas as etapas, da geração ao descarte.
- **R2:** seguir um dado real de F03 (pedido 1000001) por todas as etapas.
- **R3:** documentar a transição entre etapas, com a regra e o tratamento de falha.
- **R4:** citar retenção/descarte e referenciar F10.
- **R5:** mostrar um evento posterior (devolução) e um caso de exceção (cancelamento).
- **R6:** usar os mesmos atores, camadas e Data Marts das demais specs.

## 7. Erros e casos inválidos

- Etapa sem transição documentada.
- Exemplo com valores que divergem de F03 ou F06.
- Dado pessoal visível após a camada Curada.
- Etapa sem referência a ator, camada ou spec correspondente.

## 8. Critérios de aceitação

- [ ] F09-CA01: o documento cobre do início ao consumo final.
- [ ] F09-CA02: há um exemplo percorrendo as etapas com um dado de F03.
- [ ] F09-CA03: o documento cita retenção/descarte e referencia F10.
- [ ] F09-CA04: cada transição tem regra de passagem e tratamento de falha.
- [ ] F09-CA05: os valores do exemplo conferem com F03 e F06.
- [ ] F09-CA06: atores, camadas e Data Marts coincidem com F02, F05, F06 e o diagrama F08.

## 9. Fora do escopo

Prazos legais reais de retenção, procedimentos operacionais detalhados, código de pipelines.

## 10. Questões em aberto

Nenhuma. Exemplo central (pedido 1000001, com devolução e cancelamento) aprovado.
