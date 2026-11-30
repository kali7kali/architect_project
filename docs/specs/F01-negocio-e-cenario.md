# F01 — Definição do negócio e cenário

**Status:** validado pelo autor · **Onda:** 1 (semana 1) · **Prioridade:** Alta · **Objetivo relacionado:** O1

## 1. Contexto

- **PRD:** [docs/prd/PRD.md](../prd/PRD.md), funcionalidade F01.
- **História:** H01 — Como leitor técnico, quero entender o negócio e o problema de dados, para julgar se a arquitetura é adequada.
- **Objetivo:** O1 — Problema de negócio claro e bem contextualizado.
- **Observação:** o cenário é **fictício**. Fatos abaixo são definidos para o exemplo e não representam uma empresa real.

## 2. Conteúdo da especificação (o que o documento F01 deve conter)

### 2.1 Quem é o negócio [Confirmado]

- **Nome:** Atacadão dos Esportes.
- **Tipo:** e-commerce de artigos esportivos, de **grande porte**, acessível a todos os públicos.
- **Portfólio:** itens dos esportes mais comuns.
- **Categorias [Confirmado]:** calçados, vestuário, equipamentos, acessórios, suplementos, fitness/musculação, ciclismo, futebol, corrida e natação.
- **Canais de venda [Confirmado]:** site, app, marketplaces e loja física/omnichannel.

### 2.2 Como o negócio opera (resumo do fluxo comercial) [Proposta]

1. O cliente navega, compra e paga pelo canal escolhido (site, app, marketplace ou loja física).
2. O pagamento é processado por um gateway; a venda gera pedido.
3. O estoque é reservado e baixado; o pedido é separado e entregue por transportadora (ou retirado em loja).
4. Devoluções, trocas e cancelamentos podem ocorrer após a compra.
5. Financeiro registra recebimentos, custos (mercadoria, frete, comissões) e pagamentos a fornecedores.
6. Marketing investe em mídia paga e CRM para atrair e reter clientes.

Esse fluxo explica por que o dado nasce em vários sistemas (ver F02).

### 2.3 Problema de dados (dores) [Proposta — cenário fictício]

| ID | Dor | Consequência para o negócio |
|---|---|---|
| D01 | Vendas ficam separadas por canal (plataforma própria, marketplaces, PDV da loja física) | Não há visão única de receita, ticket médio e vendas por categoria/canal |
| D02 | Custos (CMV, frete, comissões de marketplace) e receitas estão em sistemas diferentes | Margem por pedido e rentabilidade (Lucro Bruto, EBITDA) são calculadas manualmente e com atraso |
| D03 | Estoque e vendas não são cruzados com a demanda sazonal (ex.: Copa do Mundo, volta às aulas, verão) | Ruptura de itens de alta procura e capital empatado em estoque obsoleto |
| D04 | O cliente aparece de forma fragmentada entre canais | CAC, LTV e recorrência pouco confiáveis; dificulta campanhas |
| D05 | Consultas analíticas pesadas rodam no banco que atende a operação | Lentidão na loja e relatórios inconsistentes (ver justificativa em F07) |
| D06 | Dados pessoais de clientes sem regras claras de uso e acesso | Risco de não conformidade com a LGPD (ver F10) |

### 2.4 Escopo do problema e decisões que a arquitetura deve apoiar [Proposta]

Vendas e receita por canal/categoria · rentabilidade e custos · estoque e reposição · aquisição, retenção e valor do cliente · caixa e ciclo financeiro. Cada decisão se liga a um Data Mart (F06): Vendas, Marketing/Clientes, Logística/Estoque e Financeiro.

### 2.5 Escala simulada

Volumes e período: **jan–dez 2025** [Confirmado]; volume de 100 mil pedidos/mês [Confirmado], detalhado na spec F03. F01 não deve citar números de volume sem referência a F03.

## 3. Requisitos de comportamento

- **R1:** descrever negócio, porte, categorias e canais conforme 2.1.
- **R2:** descrever o fluxo comercial em linguagem simples (2.2).
- **R3:** listar **no mínimo 3** dores de dados, cada uma com consequência de negócio (2.3).
- **R4:** ligar cada dor a pelo menos um Data Mart ou a F07/F10.
- **R5:** explicitar que o cenário é fictício e que números são simulados.
- **R6:** caber em cerca de uma página de leitura, sem jargão não explicado.

## 4. Erros e casos inválidos

- Descrição genérica ("uma loja online") sem dores de dados concretas **não atende O1**.
- Dor sem consequência de negócio ou sem ligação a Data Mart/F07/F10 é inconsistente.
- Número de volume citado em F01 que diverja de F03 é inconsistente.

## 5. Critérios de aceitação

- [ ] F01-CA01: o documento descreve o negócio, o canal de venda e ao menos 3 dores de dados (R1, R3).
- [ ] F01-CA02: o cenário é consistente com os dados simulados em F03 (categorias, canais, período) (2.5).
- [ ] F01-CA03: cada dor cita sua consequência e o Data Mart/funcionalidade que a endereça (R4).
- [ ] F01-CA04: o texto declara que o cenário é fictício (R5).

## 6. Dependências

- **Depende de:** enunciado do projeto.
- **É usada por:** F02, F03, F07 (as dores D05 e D06 alimentam F07 e F10).

## 7. Fora do escopo

Valores financeiros, volumes e nomes de pessoas reais; tecnologias e fornecedores específicos.

## 8. Questões em aberto

Nenhuma. Dores D01–D06 e sazonalidades validadas pelo autor; os itens marcados [Proposta] acima passam a ser decisões confirmadas.
