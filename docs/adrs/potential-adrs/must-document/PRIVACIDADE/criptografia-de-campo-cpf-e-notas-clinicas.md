# Potential ADR: Criptografia em nível de campo para CPF e notas clínicas (cast `encrypted` do Laravel)

**Module**: PRIVACIDADE
**Category**: Security
**Priority**: Must Document (Score: 120)
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Primeiro registro**: 2022-05-03, e-mail da DPO (Paula Mendes) a Rafael Lima e Helena Duarte, após call em 2022-05-02 (a call não tem ata; só é citada no e-mail: "call de ontem").
- **Aceite registrado**: 2022-05-04, resposta de Rafael Lima no mesmo e-mail.
- **Último commit que implementa**: `0b019de` (2022-05-24, testes). O código de produção do cast é `1be1d22` (2022-05-10); o backfill é `1896d92` (2022-05-17). `827b1b7` (2022-06-28) só adaptou o comando de conversão à remoção do schema por clínica.
- Estável desde então (nenhum commit posterior muda o cast, conferido com `git log` em `Paciente.php`/`Agendamento.php`: só mudanças alheias, como opt-in de WhatsApp em `e1dc55f`).

## Hashes que sustentam (conferidos com `git cat-file -e`)

| Hash | Data | Autor | Papel |
|---|---|---|---|
| `1be1d22` | 2022-05-10 | Rafael Lima | cast `encrypted` em `Paciente.cpf` e `Agendamento.notas_clinicas`; migration que muda `cpf` para `text` |
| `1896d92` | 2022-05-17 | Rafael Lima | comando `pacientes:criptografar` (converte dados antigos) |
| `0b019de` | 2022-05-24 | Marcos Teixeira | `CriptografiaTest` e `HashCpfTest` |
| `827b1b7` | 2022-06-28 | Rafael Lima | adapta o comando ao schema único (contexto, não decisão) |

## Rastro de onde sai o porquê

- `contexto/emails/2022-05-03-dpo-criptografia.md` (fonte primária do motivo).
- `contexto/atas/2022-05-20-reuniao-tenancy.md`, seção "Condição para a migração" (formaliza a exigência).
- Sem rastro no Slack (`contexto/slack/arquitetura.md` não menciona criptografia de campos) e sem mensagem de commit explicando (os commits são só `feat:`/`chore:`/`test:` de uma linha).

## Existing ADR Context

Não há ADRs gerados ainda (`docs/adrs/generated/` não existe). Relacionada ao módulo TENANCY (decisão de unificar por `tenant_id`, ata 2022-05-20), da qual esta foi declarada condição prévia.

---

## What Was Identified

`cpf` de `Paciente` e `notas_clinicas` de `Agendamento` são gravados criptografados pela aplicação, campo a campo, com o cast `encrypted` do Laravel (`app/Models/Paciente.php`, `app/Models/Agendamento.php`). A coluna `cpf` passou de `varchar(14)` a `text` para caber o texto cifrado. Os dados anteriores foram convertidos por um comando de uso único (ver arquivo descartado de conversão).

O momento é o fato central: a decisão nasceu como resposta da DPO à consulta sobre unificar as bases por clínica numa só (`tenant_id`). Até então o isolamento por schema era o controle de LGPD citado em `docs/ARQUITETURA.md` (atribuído ao advogado, ata de 2019-04-02). A criptografia de campo foi o controle compensatório. Em git, o cast (05-10) precede o escopo global de tenant (`396964c`, 2022-06-07), o que bate com a exigência de ordem.

## Por que o motivo (versões das fontes)

- **Versão da DPO (e-mail 2022-05-03)**: notas clínicas são dado de saúde (sensível) e CPF é identificador; com tudo numa base só, perde-se a proteção que "vem de graça" pela separação; a criptografia em repouso do RDS "protege contra outro tipo de risco" (disco ou backup), não contra acesso pela aplicação, consultas ou rotinas com acesso ao banco, nem contra consulta mal escrita que traga registros de outra clínica.
- **Versão da ata de 2022-05-20**: repete como condição para a unificação ("a separação física deixa de existir, o que aumenta o peso dos dados sensíveis em texto claro"). Atribui a exigência à DPO. Não acrescenta motivo próprio.
- **Versão de `docs/ARQUITETURA.md`**: não menciona criptografia; atribui a proteção LGPD ao isolamento por schema, o que está desatualizado desde `827b1b7` (2022-06-28). Rastro desatualizado, não é motivo desta decisão.
- Não há divergência de motivo entre as fontes que tratam do tema; há divergência de estado (ARQUITETURA.md desatualizado) e de data (abaixo).

