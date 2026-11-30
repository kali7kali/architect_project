# F07 — Justificativa: DW vs. banco relacional

**Status:** validado pelo autor · **Onda:** 4 (semana 4) · **Prioridade:** Média · **Objetivo relacionado:** O1

## 1. Contexto

- **PRD:** [docs/prd/PRD.md](../prd/PRD.md), funcionalidade F07.
- **História:** H07 — Como diretor (patrocinador), quero saber por que usar DW e não só banco relacional, para aprovar o investimento.
- **Depende de:** [F01](F01-negocio-e-cenario.md) (dores D01–D06) e [F05](F05-camadas-do-dw.md) (camadas).
- **É usada por:** F08, F09.
- **Legenda:** **[Confirmado]** vem do autor; **[Proposta]** é suposição a validar.

## 2. Pergunta a responder

Por que o Atacadão dos Esportes precisa de um Data Warehouse, se já possui bancos relacionais (plataforma de e-commerce, ERP, PDV)?

**Resposta resumida [Proposta]:** o banco relacional **continua necessário** como sistema de registro (OLTP), mas foi desenhado para registrar transações rápidas e consistentes de um sistema. O DW serve a outro objetivo: **integrar** muitas fontes, **guardar histórico** e **responder perguntas analíticas** sem competir com a operação.

## 3. Comparação geral

| Aspecto | Banco relacional operacional (OLTP) | Data Warehouse (OLAP) |
|---|---|---|
| Objetivo | Registrar e atualizar transações do dia a dia | Analisar o negócio e apoiar decisões |
| Fonte | Um sistema | Muitos sistemas integrados |
| Modelo | Normalizado, otimizado para escrita | Dimensional, otimizado para leitura e agregação |
| Dados | Estado atual | Histórico preservado e versionado |
| Consultas | Curtas, por registro (ex.: um pedido) | Longas, sobre muitos registros (ex.: receita do ano por canal) |
| Usuários | Aplicações e atendimento | Analistas, gestores, cientistas de dados |
| Impacto | Consulta pesada pode atrasar a operação | Isolado da operação |

## 4. Argumentos ligados ao cenário (F07-CA01)

Cada argumento responde a uma dor de F01 e usa números de [F03](F03-dados-simulados.md).

| # | Argumento | Dor (F01) | Como o DW resolve |
|---|---|---|---|
| A1 | **Integração de fontes.** Vendas estão em 4 canais (site, app, marketplaces, PDV) e os custos em ERP, gateway e transportadoras. Nenhum banco isolado vê tudo | D01, D02 | O DW reúne P01–P10 em um modelo único (F05); receita e margem passam a ser calculadas em um só lugar |
| A2 | **Visão única do cliente.** O mesmo cliente compra em canais diferentes | D04 | `dim_cliente` integra o cliente entre canais; CAC, LTV e recorrência ficam confiáveis |
| A3 | **Histórico e mudança no tempo.** Preço e custo mudam; o banco operacional guarda só o valor atual | D02, D03 | `dim_produto` versionada permite calcular o CMV e a margem do mês correto, e comparar sazonalidades (Black Friday x volta às aulas) |
| A4 | **Desempenho analítico e isolamento da operação.** ≈ 1,2 milhão de pedidos, ≈ 2,6 milhões de itens e ≈ 120 milhões de eventos por ano. Uma consulta como "receita por categoria e canal, mês a mês, nos últimos 12 meses" varre milhões de linhas e cruza várias tabelas | D05 | Consultas leem a camada Agregada, que já traz a soma pronta; a operação fica livre, inclusive em picos |
| A5 | **Uma versão da verdade.** Cada área calcula "receita" ou "margem" de um jeito | D01, D02 | O catálogo de métricas (F06) define cada indicador uma vez |
| A6 | **Qualidade e governança.** Dados vêm com erros, duplicidades e dados pessoais soltos | D06 | O processamento valida e mascara; o DW concentra regras de acesso e LGPD (F10) |
| A7 | **Dados que não cabem no modelo transacional.** Eventos de navegação e gasto de mídia são volumosos e não pertencem ao banco da loja | D04 | A coleta por streaming e a camada Raw absorvem esses dados |

Números derivados: 100 mil pedidos/mês × 12; ≈ 2,2 itens/pedido; ≈ 10 milhões de eventos/mês (F03, premissas **[Proposta]**).

## 5. Exemplo ilustrativo

Pergunta da diretoria (C06): "Qual a margem por canal e categoria nos últimos 12 meses?"

- **Só no relacional:** exige juntar pedidos, itens, produtos, pagamentos, entregas, comissões e lançamentos de sistemas diferentes, sem custo histórico, durante o horário de operação.
- **Com o DW:** a resposta vem de `agg_vendas_dia` e `agg_financeiro_mes` (F05), com custo e imposto da época da venda e sem afetar a loja.

## 6. Quando o relacional bastaria (limites e custos do DW) [Proposta]

- Uma loja pequena, com um único canal e poucas perguntas analíticas, pode usar relatórios do próprio banco operacional.
- O DW traz **custo e complexidade**: mais componentes, cargas a operar e equipe de dados.
- Há **latência**: dados chegam depois de processados; mitigada com streaming para vendas e estoque (F04).

Para o Atacadão, com 100 mil pedidos/mês, 4 canais e 10 fontes, esses limites são superados pelos ganhos de A1–A7.

## 7. Relação entre os dois

O banco relacional **não é substituído**: ele permanece como fonte (P02, P07, P08 etc.) e o DW o consome pela coleta (F04). Um alimenta o outro.

## 8. Requisitos de comportamento

- **R1:** comparar OLTP e DW de forma objetiva.
- **R2:** ligar cada argumento a uma dor de F01.
- **R3:** usar números e fontes do cenário (F03).
- **R4:** declarar limites do DW e quando o relacional bastaria.
- **R5:** explicar que o relacional segue como fonte do DW.

## 9. Erros e casos inválidos

- Argumento genérico, sem ligação com o cenário.
- Argumento sem dor de F01 correspondente.
- Números que divergem de F03.
- Apresentar o DW como substituto do banco relacional.

## 10. Critérios de aceitação

- [ ] F07-CA01: o texto compara DW e banco relacional com ao menos um argumento ligado ao cenário.
- [ ] F07-CA02: cada argumento aponta para uma dor de F01.
- [ ] F07-CA03: os números usados conferem com F03.
- [ ] F07-CA04: o texto cita limites do DW e quando o relacional bastaria.
- [ ] F07-CA05: o texto explica que o relacional continua como fonte do DW.

## 11. Fora do escopo

Comparação de produtos ou fornecedores; testes de desempenho reais.

## 12. Questões em aberto

Nenhuma. Argumentos A1–A7 e limites do DW aprovados.
