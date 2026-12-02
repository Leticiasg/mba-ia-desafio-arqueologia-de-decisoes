# Mapeamento da Arquitetura do Horalis (Fase 1)

Convenções de citação deste arquivo:

- `contexto/...`, `docs/...`: rastro (fonte que pode estar incompleta ou errada).
- `caminho/no/repo`: afirmação conferida no código do HEAD (`683762f`).
- `abc1234`: hash curto de commit (git).
- "Needs Input": as fontes não respondem; não foi inventado motivo.

## Visão geral do projeto

- **Nome**: Horalis. SaaS de agendamento para clínicas (`composer.json`: "Agendamento para clínicas"; `contexto/atas/2019-04-02-kickoff-tecnico.md`).
- **Tipo**: monólito Laravel com telas Blade renderizadas no servidor e uma API REST versionada (`routes/web.php`, `routes/api.php`).
- **Linguagem/framework no HEAD**: PHP 8.2, Laravel 10 (`composer.json`, `40d1dc9`). Começou em Laravel 5.8 (`c5c258b`), passou por 6 (`5f57d55`), 8 (`2069974`), 9 (`9cae2ef`) e 10 (`40d1dc9`).
- **Histórico**: 163 commits, 2019-04-01 a 2025-11-18 (mais dois de documentação em 2026: `c6caa5f`, `683762f`). Autores: Juliana Prado (44), Marcos Teixeira (37), Rafael Lima (34), Beatriz Nogueira (21), Thiago Fonseca (18), Camila Rocha (8), e PierryMedeiros (1, `683762f`, documentação de 2026).
- **Clientes do sistema**: recepção e profissionais pelo painel Blade; pacientes pelo app mobile, que consome `/api/v1` e não está no repositório (`contexto/slack/arquitetura.md`, 2021-02-17; `README.md`).

## Aviso sobre as fontes (leia antes de usar o mapa)

`docs/ARQUITETURA.md` (última atualização jul/2019, `dd800dc`) está desatualizado em quase tudo que não é a base Laravel/Blade/Postgres. Divergências conferidas contra o código:

| O doc de 2019 diz | O que o código/git mostra |
|---|---|
| Um schema Postgres por clínica; middleware `DefinirSchemaTenant`; `tenants:migrate`, `tenants:criar` | Removidos em `827b1b7` (2022-06-28). Hoje: schema único com `tenant_id` (`app/Tenancy/*`, `app/Http/Middleware/IdentificarTenant.php`) |
| Lembrete por e-mail, síncrono, comando `lembretes:enviar` a cada 10 min | Fila Redis + job (`d79772d`, `2fb26b9`); canais WhatsApp/SMS (`16d93d2`); canal e-mail removido (`5b4aca3`) |
| Anexos em disco local `storage/app/anexos` | S3 com URL temporária (`1eec607`, `app/Anexos/ArmazenamentoAnexos.php`) |
| Sessão em arquivo | Redis (`4e96d46`, `.env.example`: `SESSION_DRIVER=redis`) |
| VPS única, deploy com `scripts/deploy.sh`, mailhog no dev | Script removido em `cad4e26`; mailhog removido em `9ca4b39`; produção em AWS segundo Slack (ver INFRA) |
| "Próximos passos": app em React Native com API GraphQL; microsserviço de agenda em 2020 | Nenhum rastro de GraphQL ou microsserviço no código ou no git. A API é REST (`routes/api.php`). Tratar como intenção não realizada |
| "Pacientes não acessam o sistema" | Desde 2021 acessam por app via `/api/v1` (`4381c6b`, `e75f608`) |

`docs/postmortems/2022-04-12-deploy-travado.md` descreve a infra de abril/2022 (RDS, duas instâncias atrás de balanceador, worker, ElastiCache, Sentry). Isso não é verdade do HEAD em tudo: o schema por clínica descrito nele não existe mais.

Conflito de motivo registrado no material: `contexto/slack/geral.md` (2023-10-17) atribui a unificação do banco à economia no RDS; `contexto/atas/2022-05-20-reuniao-tenancy.md` diz que a economia foi efeito colateral e que "o motivo é o deploy" (Rafael pediu para não vender como economia). Candidato forte a divergência a registrar na ADR de tenancy.

## Notas de contexto (de `contexto/`)

**Arquivos analisados**: `contexto/LEIA-ME.md`, `contexto/slack/arquitetura.md`, `contexto/slack/geral.md`, `contexto/atas/2019-04-02-kickoff-tecnico.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`. Também lidos: `docs/ARQUITETURA.md`, `docs/postmortems/2022-04-12-deploy-travado.md`.

