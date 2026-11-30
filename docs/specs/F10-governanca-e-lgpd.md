# F10 — Governança e LGPD (nível básico)

**Status:** validado pelo autor · **Onda:** 4 (semana 4) · **Prioridade:** Média · **Objetivos relacionados:** O4 e O6

## 1. Contexto

- **PRD:** [docs/prd/PRD.md](../prd/PRD.md), funcionalidade F10.
- **História:** H10 — Como encarregado de dados (DPO), quero ver as práticas básicas de governança e LGPD aplicadas aos dados de clientes, para garantir o tratamento responsável de dados pessoais.
- **Depende de:** [F02](F02-atores.md) (atores), [F03](F03-dados-simulados.md) (dados) e [F05](F05-camadas-do-dw.md) (camadas).
- **É usada por:** F09.
- **Escopo [Confirmado]:** aspectos básicos da Lei Geral de Proteção de Dados (Lei nº 13.709/2018) e de práticas de mercado. Este documento **não é parecer jurídico**; itens legais devem ser validados com o jurídico real da empresa.
- **Legenda:** **[Confirmado]** vem do autor; **[Proposta]** é suposição a validar.

## 2. Papéis e responsabilidades [Proposta]

| Papel | Quem (no cenário) | Responsabilidade |
|---|---|---|
| Controlador | Atacadão dos Esportes | Decide finalidades e meios do tratamento |
| Operadores | Gateway (P05), transportadoras (P06), marketplaces (P03), plataformas de mídia/CRM (P09) | Tratam dados em nome do controlador, sob contrato |
| Encarregado (DPO) | Dentro de C07 (governança) | Canal com titulares e com a autoridade; orienta a empresa |
| Dono do dado | Gestor da área de origem (ex.: Financeiro para `lancamento_financeiro`) | Responde pelo significado e uso do dado |
| Guardião técnico | Engenharia de dados (C07) | Qualidade, acesso, catálogo e retenção |

## 3. Classificação dos dados (F10-CA01)

| Tabela (F03) | Campos | Classificação | Tratamento |
|---|---|---|---|
| `cliente` | nome, cpf, email, cidade, uf | **Pessoal** (identificável) | Mascarar/pseudonimizar na Curada; ausente na Agregada |
| `cliente` | id_cliente, data_cadastro, canal_cadastro | Pessoal indireto (identificador) | Pseudonimizar o identificador na Curada |
| `evento_navegacao` | id_sessao, id_cliente | Pessoal quando há `id_cliente`; anônimo caso contrário | Pseudonimizar; retenção curta |
| `pedido`, `pagamento`, `entrega`, `devolucao` | ligados a `id_cliente` | Pessoal indireto | Pseudonimizar o vínculo; acesso restrito |
| `pagamento` | meio, valor, status | Financeiro, sem número de cartão | **Não armazenar** dados completos de cartão |
| `produto`, `fornecedor`, `estoque_*`, `gasto_midia`, `lancamento_financeiro`, `saldo_caixa_diario`, `comissao_marketplace` | — | Não pessoal (confidencial de negócio) | Acesso por perfil |

Dados pessoais **sensíveis** (saúde, biometria etc.) não são coletados no cenário **[Proposta]**.

**Ponto de atenção — crianças e adolescentes [Proposta]:** como a loja é acessível a todos os públicos, pode haver clientes menores de 18 anos. O tratamento de dados de crianças e adolescentes exige cuidados específicos (LGPD, art. 14), como consentimento de um responsável para crianças. O campo de data de nascimento não existe em F03 e **não será incluído [Confirmado]**; o tema fica como ponto de atenção.

## 4. Finalidade e base legal por tipo de dado [Proposta]

A empresa deve tratar dados pessoais só para finalidades definidas e informadas (princípios da finalidade, adequação e necessidade, LGPD art. 6º). Bases legais possíveis (LGPD art. 7º):

| Uso dos dados | Finalidade | Base legal sugerida |
|---|---|---|
| Pedido, pagamento, entrega, devolução | Cumprir a compra | Execução de contrato |
| Dados fiscais e financeiros | Cumprir obrigações legais | Obrigação legal ou regulatória |
| Análise de vendas e clientes (Data Marts) | Gestão do negócio, com dados pseudonimizados | Legítimo interesse |
| Campanhas e comunicação de marketing | Atrair e reter clientes | Consentimento ou legítimo interesse, conforme o caso |
| Navegação e personalização | Melhorar a experiência | Consentimento (cookies/rastreamento) |
| Modelos do cientista de dados (A01) | Previsão e segmentação | Legítimo interesse, com dados pseudonimizados |

## 5. Princípios aplicados à arquitetura [Proposta]

| Princípio | Aplicação |
|---|---|
| Minimização | Coletar só os campos necessários; Data Marts não expõem nome, CPF ou e-mail |
| Pseudonimização/mascaramento | Na Curada: identificador substituído por chave técnica; CPF e e-mail removidos ou tokenizados; na Agregada: sem identificadores diretos; `agg_cliente` usa só a chave pseudonimizada e segue as regras de acesso desta spec |
| Segurança | Criptografia em trânsito e em repouso; Raw com acesso mínimo; trilha de auditoria de acessos |
| Qualidade | Regras de validação no processamento (F04); registros rejeitados vão para tratamento |
| Transparência | Aviso de privacidade informa finalidades e compartilhamento com operadores |
| Prestação de contas | Registro das operações de tratamento e relatório de impacto (ver seção 8) |

## 6. Controle de acesso por perfil (F10-CA02)

Princípio do **menor privilégio**. "Mascarado" = sem identificadores diretos.

