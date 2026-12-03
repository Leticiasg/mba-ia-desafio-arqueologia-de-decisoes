# Decisões de arquitetura da Horalis

Estas são as decisões de arquitetura da Horalis de 2019 a 2023, reconstruídas a partir do código, do histórico do git e dos rastros guardados em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. Cada ADR cita os commits e os arquivos que a sustentam. Onde as fontes não dizem o porquê, a ADR marca **Needs Input** e diz o que falta saber.

## Linha do tempo

A numeração segue a data de cada ADR. A data é a de um commit ou rastro citado na própria ADR.

| Nº | Título | Status | Data | Relações |
|---|---|---|---|---|
| 001 | [PostgreSQL como banco de dados](ADR-001-postgresql-como-banco-de-dados.md) | Accepted | 2019-04-01 | |
| 002 | [Monólito Laravel com painel em Blade, sem front-end separado](ADR-002-monolito-laravel-com-painel-blade.md) | Accepted | 2019-04-02 | |
| 003 | [Um schema do PostgreSQL por clínica](ADR-003-um-schema-por-clinica.md) | Superseded | 2019-04-02 | superseded by 013; depends on 001 |
| 004 | [Sentry para monitorar erros da aplicação](ADR-004-sentry-para-erros.md) | Accepted | 2019-09-10 | |
| 005 | [Lembretes enviados por fila no Redis, com worker dedicado](ADR-005-lembretes-por-fila-no-redis.md) | Accepted | 2020-02-12 | |
| 006 | [SMS pelo Twilio, atrás de uma interface de canal de lembrete](ADR-006-sms-pelo-twilio-atras-da-interface-de-canal.md) | Accepted | 2020-03-10 | depends on 005; amended by 014 e 016 |
| 007 | [API REST para o app do paciente, versionada na URL e dentro do monólito](ADR-007-api-rest-versionada-na-url.md) | Accepted | 2021-02-17 | relates to 002 |
| 008 | [Autenticação do app com Sanctum, um token opaco por dispositivo](ADR-008-autenticacao-do-app-com-sanctum.md) | Accepted | 2021-02-17 | relates to 007 |
| 009 | [Migração da produção da VPS para a AWS](ADR-009-migracao-da-vps-para-a-aws.md) | Accepted | 2021-06-07 | |
| 010 | [Anexos no S3, com download por URL temporária](ADR-010-anexos-no-s3-com-url-temporaria.md) | Accepted | 2021-08-10 | depends on 009 |
| 011 | [Sessão do painel no Redis](ADR-011-sessao-no-redis.md) | Accepted | 2021-08-10 | depends on 005 e 009; relates to 010 |
| 012 | [Criptografia de campo para CPF e notas clínicas, com hash do CPF para a busca](ADR-012-criptografia-de-campo-e-hash-do-cpf.md) | Accepted | 2022-05-04 | |
| 013 | [Schema único com `tenant_id` e escopo global](ADR-013-schema-unico-com-tenant-id.md) | Accepted | 2022-05-20 | supersedes 003; depends on 012 |
| 014 | [WhatsApp como canal principal dos lembretes, com fallback para SMS](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md) | Accepted | 2023-09-12 | amends 006 |
| 015 | [WhatsApp pela Cloud API da Meta, sem intermediário (BSP)](ADR-015-whatsapp-pela-cloud-api-da-meta.md) | Accepted | 2023-09-12 | relates to 014 |
| 016 | [E-mail deixa de ser canal de lembrete](ADR-016-remocao-do-canal-de-email.md) | Accepted | 2023-12-05 | amends 006; relates to 014 |

## Relações entre as decisões

Cada seta é uma relação declarada nos metadados das ADRs, desenhada a partir da ADR que a declara (a que substitui, emenda, depende ou se relaciona). O par inverso (superseded by, amended by) fica na outra ADR e não ganha seta própria. A ADR substituída aparece tracejada.

```mermaid
flowchart TB
    ADR001["001 · PostgreSQL"]
    ADR002["002 · Monólito Laravel + Blade"]
    ADR003["003 · Schema por clínica"]
    ADR004["004 · Sentry"]
    ADR005["005 · Fila no Redis + worker"]
    ADR006["006 · SMS Twilio + interface de canal"]
    ADR007["007 · API REST /api/v1"]
    ADR008["008 · Sanctum"]
    ADR009["009 · VPS para AWS"]
    ADR010["010 · Anexos no S3"]
    ADR011["011 · Sessão no Redis"]
    ADR012["012 · Criptografia de campo + hash do CPF"]
    ADR013["013 · Schema único com tenant_id"]
    ADR014["014 · WhatsApp principal + fallback SMS"]
    ADR015["015 · WhatsApp pela Cloud API"]
    ADR016["016 · Fim do canal de e-mail"]

    ADR003 -->|depends on| ADR001
    ADR013 -->|supersedes| ADR003
    ADR013 -->|depends on| ADR012
    ADR006 -->|depends on| ADR005
    ADR014 -->|amends| ADR006
    ADR016 -->|amends| ADR006
    ADR015 -->|relates to| ADR014
    ADR007 -->|relates to| ADR002
    ADR008 -->|relates to| ADR007
    ADR010 -->|depends on| ADR009
    ADR011 -->|depends on| ADR005
    ADR011 -->|depends on| ADR009
    ADR011 -->|relates to| ADR010
    ADR016 -->|relates to| ADR014

    classDef superseded stroke-dasharray: 5 5
    class ADR003 superseded
```

