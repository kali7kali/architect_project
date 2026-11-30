# PRD — Arquitetura de Dados para E-commerce de Artigos Esportivos

## 1. Resumo executivo

Projeto acadêmico/prático de **arquitetura de dados** para o e-commerce **Atacadão dos Esportes**, loja fictícia de grande porte de artigos esportivos **[Confirmado]**. O resultado é um conjunto de documentos e um diagrama que descrevem atores (produtores e consumidores de dados), camadas de coleta, processamento e armazenamento, e um Data Warehouse (DW) com Data Marts **[Confirmado]**. Não há código de aplicação; os entregáveis são diagrama com legenda, documento do ciclo de vida do dado e explicação do cenário **[Confirmado]**. Governança e LGPD entram em nível básico **[Confirmado]** (F10).

Resultado esperado: arquitetura completa, coerente e rastreável, atendendo aos objetivos da seção 4.

## 2. Problema e oportunidade

- **Fato [Confirmado]:** é preciso projetar uma arquitetura de dados personalizada para um problema real de e-commerce, com DW, Data Marts, atores e camadas bem definidos.
- **Hipótese [Proposta]:** o e-commerce gera dados em sistemas separados (pedidos, catálogo, pagamentos, logística, navegação, marketing) que dificultam análises integradas, e bancos relacionais transacionais não são adequados para análises históricas pesadas.
- **Lacunas:** nenhuma de volume: 100 mil pedidos/mês **[Confirmado]** (F03). Período simulado: jan–dez 2025 **[Confirmado]**. Plataforma: conceitual, sem fornecedor **[Confirmado]**.
- **Oportunidade:** mostrar como um DW em camadas e Data Marts atendem decisões de vendas, marketing e operação.

## 3. Público-alvo

| Perfil | Necessidade | Contexto |
|---|---|---|
| Autor do projeto | Estruturar e justificar a arquitetura | Elabora os artefatos **[Confirmado]** |
| Leitores técnicos e de negócio | Entender o cenário, as decisões e o fluxo do dado sem contexto prévio | Consultam a documentação **[Confirmado]** |

Os atores de **dados** (produtores/consumidores do e-commerce) são tratados na funcionalidade F02, não neste público.

## 4. Objetivos e métricas mensuráveis

Meta geral **[Confirmado]**: qualidade máxima em todos os objetivos, medida pelo atendimento de 100% dos critérios de aceitação (`Fxx-CAnn`) das funcionalidades relacionadas.

| ID | Objetivo | Métrica / medição | Referência atual | Meta | Período |
|---|---|---|---|---|---|
| O1 | Problema de negócio claro e bem contextualizado | Critérios F01 e F07 atendidos | não há (projeto novo) | 100% | Entrega final (semana 6) |
| O2 | Diagrama completo, legível e coerente | Critérios F04 e F08 atendidos | não há | 100% | Entrega final |
| O3 | Atores completos, com funções claras | Critérios F02 atendidos | não há | 100% | Entrega final |
| O4 | Camadas do DW coerentes e justificadas | Critérios F05 e F10 atendidos | não há | 100% | Entrega final |
| O5 | Data Marts relevantes e bem definidos | Critérios F06 atendidos | não há | 100% | Entrega final |
| O6 | Fluxo de dados completo, do início ao consumo | Critérios F03, F09 e F10 atendidos | não há | 100% | Entrega final |

## 5. Histórias de usuário

