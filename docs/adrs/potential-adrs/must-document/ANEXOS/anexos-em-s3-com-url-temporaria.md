# Potential ADR: Anexos de agendamento em S3, com download por URL temporária

**Module**: ANEXOS
**Category**: Technology / Infraestrutura (armazenamento de objetos)
**Priority**: Must Document (Score: 115) — Step 0, Categoria 1 (serviço de infraestrutura externo, base 75) + Escopo 15 + Custo de mudança 15 + Conhecimento do time 10
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Primeiro registro nas fontes**: 2021-08-10 10:40, mensagem de Marcos Teixeira em `contexto/slack/arquitetura.md` (anexo dá 404). A decisão aparece no mesmo dia, 11:05 (Rafael Lima).
- **Último commit que a implementa**: `6ac7756` (2021-08-24, `fix: content-type dos anexos`). Commits posteriores só adaptam a decisão a outras mudanças (`d83fcc2`, `827b1b7`, `d7a7363`, listados abaixo).
- **Decisão que ela substitui**: disco local `storage/app/anexos`, introduzido em `33e9bfb` (2019-06-07). Não há discussão dessa escolha nas fontes (a ata de kickoff e o Slack não citam anexos).

## Hashes que sustentam (todos conferidos com `git cat-file -e`)

| Hash | Data | O que faz |
|---|---|---|
| `33e9bfb` | 2019-06-07 | Estado anterior: upload no disco `anexos` (`storage_path('app/anexos')`), download via `Storage::disk('anexos')->download` |
| `72295a3` | 2021-08-10 | Disco `s3` e serviço S3 local (MinIO) no `docker-compose.yml`; `league/flysystem-aws-s3-v3` no `composer.json` |
| `1eec607` | 2021-08-11 | `app/Anexos/ArmazenamentoAnexos.php`: grava no S3, `temporaryUrl` de 10 min; controller passa a redirecionar para a URL; `endpoint_publico` para dev |
| `220dd2e` | 2021-08-12 | Comando de uso único `anexos:migrar-para-s3` |
| `6ac7756` | 2021-08-24 | `ContentType` gravado no objeto |
| `e1f518b` | 2021-09-14 | Teste de feature com storage fake |
| `827b1b7` | 2022-06-28 | Prefixo do caminho passa de id do schema para `tenant_id` (acompanha a unificação de tenancy) |
| `d83fcc2` | 2022-09-15 | Ajustes para Flysystem 3; `'throw' => true` no disco s3; teste movido para `tests/Feature/Painel/AnexoTest.php` |
| `d7a7363` | 2022-08-09 | Remove `MigrarAnexosParaS3` e o disco `anexos` do `config/filesystems.php` |
| `23ac85a` | 2025-07-08 | Emulador S3 de dev passa de MinIO para `adobe/s3mock` (detalhe, ver "Fora de escopo") |

## Arquivos (existem no HEAD, exceto onde indicado)

- [`app/Anexos/ArmazenamentoAnexos.php`](../../../../../app/Anexos/ArmazenamentoAnexos.php)
- [`app/Http/Controllers/AnexoController.php`](../../../../../app/Http/Controllers/AnexoController.php)
- [`app/Models/Anexo.php`](../../../../../app/Models/Anexo.php)
- [`config/filesystems.php`](../../../../../config/filesystems.php) (disco `s3`, chave `endpoint_publico`)
- [`docker-compose.yml`](../../../../../docker-compose.yml), [`.env.example`](../../../../../.env.example)
- [`tests/Feature/Painel/AnexoTest.php`](../../../../../tests/Feature/Painel/AnexoTest.php)
- Removido, existe em `220dd2e`: `app/Console/Commands/MigrarAnexosParaS3.php`

## O que foi identificado

Os anexos (exames e documentos enviados pela recepção) saíram do disco local do servidor para um bucket S3. O controller não serve mais o arquivo: faz `redirect()->away()` para uma URL pré-assinada válida por 10 minutos (`ArmazenamentoAnexos::VALIDADE_MINUTOS`). Os objetos ficam em `tenants/{tenant_id}/agendamentos/{id}/{uuid}.ext`. Em dev há um emulador S3 no compose, e a chave `endpoint_publico` existe porque o host que a aplicação usa dentro do compose (`http://s3:9090`) não é o que o navegador alcança (`http://localhost:9090`).

Temporalmente: decidido e implementado em 2021-08-10 a 2021-08-12, migração de dados concluída em 2021-08-18 e arquivos locais apagados em 2021-08-19 (Slack). Código estável desde então, só com adaptações de upgrade e de tenancy.

## Motivo (rastro: `contexto/slack/arquitetura.md`, 2021-08-10)

