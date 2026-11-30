# ADR 0008 — Mascaramento e pseudonimização na passagem Raw → Curada

- **Status:** Aceita
- **Funcionalidades:** F10, F04, F05, F09

## Contexto

`cliente` e `evento_navegacao` contêm dados pessoais (nome, CPF, e-mail, cidade/UF). A LGPD exige minimização e segurança (dor D06). Quase nenhum consumidor precisa identificar a pessoa.

## Decisão

Dados pessoais identificáveis existem apenas na **Raw**, com acesso mínimo e auditado. O processamento aplica **mascaramento/pseudonimização** ao gerar a Curada: identificador por chave técnica, CPF e e-mail removidos ou tokenizados. A Agregada não tem identificadores diretos (`agg_cliente` usa só a chave pseudonimizada, que segue sendo dado pessoal e tem acesso controlado). Reidentificação só na Raw ou em ambiente controlado, com justificativa e registro.

## Alternativas consideradas

- **Mascarar só na visualização:** deixa o dado exposto nas camadas e amplia o controle de acesso necessário.

## Consequências

- (+) Menor exposição e controle de acesso mais simples.
- (−) Atender direitos do titular exige linhagem para localizar o dado em todas as camadas.