| ID | Funcionalidade | História |
|---|---|---|
| H01 | F01 | Como leitor técnico, quero entender o negócio e o problema de dados, para julgar se a arquitetura é adequada. |
| H02 | F02 | Como leitor técnico, quero ver produtores e consumidores com funções claras, para saber quem gera e quem usa cada dado. |
| H03 | F03 | Como leitor técnico, quero ver exemplos de dados simulados, para confirmar que a arquitetura sustenta dados reais. |
| H04 | F04 | Como leitor técnico, quero ver as camadas de coleta, processamento e armazenamento, para entender como o dado é tratado. |
| H05 | F05 | Como engenheiro de dados, quero as camadas Raw, Curada e Agregada justificadas, para implementar o DW de forma coerente. |
| H06 | F06 | Como gestor de área (ator de dados), quero um Data Mart focado na minha necessidade, para consultar indicadores sem depender do DW completo. |
| H07 | F07 | Como diretor (patrocinador), quero saber por que usar DW e não só banco relacional, para aprovar o investimento. |
| H08 | F08 | Como leitor técnico, quero um diagrama legível com legenda, para ver o caminho coleta → armazenamento → consumo. |
| H09 | F09 | Como leitor técnico, quero o ciclo de vida do dado do início ao consumo final, para entender como ele circula e é usado. |
| H10 | F10 | Como encarregado de dados (DPO), quero ver as práticas básicas de governança e LGPD aplicadas aos dados de clientes, para garantir o tratamento responsável de dados pessoais. |

## 6. Funcionalidades

Todas as funcionalidades são **artefatos de documentação/design**. Detalhes marcados **[Proposta]** são exemplos para validação.

### F01 — Definição do negócio e cenário
- **Consome:** enunciado do projeto.
- **Fornece:** descrição do negócio (e-commerce de artigos esportivos) e do problema de dados.
- **Capacidades e regras:** descrever canais de venda, categorias de produtos e dores de dados. **[Confirmado]** negócio: **Atacadão dos Esportes**, loja fictícia de **grande porte**, com itens dos esportes mais comuns, acessível a todos os públicos. **[Confirmado]** canais: site, app, marketplaces e loja física/omnichannel. **[Confirmado]** categorias: calçados, vestuário, equipamentos, acessórios, suplementos, fitness/musculação, ciclismo, futebol, corrida e natação. Volumes: ver F03.
- **Experiência:** leitor entende o contexto em uma página.
- **Erros:** descrição genérica sem dores de dados concretas não atende O1.
- **Vínculos:** H01, O1.

### F02 — Atores (produtores e consumidores de dados)
- **Consome:** F01.
- **Fornece:** tabela de atores, com tipo (produtor/consumidor/ambos), função e dados que produz ou consome.
- **Capacidades e regras:** todo ator deve ter função clara. Conjunto final validado na spec F02 (P01–P10, C01–C07, A01; inclui C07 engenharia de dados/governança e A01 cientista de dados). Resumo inicial: produtores: cliente (via site/app), plataforma de e-commerce, marketplaces, gateway de pagamento, transportadora/logística, ERP/estoque, ERP financeiro/contabilidade (custos, contas a pagar/receber, caixa), plataformas de mídia paga e marketing, fornecedores. **[Proposta]** consumidores: analista de vendas, time de marketing, logística/estoque, financeiro/controladoria, diretoria, cientista de dados. Os produtores financeiros e de mídia paga decorrem dos indicadores do Data Mart Financeiro (F06).
- **Erros:** ator sem função ou sem dado associado é inválido.
- **Vínculos:** H02, O3.

### F03 — Simulação de dados coletados
- **Consome:** F01, F02.
- **Fornece:** conjuntos de dados simulados em arquivos com dicionário de dados.
- **Capacidades e regras:** incluir ao menos vendas e produtos **[Confirmado]**. **[Proposta]** também: clientes, itens de pedido, pagamentos, entregas, estoque, eventos de navegação, custos de produto (CMV), contas a pagar/receber, gastos de mídia e devoluções/cancelamentos (necessários aos indicadores do Data Mart Financeiro). Volume simulado: **100 mil pedidos/mês [Confirmado]**, período jan–dez 2025, formato em tabelas Markdown (spec F03). Como a loja física é um canal, a venda em loja entra em vendas/pedidos com campo de canal.
- **Erros:** dados sem chave de relacionamento ou com campos sem descrição no dicionário são inválidos.
- **Vínculos:** H03.