**Limites declarados pela fonte** (`contexto/LEIA-ME.md`): material incompleto; há decisões sem a discussão que levou a elas; para algumas "ninguém lembra o motivo"; mensagens de chat são de memória.

**Padrões e decisões citados nos rastros**:

- Monólito Laravel + Blade; alternativa Node + SPA React descartada por falta de experiência e prazo (ata 2019-04-02).
- Schema por clínica por orientação do advogado/LGPD; alternativa `clinica_id` descartada (ata 2019-04-02).
- Fila Redis + worker dedicado; `database` e SQS descartados (slack/arquitetura 2020-02-12).
- Interface `CanalLembrete`; SMS via Twilio por faltas altas (slack/arquitetura 2020-03-10).
- API REST `/api/v1` com versão na URL e Sanctum (JWT descartado) (slack/arquitetura 2021-02-17).
- Anexos no S3 com URL pré-assinada e sessão no Redis, após incidente com a segunda instância (slack/arquitetura 2021-08-10).
- Criptografia de campo (`cpf`, `notas_clinicas`) + `cpf_hash` por exigência da DPO, antes da unificação (email 2022-05-03; ata 2022-05-20).
- Unificação em schema único com `tenant_id` + escopo global; paralelizar migrations, banco por clínica e RLS descartados (ata 2022-05-20).
- Teste de Meilisearch/Scout revertido (slack/geral 2023-05-09 a 2023-06-07).
- WhatsApp (Cloud API direta, sem BSP) como canal principal, SMS fallback (slack/geral 2023-09-12).
- Ajuste de timeout/tries/backoff do job após instabilidade do Twilio (slack/arquitetura 2024-03-12).

**Lacunas entre rastros e código (candidatas a Needs Input)**:

- Migração VPS para AWS (RDS, ElastiCache): citada só como fato em `contexto/slack/arquitetura.md` (2021-06-07) e no postmortem; sem motivo, sem alternativas, sem commit de infra de produção no repositório (só `cad4e26` remove o deploy da VPS e `69b2887` ajusta para balanceador).
- Remoção do canal de e-mail dos lembretes (`5b4aca3`, 2023-12-05, Juliana): nenhuma discussão encontrada. O commit só apaga `app/Lembretes/Canais/EmailCanal.php`.
- Eventos de status do agendamento e listeners (`8aad4ed`, `9c5c3ab`): sem discussão nos rastros.
- Lista de espera (`7af58ab`, `3f24942`): sem discussão. O listener `AvisarListaEspera` só grava `avisado_em` e escreve log, não envia nada (`app/Listeners/AvisarListaEspera.php`).
- Extração do serviço `Disponibilidade` (`e3b2252`, 2025-01-21): sem discussão.
- Sentry (`2bc64ae`, 2019-09-10) e health check (`3f8c39d`): sem discussão.
- Escolha de Postgres ("o Rafael já deixou configurado", ata 2019-04-02) e de Redis versus alternativas: Redis tem discussão; Postgres não tem alternativas registradas.

## Stack tecnológica (HEAD)

| Camada | Tecnologia | Evidência |
|---|---|---|
| Linguagem/framework | PHP 8.2, Laravel 10 | `composer.json`, `docker/Dockerfile` (php:8.2-fpm) |
| Front | Blade server-side, CSS simples, sem build de JS | `resources/views/*`, `public/css/painel.css`, `92b00f0` |
| API | REST em `/api/v1`, Laravel Sanctum (token opaco no banco) | `routes/api.php`, `config/sanctum.php`, `4381c6b` |
| Banco | PostgreSQL (16 no compose) | `docker-compose.yml`, `c83bd4a` |
| Fila/cache/sessão | Redis via predis; fila `notificacoes` | `.env.example`, `docker-compose.yml`, `config/queue.php` |
| Armazenamento de arquivos | S3 (adobe/s3mock no dev) com URL temporária de 10 min | `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php` |
| Lembretes | WhatsApp Cloud API (Meta) com fallback SMS (Twilio) | `app/Lembretes/*`, `config/lembretes.php` |
| Erros | Sentry (`sentry/sentry-laravel` 4) | `composer.json`, `config/sentry.php`, `4e03756` |
| Web | nginx + PHP-FPM | `docker/nginx/default.conf`, `docker/Dockerfile` |
| Formatação | Laravel Pint | `pint.json`, `d179407` |
| Testes | PHPUnit 10, banco `horalis_test` | `phpunit.xml`, `docker/postgres/criar-banco-testes.sql`, `5bedfc9` |

