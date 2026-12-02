# ADR-XXX: Retirada do e-mail como canal de lembrete

**Status:** Proposed
**Data:** 2023-09-12
**Relações com outras ADRs:** Needs Input (ver nota no fim)

## Contexto

O lembrete de consulta nasceu em 2019 como e-mail enviado pelo SMTP da VPS (Slack `arquitetura` 2019-06-03; ata de kickoff 2019-04-02; commit `2187466`). Em 2020-03-10 a equipe constatou, a partir de conversas da Helena com seis clínicas, que o paciente não lê e-mail e que as faltas haviam subido para 22% em fevereiro numa clínica. Decidiu-se adicionar SMS e extrair a interface de canal, com o e-mail "só uma implementação dela" (Slack `arquitetura` 2020-03-10; commit `850b301`). Nessa conversa o e-mail deixou de ser o canal único, mas não foi proposta sua retirada.

Em 2023-09-12 a configuração passou de um único canal definido no ambiente para uma lista fixa `whatsapp`, `sms` (commit `16d93d2`), e o WhatsApp virou canal principal com SMS de fallback (anúncio no Slack `geral` 2023-09-12). O e-mail ficou fora da lista sem ser citado no anúncio. Em 2023-12-05 a classe do canal de e-mail foi apagada (commit `5b4aca3`, mensagem "remove canal de e-mail dos lembretes", sem corpo).

## Opções consideradas

Nenhuma fonte registra alternativas avaliadas para esta retirada.

Needs Input: quais alternativas foram consideradas (manter o e-mail como último recurso da cadeia, manter o código sem uso, remover)?

Observação do código (fato, não alternativa): no commit `16d93d2`, o mesmo que tirou o e-mail da lista, a classe do canal de e-mail ganhou o método de aceite por paciente (aceita se houver e-mail cadastrado), como os demais canais. Ou seja, o canal foi mantido compatível com a cadeia por mais ~12 semanas antes de ser apagado.

## Decisão

O e-mail deixou de ser canal de lembrete: saiu da cadeia de canais em 2023-09-12 (`16d93d2`) e o código foi removido em 2023-12-05 (`5b4aca3`). Os canais ativos passaram a ser WhatsApp e SMS.

Motivo: Needs Input: por que o e-mail foi retirado. Nenhuma fonte em `contexto/`, `docs/ARQUITETURA.md` ou `docs/postmortems/` trata da retirada. Os motivos de 2020 (baixa leitura) explicam por que o e-mail deixou de ser o canal único, não por que foi removido; não foram atribuídos à retirada.

## Consequências

Positivas:
- Needs Input: benefício buscado com a retirada (custo, manutenção, entregabilidade). Nenhuma fonte.

Negativas / efeitos observados no código:
- Paciente sem telefone utilizável ou sem aceite em nenhum canal da cadeia não recebe lembrete. Quando nenhum canal aceita ou envia, o envio com fallback lança a falha de envio do lembrete (`app/Lembretes/CanalComFallback.php`).
- Needs Input: se isso é caso conhecido e como a equipe o tratava; se havia plano de reintroduzir o e-mail como último recurso.

## Evidências

Commits (conferidos com `git cat-file -e`, presentes na `main`):
- `16d93d2` (2023-09-12, Marcos Teixeira): canais passam a `whatsapp`, `sms`; e-mail fora da lista.
- `5b4aca3` (2023-12-05, Juliana Prado): apaga o canal de e-mail.
- `2187466` (2019-06-04) e `850b301` (2020-03-10): origem do canal e da interface.

Arquivos:
- `app/Lembretes/Canais/EmailCanal.php` (existe de `850b301` a `16d93d2`, removido em `5b4aca3`)
- `config/lembretes.php` e `app/Lembretes/CanalComFallback.php` (no HEAD)

Rastros:
- `contexto/slack/arquitetura.md` (2019-06-03 e 2020-03-10)
- `contexto/slack/geral.md` (2023-09-12, anúncio sem menção ao e-mail; 2023-12-19, saída da Juliana)
- `contexto/atas/2019-04-02-kickoff-tecnico.md`

## Notas

Datas possíveis: 2023-09-12 (primeiro registro: `16d93d2` e anúncio no Slack, e-mail sai da cadeia) ou 2023-12-05 (`5b4aca3`, último commit que implementa). Adotada a primeira por ser o primeiro registro da decisão; a segunda é a opção alternativa.

Status final proposto: Proposed, por ausência total de rastro do motivo. Relações propostas, sem decidir: ADR de WhatsApp principal com fallback SMS (`must-document/LEMBRETES/whatsapp-principal-com-fallback-sms-e-optin.md`), porque `16d93d2` implementa as duas mudanças juntas; ADR da interface de canal (`interface-canal-lembrete-para-trocar-canais-de-envio.md`), porque o e-mail foi a primeira implementação dela.