### F04 — Camadas de arquitetura: Coleta, Processamento, Armazenamento
- **Consome:** F02, F03.
- **Fornece:** descrição de cada camada, com fontes, tipo de ingestão (batch/streaming) e responsabilidades.
- **Capacidades e regras:** as três camadas são obrigatórias **[Confirmado]**. A arquitetura é **conceitual, sem fornecedor específico [Confirmado]**. Escolha batch/streaming por fonte: **[Confirmado]** (spec F04), por classes (streaming, intradiário, diário).
- **Erros:** fonte de F03 sem caminho de coleta é inconsistente.
- **Vínculos:** H04, O2.

### F05 — Camadas do DW: Raw, Curada e Agregada
- **Consome:** F04.
- **Fornece:** definição e justificativa de cada camada.
- **Capacidades e regras:** as três camadas são obrigatórias **[Confirmado]**. **[Proposta]** Raw: dado original imutável; Curada: limpo, padronizado e modelado; Agregada: métricas pré-calculadas. Estratégia de modelagem: **dimensional (estrela) na Curada [Confirmado]**, com versionamento de produto e cliente (spec F05).
- **Erros:** camada sem justificativa é inválida.
- **Vínculos:** H05, O4.

### F06 — Data Marts
- **Consome:** F05, F02.
- **Fornece:** ao menos 2 Data Marts, cada um com foco, consumidores, indicadores e entidades **[Confirmado: mínimo 2]**.
- **Capacidades e regras:** **[Confirmado]** quatro Data Marts: Vendas, Marketing/Clientes, Logística/Estoque e Financeiro.
  - **Financeiro [Confirmado, indicadores informados pelo autor]:**
    - *Receita:* Receita Bruta, Receita Líquida, Ticket Médio, Receita por Categoria/Marca/Canal de Venda.
    - *Rentabilidade:* Lucro Bruto, Margem Bruta, EBITDA, Margem EBITDA.
    - *Custos:* CMV, CAC, custos logísticos, comissões de marketplace, margem por pedido.
    - *Caixa:* Fluxo de Caixa Operacional, Saldo de Caixa, PMR, PMP, Ciclo Financeiro.
    - *Clientes:* LTV, relação LTV/CAC, receita e rentabilidade por cliente.
    - *Estoque:* Valor do Estoque, Giro, Cobertura, Capital Empatado, Estoque Obsoleto.
    - *E-commerce:* Taxa de Devolução, Taxa de Cancelamento, ROAS, MER.
  - **Vendas, Marketing/Clientes, Logística/Estoque:** indicadores **[Proposta]** — Vendas (receita, ticket médio, vendas por categoria); Marketing/Clientes (conversão, recorrência); Logística/Estoque (prazo de entrega, ruptura).
  - **Regra de não duplicação [Proposta]:** indicadores que aparecem em mais de um Data Mart (Receita, Ticket Médio, CAC, Valor/Giro de Estoque) têm **uma definição única** no DW (camada Agregada) e são reaproveitados pelos Data Marts; cada Data Mart os usa com foco e granularidade próprios. Fórmulas definidas e validadas na spec F06.
- **Erros:** Data Mart genérico, sem consumidor ou indicador definido, é inválido.
- **Vínculos:** H06, O5.

### F07 — Justificativa: DW vs. banco relacional
- **Consome:** F01, F05.
- **Fornece:** texto comparando OLTP e DW para este cenário.
- **Capacidades e regras:** ligar argumentos a necessidades do e-commerce (histórico, integração de fontes, análise agregada, isolamento da carga transacional). **[Confirmado]** que a justificativa é exigida.
- **Vínculos:** H07, O1.

### F08 — Diagrama da arquitetura com legenda
- **Consome:** F02, F04, F05, F06.
- **Fornece:** diagrama completo (coleta → processamento → armazenamento → consumo) e legenda.
- **Capacidades e regras:** exibir atores, camadas, DW (Raw/Curada/Agregada) e Data Marts. Formato: **Mermaid [Confirmado]**, versionado no repositório; exportação em imagem **[Proposta]**.
- **Erros:** elemento sem legenda ou fluxo sem direção é inválido.
- **Vínculos:** H08, O2.

