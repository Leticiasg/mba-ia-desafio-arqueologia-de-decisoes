# Potential ADR: Duas instâncias da aplicação atrás de balanceador (e a exigência de aplicação sem estado local)

**Module**: INFRA
**Category**: Infraestrutura / escalabilidade
**Priority**: Must Document (Score: 125)
**Date Identified**: 2026-12-01

**Janela da decisão**: 2021-05-11 (`69b2887`, primeira preparação para balanceador) até 2021-08-18 (Slack: "duas instâncias de volta no balanceador"); commits que fecham o requisito de estado: `1eec607` (2021-08-11) e `4e96d46` (2021-08-17).

---

## What Was Identified

A produção roda a aplicação Laravel em duas instâncias atrás de um balanceador (confirmado pelo postmortem de abril/2022). A primeira tentativa foi em 2021-08-09 e foi revertida no mesmo dia, porque o upload de anexo gravava em disco local e a sessão em arquivo, e a requisição seguinte caía na outra instância (anexo "sumiu" com 404, usuário deslogado). A segunda instância só voltou em 2021-08-18, depois de anexos irem para o S3 e sessões para o Redis. O resultado é uma regra estrutural: nenhuma instância pode guardar estado local de requisição.

O motivo de ter duas instâncias (capacidade? disponibilidade? deploy sem parada?) não aparece em nenhuma fonte.

## Why This Might Deserve an ADR

- **Impact**: obriga anexos, sessão, cache e fila a viver fora da instância; condiciona qualquer feature que escreva em disco.
- **Trade-offs**: ganho de capacidade/disponibilidade (não registrado) contra a restrição acima; custo de uma segunda instância (não registrado).
- **Team Knowledge**: um agente novo pode voltar a gravar em `storage/` e quebrar silenciosamente com 2 nós.
- **Future Implications**: o deploy da pipeline atualiza "as duas instâncias" (postmortem), o que também abriu a janela de estado misto de 2022-04-12.
- **Temporal Context**: estável desde 2021-08-18.

3 Es: estrutural sim; evidente sim; estável sim.

## Evidence Found in Codebase

### Key Files
- [`app/Http/Middleware/TrustProxies.php`](../../../../../app/Http/Middleware/TrustProxies.php)
- [`.env.example`](../../../../../.env.example) - `SESSION_DRIVER=redis`, `CACHE_DRIVER=redis`
- [`routes/web.php`](../../../../../routes/web.php) - `Route::get('/health', ...)`
- [`config/session.php`](../../../../../config/session.php), [`config/filesystems.php`](../../../../../config/filesystems.php)

### Commits (conferidos, todos na `main`)
`69b2887` (2021-05-11), `3f8c39d` (2021-06-22, `/health` retorna `{"status":"ok"}` sem checar banco; a finalidade para o balanceador é inferência, o commit não diz), `1eec607` (2021-08-11), `4e96d46` (2021-08-17), `220dd2e` (2021-08-12).

### Rastros
- `contexto/slack/arquitetura.md` 2021-08-10 09:12 a 11:13: Thiago subiu a segunda instância "ontem no fim do dia"; Marcos reproduz "o anexo sumiu" uma vez sim, uma vez não; Juliana: anexo em `storage/app/anexos`, "upload caiu numa instância e o download na outra"; Thiago: usuários deslogados; sessão em `storage/framework/sessions`; Rafael: "tira a segunda instância por enquanto"; depois, S3 com URL pré-assinada e sessão no Redis.
- Slack 2021-08-18 08:50: "anexos copiados (uns 41 mil arquivos), sessão no redis, duas instâncias de volta no balanceador"; 10:02: teste alternando instância.
- `docs/postmortems/2022-04-12-deploy-travado.md`: "Duas instâncias da aplicação Laravel atrás de um balanceador".

### Impact Analysis
- Introduced: 2021-08-09 (tentativa), 2021-08-18 (definitiva).
- Modified: sem mudança posterior visível no repo.
- Surpresa: o incidente de 2021-08-10 é a causa documentada dos ADRs de S3 e sessão no Redis (módulo ANEXOS); aqui interessa o requisito de estado externo.

### Divergências
- Nenhuma entre fontes sobre o fato. Sobre o motivo: ausente.

## Alternativas (observáveis)
- Sessão sticky no balanceador ou volume compartilhado: não aparecem nas fontes. Needs Input se foram consideradas.

## Questions to Address in ADR (if created)
- Needs Input: por que duas instâncias (carga, disponibilidade, deploy sem parada)? Quem pediu?
- Needs Input: qual balanceador e política de saúde (ALB? o código só traz `HEADER_X_FORWARDED_AWS_ELB`, sugestão de ELB/ALB, não prova) e o que o `/health` é de fato usado para.
- Needs Input: `TrustProxies` voltou a `null` em `40d1dc9` (2023-07-11); como a produção confia no balanceador hoje?

## Related Potential ADRs
- `migracao-vps-para-aws.md`, `redis-como-fila-e-worker-dedicado.md`; ANEXOS (S3) em outro módulo.

## Additional Notes
Possível consolidar com o ADR da migração se o time preferir uma decisão só; mantive separado porque a janela, o incidente e o requisito resultante são distintos.
