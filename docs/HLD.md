# Horalis: visão geral da arquitetura (HLD)

Este documento mostra a Horalis como ela está no último commit do sistema, `989d7cc` (2025-11-18). Tudo o que se afirma sobre o código foi conferido nele.

O repositório só traz o ambiente de desenvolvimento. O que se sabe da produção vem do Slack e do postmortem, com a data da fonte. O que nenhuma fonte responde está marcado como **Needs Input**. O porquê das escolhas está nas [ADRs](adrs/README.md).

## 1. Objetivo técnico

A Horalis é um sistema de agenda para clínicas. Várias clínicas usam a mesma aplicação e o mesmo banco, e cada uma só deve ver os próprios dados.

| Quem usa | Por onde | Para quê |
|---|---|---|
| Equipe da clínica | Painel no navegador | Ver a agenda, marcar consultas, cadastrar pacientes, anexar exames |
| Paciente | App, pela API | Ver horários livres, marcar, reagendar e cancelar consultas |
| Paciente | WhatsApp ou SMS | Receber o lembrete até 24 horas antes da consulta |

Em fevereiro de 2025 eram 900 clínicas ativas ([Slack #geral](../contexto/slack/geral.md), 2025-02-03).

A arquitetura precisa garantir quatro coisas:

- uma clínica não vê os dados de outra;
- CPF e notas clínicas ficam criptografados no banco;
- enviar lembretes não trava o painel nem a API;
- a aplicação pode rodar em mais de uma instância.

## 2. Arquitetura geral

A Horalis é um monólito Laravel 10 em PHP 8.2 ([ADR-002](adrs/ADR-002-monolito-laravel-com-painel-blade.md)). O mesmo código roda em três processos: a aplicação, o worker e o scheduler.

```mermaid
flowchart LR
    equipe["Equipe da clínica"] -->|HTTP| nginx
    paciente["App do paciente"] -->|REST/JSON| nginx
    nginx -->|FastCGI| app["app (PHP-FPM)"]
    scheduler["scheduler"] -->|SQL| pg[("PostgreSQL")]
    app -->|SQL| pg
    worker["worker"] -->|SQL| pg
    app -->|"sessão e cache"| redis[("Redis")]
    scheduler -->|"fila e travas"| redis
    worker -->|"lê a fila"| redis
    app -->|"API S3"| s3[("Armazenamento S3")]
    equipe -->|"baixa anexo por URL temporária"| s3
    worker -->|HTTPS| wa["WhatsApp Cloud API"]
    worker -->|HTTPS| tw["Twilio (SMS)"]
    app -->|HTTPS| sentry["Sentry"]
    worker -->|HTTPS| sentry
    scheduler -->|HTTPS| sentry
```

### Desenvolvimento e produção

| Parte | Desenvolvimento (`docker-compose.yml`) | Produção (fontes) |
|---|---|---|
| Entrada | nginx 1.27.5, porta 8080 | Balanceador na frente de duas instâncias ([postmortem](postmortems/2022-04-12-deploy-travado.md), 2022). Needs Input: se o nginx também é usado |
| Aplicação | Um contêiner `app`, imagem `php:8.2.34-fpm` | Duas instâncias (postmortem, 2022). Needs Input: se ainda são duas |
| Worker | Um contêiner | Um contêiner (postmortem, 2022) |
| Scheduler | Um contêiner | Needs Input: como roda em produção |
| Banco | PostgreSQL 16.15 | RDS ([Slack #arquitetura](../contexto/slack/arquitetura.md), 2021-06-07 e 2024-02-07). Needs Input: versão |
| Redis | Redis 7.2.16 | ElastiCache (Slack, 2021-06-07; postmortem, 2022). Needs Input: versão |
| Arquivos | `adobe/s3mock` 4.7.0, porta 9090, só simula o S3 | Bucket S3 sem acesso público (Slack, 2021-08-10 e 2021-08-12) |

A produção fica na AWS ([ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md)). Em 2022, uma pipeline trocava o código nas instâncias, rodava a migration e reiniciava o worker (postmortem). O Slack cita também um ambiente de staging (2022-09-14 e 2023-07-05). Needs Input: rede, região, se o staging ainda existe e se o deploy continua assim. Nada disso está no repositório.

## 3. Componentes

### Processos e armazenamento

| Componente | O que faz | Decisão |
|---|---|---|
| `nginx` | Entrega os arquivos de `public/` e repassa o resto ao `app` por FastCGI | — |
| `app` | Atende o painel e a API | [ADR-002](adrs/ADR-002-monolito-laravel-com-painel-blade.md) |
| `worker` | Roda `queue:work redis --queue=notificacoes,default` e envia os lembretes | [ADR-005](adrs/ADR-005-lembretes-por-fila-no-redis.md) |
| `scheduler` | Roda `schedule:work`. Chama `lembretes:enfileirar` a cada 10 minutos, sem sobrepor execuções | [ADR-005](adrs/ADR-005-lembretes-por-fila-no-redis.md) |
| PostgreSQL | Guarda os dados de todas as clínicas | [ADR-001](adrs/ADR-001-postgresql-como-banco-de-dados.md), [ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md) |
| Redis | Guarda a fila, as sessões do painel, o cache e as travas | [ADR-005](adrs/ADR-005-lembretes-por-fila-no-redis.md), [ADR-011](adrs/ADR-011-sessao-no-redis.md) |
| S3 | Guarda os anexos. O código usa sempre o disco `s3` | [ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md) |

### Serviços externos

| Serviço | Uso | Decisão |
|---|---|---|
| WhatsApp Cloud API (Meta) | Canal principal dos lembretes | [ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md), [ADR-015](adrs/ADR-015-whatsapp-pela-cloud-api-da-meta.md) |
| Twilio | SMS, quando o WhatsApp não pode ser usado ou falha | [ADR-006](adrs/ADR-006-sms-pelo-twilio-atras-da-interface-de-canal.md), [ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md) |
| Sentry | Recebe os erros da aplicação | [ADR-004](adrs/ADR-004-sentry-para-erros.md) |

Não há canal de e-mail para lembretes ([ADR-016](adrs/ADR-016-remocao-do-canal-de-email.md)).

### Partes do código

| Parte | Onde | O que faz |
|---|---|---|
| Painel | `app/Http/Controllers/`, `resources/views/` | Telas em Blade, montadas no servidor |
| API | `app/Http/Controllers/Api/V1/`, `app/Http/Resources/` | Respostas JSON para o app |
| Isolamento | `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` | Descobre a clínica e filtra as consultas por ela |
| Rotas e middlewares | `routes/`, `app/Http/Kernel.php` | Conferem login, limite de chamadas da API e clínica |
| Login | `app/Http/Controllers/Auth/`, `app/Http/Controllers/Api/V1/AuthController.php` | Abre a sessão do painel e cria o token do app |
| Models | `app/Models/` | Acessam o banco, com o filtro da clínica e os campos criptografados |
| Erros | `app/Exceptions/Handler.php` | Envia exceções ao Sentry |
| Agenda | `app/Agenda/Disponibilidade.php` | Calcula horários livres, conflitos, feriados e bloqueios |
| Lembretes | `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | Monta a mensagem e escolhe o canal |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no S3 e gera a URL temporária |
| Criptografia | `app/Criptografia/HashCpf.php`, casts dos models | Calcula o hash do CPF e criptografa os campos |
| Status | `app/Events/`, `app/Listeners/` | Registra a mudança de status e marca a lista de espera |
| Comandos | `app/Console/Commands/` | Enfileira lembretes, gera o relatório de faltas e converte dados antigos para o formato criptografado |

## 4. Fluxo de requisição

### Painel

1. A pessoa entra com e-mail e senha. A sessão fica no Redis ([ADR-011](adrs/ADR-011-sessao-no-redis.md)).
2. O middleware `auth` confere a sessão.
3. O middleware `tenant` lê o `tenant_id` do usuário e guarda a clínica da requisição.
4. O controller consulta o banco. O escopo global acrescenta o filtro da clínica ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).
5. A resposta volta como página HTML.

### App do paciente

1. O app manda e-mail, senha e o `slug` da clínica para `POST /api/v1/auth/token`.
2. A API devolve um token ([ADR-008](adrs/ADR-008-autenticacao-do-app-com-sanctum.md)).
3. Nas chamadas seguintes, o app manda o token e a API descobre a clínica pelo paciente dono dele.
4. Para marcar, a API abre uma transação, trava o registro do profissional e confere o horário. Horário ocupado devolve 409. Horário fora da agenda devolve 422.
5. No reagendamento, a mesma transação cria o horário novo e cancela o antigo.

### Lembrete

As escolhas estão nas ADRs de [fila](adrs/ADR-005-lembretes-por-fila-no-redis.md), [SMS](adrs/ADR-006-sms-pelo-twilio-atras-da-interface-de-canal.md), [canais](adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md) e [WhatsApp](adrs/ADR-015-whatsapp-pela-cloud-api-da-meta.md).

```mermaid
sequenceDiagram
    participant S as scheduler
    participant P as PostgreSQL
    participant R as Redis
    participant W as worker
    participant WA as WhatsApp Cloud API
    participant T as Twilio
    loop A cada 10 minutos
        S->>P: Busca consultas das próximas 24h sem lembrete
        S->>R: Cria trava de 1h por consulta
        S->>R: Coloca o job na fila notificacoes
    end
    W->>R: Pega o job
    W->>P: Relê a consulta
    alt Cancelada, encerrada ou já avisada
        W->>W: Termina sem enviar
    else Ainda precisa de lembrete
        opt Paciente aceita WhatsApp e tem telefone
            W->>WA: Envia o modelo de mensagem
        end
        opt WhatsApp não usado ou com falha
            W->>T: Envia SMS
        end
        W->>P: Grava lembrete_enviado_em se algum envio deu certo
    end
```

O "agora" usa o fuso de cada clínica. Se todos os canais falharem, o job é tentado de novo, até 3 vezes no total.

### Anexo

1. O painel recebe o arquivo, de até 10 MB, em PDF, JPG, PNG ou TXT.
2. A aplicação grava o arquivo no S3 e os dados dele na tabela `anexos`.
3. Para baixar, o painel redireciona o navegador para uma URL do S3 que vale 10 minutos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)).

### Cancelamento

Ao mudar o status, a aplicação grava a mudança no log. Se a consulta foi cancelada, ela também marca como avisadas as entradas da lista de espera com a mesma clínica e data, e com o mesmo profissional ou sem preferência. O serviço desejado não entra na comparação. Nenhuma mensagem é enviada ao paciente nesse passo.

## 5. Modelo de dados

Todas as clínicas ficam no mesmo schema do PostgreSQL. A coluna `tenant_id` diz de qual clínica é cada linha ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).

```mermaid
erDiagram
    tenants ||--o{ users : "tem"
    tenants ||--o{ pacientes : "tem"
    tenants ||--o{ profissionais : "tem"
    tenants ||--o{ servicos : "tem"
    profissionais ||--o{ disponibilidades : "atende em"
    profissionais |o--o{ bloqueios : "não atende em"
    pacientes ||--o{ agendamentos : "marca"
    profissionais ||--o{ agendamentos : "atende"
    servicos ||--o{ agendamentos : "define duração"
    agendamentos ||--o{ anexos : "tem"
    pacientes ||--o{ lista_espera : "entra em"
    profissionais |o--o{ lista_espera : "desejado"
    servicos |o--o{ lista_espera : "desejado"
```

Para o desenho ficar legível, ele não mostra as ligações de `tenants` com `disponibilidades`, `bloqueios`, `agendamentos`, `anexos` e `lista_espera`. Elas também existem.

| Tabela | O que guarda |
|---|---|
| `tenants` | Clínica: nome, `slug` único e fuso horário |
| `users` | Equipe da clínica: e-mail único no sistema todo, senha e papel |
| `pacientes` | Cadastro, CPF criptografado, `cpf_hash`, senha do app e aceite de WhatsApp. E-mail único por clínica |
| `profissionais` | Nome, especialidade, registro e se está ativo |
| `servicos` | Nome e duração em minutos |
| `disponibilidades` | Horário de atendimento por dia da semana |
| `bloqueios` | Datas sem atendimento, de um profissional ou da clínica toda |
| `agendamentos` | Início, fim, status, convênio, link de teleconsulta, notas criptografadas e hora do lembrete |
| `anexos` | Caminho no S3, nome, tipo e tamanho do arquivo |
| `lista_espera` | Data desejada, profissional e serviço opcionais, e quando foi avisada |
| `personal_access_tokens` | Tokens do app |
| `failed_jobs` | Jobs que falharam em todas as tentativas |
| `password_resets` | Tabela padrão do Laravel. Nenhuma rota a usa |

Status de um agendamento: `agendado`, `confirmado`, `cancelado`, `faltou` e `realizado`.

CPF e notas clínicas são criptografados pela aplicação. O `cpf_hash` permite buscar pelo CPF completo sem abrir o campo ([ADR-012](adrs/ADR-012-criptografia-de-campo-e-hash-do-cpf.md)).

## 6. Interfaces públicas

### API do paciente

A API é REST, devolve JSON e tem a versão na URL ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)).

| Método e rota | O que faz | Precisa de token |
|---|---|---|
| `POST /api/v1/auth/token` | Entra e devolve o token | Não |
| `GET /api/v1/horarios` | Lista horários livres de um profissional num dia | Sim |
| `GET /api/v1/agendamentos` | Lista as consultas do paciente | Sim |
| `POST /api/v1/agendamentos` | Marca ou reagenda | Sim |
| `DELETE /api/v1/agendamentos/{id}` | Cancela | Sim |

O limite é de 60 chamadas por minuto, por paciente ou por IP quando não há login. Desde 2025, o README do sistema listava rotas e campos de entrada (`dafd64b`). Needs Input: onde fica o contrato completo, com respostas e erros.

### Painel

| Rotas | O que fazem |
|---|---|
| `GET` e `POST /login`, `POST /logout` | Entrar e sair |
| `GET /agenda` | Agenda do dia. A rota `/` leva para cá |
| `GET /agendamentos/novo`, `POST /agendamentos` | Marcar consulta |
| `PATCH /agendamentos/{id}/status` | Mudar o status |
| `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}` | Enviar e baixar anexo |
| `GET` e `POST /pacientes`, `GET /pacientes/{id}`, `GET /pacientes/busca` | Listar, cadastrar, ver e buscar por CPF |
| `GET /profissionais`, `GET /lista-espera` | Consultar |

### Saúde

`GET /health` responde `{"status":"ok"}` sem login.

A instalação com as dependências de desenvolvimento também cria as rotas `_ignition/*`, e o Sanctum cria `GET /sanctum/csrf-cookie`. Nenhuma delas é definida pelo código da Horalis.

### Comandos internos

| Comando | Quando roda |
|---|---|
| `lembretes:enfileirar` | A cada 10 minutos, pelo scheduler |
| `relatorios:faltas` | À mão |
| `pacientes:criptografar` | À mão |

## 7. Escalabilidade

| Parte | Como cresce | Limite |
|---|---|---|
| Aplicação | Pode ter mais instâncias, porque sessão, cache e anexos ficam fora dela ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md), [ADR-011](adrs/ADR-011-sessao-no-redis.md)) | Conexões com o banco |
| Worker | Podem rodar vários lendo a mesma fila | Limites do WhatsApp e do Twilio |
| Scheduler | Deve haver só um. As travas no Redis reduzem duplicatas | Percorre todas as clínicas em sequência |
| Banco | Uma migration roda uma vez para todas as clínicas ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)) | Todas as clínicas dividem o mesmo banco |
| Redis | Um só para fila, sessões, cache e travas | Falha ou lotação afeta tudo isso |

Os tempos do job estão ajustados entre si ([ADR-005](adrs/ADR-005-lembretes-por-fila-no-redis.md)): cada chamada externa espera 10 segundos, o job 30, o worker 60 (padrão, para jobs sem tempo próprio), e a fila só reapresenta um job depois de 90.

Needs Input: metas de desempenho, volume de acessos e resultados de teste de carga.

## 8. Segurança

| Assunto | Como é hoje |
|---|---|
| Isolamento | Filtro por `tenant_id` nos models, testado em `tests/Feature/Tenancy/` ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)) |
| Dados sensíveis | CPF e notas clínicas em AES-256-CBC. Hash do CPF em HMAC-SHA256, com chave própria ([ADR-012](adrs/ADR-012-criptografia-de-campo-e-hash-do-cpf.md)) |
| Login do painel | E-mail e senha, sessão no Redis, proteção CSRF ([ADR-011](adrs/ADR-011-sessao-no-redis.md)) |
| Login do app | Token opaco, guardado como hash no banco ([ADR-008](adrs/ADR-008-autenticacao-do-app-com-sanctum.md)) |
| Senhas | Guardadas como hash |
| Anexos | URL que vale 10 minutos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)). Em 2021, Thiago descreveu o bucket com acesso público bloqueado e criptografia e, dois dias depois, avisou que estava pronto (Slack, 2021-08-10 e 2021-08-12) |
| Lembretes | WhatsApp só para quem aceitou ([ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md)) |
| Banco | Criptografia de disco no RDS ([e-mail da DPO](../contexto/emails/2022-05-03-dpo-criptografia.md), 2022-05-03) |
| Segredos | Lidos do `.env`, que não é versionado. O `.env.example` traz `APP_KEY` e `CPF_HASH_KEY` fixas, para desenvolvimento. Needs Input: se a produção usa outras. Needs Input: onde ficam as chaves de produção e quem tem acesso |

Os papéis `admin`, `recepcao` e `profissional` existem no cadastro, mas nenhuma rota os usa para permitir ou negar acesso.

## 9. Observabilidade

| Sinal | O que existe |
|---|---|
| Erros | Exceções vão para o Sentry ([ADR-004](adrs/ADR-004-sentry-para-erros.md)) |
| Logs | Pelo Laravel. O `.env.example` manda para a saída do contêiner (`stderr`). Sem essa configuração, vai para `storage/logs/laravel.log` |
| Mudança de status | Log com agendamento, clínica, status antigo e novo, e id de quem estava logado. Pelo painel é um usuário; pela API é um paciente, e o log não diferencia |
| Falha de canal | Log de aviso com o paciente e o erro |
| Jobs | Depois de 3 tentativas, vão para `failed_jobs` |
| Saúde | `GET /health` mostra que a aplicação responde. Não testa banco, Redis nem S3 |
| Desempenho | O Sentry aceita rastreamento por `SENTRY_TRACES_SAMPLE_RATE`. Needs Input: se está ligado em produção |

Não há no repositório métricas próprias, painéis nem alertas. Needs Input: se o alerta no Sentry pedido no postmortem de 2022 foi criado e se os logs de produção são reunidos em algum lugar.

## 10. Riscos

Os riscos abaixo vêm da leitura do código. Não são incidentes registrados, a não ser quando o texto diz.

### Alta prioridade

| Risco | O que mostra isso | O que pode acontecer |
|---|---|---|
| O filtro de clínica não age sem uma clínica definida | `TenantScope` só filtra se o contexto estiver ativo. Worker e comandos rodam sem ele | Uma consulta nova nesses processos pode misturar clínicas |
| O banco não reforça o isolamento | `tenant_id` aceita nulo em sete tabelas, e as chaves estrangeiras não conferem se os dois lados são da mesma clínica | Um erro no código pode ligar dados de clínicas diferentes |
| Dois agendamentos no mesmo horário | O painel confere o conflito e grava sem trava. A mudança de status reativa uma consulta cancelada sem conferir se o horário já foi ocupado. O banco não tem regra contra isso | Dois atendimentos no mesmo horário, por marcação simultânea ou por reativação |
| Papéis sem efeito | Nenhuma rota confere `papel` | Qualquer pessoa da clínica vê notas, anexos e pacientes |
| Token do app sem prazo | `expiration` é nulo, e não há rota para revogar | Um token roubado vale até alguém apagá-lo no banco |
| Login do painel sem limite de tentativas | `POST /login` não tem limitador | Facilita adivinhar senhas |
| Troca de chaves sem plano | As chaves vêm do `.env`, sem suporte a chave anterior no código | Trocar a chave pode deixar CPF, notas e busca por CPF inutilizáveis |

### Média prioridade

| Risco | O que mostra isso | O que pode acontecer |
|---|---|---|
| Lembrete repetido | O envio acontece antes de gravar `lembrete_enviado_em`. Já houve SMS repetido em 2024, por tempo limite mal ajustado (Slack, 2024-03-12) | Se a gravação falhar, o paciente recebe de novo |
| Canal de lembrete no driver `log` | É o padrão dos canais. Ele grava o telefone e a mensagem inteira no log, e o job marca o lembrete como enviado | Sem a configuração certa, ninguém recebe nada, nenhum erro aparece e dados de pacientes ficam expostos no log |
| Paciente sem telefone | O painel exige telefone, mas o banco aceita vazio. Nesse caso, sem canal possível, o job falha 3 vezes e volta a ser criado quando a trava de 1 hora acaba | Nenhum lembrete e muitos erros repetidos |
| Feriados móveis parados em 2020 | `config/feriados.php` | A agenda oferece horários em feriados como o Carnaval |
| Cancelamento de consulta já encerrada | A API cancela consultas em qualquer status, até `realizado` | Histórico e relatório de faltas errados |
| Agenda ignorada no painel | O painel não confere o horário de atendimento do profissional | Consulta marcada fora do expediente |
| Lista de espera que não avisa | O código só marca e grava no log. Também marca todas as entradas compatíveis de uma vez | A clínica acha que o paciente foi avisado |
| Lista de espera e bloqueios sem cadastro | Não há rota para criar entradas. Needs Input: como são criadas | Depende de acesso direto ao banco ou de ferramenta fora do repositório |
| CPF repetido | A verificação é feita antes de gravar, e o `cpf_hash` não é único no banco | Dois cadastros simultâneos passam |
| IP errado atrás do balanceador | `TrustProxies` não define quais proxies são confiáveis | Sem outro ajuste em produção, pacientes podem dividir o limite de 60 logins por minuto |
| Redis e banco como pontos únicos | Uma conexão de cada na configuração | A queda de um derruba o painel e os lembretes. Needs Input: se há réplica em produção |
| Saúde superficial | `/health` não consulta nenhuma dependência | O balanceador pode mandar acessos a uma instância que não funciona |

### Documentação e operação

| Risco | O que mostra isso |
|---|---|
| Documento antigo no repositório | [`docs/ARQUITETURA.md`](ARQUITETURA.md) é de 2019 e não retrata o sistema atual. Foi mantido como fonte histórica |
| Ata e código não batem | A [ata de 2022-05-20](../contexto/atas/2022-05-20-reuniao-tenancy.md) diz que os jobs levam o `tenant_id`. O job leva só o id do agendamento |
| Rotina que migra na subida | `docker/entrypoint.sh` roda migration e seed toda vez que o `app` inicia. O seed para se já houver clínicas. Needs Input: se produção usa essa imagem; se usar, várias instâncias podem migrar ao mesmo tempo e um banco vazio ganha usuários de demonstração |
| Produção fora do repositório | Não há infraestrutura como código nem pipeline. Needs Input: backup, recuperação e retenção de dados |