Versão única encontrada. Na véspera (2021-08-09) entrou a segunda instância atrás do balanceador. Clínica reportou "o anexo sumiu" (404); Juliana Prado explicou que o upload caiu numa instância e o download na outra, porque o anexo ia para o disco local. Rafael Lima tirou a segunda instância (10:50) e decidiu às 11:05: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público". Justificativa explícita para URL temporária: o arquivo nunca fica público. Thiago Fonseca acrescentou bucket com bloqueio de acesso público, criptografia e role da aplicação só com put/get (11:08).

O mesmo incidente também gerou a decisão de mover a sessão para Redis. Isso pertence a outro módulo (autenticação/infra) e deve ser um ADR separado.

## Divergências entre fontes

- `docs/ARQUITETURA.md` (seção "Anexos") ainda descreve disco local `storage/app/anexos`, disco `anexos` e download por `GET /anexos/{id}` conferindo login. Isso era verdade antes de 2021-08 e está desatualizado: o código usa S3 e o disco `anexos` foi removido em `d7a7363`. Vale o código e o Slack.
- Slack (2021-08-10 11:12) fala em "minio no compose de dev"; o compose de hoje usa `adobe/s3mock` (`23ac85a`). Não é divergência de decisão, só de ferramenta de dev que mudou depois.
- Ordem dos timestamps: o commit `72295a3` está datado 2021-08-10 10:40, antes da decisão registrada às 11:05 (e no mesmo minuto do primeiro relato do problema). Pode ser data de commit imprecisa ou trabalho antecipado; as fontes não resolvem. Não afeta a janela em mais de um dia.

## Alternativas

- Mantida em disco local: rejeitada pelo incidente acima (não funciona com mais de uma instância).
- **Needs Input**: o Slack não registra nenhuma outra alternativa avaliada (volume compartilhado, EFS, sticky session, outro provedor de objetos). Falta saber se foram consideradas e por que S3 venceu além de "já estávamos na AWS" (isso é inferência, não está dito).
- **Needs Input**: por que 10 minutos de validade. O Slack diz "poucos minutos"; o código fixa 10; nenhuma fonte explica o número.

## Consequências

Observáveis nas fontes:
- Qualquer instância atende upload e download (validado em 2021-08-18 por Marcos Teixeira, Slack).
- Download não passa pelo Laravel: o controller só gera a URL (`AnexoController::show`). Isso muda onde a autorização acontece: quem tem a URL a usa por 10 minutos. O que o `show` confere hoje: `Anexo::findOrFail` (escopo global de tenant desde `396964c`).
- Dependência de S3 também em dev e teste (emulador no compose, `Storage::fake` nos testes).
- Migração única de cerca de 41 mil arquivos (Slack 2021-08-18), com comando que depois foi apagado.

**Needs Input**: custo, retenção/ciclo de vida do bucket, backup e política de exclusão (nada nas fontes). A criação do bucket, o bloqueio público e a role foram feitos à mão em produção (Slack 2021-08-12 "bucket e role prontos"); não há IaC no repositório, então a configuração real não é verificável aqui.

## 3 Es

- Estrutural: sim (muda onde ficam os dados e como o arquivo chega ao navegador).
- Evidente: sim (explica o 404 e o fluxo de redirecionamento; a doc oficial contradiz o código).
- Estável: sim (quatro anos sem mudança de rumo, só adaptações).

## Fora de escopo deste ADR (parece não ser matéria de ADR)

- Troca MinIO por `adobe/s3mock` no compose (`23ac85a`, 2025-07-08): ferramenta de dev, sem discussão, fácil de reverter. Não é ADR.
- `6ac7756` (ContentType): bug fix local.
- `d83fcc2`: ajuste de upgrade (Flysystem 3), incluindo `throw => true`. Mudança de comportamento de erro que merece só uma menção neste ADR.
- `endpoint_publico` (`1eec607`): solução de ajuste para dev; sem discussão.
- `anexos:migrar-para-s3` (`220dd2e`): comando de uso único, removido em `d7a7363`.
- Validação de upload (`max:10240`, `mimes:pdf,jpg,jpeg,png,txt` em `AnexoController`): sem rastro de motivo; regra de negócio/ajuste local. Não investigado em git.
- Caminho `tenants/{tenant_id}/...`: parte desta decisão, não ADR própria; sem discussão do porquê do prefixo e do uuid (Needs Input).

## Questions to Address in ADR (if created)

- Por que S3 e não outra opção de armazenamento compartilhado? (Needs Input)
- Por que 10 minutos de validade da URL? (Needs Input)
- A URL pré-assinada atende ao requisito de privacidade dos anexos clínicos? A DPO tratou de cpf e notas clínicas em 2022 (`contexto/emails/2022-05-03-dpo-criptografia.md`); não há menção aos anexos.

## Related Potential ADRs

- Sessão em Redis (mesmo incidente, 2021-08-10; fora do módulo ANEXOS).
- Unificação de tenancy (afetou o prefixo do caminho em `827b1b7`).
- Migração VPS para AWS (2021-06, pré-condição; sem motivo registrado).
