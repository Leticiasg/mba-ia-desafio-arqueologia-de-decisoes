# Potential ADR: Anexos no S3 com URL pré-assinada e sessão no Redis, no lugar de disco local e sessão em arquivo

**Module**: HISTORICO (o estado atual pertence também ao módulo ANEXOS; evitar duplicar)
**Category**: Architecture / Infrastructure / Security
**Priority**: Must Document (Score: 120)
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Origem do mecanismo antigo**: `33e9bfb` (2019-06-07, upload de anexos em disco local `storage/app/anexos`); sessão em arquivo era o padrão do Laravel (`docs/ARQUITETURA.md`).
- **Primeiro registro da decisão nova**: 2021-08-10 (Slack `#arquitetura`, 10:40, "o anexo sumiu").
- **Último commit que implementa**: `4e96d46` (2021-08-17, sessão e cache no Redis). Sequência: `72295a3` (08-10, disco s3 e serviço s3 local no compose), `1eec607` (08-11, anexos no S3 com URL temporária), `220dd2e` (08-12, comando de cópia).
- Migração de dados concluída em 2021-08-18 (cerca de 41 mil arquivos) e disco local apagado em 2021-08-19 (Slack). Limpeza do código: `d7a7363` (2022-08-09) removeu o disco `anexos` de `config/filesystems.php` e o comando `MigrarAnexosParaS3`. (O mapping diz que a remoção foi em `1eec607`/`4e96d46`; pelo diff, o disco local só sai em `d7a7363`.)

## What Was Identified

Com a segunda instância atrás do balanceador (subida em 2021-08-09), o upload caía numa instância e o download na outra, e a sessão em arquivo se perdia ao trocar de instância. Decisão: anexos vão para um bucket S3, com download por URL pré-assinada (`temporaryUrl`) de validade curta; sessão (e, no diff, também o cache) passa para o Redis que já existia no ElastiCache.

## Motivo (de onde sai o porquê)

Slack `#arquitetura`, 2021-08-10 (Marcos, Juliana, Thiago, Rafael). Única versão:
- "O anexo sumiu" na Clínica Movimento (404, reprodutível uma vez sim e outra não) e usuários deslogados do nada.
- Juliana: anexo ia para disco local do servidor; sessão em arquivo. Trocou de instância, perdeu.
- Rafael tirou a segunda instância do ar e decidiu: S3 com URL pré-assinada expirando em poucos minutos, "o arquivo nunca fica público"; sessão no Redis, "no mesmo movimento".
- Controles de segurança dados por Thiago: bucket com bloqueio de acesso público e criptografia, role da aplicação só com put/get. Validade da URL no código: 10 minutos (`VALIDADE_MINUTOS`, `app/Anexos/ArmazenamentoAnexos.php`).

## Alternativas

Nenhuma registrada. Slack mostra a decisão tomada em 25 minutos sem comparação. Needs Input: se sticky session, volume compartilhado (NFS/EFS) ou outro foi cogitado; por que S3 e não outra forma.

## Consequências

- Voltaram as duas instâncias ao balanceador em 2021-08-18, teste alternando instâncias ok.
- Em dev, S3 simulado no compose: MinIO em `72295a3`, trocado por `adobe/s3mock` em `23ac85a` (2025-07-08). Troca de imagem de dev, detalhe, não ADR.
- Cache também foi para o Redis em `4e96d46` (`CACHE_DRIVER=redis`); o Slack não menciona isso. Needs Input: se foi intencional como parte da decisão.

## Needs Input

- Alternativas consideradas (acima).
- Se os backups/retention do bucket foram discutidos (não consta).

## 3 Es e score

Estrutural e estável, evidente (explica o comportamento de upload/download). Categoria 1 do Step 0 (serviço de infraestrutura: S3 e Redis): base 75 + escopo 15 + custo 15 + conhecimento 15 = 120. Parte "sessão no Redis" isolada seria Red Flag 3/5 (uma variável de driver); por isso fica consolidada aqui.

## Evidence Found in Codebase

- `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php`, `config/session.php`, `docker-compose.yml` (HEAD).
- `app/Console/Commands/MigrarAnexosParaS3.php` (existe em `d7a7363^`).

Trecho (`1eec607`):
```php
const DISCO = 's3';
const VALIDADE_MINUTOS = 10;
```

## Related Potential ADRs
- `migracao-da-vps-para-aws.md`
- ANEXOS (decisão viva, pode duplicar).
