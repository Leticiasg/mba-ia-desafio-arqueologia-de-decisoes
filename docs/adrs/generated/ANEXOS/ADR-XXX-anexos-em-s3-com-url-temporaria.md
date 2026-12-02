# ADR-XXX: Anexos de agendamento em S3, com download por URL temporária

**Status:** Proposed (rascunho; ver nota final)
**Data:** 2021-08-10 (rastro: `contexto/slack/arquitetura.md`, decisão de Rafael Lima às 11:05; outras datas possíveis na nota final)

## Contexto

Os anexos (exames e documentos enviados pela recepção) ficavam no disco local do servidor, em `storage/app/anexos`, desde `33e9bfb` (2019-06-07). O download passava pelo Laravel, que conferia o login (`docs/ARQUITETURA.md`, seção "Anexos"). As fontes não registram discussão dessa escolha original.

Em 2021-08-09 entrou a segunda instância da aplicação atrás do balanceador (Thiago Fonseca, Slack 2021-08-10 09:12). No dia seguinte, a Clínica Movimento relatou que "o anexo sumiu": o exame subido de manhã dava 404, de forma intermitente. Juliana Prado explicou que o upload caía numa instância e o download na outra, porque o arquivo ia para o disco local (Slack 10:40 a 10:45). Rafael Lima tirou a segunda instância do ar às 10:50 e decidiu às 11:05.

## Opções consideradas

1. Manter o disco local. Descartada pelo incidente acima: não funciona com mais de uma instância. As fontes não registram uma avaliação formal desta opção, só o diagnóstico.
2. Armazenar em S3 e entregar o arquivo por URL pré-assinada temporária (a escolhida).
3. Outras alternativas (volume compartilhado, sticky session, outro provedor de objetos): Needs Input: nenhuma fonte diz se foram consideradas nem por que o S3 venceu.

## Decisão

Os anexos passam a ser gravados num bucket S3. O controller deixa de servir o arquivo: redireciona o navegador para uma URL pré-assinada com validade de 10 minutos (`1eec607`). Os objetos ficam sob `tenants/{tenant_id}/agendamentos/{id}/{uuid}.ext` (prefixo por schema na origem, trocado por `tenant_id` em `827b1b7`).

Motivo registrado (versão única nas fontes): o incidente da segunda instância; a URL temporária foi escolhida porque "o arquivo nunca fica público" (Rafael Lima, 2021-08-10 11:05). Thiago Fonseca acrescentou bucket com bloqueio de acesso público, criptografia e uma role da aplicação só com put/get (11:08).

Needs Input: por que 10 minutos de validade. O Slack diz "poucos minutos"; o código fixa 10; nenhuma fonte explica o número.

Execução: bucket e role criados em produção em 2021-08-12 (Slack 10:15); comando de uso único `anexos:migrar-para-s3` (`220dd2e`) copiou cerca de 41 mil arquivos até 2021-08-18; Marcos Teixeira testou upload e download alternando instâncias (2021-08-18 10:02); os arquivos locais foram apagados em 2021-08-19, após conferência de contagens (Juliana Prado). O comando e o disco `anexos` foram removidos em `d7a7363`.

## Consequências

Positivas:
- Qualquer instância atende upload e download (validado em 2021-08-18, Slack).
- O download não passa pelo Laravel: o controller só gera a URL.

Negativas:
- A autorização muda de lugar: quem tem a URL a usa por 10 minutos. O que o controller confere hoje é a busca do anexo com escopo de tenant (`Anexo::findOrFail`; o escopo global de tenant vem de `396964c`, 2022-06-07).
- S3 passa a ser dependência também em dev e teste (emulador no compose, storage fake nos testes, `e1f518b`).
- Migração única de cerca de 41 mil arquivos, exigindo comando próprio (depois removido).
- `docs/ARQUITETURA.md` ainda descreve disco local e download por `GET /anexos/{id}`; está desatualizado em relação ao código e ao Slack.

Needs Input: custo, retenção/ciclo de vida do bucket, backup e política de exclusão (nada nas fontes). Bucket, bloqueio público e role foram criados à mão em produção (Slack 2021-08-12); não há IaC no repositório, então a configuração real não é verificável.

Needs Input: se a URL pré-assinada atende ao requisito de privacidade dos anexos clínicos. O e-mail do DPO (`contexto/emails/2022-05-03-dpo-criptografia.md`) trata de cpf e notas clínicas e não menciona anexos.

## Evidências

Commits (conferidos com `git cat-file -e`; presentes na `main`):
- `33e9bfb` (2019-06-07): estado anterior, upload no disco `anexos`.
- `72295a3` (2021-08-10): disco `s3` e serviço S3 local no `docker-compose.yml`.
- `1eec607` (2021-08-11): gravação no S3, `temporaryUrl` de 10 min, redirecionamento no controller.
- `220dd2e` (2021-08-12): comando de migração para o S3.
- `6ac7756` (2021-08-24): content-type gravado no objeto (último commit da implementação).
- `e1f518b` (2021-09-14): teste com storage fake.
- `827b1b7` (2022-06-28): prefixo passa para `tenant_id`.
- `d7a7363` (2022-08-09): remove comando e disco `anexos`.
- `d83fcc2` (2022-09-15): ajustes para Flysystem 3, com `throw => true` no disco s3.

Arquivos (existentes no HEAD):
- `app/Anexos/ArmazenamentoAnexos.php`
- `app/Http/Controllers/AnexoController.php`
- `config/filesystems.php`
- `tests/Feature/Painel/AnexoTest.php`
- `app/Console/Commands/MigrarAnexosParaS3.php` (removido, existe em `220dd2e`)

Rastros:
- `contexto/slack/arquitetura.md`, 2021-08-10 09:12 a 11:13, 2021-08-12, 2021-08-18 e 2021-08-19: incidente, decisão, execução e migração.
- `docs/ARQUITETURA.md`, seção "Anexos": descreve o estado anterior (divergência com código e Slack; vale o código e o Slack).
- Divergência menor: o Slack cita "minio no compose de dev"; o compose atual usa `adobe/s3mock` (`23ac85a`, 2025-07-08). É troca de ferramenta de dev posterior, não da decisão.
- Divergência de horário: `72295a3` está datado 2021-08-10 10:40, antes da decisão registrada às 11:05. As fontes não resolvem (data de commit imprecisa ou trabalho antecipado).

## Notas finais (propostas, não decididas)

- Data: a escolhida é 2021-08-10 (primeiro registro e decisão no Slack). Outras opções dentro da janela: 2021-08-11 (`1eec607`, implementação principal), 2021-08-12 (`220dd2e`), 2021-08-24 (`6ac7756`, último commit da janela).
- Status: proposta de `Accepted`, pois o código está em uso e estável desde 2021-08 (evidência: `1eec607` presente no HEAD, sem reversão). A decisão final é de quem revisa.
- Relações: a decisão da sessão em Redis nasceu do mesmo incidente (Slack 2021-08-10 11:06) e deve ser outra ADR; relação proposta: relacionada. A unificação de tenancy relaciona-se por `827b1b7`. `docs/ARQUITETURA.md` (seção "Anexos") sugere atualização; nenhuma ADR é substituída (a decisão de 2019 não tem ADR nem discussão nas fontes).
