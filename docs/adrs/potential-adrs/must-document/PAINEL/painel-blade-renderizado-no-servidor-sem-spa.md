# Potential ADR: Painel em Blade renderizado no servidor, sem front-end separado (sem SPA nem build de JavaScript)

**Module**: PAINEL
**Category**: Architecture
**Priority**: Must Document (Score: 135 — ver "Pontuação")
**Date Identified**: 2026-12-01

---

## Janela da decisão

- **Primeiro registro nas fontes**: 2019-04-01, commit `92b00f0` ("remove frontend do skeleton, vamos de blade puro", Rafael Lima, 16:40). Vem um dia **antes** da ata que formaliza a decisão (2019-04-02, kickoff técnico).
- **Último commit que implementa**: `5a498bb` (2019-04-04, layout base do painel em Blade + `public/css/painel.css`). `4cef92a` (2019-04-08, login do painel em Blade) fecha o esqueleto das telas.
- **Reafirmação**: `contexto/slack/arquitetura.md`, 2021-02-17 ("tudo blade. a api mora no mesmo monolito"). Nenhum commit posterior reabre a decisão.
- Estado no HEAD: continua valendo (`resources/views/*`, sem `package.json`, sem `resources/js`).

## Existing ADR Context

Nenhum ADR formal existe (`docs/adrs/` só tem `mapping.md`). Relacionada ao potencial ADR de API REST `/api/v1` (módulo API), que nasceu por causa do app do paciente e foi colocada **no mesmo monólito**, sem tirar o painel do Blade.

## What Was Identified

O painel da recepção e dos profissionais é um monólito Laravel com telas Blade renderizadas no servidor. Não há front-end separado, bundler nem JavaScript próprio: o visual vem de um único CSS escrito à mão, `public/css/painel.css` (259 linhas no HEAD). O commit `c5c258b` (projeto inicial, Laravel 5.8) trouxe o esqueleto padrão com `package.json`, `webpack.mix.js`, `resources/js/*` (incluindo um componente Vue de exemplo) e `resources/sass/*`; `92b00f0` apagou tudo isso no mesmo dia.

Contexto git: 52 commits tocam `resources/`, `public/css` e rotas do painel entre 2019 e 2025, todos incrementais (telas, ajustes de CSS). Nenhum reintroduz `package.json`, `webpack.mix.js`, `resources/js` ou `resources/sass` (conferido com `git log --all`). Não há `<script>`, `@vite` nem `mix()` nas views do HEAD.

## Why This Might Deserve an ADR

- **Impacto**: define como todas as telas são construídas e quem consegue mexer nelas; todo o painel (agenda, pacientes, profissionais, lista de espera, anexos, login).
- **Trade-offs visíveis**: simplicidade e um único projeto contra interface pouco dinâmica; o próprio kickoff reconhece que o front mais rico pode pedir revisão.
- **Alternativa explícita e descartada** na fonte (Node + SPA React), o que é exatamente o material de um ADR.
- **Temporal**: estável há mais de 6 anos; o app do paciente (2021) foi atendido por API no mesmo monólito em vez de mudar o painel.

### Os 3 Es
- Estrutural: sim (como a interface é construída e entregue).
- Evidente: sim (a ata registra motivos e alternativa; hoje ninguém novo infere o "porquê" olhando só o código).
- Estável: sim (2019 até o HEAD, 2025).

### Pontuação
Tratada como decisão de plataforma/framework de apresentação (Categoria 2 do Step 0, base 75) por julgamento do analista; Blade é parte do Laravel, mas a escolha "SSR sem SPA" é uma decisão própria, com alternativa registrada. Dimensões (estimativas do analista, não vêm das fontes): escopo 20 (todas as telas), custo de mudança 20, conhecimento do time 20. Total 135. Se o revisor preferir não aplicar o Step 0, sem a base a pontuação (60) cairia abaixo do corte de 75.

## Evidence Found in Codebase

