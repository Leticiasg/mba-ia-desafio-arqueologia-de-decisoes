# Índice dos potenciais ADRs

Material de trabalho da investigação. O ponto de partida foi o `mapping.md` e uma análise por módulo do sistema, guardada em `potential-adrs/`. A tabela abaixo é o que ficou depois de cruzar essas análises com o código, com o histórico do git e com os rastros. Ela também registra o que foi decidido sobre cada candidato. As ADRs formais ficam nesta mesma pasta, com o nome `ADR-NNN-...`.

Pastas:

- `must-document/` e `consider/`: candidatos, por módulo;
- `descartados/`: casos avaliados que não pedem ADR.

Alguns candidatos aparecem em mais de um módulo. Nesses casos, a coluna "Arquivo base" indica qual análise foi usada.

## Candidatos que viram ADR (16)

A ordem é a da investigação. A coluna "ADR" mostra o arquivo final, com a numeração definitiva por data. Os rascunhos gerados a partir de cada candidato ficam em `generated/`.

| # | ADR | Decisão | Janela nas fontes | Porquê | Arquivo base (outros) |
|---|---|---|---|---|---|
| 1 | [ADR-002](ADR-002-monolito-laravel-com-painel-blade.md) | Monólito Laravel com painel Blade, sem front separado | `c5c258b`/`92b00f0` 2019-04-01 → `5a498bb` 2019-04-04 | ata de 2019-04-02 | `must-document/PAINEL/painel-blade-renderizado-no-servidor-sem-spa.md` |
| 2 | [ADR-001](ADR-001-postgresql-como-banco-de-dados.md) | PostgreSQL como banco | `c5c258b` 2019-04-01; ata de 2019-04-02 | Needs Input ("o Rafael já deixou configurado") | `must-document/INFRA/postgresql-como-banco-de-dados.md` |
| 3 | [ADR-003](ADR-003-um-schema-por-clinica.md) | Um schema por clínica | ata de 2019-04-02 → `47031f4` 2019-05-17 | ata de 2019-04-02 (advogado, LGPD) | `must-document/TENANCY/isolamento-por-schema-por-clinica-superado.md` (`HISTORICO/schema-por-clinica-no-postgres.md`) |
| 4 | [ADR-004](ADR-004-sentry-para-erros.md) | Sentry para erros | `2bc64ae` 2019-09-10 | Needs Input | `consider/INFRA/sentry-monitoramento-de-erros.md` |
| 5 | [ADR-005](ADR-005-lembretes-por-fila-no-redis.md) | Envio de lembretes por fila no Redis, com worker dedicado | Slack 2020-02-11 → `8142e75` 2020-02-27 | Slack de 2020-02-11 e 2020-02-12 | `must-document/LEMBRETES/envio-assincrono-de-lembretes-com-fila-redis.md` (`INFRA/redis-como-fila-e-worker-dedicado.md`, `HISTORICO/fila-redis-no-lugar-do-envio-sincrono-de-lembretes.md`) |
| 6 | [ADR-006](ADR-006-sms-pelo-twilio-atras-da-interface-de-canal.md) | Interface `CanalLembrete` com SMS pelo Twilio | Slack 2020-03-10 → `ecca671` 2020-03-16 | Slack de 2020-03-10 | `must-document/LEMBRETES/interface-canal-lembrete-para-trocar-canais-de-envio.md` + `consider/LEMBRETES/canal-sms-via-twilio.md` |
| 7 | [ADR-007](ADR-007-api-rest-versionada-na-url.md) | API REST versionada na URL (`/api/v1`), dentro do monólito | Slack 2021-02-17 → `4f09b9c` 2021-03-23 | Slack de 2021-02-17 | `must-document/API/api-rest-versionada-na-url.md` |
| 8 | [ADR-008](ADR-008-autenticacao-do-app-com-sanctum.md) | Autenticação do app por Sanctum, com token opaco por dispositivo | Slack 2021-02-17 → `e75f608` 2021-03-04 | Slack de 2021-02-17 | `must-document/API/api-autenticacao-sanctum-token-opaco-por-dispositivo.md` |
| 9 | [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md) | Migração da VPS para a AWS | `69b2887` 2021-05-11 → `3f8c39d` 2021-06-22 | Needs Input (só o anúncio no Slack de 2021-06-07) | `must-document/INFRA/migracao-vps-para-aws.md` (`HISTORICO/migracao-da-vps-para-aws.md`) |
| 10 | [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md) | Anexos no S3, com download por URL temporária | Slack 2021-08-10 → `6ac7756` 2021-08-24 | Slack de 2021-08-10 | `must-document/ANEXOS/anexos-em-s3-com-url-temporaria.md` (`HISTORICO/anexos-no-s3-e-sessao-no-redis-no-lugar-de-disco-local.md`) |
| 11 | [ADR-011](ADR-011-sessao-no-redis.md) | Sessão no Redis | Slack 2021-08-10 → `4e96d46` 2021-08-17 | Slack de 2021-08-10 | `consider/PAINEL/sessao-do-painel-no-redis.md` |
| 12 | [ADR-012](ADR-012-criptografia-de-campo-e-hash-do-cpf.md) | Criptografia de campo (CPF e notas clínicas) com hash HMAC do CPF para a busca | e-mail de 2022-05-03 → `0b019de` 2022-05-24 | e-mail da DPO; ata de 2022-05-20 | `must-document/PRIVACIDADE/criptografia-de-campo-cpf-e-notas-clinicas.md` + `must-document/PRIVACIDADE/hash-hmac-do-cpf-para-busca.md` |
| 13 | [ADR-013](ADR-013-schema-unico-com-tenant-id.md) | Schema único com `tenant_id` e escopo global | postmortem `a3612e0` 2022-04-14 → `827b1b7` 2022-06-28 | ata de 2022-05-20 × #geral de 2023-10-17 (divergência) | `must-document/TENANCY/unificacao-em-schema-unico-com-tenant-id-e-escopo-global.md` (`HISTORICO/unificacao-do-banco-com-tenant-id-e-escopo-global.md`) |
| 14 | [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md) | WhatsApp como canal principal, com fallback para SMS e opt-in | `174d1ba` 2023-09-05 → `16d93d2` 2023-09-12 | #geral de 2023-09-12 | `must-document/LEMBRETES/whatsapp-principal-com-fallback-sms-e-optin.md` |
| 15 | [ADR-015](ADR-015-whatsapp-pela-cloud-api-da-meta.md) | WhatsApp pela Cloud API da Meta, sem BSP | `174d1ba` 2023-09-05 → `16d93d2` 2023-09-12 | #geral de 2023-09-12 | `must-document/LEMBRETES/whatsapp-via-cloud-api-direta-da-meta-sem-bsp.md` |
| 16 | [ADR-016](ADR-016-remocao-do-canal-de-email.md) | Remoção do canal de e-mail dos lembretes | `16d93d2` 2023-09-12 → `5b4aca3` 2023-12-05 | Needs Input | `consider/LEMBRETES/remocao-do-canal-de-email-dos-lembretes.md` |