## Candidatos descartados

Nem toda mudança do histórico é matéria de ADR. Cada candidato passou pelos 3 Es: a decisão precisa ser **estrutural** (muda como o sistema é construído ou integrado), **evidente** (alguém no futuro vai precisar entender o porquê) e **estável** (dura meses ou anos). Os casos abaixo falham em pelo menos um deles.

| Candidato | Evidência | Por que não vira ADR |
|---|---|---|
| Busca de pacientes com Laravel Scout + Meilisearch | `0494bd3`, `a08461f`, `8629f57` (2023-05-16 a 18); reverts `a9de541`, `307e564`, `c99efbb` (2023-06-06); `contexto/slack/geral.md`, 2023-05-09 e 2023-06-06 | Foi um teste combinado para durar duas semanas. O código entrou em 2023-05-16 e foi revertido em 2023-06-06, três semanas depois. Não é estável e nunca chegou a mudar a estrutura do sistema. Fica a lição registrada no Slack: para o volume atual, a busca no banco dá conta. |
| Deploy travado de 2022-04-12 | `a3612e0`; `docs/postmortems/2022-04-12-deploy-travado.md` | Não é estrutural nem estável: é um incidente de um dia, e o lugar dele é o postmortem. A decisão que ele motivou, o schema único, está na [ADR-013](ADR-013-schema-unico-com-tenant-id.md). |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf` (2023-01-10); `contexto/slack/geral.md`, 2023-01-10 | Não é estrutural: ferramenta de formatação é convenção de código e não muda como o sistema é construído. |
| Timeout, tentativas e backoff do job de lembrete | `83763e2`; `contexto/slack/arquitetura.md`, 2024-03-12 | Ajuste de valores de configuração depois de uma instabilidade do Twilio. Não é estrutural e pode mudar no próximo incidente. A fila em si está na [ADR-005](ADR-005-lembretes-por-fila-no-redis.md). |
| Lembretes saindo 3 horas adiantados | `81c9949`; `contexto/slack/geral.md`, 2022-11-08 | Não é estrutural: é a correção de um bug, em que o cálculo passou a usar o horário da clínica. |
| Lembrete também para agendamento confirmado | `c068e49` | Regra de negócio corrigida em poucos arquivos, sem mudança de contrato. Não é estrutural. |
| Comando `pacientes:criptografar` | `1896d92`; `app/Console/Commands/CriptografarDadosPacientes.php` | Não é estável: é um script de migração de dados, feito para rodar uma vez. A ordem "criptografar antes de unificar" é condição da [ADR-013](ADR-013-schema-unico-com-tenant-id.md), não decisão própria. |
| Evento de mudança de status do agendamento | `8aad4ed`, `9c5c3ab`, `3f24942` | Não é estrutural: é um padrão interno pequeno (um evento e dois listeners), barato de mudar e sem contrato externo. |
| Regras da agenda: sobreposição, feriados, fuso e lista de espera | `0c9512e`, `20ed8e7`, `81c9949`, `7af58ab` | Não são estruturais: são regras de negócio e configuração da agenda, e mudá-las não altera como o sistema é construído. |
| Serviço de disponibilidade | `e3b2252`, `a09664a`, `8cd4f7d` | Não é estrutural: é uma refatoração que organizou o código da agenda numa classe, sem mudar infraestrutura nem contrato. |
| Upgrades de Laravel, PHP e PostgreSQL | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`, `c83bd4a` | Não são estruturais: mantêm a versão das escolhas que já têm ADR, sem trocar de tecnologia. |
| MinIO trocado pelo s3mock e Mailhog removido do compose | `72295a3`, `23ac85a`, `9ca4b39` | Não são estruturais: ajustam só o ambiente de desenvolvimento, sem efeito em produção. |

## Material de trabalho

Os arquivos abaixo registram a investigação e não seguem o padrão `ADR-NNN-`:

- `mapping.md`: mapa do código, do histórico e dos rastros, por módulo;
- `potential-adrs-index.md` e `potential-adrs/`: candidatos avaliados por módulo, com o que foi decidido sobre cada um;
- `generated/`: rascunhos de onde as ADRs finais partiram.
