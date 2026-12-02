# Não é ADR: experimento Meilisearch + Laravel Scout na busca de pacientes

**Module**: INFRA (a busca em si pertence a PAINEL)
**Veredito**: experimento curto, revertido. Não registrar como ADR de decisão vigente; listar entre os "avaliados e descartados" no índice.

## Janela e rastros
- **Primeiro registro e fim**: 2023-05-09 (Slack `geral`, 11:00) até 2023-06-07 (container desligado, 14:10). Commits, conferidos e na `main`: `0494bd3` (2023-05-16, meilisearch no compose), `a08461f`, `8629f57` (2023-05-18, indexa pacientes), reverts `a9de541`, `307e564`, `c99efbb` (2023-06-06).
- **Arquivos**: `docker-compose.yml`, `.env.example` (existiam em `0494bd3`; removidos em `307e564`).

## O que aconteceu (fontes)
- Motivo do teste (Marcos, 2023-05-09): clínicas grandes reclamavam que a busca por nome não acha com erro de digitação ou sem acento. Rafael: "é teste. duas semanas e a gente decide".
- 2023-05-24: o Meilisearch reiniciou de madrugada e perdeu atualizações; Thiago reindexou.
- Motivo da reversão (2023-06-06, Marcos e Thiago): "mais um serviço pra manter (índice, reindexação quando falha, backup, alerta)" e, para o volume atual, "a diferença foi pequena"; a maior clínica tem cerca de 30 mil pacientes e a busca no banco dá conta.
- Os rastros concordam entre si.

## 3 Es
Estrutural: não (nunca chegou à produção como decisão, 4 semanas). Evidente: só como lição. Estável: não (revertido). 

## Vale guardar
A lição ("não adicionar serviço de busca para ~30 mil pacientes; reavaliar se o volume crescer") pode virar nota na ADR de busca/PAINEL, se existir. Needs Input: se o limiar de volume que reabriria a decisão foi discutido.