Dev (`docker-compose.yml`): nginx, app (php-fpm), worker (`queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`), scheduler (`schedule:work`), postgres, redis, s3 (adobe/s3mock). Sem mailhog, sem Meilisearch.

## Módulos do sistema

### Índice de módulos

1. **TENANCY** - Isolamento multi-clínica (hoje: `tenant_id` + escopo global)
2. **AGENDA** - Disponibilidade, agendamentos, bloqueios, feriados, lista de espera
3. **LEMBRETES** - Fila, canais WhatsApp/SMS, fallback
4. **API** - API REST v1 do app do paciente e autenticação por token
5. **PAINEL** - Painel web Blade e login da equipe
6. **ANEXOS** - Upload e download de arquivos no S3
7. **PRIVACIDADE** - Criptografia de campos e hash de CPF
8. **EVENTOS** - Evento de mudança de status e listeners
9. **INFRA** - Contêineres, ambiente de dev, produção na AWS, observabilidade
10. **HISTORICO** - Módulos e mecanismos que existiram e foram removidos (não são código vivo)

---

### TENANCY: Isolamento multi-clínica

**Propósito**: garantir que dados de uma clínica não apareçam para outra.
**Localização**: `app/Tenancy/*`, `app/Http/Middleware/IdentificarTenant.php`, `app/Models/Tenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`, `tests/Feature/Tenancy/*`.
**Componentes**: `TenantContext` (tenant corrente, singleton em `AppServiceProvider`), `BelongsToTenant` (trait que adiciona `TenantScope` e preenche `tenant_id` no `creating`), `TenantScope`, middleware `IdentificarTenant` (alias `tenant` em `app/Http/Kernel.php`; usa `$request->user()->tenant_id`, aborta 401/403).
**Tecnologias**: Eloquent global scope, Postgres schema `public`.
**Dependências**: Laravel auth (web) e Sanctum (API). Usado por todos os models de negócio.
**Padrões**: multi-tenancy por coluna discriminadora com filtro na aplicação.
**Pontos de atenção (código)**: `app/Console/Commands/CriptografarDadosPacientes.php` usa `DB::table` direto, fora do escopo global. `AvisarListaEspera` filtra `tenant_id` manualmente. A ata de 2022-05-20 previa revisão obrigatória de `DB::table` e `withoutGlobalScopes`.
**Linha do tempo (git)**:
- 2019-04-02: decisão do schema por clínica (ata kickoff).
- 2019-05-06 a 2019-05-14: `3b304c1` (wip), `7a4da6a` (middleware com `search_path`), `797ec44` (`tenants:migrate`), `47031f4` (`tenants:criar`).
- 2022-04-12: incidente (`docs/postmortems/2022-04-12-deploy-travado.md`), `a3612e0`, `d2bbdab`.
- 2022-05-03/04: e-mail da DPO como condição da unificação.
- 2022-05-20: ata escolhe `tenant_id` + escopo global.
- 2022-06-07 a 2022-06-28: `396964c` (escopo global), `e75b0d0` (`IdentificarTenant`), `08fab1a` (tabelas no `public` com `tenant_id`), `f60eb60` (comando de cópia), `f61f605` (testes de isolamento), `827b1b7` (remove schema por clínica), janela de sábado concluída segundo `contexto/slack/arquitetura.md` (2022-06-27).
- 2022-07-12: `9356b12` troca o `IdentificarTenantPorCabecalho` (header `X-Clinica`) por tenant do dono do token na API.
- 2022-08-09: `d7a7363` remove `UnificarSchemas`.
**Escopo**: Médio, cerca de 5 arquivos de código + 3 de teste.

### AGENDA: Agenda e agendamentos

**Propósito**: profissionais, serviços, disponibilidades, bloqueios, feriados, agendamentos, lista de espera, relatório de faltas.
**Localização**: `app/Agenda/Disponibilidade.php`, `app/Models/{Agendamento,Profissional,Servico,Disponibilidade,Bloqueio,ListaEspera,Paciente}.php`, `app/Http/Controllers/{Agenda,Agendamento,Profissional,Paciente,ListaEspera}Controller.php`, `config/feriados.php`, `app/Console/Commands/RelatorioFaltas.php`.
**Tecnologias**: Eloquent, Carbon (fuso por clínica via `Tenant::agora()` com coluna `timezone`).
**Padrões**: serviço de domínio `Disponibilidade` extraído dos controllers (`e3b2252`, usado também pela API em `8cd4f7d`); sem sobreposição de agendamentos do mesmo profissional (`conflita()`); status agendado, confirmado, cancelado, faltou, realizado (`fc66a73`).
**Histórico**: bloqueios (`594b7f2`), feriados (`20ed8e7`), teleconsulta (`e28ebbc`), convênio (`bc6e413`), lista de espera (`7af58ab`, `9a2bd0e`, `3f24942`).
**Escopo**: Grande, cerca de 25 arquivos.