## Avaliados e descartados

Cada caso tem a justificativa pela regra dos 3 Es: a decisão precisa ser estrutural, evidente e estável.

| Candidato | Evidência | Arquivo |
|---|---|---|
| Busca com Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`, reverts `a9de541`, `307e564`, `c99efbb`; #geral de 2023-05-09 a 2023-06-07 | `descartados/INFRA/meilisearch-experimento-de-busca-de-pacientes.md` |
| Ajuste de timeout, tentativas e backoff do job | `83763e2`; Slack de 2024-03-12 | `descartados/LEMBRETES/ajuste-de-timeout-tries-e-backoff-do-job.md` |
| Hora da clínica no cálculo dos lembretes (bug dos lembretes 3h adiantados) | `81c9949`; #geral de 2022-11-08 | `descartados/LEMBRETES/hora-da-clinica-no-calculo-da-janela-de-lembretes.md` |
| Lembrete também para agendamento confirmado | `c068e49` | `descartados/LEMBRETES/lembrete-tambem-para-agendamento-confirmado.md` |
| Comando de conversão dos dados existentes | `1896d92` | `descartados/PRIVACIDADE/comando-de-conversao-dos-dados-existentes.md` |
| Evento de mudança de status do agendamento | `8aad4ed`, `9c5c3ab`, `3f24942` | `descartados/EVENTOS/evento-de-dominio-para-mudanca-de-status-do-agendamento.md` |
| Regras da agenda (sobreposição, feriados, fuso, lista de espera) | `0c9512e`, `20ed8e7`, `81c9949`, `7af58ab` | `descartados/AGENDA/` |
| Serviço de disponibilidade | `e3b2252`, `a09664a`, `8cd4f7d` | `consider/AGENDA/servico-de-dominio-disponibilidade.md` |
| Ambiente de desenvolvimento em docker-compose | `c5c258b` … `989d7cc` | `consider/INFRA/ambiente-de-desenvolvimento-docker-compose.md` |
| Duas instâncias atrás do balanceador | `69b2887`; Slack de 2021-08-10 | `must-document/INFRA/duas-instancias-atras-de-balanceador-e-app-stateless.md` |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; #geral de 2023-01-10 | sem arquivo |
| Postmortem do deploy travado (incidente) | `a3612e0` | sem arquivo |
| Upgrades de Laravel, PHP, Postgres e Redis | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`, `c83bd4a` | sem arquivo |
| MinIO trocado por s3mock; Mailhog removido | `23ac85a`, `9ca4b39` | sem arquivo |

## Correções feitas ao `mapping.md` durante a conferência

- O disco local `anexos` só sai de `config/filesystems.php` em `d7a7363` (2022-08-09), e não em `1eec607`/`4e96d46`.
- A janela do schema por clínica vai até `47031f4` (2019-05-17), e não até 2019-05-14.
- O `TrustProxies` recebeu `'*'` em `69b2887`, mas voltou a `null` no upgrade `40d1dc9`. No HEAD ele não confia no balanceador.
