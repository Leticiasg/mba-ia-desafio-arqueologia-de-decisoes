# Potential ADR: Sentry para monitoramento de erros

**Module**: INFRA
**Category**: Observabilidade
**Priority**: Consider (Score: 85)
**Date Identified**: 2026-12-01

**Janela da decisão**: 2019-09-10 (`2bc64ae`, primeiro registro e implementação) até 2024-09-24 (`4e03756`, `sentry-laravel` 4 e `config/sentry.php` ampliado; só atualização de versão).

---

## What Was Identified
Em 2019-09-10 Rafael Lima integrou o Sentry (`sentry/sentry-laravel`) ao `Handler` de exceções, com DSN pelo `.env`. O Sentry segue como o monitoramento de erros em produção: o postmortem de 2022 o cita como o que "detectou o problema em dois minutos" e lista como ação um alerta de 500 eventos em 5 minutos (configuração que vive no Sentry, não no repo). O commit não traz motivo e nenhum canal o discute.

## Why This Might Deserve an ADR
- **Impact**: único canal de erro confirmado; a detecção de incidentes depende dele.
- **Trade-offs**: sem rastro. Needs Input.
- **Temporal Context**: estável 7 anos.
- Fraqueza como ADR: escolha de ferramenta de SaaS, trocável com baixo custo (poucos arquivos: `config/sentry.php`, `app/Exceptions/Handler.php`, `composer.json`). Por isso fica em "consider". Os 3 Es: estrutural fraco, evidente médio, estável sim. Aceitável se o time tratar observabilidade como uma decisão só (Sentry + logs + health).

## Evidence Found in Codebase
- [`config/sentry.php`](../../../../../config/sentry.php), [`app/Exceptions/Handler.php`](../../../../../app/Exceptions/Handler.php) (usa `Sentry\Laravel\Integration`), [`composer.json`](../../../../../composer.json) (`sentry/sentry-laravel ^4.1`), [`.env.example`](../../../../../.env.example) (`SENTRY_LARAVEL_DSN`, `SENTRY_TRACES_SAMPLE_RATE=0`).
- Commits conferidos na `main`: `2bc64ae` (2019-09-10), `4e03756` (2024-09-24). `abd9fdd` (2019-08-20, log diário) é irmão cronológico.
- Rastros: `docs/postmortems/2022-04-12-deploy-travado.md` (contexto, 10h14 e "O que funcionou", ações de alerta); nada em `contexto/slack/*` e `contexto/atas/*` sobre a escolha.
- Divergência: nenhuma. Observação: o `.env.example` põe `SENTRY_TRACES_SAMPLE_RATE=0` (tracing desligado no exemplo); valor de produção desconhecido.

## Questions to Address in ADR (if created)
- Needs Input: por que Sentry (SaaS ou self-hosted? alternativas como Bugsnag, Flare, log em arquivo)?
- Needs Input: quem administra a conta, qual o plano, onde está o alerta de 500 eventos em 5 min (ação do postmortem, prazo 2022-04-22; sem confirmação de que foi feito).

## Related Potential ADRs
`migracao-vps-para-aws.md`.