### LEMBRETES: Lembretes de consulta

**Propósito**: avisar o paciente da consulta com 24 h de antecedência.
**Localização**: `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/*`, `app/Lembretes/Canais/{WhatsAppCloud,SmsTwilio,LogCanal}.php`, `config/lembretes.php`, `app/Console/Kernel.php` (`lembretes:enfileirar` a cada 10 min, `withoutOverlapping`).
**Componentes**: comando que seleciona e despacha 1 job por agendamento com lock de cache (`Cache::add`, `8142e75`); job na fila `notificacoes` (`$tries=3`, `$timeout=30`, `$backoff=[30,120,300]`, `83763e2`); interface `CanalLembrete`, `CanalComFallback`, `FabricaDeCanais`; canal só envia por WhatsApp se `aceita_whatsapp` (`e1dc55f`).
**Tecnologias**: Redis queue, Guzzle (Cloud API), Twilio.
**Padrões**: strategy/chain of responsibility com fallback.
**Linha do tempo**: e-mail síncrono (`2187466`, 2019-06-04), fila Redis (`2fb26b9`, `d79772d`, `e4cf1d5`, fev/2020), interface de canal (`850b301`) e SMS (`8aad430`, mar/2020), WhatsApp principal (`174d1ba`, `16d93d2`, set/2023), e-mail removido (`5b4aca3`, dez/2023), ajuste de retries (`83763e2`, mar/2024). Bug de fuso corrigido em `81c9949` (2022-11-08).
**Escopo**: Médio, cerca de 12 arquivos.

### API: API REST v1 (app do paciente)

**Propósito**: ver horários livres, marcar, listar, cancelar e reagendar agendamentos pelo app.
**Localização**: `routes/api.php`, `app/Http/Controllers/Api/V1/*`, `app/Http/Resources/AgendamentoResource.php`, `config/sanctum.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`, `tests/Feature/Api/*`.
**Padrões**: REST, versão na URL, token opaco por dispositivo (`createToken($dados['dispositivo'])`), login do paciente com `email`, `senha` e `clinica` (slug). Observação: `routes/api.php` expõe `GET /horarios`, `GET/POST /agendamentos` e `DELETE /agendamentos/{id}`; o reagendamento (`09c6423`) não é rota própria: é o campo opcional `reagendar_de` em `POST /agendamentos` (`app/Http/Controllers/Api/V1/AgendamentoController.php`).
**Linha do tempo**: decisão em 2021-02-17 (slack); `4381c6b` (Sanctum, 2021-03-02), `e75f608`, `c1f87bc`, `5d1b376`, `b267361`; em produção 2021-03-24 (slack); `7be0a67` (409 em conflito).
**Escopo**: Médio, cerca de 12 arquivos.

### PAINEL: Painel web

**Propósito**: telas da recepção e profissionais (agenda, pacientes, anexos, lista de espera).
**Localização**: `resources/views/*`, `public/css/painel.css`, `routes/web.php`, `app/Http/Controllers/Auth/LoginController.php`.
**Padrões**: Blade renderizado no servidor, sessão (Redis), guard web com `tenant`.
**Decisão de origem**: `92b00f0` ("vamos de blade puro"), ata 2019-04-02.
**Escopo**: Médio, cerca de 15 arquivos.

### ANEXOS: Arquivos de agendamento

**Localização**: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `app/Models/Anexo.php`, `config/filesystems.php` (disco `s3`).
**Padrões**: caminho `tenants/{tenant_id}/agendamentos/{id}/{uuid}.ext`; download por `temporaryUrl` de 10 min, com endpoint público separado para dev.
**Linha do tempo**: disco local (`33e9bfb`, 2019-06-07) para S3 (`72295a3`, `1eec607`, `220dd2e`, ago/2021). Gatilho: `contexto/slack/arquitetura.md` 2021-08-10 (segunda instância quebrou anexos e sessão). O Slack cita MinIO; o compose começou com `minio/minio` (`72295a3`) e hoje usa `adobe/s3mock` (`23ac85a`).
**Escopo**: Pequeno, cerca de 5 arquivos.

