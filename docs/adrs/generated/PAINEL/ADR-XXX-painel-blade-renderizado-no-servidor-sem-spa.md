# ADR-XXX: Painel em Blade renderizado no servidor, sem front-end separado

**Status:** Proposed
**Date:** 2019-04-02

## Contexto

O Horalis é um sistema de agenda para clínicas. Na reunião de kickoff técnico (2019-04-02), o MVP foi definido com agenda por profissional, cadastro de pacientes, marcação/remarcação/cancelamento pela recepção, lembrete por e-mail e relatório mensal, com prazo de três meses (clínicas parceiras em produção no começo de julho). O prazo foi descrito como inegociável (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seções 1 e 2).

O time técnico era Rafael Lima e Juliana Prado, ambos com domínio de PHP e Laravel. Era preciso decidir como construir a interface do painel da recepção e dos profissionais.

O projeto nasceu em 2019-04-01 com o esqueleto padrão do Laravel 5.8, que inclui `package.json`, Laravel Mix, um componente Vue de exemplo e SASS (`c5c258b`). Poucas horas depois esse front-end foi removido (`92b00f0`), antes da ata que formaliza a decisão.

## Opções consideradas

1. **Monólito Laravel com telas renderizadas no servidor em Blade, sem front-end separado** (escolhida).
2. **Back-end em Node com SPA em React** (descartada na ata).
3. **Esqueleto Laravel com Vue e Mix** (existiu em `c5c258b` e foi removido em `92b00f0`; nenhuma fonte registra avaliação além disso).

## Decisão

Opção 1: um monólito PHP/Laravel com as telas em Blade, sem front-end separado, sem bundler e sem JavaScript próprio. O visual vem de um único CSS escrito à mão.

Motivos registrados na ata de 2019-04-02:

- o time domina PHP e Laravel e já entregou projetos assim;
- com três meses de prazo, não havia espaço para aprender stack nova nem para manter dois projetos (API e front);
- as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.

Motivo da rejeição da opção 2, também na ata: ninguém do time tem experiência real com a combinação Node + React, e o prazo não comporta a curva de aprendizado. Rafael comentou que "pode fazer sentido rever no futuro se houver app ou front mais rico, mas não agora".

Needs Input: por que o CSS é escrito à mão em vez de usar um framework de CSS? As fontes só dizem "CSS simples".

Needs Input: houve conversa anterior ao kickoff? O commit `92b00f0` (2019-04-01) antecede a ata (2019-04-02) e não há registro dessa conversa.

## Consequências

Positivas (registradas nas fontes ou observáveis no código):

- O painel não tem build de JavaScript e usa um único CSS (`docs/ARQUITETURA.md`; `public/css/painel.css` no HEAD).
- Há um só projeto a manter, em vez de dois (motivo declarado na ata).
- Quando o app do paciente surgiu (2021-02-17), a API REST foi colocada no mesmo monólito, em `routes/api.php`, sem alterar o painel em Blade: "tudo blade. a api mora no mesmo monolito" (`contexto/slack/arquitetura.md`).

Negativas:

- A ata registra que a decisão pode ser revista se houver app ou front mais rico. Nenhuma fonte registra se essa revisão ocorreu depois do app do paciente e das telas novas. Needs Input: houve reavaliação do Blade depois de 2021, ou decisão explícita de não fazê-la? Perguntar à Camila ou ao ex-time.
- Needs Input: quais custos ou limitações a decisão trouxe (por exemplo, para telas mais interativas)? Nenhuma fonte registra consequências negativas.

## Evidências

Commits (conferidos com `git cat-file -e`):

- `c5c258b` (2019-04-01): projeto inicial Laravel 5.8, com esqueleto de front (`package.json`, `webpack.mix.js`, Vue, SASS).
- `92b00f0` (2019-04-01, "remove frontend do skeleton, vamos de blade puro"): remove `package.json`, `webpack.mix.js`, `resources/js/*`, `resources/sass/*`, `public/js/app.js`, `public/css/app.css`.
- `5a498bb` (2019-04-04): layout base do painel em Blade e `public/css/painel.css`.
- `4cef92a` (2019-04-08): login do painel em Blade.
- `dd800dc` (2019-07-03): `docs/ARQUITETURA.md` descreve o resultado, sem motivo novo.

Arquivos no HEAD: `resources/views/layouts/painel.blade.php`, `resources/views/agenda/index.blade.php`, `public/css/painel.css`, `routes/web.php`.
Arquivos só em commit: `package.json`, `webpack.mix.js`, `resources/js/*`, `resources/sass/*` (em `c5c258b`).

Rastros (de onde sai o porquê):

- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2 (decisão, motivos e alternativa descartada).
- `docs/ARQUITETURA.md` (descreve o como).
- `contexto/slack/arquitetura.md`, 2021-02-17, 10:02-10:03 (reafirmação).

As fontes não divergem quanto ao motivo.

---

## Notas (fora do corpo da decisão)

**Data.** Janela da decisão: de 2019-04-01 (`92b00f0`, primeiro registro) a 2019-04-04 (`5a498bb`, último commit que a implementa; `4cef92a`, 2019-04-08, fecha o esqueleto das telas). Datas possíveis: 2019-04-01 (commit `92b00f0`, primeira ação), 2019-04-02 (ata que formaliza e registra o porquê) ou 2019-04-04 (`5a498bb`). Adotada 2019-04-02 por ser a data do rastro que registra a decisão e seus motivos; a escolha final é do revisor.

**Status proposto.** Accepted, porque o HEAD continua sem `package.json`, `resources/js` ou `resources/sass`, e nenhum commit posterior reabre a decisão (`git log --all`). Registrado como Proposed até confirmação.

**Relações propostas.** (a) ADR da API REST `/api/v1` (módulo API): relacionada, pois a API do app do paciente foi colocada no mesmo monólito sem mexer no painel (`contexto/slack/arquitetura.md`, 2021-02-17). (b) ADR do monólito Laravel como plataforma: relacionada, pois a ata trata as duas decisões juntas na seção 2. Nenhuma relação de substituição encontrada.