### Rastros (de onde sai o porquê)
- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2: "**Decidido:** um monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade. Sem front-end separado."
  - Motivos registrados: (1) o time (Rafael e Juliana) domina PHP e Laravel; (2) com três meses de prazo não há espaço para aprender stack nova nem manter dois projetos (API + front); (3) as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.
  - Alternativa considerada: back-end em Node com SPA em React. Descartada: ninguém do time tem experiência real com a combinação e o prazo não comporta a curva de aprendizado. Rafael comentou que "pode fazer sentido rever no futuro se houver app ou front mais rico, mas não agora".
- `docs/ARQUITETURA.md` (jul/2019, `dd800dc`): "Não existe front-end separado nem build de JavaScript: cada tela é uma view Blade e o visual vem de um CSS simples em `public/css/painel.css`." Descreve o como, sem motivo novo.
- `contexto/slack/arquitetura.md`, 2021-02-17 10:02-10:03: Beatriz: "hoje tudo é Blade, né?"; Rafael: "tudo blade. a api mora no mesmo monolito, em routes/api.php".

### Commits (todos conferidos com `git cat-file -e`)
- `c5c258b` (2019-04-01) projeto inicial com esqueleto de front (Vue, mix, sass).
- `92b00f0` (2019-04-01) remove o front do esqueleto: apaga `package.json`, `webpack.mix.js`, `resources/js/app.js`, `resources/js/bootstrap.js`, `resources/js/components/ExampleComponent.vue`, `resources/sass/app.scss`, `resources/sass/_variables.scss`, `public/js/app.js`, `public/css/app.css`.
- `5a498bb` (2019-04-04) layout base do painel (`resources/views/layouts/painel.blade.php`, `public/css/painel.css`).
- `4cef92a` (2019-04-08) login do painel (`resources/views/auth/login.blade.php`).

### Arquivos
- No HEAD: `resources/views/layouts/painel.blade.php`, `resources/views/agenda/index.blade.php`, `public/css/painel.css`, `routes/web.php`.
- Só em commit (apagados): `package.json`, `webpack.mix.js`, `resources/js/*`, `resources/sass/*` em `c5c258b`.

## Alternativas (observáveis nas fontes)
- Node + SPA React: descartada (ata 2019-04-02), motivos acima.
- Esqueleto Laravel com Vue/Mix: existiu por algumas horas em `c5c258b` e foi removido em `92b00f0`; nenhuma fonte diz por que não foi usado além do que a ata registra.

## Consequências observáveis (só o que está nas fontes ou no código)
- Painel sem build de JS e com um CSS único (`docs/ARQUITETURA.md`; código no HEAD).
- O app do paciente (2021) consome uma API REST no mesmo monólito, e não reaproveita o painel (`contexto/slack/arquitetura.md`, 2021-02-17).

## Needs Input
- Por que o CSS é escrito à mão em vez de usar framework de CSS (Bootstrap, Tailwind etc.)? As fontes só dizem "CSS simples".
- Houve alguma reavaliação do painel em Blade depois do app do paciente e das telas novas (lista de espera, resumo do dia)? A ata de 2019 deixou a revisão em aberto ("se houver app ou front mais rico"); nenhuma fonte registra a revisão nem a decisão de não fazer. Perguntar à Camila / ex-time.
- A hora de `92b00f0` (01/04) é anterior à reunião (02/04): existiu conversa anterior ao kickoff? Não há registro.
- Não há consequências negativas ou custos registrados nas fontes (por exemplo, dificuldade de tornar telas mais interativas). Não inferir.

## Questions to Address in ADR (if created)
- Qual problema foi resolvido e com que restrições (prazo de 3 meses, time de 2 pessoas)?
- Quais critérios fariam reabrir a decisão (a própria ata cita app ou front mais rico)?

## Related Potential ADRs
- API REST `/api/v1` com Sanctum (módulo API).
- Monólito Laravel como plataforma (módulo de arquitetura geral).