### PRIVACIDADE: Criptografia de campos

**Localização**: `app/Models/Paciente.php` (cast `encrypted` em `cpf`), `app/Models/Agendamento.php` (`notas_clinicas`), `app/Criptografia/HashCpf.php` (HMAC-SHA256 com `config('app.cpf_hash_key')`), `app/Console/Commands/CriptografarDadosPacientes.php`, `.env.example` (`CPF_HASH_KEY`), `tests/Feature/CriptografiaTest.php`, `tests/Unit/HashCpfTest.php`.
**Linha do tempo**: e-mail DPO 2022-05-03; `1be1d22` (2022-05-10), `98ff77d` (busca por CPF com hash), `1896d92` (conversão dos dados existentes), `0b019de` (testes). Rastro: condição da ata 2022-05-20 para unificar.
**Escopo**: Pequeno, cerca de 6 arquivos.

### EVENTOS: Eventos de domínio

**Localização**: `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/*`, `app/Providers/EventServiceProvider.php`.
**Histórico**: `8aad4ed` (2022-10-04), `9c5c3ab`, `3f24942`. Sem discussão nos rastros. Provável candidato fraco a ADR (poucos arquivos, estabilidade e "evidência" duvidosas). Avaliar no Phase 2.
**Escopo**: Pequeno, 4 arquivos.

### INFRA: Contêineres, produção e observabilidade

**Localização**: `docker-compose.yml`, `docker/*`, `.env.example`, `config/sentry.php`, `config/logging.php`, `routes/web.php` (`/health`).
**Componentes (dev)**: nginx, app (php-fpm), worker, scheduler (`d93c79b`), postgres 16 (`c83bd4a`), redis 7.2, adobe/s3mock; entrypoint que espera o banco e roda migrate/seed (`eff7ee9`).
**Produção (só por rastros, não conferível no repo)**: AWS com RDS, ElastiCache, 2 instâncias atrás de balanceador, worker (`contexto/slack/arquitetura.md` 2021-06-07 e 2021-08-10; postmortem). Segunda instância ativada em 2021-08-09 e revertida no mesmo dia (slack 2021-08-10), restaurada em 2021-08-18. Config `TrustProxies` para balanceador (`69b2887`).
**Observabilidade**: Sentry (`2bc64ae`), log diário (`abd9fdd`), `/health` (`3f8c39d`). Em dev o log vai para stderr (`.env.example`).
**Escopo**: Médio, cerca de 15 arquivos.

### HISTORICO: Existiu e foi removido (não retratar como atual)

| Mecanismo | Nasceu | Removido | Observação |
|---|---|---|---|
| Schema por clínica (`DefinirSchemaTenant`, `GerenciadorSchemas`, `tenants:migrate`, `tenants:criar`, pasta `database/migrations/tenant`) | `7a4da6a`, `797ec44`, `47031f4` | `827b1b7` (2022-06-28) | Substituído por `tenant_id`. Os arquivos de migration foram movidos para `database/migrations` em `08fab1a` |
| `IdentificarTenantPorCabecalho` (header `X-Clinica`) | `827b1b7` (versão 2022 da API) | `9356b12` (2022-07-12) | A API passou a usar o tenant do dono do token |
| `UnificarSchemas` (cópia de dados) | `f60eb60` | `d7a7363` (2022-08-09) | Comando de uso único |
| `MigrarAnexosParaS3` | `220dd2e` | `d7a7363` | Comando de uso único |
| Lembrete síncrono `lembretes:enviar` | `2187466` | `d79772d` (2020-02-17) | Virou `lembretes:enfileirar` |
| Mailable/e-mail do lembrete (`LembreteConsulta`, view) | `2187466` | `850b301` (2020-03-10) | Passou a `EmailCanal` |
| Canal `EmailCanal` | `850b301` | `5b4aca3` (2023-12-05) | Sem discussão nos rastros: Needs Input |
| Scripts da VPS (`scripts/deploy.sh`, `crontab`, supervisor) | `48fa4b5`, `e4cf1d5` | `cad4e26` (2021-06-08) | Alinhado à migração para AWS (slack 2021-06-07), mas o commit não cita o motivo |
| Disco local de anexos e sessão em arquivo | início | `1eec607`/`4e96d46` (2021-08) | Ver ANEXOS |
| Meilisearch + Laravel Scout (PoC) | `0494bd3`, `a08461f`, `8629f57` (maio/2023) | Reverts `a9de541`, `307e564`, `c99efbb` (2023-06-06) | Experimento descartado; motivos em `contexto/slack/geral.md` 2023-06-06 |
| Mailhog no compose | início (`docker-compose.yml`) | `9ca4b39` (2024-06-11) | Sem rastro do motivo |
| MinIO no compose | `72295a3` | trocado por adobe/s3mock em `23ac85a` (2025-07-08, o diff de `23ac85a` é o que introduz `s3mock` no compose) | Trocar de imagem de dev: provável detalhe, não ADR |
| php-cs-fixer | `d747518` | `d179407` (2023-01-10) | Troca por Pint; detalhe de ferramenta |
| JWT (`tymon/jwt-auth`) | nunca entrou | n/a | Proposta descartada em 2021-02-17 (slack) |
| GraphQL, React Native no repo, microsserviço de agenda | nunca entraram | n/a | Só no "Próximos passos" de `docs/ARQUITETURA.md` |

