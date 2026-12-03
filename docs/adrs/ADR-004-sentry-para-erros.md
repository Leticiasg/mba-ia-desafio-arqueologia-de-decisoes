---
status: Accepted
date: 2019-09-10
---

# ADR-004: Sentry para monitorar erros da aplicação

- **Status:** Accepted
- **Data:** 2019-09-10

## Contexto

Em 2019-09-10, Rafael Lima integrou o Sentry ao tratamento de exceções do Laravel (`2bc64ae`, com a mensagem "sentry"). O commit acrescenta o pacote `sentry/sentry-laravel`, o `config/sentry.php` e o DSN no `.env.example`. Três semanas antes, `abd9fdd` tinha trocado o `LOG_CHANNEL` do `.env.example` para `daily`. As fontes não dizem se as duas mudanças foram pensadas juntas.

Nenhuma ata nem conversa de 2019 trata do assunto.

Needs Input: que problema ou necessidade levou à adoção em 2019.

## Opções consideradas

1. Sentry integrado ao Laravel.
2. Needs Input: que outras ferramentas, se alguma, foram avaliadas. Nenhuma fonte cita alternativa. O `.env.example` já apontava para o log diário, mas nada indica que ele tenha sido comparado ao Sentry.

## Decisão

As exceções da aplicação vão para o Sentry, configurado em `config/sentry.php`, com o DSN em variável de ambiente (`SENTRY_LARAVEL_DSN`). Em 2024-09-24, `4e03756` atualizou o pacote para a versão 4. A escolha continuou a mesma. O commit também trouxe valores padrão novos no `config/sentry.php`, como o rastreamento de jobs ligado.

Needs Input: se o Sentry é o serviço hospedado ou uma instalação própria, e quem administra a conta.

## Consequências

### Positivas

- No incidente de 2022-04-12, o Sentry "detectou o problema em dois minutos" e agrupou os erros por mensagem, o que mostrou de cara que faltava a coluna `convenio` (postmortem, seção "O que funcionou"). O fim dos erros 500 também foi confirmado por ele, às 15h44.
- A integração ocupa poucos arquivos: `composer.json`, `config/sentry.php`, `app/Exceptions/Handler.php` e `.env.example`.

### Negativas

- O alerta automático de erros depende de um serviço externo. As fontes também mostram erros percebidos por chamados de clientes (postmortem) e pela leitura do log (Slack, 2020-02-11).
- Uma das ações do postmortem foi criar um alerta para quando o mesmo erro passar de 500 eventos em 5 minutos. Esse alerta fica no Sentry, fora do repositório. Needs Input: se a ação foi feita. O Slack de 2022-04-20 confirma outra ação do postmortem, mas não essa.

## Evidências

- Commits: `2bc64ae` (2019-09-10, integração do Sentry), `abd9fdd` (2019-08-20, `LOG_CHANNEL=daily` no exemplo), `4e03756` (2024-09-24, `sentry-laravel` 4).
- Arquivos: `config/sentry.php`, `app/Exceptions/Handler.php`, `composer.json`, `.env.example`.
- Rastros: `docs/postmortems/2022-04-12-deploy-travado.md` (contexto da infraestrutura, linha do tempo, "O que funcionou", ações); `contexto/slack/arquitetura.md` (2020-02-11, 2022-04-12, 2022-04-20, 2022-06-27). Não há rastro da escolha em 2019.
- A data é a do commit `2bc64ae`, único registro da decisão.
