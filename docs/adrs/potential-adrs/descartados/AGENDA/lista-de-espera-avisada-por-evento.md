# Não é matéria de ADR (ainda): lista de espera avisada por listener do evento de status

**Módulo**: AGENDA (toca EVENTOS)
**Veredito**: funcionalidade de produto incompleta; a parte arquitetural (evento de domínio) pertence ao módulo EVENTOS e é fraca.
**Data da identificação**: 2026-12-01
**Janela**: primeiro registro = `8aad4ed` (2022-10-04, evento `AgendamentoStatusAlterado`) e `7af58ab` (2023-08-08, lista de espera); último commit que implementa = `3f24942` (2023-11-14). Não há discussão em `contexto/`.

## O que é

- `7af58ab`/`9a2bd0e` (2023-08-08/10, Juliana Prado): model e tela da lista de espera; `92c28b7` (2023-10-17): ordena por data de entrada.
- `3f24942` (2023-11-14): ao cancelar um agendamento, o listener `AvisarListaEspera` ([`app/Listeners/AvisarListaEspera.php`](../../../../../app/Listeners/AvisarListaEspera.php)) marca `avisado_em` nas entradas da mesma data e profissional (ou sem profissional) e escreve log. **Não envia nada ao paciente.** A mensagem "avisa" do commit corresponde só a esse registro.
- O evento `AgendamentoStatusAlterado` (`8aad4ed`, `9c5c3ab`) e `Agendamento::alterarStatus()` ([`app/Models/Agendamento.php`](../../../../../app/Models/Agendamento.php)) só tinham o listener de log antes de `3f24942`.

## Por que não é ADR

- Feature de produto (Red Flag 2), de poucos arquivos.
- O padrão "evento de status + listeners" é decisão do módulo EVENTOS; o mapping já o avalia como candidato fraco. Um segundo listener não muda isso.
- Estado incompleto: documentar como decisão algo que ainda não notifica ninguém seria registrar uma intenção, não uma decisão.

## Hashes (conferidos com `git cat-file -e`)

`8aad4ed`, `9c5c3ab`, `7af58ab`, `9a2bd0e`, `92c28b7`, `3f24942`.

## Needs Input

- Por que o listener só marca e loga? Está em andamento, foi uma escolha provisória ou o envio acontece por outro caminho não versionado? Sem rastro.
- Por que usar o evento de status em vez de chamar a lista de espera dentro do fluxo de cancelamento? Sem rastro.
- Por que a lista de espera foi criada em agosto/2023? Nenhum rastro de demanda de cliente.