## Preocupações transversais

- **Autenticação**: sessão Laravel (guard web, `app/Models/User.php`) para equipe; Sanctum (`HasApiTokens` em `Paciente`) para app. Papéis admin/recepção/profissional estão no doc de 2019; não verificado no HEAD.
- **Filas/Jobs**: Redis, filas `notificacoes` e `default`; `retry_after=90` (`config/queue.php`), worker `--timeout=60` (`docker-compose.yml`, `83763e2`).
- **Dados**: Postgres único, 17 tabelas em `database/migrations` (ver `database/migrations/*`), `tenant_id` em todas as tabelas de clínica.
- **Fuso horário**: `America/Sao_Paulo` na app (`config/app.php`), `timezone` por clínica em `tenants`; bug de lembretes em UTC corrigido em `81c9949`.
- **Testes**: suíte em `tests/Feature` e `tests/Unit`; isolamento entre clínicas em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Governança de deploy** (só rastros): sem deploy em sexta ou véspera de feriado (slack 2020-02-14, 2020-11-27, 2021-08-13, 2022-12-15, 2024-12-13); postmortem pede deploy com migration depois das 20h.

## Sinais de decisões para a Fase 2 (não são ADRs ainda)

Ordem cronológica provável, com a janela de fontes:

1. Monólito Laravel + Blade (ata 2019-04-02; `c5c258b`, `92b00f0`).
2. Schema por clínica (ata 2019-04-02; `7a4da6a`), depois **superado** pela unificação (ata 2022-05-20; `827b1b7`). Divergência de motivo da unificação (ata x `geral.md` 2023-10-17).
3. Postgres como banco (ata 2019-04-02; sem alternativas: Needs Input).
4. Lembrete assíncrono via fila Redis (slack 2020-02-12; `d79772d`, `e4cf1d5`).
5. Abstração `CanalLembrete` (slack 2020-03-10; `850b301`) + SMS Twilio (`8aad430`), depois WhatsApp principal com fallback (slack/geral 2023-09-12; `16d93d2`).
6. API REST `/api/v1` + Sanctum (slack 2021-02-17; `4381c6b`). Possível separar versionamento e autenticação em duas decisões.
7. Migração para AWS (slack 2021-06-07; `cad4e26`): Needs Input.
8. Anexos no S3 com URL temporária e sessão no Redis (slack 2021-08-10; `1eec607`, `4e96d46`): duas decisões distintas no mesmo dia.
9. Criptografia de campo + `cpf_hash` (email 2022-05-03; `1be1d22`).
10. Fila: ajuste de retry/timeout (`83763e2`): provável detalhe ("overly granular"), não ADR.
11. Meilisearch/Scout: experimento revertido (`8629f57` e reverts): avaliar como candidato descartado ou ADR Rejected, conforme critérios.
12. Candidatos fracos pelos 3 Es: Pint (`d179407`), upgrades de Laravel (`2069974`, `9cae2ef`, `40d1dc9`), mailhog, troca de minio por s3mock, eventos de status (`8aad4ed`), serviço `Disponibilidade` (`e3b2252`), remoção do canal e-mail (`5b4aca3`, sem rastro do porquê), Sentry, health check.

Próximos módulos sugeridos para a Fase 2: TENANCY, LEMBRETES, API, INFRA, ANEXOS, PRIVACIDADE, depois AGENDA/EVENTOS/PAINEL.