### F09 — Documento do ciclo de vida do dado
- **Consome:** F03, F04, F05, F06.
- **Fornece:** texto explicando geração, coleta, processamento, armazenamento, consumo e, **[Proposta]**, retenção/descarte.
- **Capacidades e regras:** seguir um dado real de exemplo (ex.: um pedido) do início ao consumo final, incluindo retenção/descarte e referência às práticas de F10.
- **Erros:** etapa sem transição documentada é inconsistência.
- **Vínculos:** H09, O6.

### F10 — Governança e LGPD (nível básico)
- **Consome:** F02, F03, F05.
- **Fornece:** seção que descreve práticas básicas de governança e adequação à LGPD aplicadas aos dados do Atacadão dos Esportes.
- **Capacidades e regras:** **[Confirmado]** nível básico, com base na legislação brasileira (LGPD) e em práticas de mercado. **[Proposta]** conteúdo: classificação de dados (pessoais/sensíveis/não pessoais), base legal e finalidade de uso, minimização, pseudonimização/mascaramento de dados pessoais nas camadas Curada e Agregada, controle de acesso por perfil de ator, retenção e descarte, direitos do titular (acesso, correção, exclusão), responsáveis (dono do dado, encarregado/DPO) e qualidade e catálogo/linhagem de dados em nível conceitual. Profundidade jurídica: fora do escopo (ver seção 7).
- **Erros:** dado pessoal citado em F03 sem classificação ou sem regra de acesso é inconsistente.
- **Vínculos:** H10, O4, O6.

## 7. Fora do escopo

- **Fora do escopo [Confirmado]:** fornecedores e tecnologias específicas (arquitetura conceitual); aprofundamento jurídico da LGPD (apenas nível básico); pipelines executáveis, código e SQL (somente documentação e dados simulados em tabelas Markdown).
- Demais exclusões: nenhuma identificada.

## 8. Grafo de dependências, prioridades e ondas

Seta `A → B` significa "B depende de A".

```
F01 → F02 → F03 → F04 → F05 → F06
F01 ────────────────────→ F07 (também depende de F05)
F02, F03, F05 → F10
F02, F04, F05, F06 → F08
F03, F04, F05, F06, F10 → F09
```

Dependências diretas: F02←F01; F03←F01,F02; F04←F02,F03; F05←F04; F06←F05,F02; F07←F01,F05; F10←F02,F03,F05; F08←F02,F04,F05,F06; F09←F03,F04,F05,F06,F10. Sem ciclos identificados.

**Prazo [Confirmado]** — 6 semanas, com base na quantidade de artefatos (10 funcionalidades) e nas dependências.

| Onda | Semana | Funcionalidades | Observação |
|---|---|---|---|
| 1 | 1 | F01, F02 | Negócio e atores |
| 2 | 2 | F03 | Dados simulados e dicionário (maior esforço isolado) |
| 3 | 3 | F04, F05 | Camadas de arquitetura e do DW |
| 4 | 4 | F06, F07, F10 | Data Marts (4), justificativa DW e governança/LGPD |
| 5 | 5 | F08, F09 | Diagrama final e ciclo de vida (dependem de tudo) |
| — | 6 | Revisão | Checar todos os critérios Fxx-CAnn; margem de segurança |

**Prioridade [Confirmado]:** Alta — F01 (contexto que sustenta todo o projeto) e F08 (diagrama, síntese da arquitetura); Média — F02 a F07, F09 e F10.

## 9. Critérios de aceitação

**F01**
- [ ] F01-CA01: o documento descreve o negócio, o canal de venda e ao menos 3 dores de dados.
- [ ] F01-CA02: o cenário é consistente com os dados simulados em F03.

**F02**
- [ ] F02-CA01: há tabela de atores com tipo, função e dados produzidos/consumidos.
- [ ] F02-CA02: existem produtores e consumidores, e todo ator aparece no diagrama F08.

