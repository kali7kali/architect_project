# F02 — Atores (produtores e consumidores de dados)

**Status:** validado pelo autor · **Onda:** 1 (semana 1) · **Prioridade:** Média · **Objetivo relacionado:** O3

## 1. Contexto

- **PRD:** [docs/prd/PRD.md](../prd/PRD.md), funcionalidade F02.
- **História:** H02 — Como leitor técnico, quero ver produtores e consumidores com funções claras, para saber quem gera e quem usa cada dado.
- **Objetivo:** O3 — Atores completos, com funções claras.
- **Depende de:** [F01](F01-negocio-e-cenario.md) (canais, fluxo comercial e dores).

## 2. Conteúdo da especificação

Cada ator tem ID estável, tipo (**Produtor**, **Consumidor** ou **Ambos**), função e os dados que produz ou consome. Os IDs serão usados em F03, F08 e F10. Atores validados pelo autor (P01–P10, C01–C07, A01).

### 2.1 Produtores de dados

| ID | Ator | Função no negócio | Dados que produz |
|---|---|---|---|
| P01 | Cliente (site/app/loja) | Navega, cadastra-se, compra e devolve | Cadastro, endereços, eventos de navegação, avaliações |
| P02 | Plataforma de e-commerce (site/app) | Opera loja online, carrinho e checkout | Pedidos, itens, carrinhos, catálogo, preços |
| P03 | Marketplaces | Vendem produtos do Atacadão em canais de terceiros | Pedidos, comissões, tarifas, devoluções |
| P04 | PDV da loja física | Registra vendas presenciais e retiradas | Vendas em loja, itens, formas de pagamento |
| P05 | Gateway de pagamento | Processa pagamentos e estornos | Transações, status, meios de pagamento, estornos |
| P06 | Transportadoras/logística | Entregam pedidos | Fretes, rastreio, prazos e status de entrega |
| P07 | ERP de estoque/WMS | Controla armazenagem e movimentação | Saldo de estoque, movimentações, custo do produto |
| P08 | ERP financeiro/contabilidade | Registra custos, contas e caixa | Contas a pagar/receber, CMV, fluxo e saldo de caixa |
| P09 | Plataformas de mídia paga e CRM | Executam campanhas e comunicação | Gasto de mídia, cliques, impressões, campanhas, e-mails |
| P10 | Fornecedores | Abastecem produtos | Tabela de preços de compra, prazos de entrega, lotes |

### 2.2 Consumidores de dados

| ID | Ator | Função no negócio | Dados que consome | Data Mart principal |
|---|---|---|---|---|
| C01 | Comercial/analista de vendas | Acompanha vendas, preço e sortimento | Receita, ticket médio, vendas por categoria/canal/marca | Vendas |
| C02 | Marketing | Planeja campanhas e retenção | Conversão, CAC, ROAS, MER, LTV, recorrência | Marketing/Clientes |
| C03 | Logística | Gerencia entregas e transportadoras | Prazo de entrega, custo logístico, devoluções | Logística/Estoque |
| C04 | Compras/Estoque | Faz reposição e controla ruptura | Giro, cobertura, ruptura, estoque obsoleto | Logística/Estoque |
| C05 | Financeiro/controladoria | Controla rentabilidade e caixa | Receita líquida, margens, EBITDA, fluxo de caixa, PMR/PMP | Financeiro |
| C06 | Diretoria/executivos | Decide estratégia | Visão consolidada dos 4 Data Marts | Todos |
| C07 | Engenharia de dados e governança/DPO | Mantém dados, qualidade, acessos e conformidade com a LGPD | Metadados, linhagem, logs de acesso, classificação | Todos (metadados) |

### 2.3 Atores que produzem e consomem

| ID | Ator | Papel de consumidor | Papel de produtor |
|---|---|---|---|
| A01 | Cientista de dados | Consome dados curados e agregados | Devolve modelos, previsões de demanda e escores de cliente ao DW |

Marketing (C02) permanece como consumidor; seus segmentos e campanhas entram no DW via P09 (plataformas de mídia e CRM).

### 2.4 Mapa resumido ator → Data Mart

| Data Mart | Consumidores principais | Produtores que mais alimentam |
|---|---|---|
| Vendas | C01, C06 | P02, P03, P04, P05 |
| Marketing/Clientes | C02, C06 | P01, P02, P09 |
| Logística/Estoque | C03, C04, C06 | P06, P07, P10 |
| Financeiro | C05, C06 | P03, P05, P06, P07, P08, P09 |

## 3. Requisitos de comportamento

- **R1:** cada ator tem ID, tipo, função e dados associados (produz ou consome).
- **R2:** existem produtores e consumidores.
- **R3:** cada ator consumidor se liga a ao menos um Data Mart.
- **R4:** todo produtor deve alimentar ao menos um dado em F03.
- **R5:** nenhum ator é ligado a fornecedor ou tecnologia específica.
- **R6:** todos os atores aparecem no diagrama F08 com o mesmo ID e nome.

## 4. Erros e casos inválidos

- Ator sem função ou sem dado associado é inválido.
- Produtor sem dado correspondente em F03, ou consumidor sem Data Mart, é inconsistente.
- Ator no diagrama com nome diferente da tabela é inconsistente.
- Dado pessoal produzido por P01 sem regra de acesso por ator é sinalizado para F10.

## 5. Critérios de aceitação

- [ ] F02-CA01: há tabela de atores com tipo, função e dados produzidos/consumidos (R1).
- [ ] F02-CA02: existem produtores e consumidores, e todo ator aparece no diagrama F08 (R2, R6).
- [ ] F02-CA03: cada consumidor está ligado a pelo menos um Data Mart (R3).
- [ ] F02-CA04: cada produtor tem ao menos um conjunto de dados correspondente em F03 (R4).
- [ ] F02-CA05: os atores cobrem todos os canais de F01 (site, app, marketplaces, loja física).

## 6. Dependências

- **Depende de:** F01.
- **É usada por:** F03 (fontes), F04 (coleta), F06 (consumidores), F08 (diagrama), F10 (acesso).

## 7. Fora do escopo

Nomes de ferramentas ou fornecedores; estrutura organizacional detalhada; pessoas reais.

## 8. Questões em aberto

Nenhuma. Conjunto de atores validado pelo autor, incluindo A01 (Cientista de dados como produtor e consumidor) e C07 (engenharia de dados e governança/DPO).