| Perfil (F02) | Raw | Curada | Agregada | Data Marts |
|---|---|---|---|---|
| C01 Comercial | — | — | Leitura | Vendas |
| C02 Marketing | — | — | Leitura | Marketing/Clientes (segmentos pseudonimizados) |
| C03 Logística | — | — | Leitura | Logística/Estoque |
| C04 Compras/Estoque | — | — | Leitura | Logística/Estoque |
| C05 Financeiro | — | Leitura (mascarada) | Leitura | Financeiro |
| C06 Diretoria | — | — | Leitura | Todos |
| A01 Cientista de dados | — | Leitura (mascarada) | Leitura | Todos; escreve modelos e escores |
| C07 Engenharia de dados e governança/DPO | Leitura e administração (justificada e auditada) | Leitura e administração | Leitura e administração | Administração e catálogo |

Reidentificação (ligar o identificador pseudonimizado ao cliente real) só ocorre no Raw ou em ambiente controlado, com justificativa e registro **[Proposta]**.

## 7. Retenção e descarte (F10-CA03)

Valores abaixo são **propostas** para ilustração; prazos reais dependem do jurídico e da área fiscal.

| Dado | Camada | Retenção sugerida | Depois do prazo |
|---|---|---|---|
| Pedidos, pagamentos e lançamentos (obrigação fiscal/legal) | Raw, Curada | 5 anos | Eliminar ou anonimizar |
| Cadastro de cliente ativo | Raw, Curada | Enquanto houver relação com o cliente | Eliminar ou anonimizar após inatividade (prazo **a definir**) |
| Eventos de navegação identificados | Raw, Curada | Curto (ex.: 6 meses) | Anonimizar ou agregar |
| Métricas agregadas sem dado pessoal | Agregada | Longo prazo | Manter |
| Dados de negócio não pessoais (estoque, mídia) | Todas | Conforme necessidade | Arquivar |

O descarte vale para todas as camadas, inclusive cópias e Data Marts.

## 8. Direitos do titular e documentação (F10-CA03)

**Direitos [Proposta]** (LGPD art. 18): confirmação do tratamento, acesso, correção, anonimização, bloqueio ou eliminação de dados desnecessários, portabilidade, informação sobre compartilhamento e revogação do consentimento.

**Como a arquitetura atende:**
1. O titular faz o pedido por um canal do encarregado (DPO).
2. O DPO localiza o titular pelo identificador (Raw) e usa a linhagem para achar todas as tabelas e camadas onde o dado aparece.
3. A correção ou eliminação é propagada para Curada, Agregada recalculada e Data Marts; exceções por obrigação legal são registradas.
4. A resposta e a ação ficam em trilha de auditoria.

**Documentação básica [Proposta]:**
- Registro das operações de tratamento (LGPD art. 37): quais dados, finalidade, base legal, compartilhamento e retenção.
- Relatório de impacto à proteção de dados (art. 38), quando exigido, para tratamentos de risco como perfilamento.
- Plano de resposta a incidentes de segurança, com comunicação à autoridade e aos titulares quando houver risco relevante (art. 48).
- Contratos com operadores (gateway, transportadoras, marketplaces, mídia) com cláusulas de proteção de dados.

## 9. Governança de dados (qualidade, catálogo, linhagem) [Proposta]

| Prática | Descrição |
|---|---|
| Catálogo e dicionário | Cada tabela e métrica documentada com dono, definição e classificação (base: F03 e F06) |
| Linhagem | Rastreia o caminho do dado: produtor → Raw → Curada → Agregada → Data Mart → consumidor |
| Qualidade | Regras de completude, unicidade, domínio e consistência (ex.: total do pedido = itens + frete); indicadores de qualidade monitorados |
| Gestão de mudanças | Alteração de layout de origem ou de fórmula de métrica é registrada e comunicada |
| Auditoria | Registro de quem acessou o quê, e quando |

## 10. Requisitos de comportamento

- **R1:** classificar os dados de F03 em pessoais e não pessoais.
- **R2:** definir papéis (controlador, operadores, DPO, dono do dado).
- **R3:** definir acesso por perfil de F02, com mascaramento nas camadas Curada e Agregada.
- **R4:** definir retenção e descarte por tipo de dado.
- **R5:** descrever o atendimento aos direitos do titular e a documentação básica.
- **R6:** descrever qualidade, catálogo e linhagem em nível conceitual.
- **R7:** manter nível básico, sem aprofundamento jurídico.

## 11. Erros e casos inválidos

- Dado pessoal de F03 sem classificação ou sem regra de acesso.
- Dado pessoal identificável na camada Agregada.
- Perfil de F02 sem regra de acesso.
- Retenção sem previsão de descarte.

## 12. Critérios de aceitação

- [ ] F10-CA01: há classificação dos dados de F03 em pessoais e não pessoais (seção 3).
- [ ] F10-CA02: há regras de acesso por perfil de ator (F02) e de mascaramento de dados pessoais nas camadas Curada e Agregada (seções 5 e 6).
- [ ] F10-CA03: há regras de retenção/descarte e menção aos direitos do titular, com finalidade/base legal por tipo de dado (seções 4, 7 e 8).
- [ ] F10-CA04: há papéis definidos, incluindo o encarregado (DPO) (seção 2).
- [ ] F10-CA05: há práticas de qualidade, catálogo e linhagem em nível conceitual (seção 9).

## 13. Fora do escopo [Confirmado]

Aprofundamento jurídico da LGPD, redação de contratos e políticas, certificações de segurança, ferramentas específicas.

## 14. Questões em aberto

Nenhuma. Modelo de acesso e retenções ilustrativas aprovados. Menores de idade: **não** será incluído campo de data de nascimento; permanece apenas como ponto de atenção (seção 3).