**F03**
- [ ] F03-CA01: existem dados simulados de vendas e produtos.
- [ ] F03-CA02: cada conjunto tem dicionário de dados e chaves de relacionamento.
- [ ] F03-CA03: todo conjunto simulado se liga a um produtor de F02.
- [ ] F03-CA04: a escala de 100 mil pedidos/mês e o período jan–dez 2025 estão declarados.
- [ ] F03-CA05: cada indicador do Data Mart Financeiro aponta para tabelas de origem em F03.
- [ ] F03-CA06: dados pessoais (`cliente`, `evento_navegacao`) estão sinalizados para F10.
- [ ] F03-CA07: chaves das amostras consistentes e cálculos do pedido de exemplo fecham.

**F04**
- [ ] F04-CA01: as camadas Coleta, Processamento e Armazenamento estão descritas.
- [ ] F04-CA02: toda fonte de F03 tem caminho de coleta até o armazenamento.

**F05**
- [ ] F05-CA01: Raw, Curada e Agregada estão definidas com justificativa.
- [ ] F05-CA02: cada camada indica seu conteúdo e seus consumidores.

**F06**
- [ ] F06-CA01: há 4 Data Marts (Vendas, Marketing/Clientes, Logística/Estoque, Financeiro), acima do mínimo de 2 exigido.
- [ ] F06-CA02: cada Data Mart traz foco, consumidores, indicadores e entidades.
- [ ] F06-CA03: cada Data Mart é alimentado pela camada Agregada/Curada, conforme F05.
- [ ] F06-CA04: o Data Mart Financeiro contém todos os indicadores listados em F06 (receita, rentabilidade, custos, caixa, clientes, estoque, e-commerce).
- [ ] F06-CA05: cada indicador compartilhado entre Data Marts tem uma única definição, referenciada pelos demais.
- [ ] F06-CA06: cada indicador do Data Mart Financeiro tem fórmula e fonte de dados rastreável a F03.
- [ ] F06-CA07: os resultados do exemplo de verificação conferem com as amostras de F03.

**F07**
- [ ] F07-CA01: o texto compara DW e banco relacional com ao menos um argumento ligado ao cenário.
- [ ] F07-CA02: cada argumento aponta para uma dor de F01.
- [ ] F07-CA03: os números usados conferem com F03.
- [ ] F07-CA04: o texto cita limites do DW e quando o relacional bastaria.
- [ ] F07-CA05: o texto explica que o relacional continua como fonte do DW.

**F08**
- [ ] F08-CA01: o diagrama mostra coleta → armazenamento → consumo, com setas de direção.
- [ ] F08-CA02: há legenda para todos os símbolos e cores.
- [ ] F08-CA03: o diagrama mostra DW com 3 camadas e os Data Marts.
- [ ] F08-CA04: todos os atores de F02 aparecem com o mesmo ID e nome.
- [ ] F08-CA05: cada produtor chega à coleta pelo padrão definido em F04.
- [ ] F08-CA06: o Mermaid renderiza sem erros.

**F09**
- [ ] F09-CA01: o documento cobre do início ao consumo final.
- [ ] F09-CA02: há um exemplo percorrendo as etapas com um dado de F03.
- [ ] F09-CA03: o documento cita retenção/descarte e referencia F10.
- [ ] F09-CA04: cada transição tem regra de passagem e tratamento de falha.
- [ ] F09-CA05: os valores do exemplo conferem com F03 e F06.
- [ ] F09-CA06: atores, camadas e Data Marts coincidem com F02, F05, F06 e o diagrama F08.

**F10**
- [ ] F10-CA01: há classificação dos dados de F03 em pessoais e não pessoais.
- [ ] F10-CA02: há regras de acesso por perfil de ator (F02) e de mascaramento de dados pessoais nas camadas Curada e Agregada.
- [ ] F10-CA03: há regras de retenção/descarte e menção aos direitos do titular, com finalidade/base legal por tipo de dado.
- [ ] F10-CA04: há papéis definidos, incluindo o encarregado (DPO).
- [ ] F10-CA05: há práticas de qualidade, catálogo e linhagem em nível conceitual.
