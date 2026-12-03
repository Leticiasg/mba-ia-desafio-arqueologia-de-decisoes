---
status: Accepted
date: 2019-04-02
---

# ADR-002: Monólito Laravel com painel em Blade, sem front-end separado

- **Status:** Accepted
- **Data:** 2019-04-02

## Contexto

No kickoff técnico de 2019-04-02, Helena apresentou a Rafael e Juliana o escopo do MVP, combinado com três clínicas parceiras:

- agenda por profissional, com bloqueio de horários;
- cadastro de pacientes;
- marcação, remarcação e cancelamento pela recepção;
- lembrete por e-mail;
- relatório do mês.

O prazo era de três meses, com as parceiras usando em produção no começo de julho. A ata diz que esse prazo era inegociável, porque a primeira mensalidade começava a contar em julho. O time técnico eram duas pessoas, Rafael e Juliana.

O projeto tinha sido criado na véspera com o esqueleto padrão do Laravel 5.8, que traz `package.json`, Laravel Mix, um componente Vue de exemplo e SASS (`c5c258b`). No mesmo dia, o commit `92b00f0` ("remove frontend do skeleton, vamos de blade puro") apagou essa parte.

## Opções consideradas

1. **Monólito PHP/Laravel com as telas renderizadas no servidor em Blade.**
2. **Back-end em Node com uma SPA em React.** A ata descarta essa opção porque ninguém do time tinha experiência real com essa combinação, e o prazo não comportava a curva de aprendizado.

## Decisão

Um monólito em PHP com Laravel, com as telas em Blade e sem front-end separado. Os motivos registrados na ata:

- o time domina PHP e Laravel e já entregou projetos assim;
- com três meses, não havia espaço para aprender uma stack nova nem para manter dois projetos (API e front);
- as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.

Rafael deixou registrado que "pode fazer sentido rever no futuro se houver app ou front mais rico, mas não agora".

Needs Input: se houve conversa antes do kickoff. O commit `92b00f0`, que remove o front, é de 2019-04-01, um dia antes da ata.

## Consequências

### Positivas

- O painel não tem build de JavaScript. Cada tela é uma view Blade, e o visual vem de um único CSS, `public/css/painel.css`, criado em `5a498bb` (`docs/ARQUITETURA.md`).
- Há um só projeto para manter, que era um dos motivos da escolha.
- Quando veio o app do paciente, em 2021, a API entrou no mesmo monólito, em `routes/api.php`: "tudo blade. a api mora no mesmo monolito" (`contexto/slack/arquitetura.md`, 2021-02-17). Ver [ADR-007](ADR-007-api-rest-versionada-na-url.md).

### Negativas

- A própria ata deixou a decisão aberta a revisão se surgisse um app ou um front mais rico. Em 2021, com o app do paciente, Rafael registrou que a API ficaria no mesmo monólito (Slack, 2021-02-17). Needs Input: se o painel em Blade também foi rediscutido. As fontes não dizem.
- Needs Input: quais custos ou limites a escolha trouxe na prática. Nenhuma fonte registra consequência negativa.

## Evidências

- Commits: `c5c258b` (2019-04-01, esqueleto com `package.json`, `webpack.mix.js`, Vue e SASS), `92b00f0` (2019-04-01, remove o front do esqueleto), `5a498bb` (2019-04-04, layout base do painel e `public/css/painel.css`), `4cef92a` (2019-04-08, login do painel em Blade).
- Arquivos: `resources/views/layouts/painel.blade.php`, `public/css/painel.css`, `routes/web.php`, `webpack.mix.js` (existe só em `c5c258b`), `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2: decisão, motivos e alternativa descartada); `contexto/slack/arquitetura.md` (2021-02-17). As fontes não divergem sobre o motivo.
- A data é a da ata, que registra a decisão e o porquê. A janela vai de `92b00f0` (2019-04-01) a `5a498bb` (2019-04-04), o commit que monta o layout do painel em Blade.