## Divergências entre fontes

- A ata de 2022-05-20 diz que casts e `cpf_hash` "já estão em produção desde 17/05". O git mostra o cast em `1be1d22` (05-10) e o hash em `98ff77d` (05-12); 17/05 é a data de `1896d92` (backfill). Não é possível confirmar pelo repositório qual deploy colocou o quê em produção. Needs Input: data real de deploy de cada commit.
- A ata de 2022-05-20 já trata o código como em produção, mas os testes (`0b019de`) são de 2022-05-24, depois da ata. Needs Input: se o código foi para produção sem testes ou se havia testes fora do histórico.

## Alternativas

- Observadas nas fontes: (a) confiar só na criptografia em repouso do RDS, rejeitada pela DPO no e-mail (item 2); (b) unificar primeiro e "criptografar depois", rejeitada pela DPO (item 4). Não há registro de comparação com outras formas de criptografia (por exemplo criptografia no banco, pgcrypto, ou KMS).
- **Needs Input**: por que o cast `encrypted` do Laravel e não outra abordagem; quem escolheu e se alternativas foram avaliadas. As fontes só dizem que a ata cita o cast pelo nome, sem justificar.

## Consequências observáveis (no código; não são motivos declarados)

- Colunas cifradas não são pesquisáveis por SQL (a DPO antecipa isso; a mitigação é o outro ADR, `cpf_hash`).
- `Paciente::$hidden` oculta `cpf` e `cpf_hash`.
- Qualquer escrita via `DB::table` ignora o cast (o comando de conversão faz isso de propósito; ver nota em TENANCY sobre `DB::table`).
- A chave do cast é a `APP_KEY` do Laravel (comportamento padrão do framework, não decisão registrada). **Needs Input**: onde a `APP_KEY` de produção é guardada, quem tem acesso, e se existe plano de rotação. O e-mail diz que a chave deve ficar "separada do banco"; as fontes não dizem como foi feito.

## Por que merece um ADR (3 Es)

- **Estrutural**: sim; define como dado sensível é gravado em todo o sistema (2 models, controllers, views, comando).
- **Evidente**: sim; quem for mexer em busca por CPF, exportação, relatório ou migration precisa saber que a coluna é texto cifrado.
- **Estável**: sim; sem mudanças desde 2022-05 (cerca de 4 anos).
- Score: base 70 (infraestrutura de domínio crítica: dado de saúde) + escopo 15 + custo de mudança 20 (re-cifrar tudo, rotacionar chave) + conhecimento do time 15 = 120.

## Evidence Found in Codebase

### Key Files
- [`app/Models/Paciente.php`](../../../../../app/Models/Paciente.php) - cast `'cpf' => 'encrypted'` e `$hidden`
- [`app/Models/Agendamento.php`](../../../../../app/Models/Agendamento.php) - cast `'notas_clinicas' => 'encrypted'`
- [`database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`](../../../../../database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php)
- [`tests/Feature/CriptografiaTest.php`](../../../../../tests/Feature/CriptografiaTest.php) - verifica que o valor bruto no banco não contém o texto claro

### Impact Analysis
- Introduzido: 2022-05-10 (`1be1d22`); 4 commits em 2022-05, mais `827b1b7` em 2022-06.
- Temas dos commits: "criptografia de cpf e notas clínicas", "comando para criptografar dados existentes", "test: criptografia de campos".

## Questions to Address in ADR (if created)

- Onde e como a `APP_KEY` de produção é guardada e rotacionada? (Needs Input)
- Por que o cast do Laravel e não outra técnica? (Needs Input)
- A atualização do RIPD pedida pela DPO foi feita? (Needs Input; nenhuma fonte confirma)
- Restrição de acesso direto ao banco de produção, também recomendada pela DPO, foi implementada? (Needs Input)

## Related Potential ADRs
- [Hash HMAC do CPF para busca](./hash-hmac-do-cpf-para-busca.md)
- TENANCY: unificação por `tenant_id` (potential ADR do módulo TENANCY)
- [Comando de conversão (descartado)](../../descartados/PRIVACIDADE/comando-de-conversao-dos-dados-existentes.md)
