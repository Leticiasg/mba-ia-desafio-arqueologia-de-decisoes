# ADR-XXX: Sentry para monitoramento de erros

**Status:** Proposed
**Data:** 2019-09-10

## Contexto

Em 2019-09-10 Rafael Lima integrou o Sentry (pacote `sentry/sentry-laravel`) ao tratamento de exceções da aplicação, com o DSN lido do `.env` (commit `2bc64ae`, mensagem "sentry"). O commit não traz motivo. Um commit anterior, `abd9fdd` (2019-08-20, "log diario"), introduziu o log diário em arquivo; as fontes não dizem se os dois foram pensados em conjunto.

O Sentry segue como o monitoramento de erros em produção. O postmortem de 2022-04-12 lista "Sentry para erros" na infraestrutura da época, registra que às 10h14 o Sentry abriu o alerta do erro de coluna inexistente, que "detectou o problema em dois minutos" e agrupou os erros por mensagem, e que os erros 500 cessaram nele às 15h44. No Slack (#arquitetura), em 2022-04-12 Thiago Fonseca cita o Sentry cheio do mesmo erro e, em 2022-06-27, relata "Sentry tranquilo" após uma janela de sábado.

Needs Input: qual era o problema ou a necessidade em 2019 que levou à adoção.

## Opções consideradas

1. Sentry integrado ao Laravel (a escolhida).
2. Log em arquivo apenas: existia o log diário (`abd9fdd`), mas nenhuma fonte o apresenta como alternativa avaliada.

Needs Input: quais alternativas foram avaliadas (por exemplo outras ferramentas de erro) e por que foram descartadas; nenhuma fonte as menciona.

## Decisão

Adotar o Sentry, via `sentry/sentry-laravel`, como destino das exceções da aplicação, configurado por `config/sentry.php` e pelo DSN em variável de ambiente (`SENTRY_LARAVEL_DSN`). Em 2024-09-24 (`4e03756`, Thiago Fonseca) o pacote foi atualizado para a versão 4 e o `config/sentry.php` foi ampliado; o commit é de atualização de dependência e não muda a escolha. O `.env.example` traz `SENTRY_TRACES_SAMPLE_RATE=0`; o valor em produção não está nas fontes.

Needs Input: se é SaaS ou instalação própria, quem administra a conta e qual o plano.

## Consequências

Positivas:
- Segundo o postmortem de 2022-04-12, a detecção do incidente aconteceu em dois minutos e o agrupamento por mensagem apontou a causa (coluna ausente).
- A integração ocupa poucos arquivos (`config/sentry.php`, tratamento de exceções, `composer.json`, `.env.example`), conforme os commits `2bc64ae` e `4e03756`.

Negativas:
- A detecção de incidentes passa a depender do serviço Sentry; o postmortem o descreve como o canal que detectou o problema e nenhuma fonte cita outro canal de erro em produção.
- O postmortem lista como ação um alerta quando o mesmo erro passar de 500 eventos em 5 minutos (responsável Thiago Fonseca, prazo 2022-04-22). Esse alerta vive no Sentry e não no repositório. Needs Input: se a ação foi feita e onde o alerta está configurado (o Slack de 2022-04-20 confirma a ação do log do `tenants:migrate`, não a do alerta).

## Evidências

Commits (conferidos com `git cat-file -e`, presentes na `main`):
- `2bc64ae` (2019-09-10, Rafael Lima): integração inicial.
- `4e03756` (2024-09-24, Thiago Fonseca): `sentry-laravel` 4.
- `abd9fdd` (2019-08-20, Rafael Lima): log diário, contexto cronológico.

Arquivos (existentes no HEAD):
- `config/sentry.php`
- `app/Exceptions/Handler.php`
- `composer.json`
- `.env.example`

Rastros:
- `docs/postmortems/2022-04-12-deploy-travado.md` (infraestrutura, linha do tempo 10h14 e 15h44, "O que funcionou", tabela de ações).
- `contexto/slack/arquitetura.md` (mensagens de 2022-04-12 10:18 e 2022-06-27 09:10). Sobre a escolha em 2019 não há nada em `contexto/slack/` nem em `contexto/atas/`.
- `docs/adrs/mapping.md` (registra "sem discussão" para o Sentry).

## Notas

- Data: 2019-09-10 é a do primeiro registro e da implementação (`2bc64ae`). Outra data possível dentro da janela é 2024-09-24 (`4e03756`), mas é só atualização de versão; adotei a primeira por ser a da decisão.
- Status proposto: Accepted, pois o Sentry está em uso no HEAD (`composer.json` com `sentry/sentry-laravel` ^4.1, `config/sentry.php`) e no postmortem de 2022. Decisão final do status fica com quem revisa.
- Relações propostas (sem decidir): `migracao-vps-para-aws.md` (potential ADR) menciona o Sentry, e o postmortem de 2022 o lista na infraestrutura pós-migração. Nenhuma ADR formal existe ainda em `docs/adrs/generated/`.
