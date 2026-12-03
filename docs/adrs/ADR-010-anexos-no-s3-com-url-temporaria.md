---
status: Accepted
date: 2021-08-10
depends-on: ADR-009
---

# ADR-010: Anexos no S3, com download por URL temporária

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:** depends on [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)

## Contexto

Desde 2019 (`33e9bfb`), os exames e documentos que a recepção sobe ficavam no disco local do servidor, no disco `anexos` do `config/filesystems.php`. O download passava pelo Laravel (`docs/ARQUITETURA.md`). As fontes não registram discussão sobre essa escolha inicial.

Em 2021-08-09, já na AWS, Thiago colocou uma segunda instância da aplicação atrás do balanceador. Na manhã seguinte, a Clínica Movimento disse que "o anexo sumiu": um exame enviado de manhã dava 404 ao abrir, uma vez sim, outra não. Juliana explicou que o upload caía numa instância e o download na outra. Rafael mandou tirar a segunda instância até resolver.

## Opções consideradas

1. **Guardar os anexos no S3, com download por URL pré-assinada.** Decidida por Rafael às 11h05.
2. **Voltar a uma instância só.** Foi a medida provisória do dia, não a solução.

Needs Input: se outra forma de armazenamento compartilhado foi avaliada. As fontes não citam nenhuma.

## Decisão

Rafael decidiu: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público".

A execução ficou dividida assim:

- Thiago criou o bucket com bloqueio de acesso público e criptografia, e uma role para a aplicação só com put e get nele.
- Juliana fez o upload e o download (`1eec607`). No HEAD, a URL vale 10 minutos (`VALIDADE_MINUTOS` em `app/Anexos/ArmazenamentoAnexos.php`).
- Thiago criou o disco S3, com um S3 local no compose de desenvolvimento (`72295a3`), e o comando `anexos:migrar-para-s3`, que copiou os arquivos existentes e atualizou os caminhos no banco (`220dd2e`).

Em 2021-08-18, Thiago registrou cerca de 41 mil arquivos copiados e as duas instâncias de volta. No dia seguinte, depois de conferir as contagens, Juliana apagou os arquivos do disco local.

Needs Input: por que 10 minutos de validade. O Slack diz só "poucos minutos".

## Consequências

### Positivas

- Upload e download funcionam com as duas instâncias. Marcos testou alternando entre elas e não teve erro (Slack, 2021-08-18).
- O arquivo nunca fica público. O acesso é pela URL que expira, e o bucket bloqueia acesso público.

### Negativas

- O armazenamento passou a depender de um serviço da AWS. Thiago criou o bucket e a role em produção, e o repositório não tem a configuração deles. Needs Input: retenção, backup e custo do bucket.
- O ambiente de desenvolvimento precisa de um S3 simulado. Começou com MinIO (`72295a3`), como o Slack registra, e hoje é o `adobe/s3mock` (`23ac85a`).
- O `docs/ARQUITETURA.md` ainda descreve o disco local.

## Evidências

- Commits:
  - `33e9bfb` (2019-06-07, upload no disco local);
  - `72295a3` (2021-08-10, disco S3 e S3 local no compose);
  - `1eec607` (2021-08-11, anexos no S3 com URL temporária);
  - `220dd2e` (2021-08-12, comando de cópia para o S3);
  - `6ac7756` (2021-08-24, content-type dos anexos);
  - `d7a7363` (2022-08-09, remove o comando e o disco local `anexos`);
  - `23ac85a` (2025-07-08, MinIO trocado por s3mock).
- Arquivos:
  - `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`;
  - `app/Console/Commands/MigrarAnexosParaS3.php`, que existiu de `220dd2e` até `d7a7363`.
- Rastros:
  - `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19), de onde vem o porquê;
  - `docs/ARQUITETURA.md` (o modelo anterior).

  As fontes não divergem sobre o motivo. Há uma divergência de fato: o Slack fala em MinIO no compose, e no HEAD o compose usa `adobe/s3mock`. O git explica a diferença, porque a troca veio em `23ac85a`.
- A data é a da conversa em que a decisão foi tomada. O primeiro commit, `72295a3`, é do mesmo dia, às 10h40, 25 minutos antes da mensagem do Rafael. As fontes não explicam a ordem.
