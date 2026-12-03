# Horalis: as decisões e a arquitetura de hoje

A Horalis é um sistema de agenda para clínicas. Quem tomou a maior parte das decisões técnicas entre 2019 e 2024 [já saiu da empresa](contexto/LEIA-ME.md), e o documento de arquitetura que havia é de 2019. Para saber o que foi decidido, quando e por quê, o trabalho partiu do código, do histórico do git e do que sobrou de conversas, atas, um e-mail e um postmortem.

Como a IA completa lacunas com o que parece razoável, a regra foi só afirmar o que uma fonte mostra. Quando nenhuma delas explica o porquê de uma decisão, o documento diz "Needs Input" e conta o que falta saber.

O [enunciado original](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes) está no repositório base.

## Como ler esta entrega

| Ordem | Documento | O que traz |
|---|---|---|
| 1 | [Índice das ADRs](docs/adrs/README.md) | Linha do tempo, relações e candidatos descartados |
| 2 | [ADRs](docs/adrs/) | 16 decisões, uma por arquivo |
| 3 | [HLD](docs/HLD.md) | Como o sistema é hoje e os riscos |
| 4 | [C1: contexto](docs/c4/horalis-c1.puml) | Quem usa a Horalis e com o que ela conversa |
| 5 | [C2: containers](docs/c4/horalis-c2.puml) | As partes que rodam e como se falam |
| 6 | [C3: componentes](docs/c4/horalis-c3.puml) | O que há dentro da aplicação |

Com pouco tempo, vale ler o índice e ir direto para a [ADR-013](docs/adrs/ADR-013-schema-unico-com-tenant-id.md), que desfaz uma decisão anterior e precisa escolher entre duas fontes que discordam sobre o motivo.

Em `docs/adrs/` também ficou o material de trabalho: o [mapeamento](docs/adrs/mapping.md), os [candidatos](docs/adrs/potential-adrs-index.md) e os rascunhos em `generated/`. O mapeamento e os rascunhos foram mantidos com os erros que tinham, alguns deles contados no fim deste README, então o que vale são as ADRs finais.

Para conferir a sintaxe dos diagramas com o PlantUML:

```bash
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

## Ferramentas de IA

| Ferramenta | Papel |
|---|---|
| Claude Code | Leu as fontes, adaptou os prompts dos plugins, escreveu os textos finais e os scripts de conferência |
| Plugin `adrs-management` | Fez o mapeamento, os candidatos e os rascunhos das ADRs |
| Plugin `diagrams-generator` | Fez o rascunho dos diagramas C4 |
| context7 | Trouxe a documentação da biblioteca C4, mas só da versão atual (a usada foi a 2.14.0) |

Os dois plugins vêm do repositório `devfullcycle/claude-mkt-place`.

As decisões ficaram comigo: escolhi quais candidatos viraram ADR, com que data, status e relações, e qual fonte adotar quando elas discordam. Também decidi o que os diagramas mostram e quais riscos ficam no HLD.

## Como o trabalho foi organizado

1. Antes de usar os plugins, o Claude Code leu os rastros e listou os 163 commits da história original, os arquivos apagados e o que existe hoje no código. Essa lista serviu depois para conferir o que os plugins achavam.
2. O plugin mapeou o código e procurou candidatos a ADR em dez módulos, e o resultado foi comparado com a lista do passo 1.
3. Entre os candidatos, escolhi 16 decisões. Os que ficaram de fora estão no índice, cada um com o motivo.
4. O plugin fez um rascunho de cada ADR, e o Claude Code reescreveu todos, conferindo no git e nos rastros. Mesmo assim alguns erros passaram, e só apareceram na revisão do passo 9.
5. A linha do tempo e o diagrama do índice foram montados a partir dos metadados das ADRs.
6. O sistema subiu com Docker, para conferir os serviços e o login antes de descrevê-los.
7. O HLD foi escrito a partir do código atual, e revisei a lista de riscos.
8. Os diagramas C4 partiram do HLD e foram conferidos no código.
9. O Claude Code rodou três prompts de revisão meus contra as ADRs, o HLD e o C4, e autorizei as correções depois de ver os resultados.

Scripts conferiram commits, caminhos, datas, links e relações. Para saber se eles pegavam mesmo os problemas, foram testados com erros colocados de propósito. Esses scripts ficaram fora do repositório porque a entrega só pode mudar `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e este README.

## Prompts

Os três primeiros prompts são comandos dos plugins, que o Claude Code adaptou seguindo as decisões que tomei. Os três últimos, de revisão, fui eu que escrevi, partindo de roteiros que o Claude Code sugeriu. Todos estão como rodaram, a não ser pelo caminho da minha máquina, que aparece como `<PASTA>`.

### Procurar candidatos a ADR

Rodou uma vez para cada um dos dez módulos, trocando `<MÓDULO>`.

```text
Identify potential ADRs for the <MÓDULO> module with --project-dir=<PASTA>/projeto --output-dir=<PASTA>/projeto/docs/adrs

Restrições deste repositório (obrigatórias):
- O mapping já existe em docs/adrs/mapping.md. Analise só o módulo <MÓDULO>.
- Crie arquivos SOMENTE dentro de projeto/docs/adrs/potential-adrs/. NÃO crie nem altere docs/adrs/potential-adrs-index.md (outros agentes rodam em paralelo; o índice será montado depois). Não altere nenhum outro arquivo e não rode comandos que modifiquem o git.
- Fontes: código, git log (163 commits, 2019–2025) e os rastros contexto/, docs/ARQUITETURA.md e docs/postmortems/. Rastros podem estar errados ou desatualizados.
- Para cada potencial ADR, registre: a janela da decisão (primeiro registro nas fontes, discussão ou commit, até o último commit que a implementa), os hashes curtos que a sustentam (conferidos com git cat-file -e), os caminhos de arquivo (que existam no HEAD ou em algum commit da main) e o rastro de onde sai o porquê.
- Motivos, alternativas e consequências só das fontes. O que as fontes não respondem: escreva "Needs Input" dizendo o que falta saber. Não preencha com o que parece razoável.
- Se as fontes divergem sobre o motivo, registre as duas versões com a fonte de cada uma.
- Uma decisão por arquivo. Avalie também pelos 3 Es (estrutural, evidente, estável) e diga quando o caso parece não ser matéria de ADR (incidente, bug fix, formatter, ajuste local, experimento curto, convenção de processo).
- Escreva em português do Brasil.
```

### Escrever o rascunho de cada ADR

Rodou uma vez para cada ADR. O plugin, por padrão, estima datas, traduz os status e não cita commits, então o prompt muda essas três regras.

```text
Generate formal ADR from <ARQUIVO(S)> with --output-dir=<PASTA>/projeto/docs/adrs --context-dir=<PASTA>/projeto/contexto

Este é um RASCUNHO; regras deste repositório que prevalecem sobre as instruções padrão do gerador:
- Grave um único arquivo em projeto/docs/adrs/generated/<MÓDULO>/ADR-XXX-<titulo-em-kebab-case>.md. Não crie nem altere nenhum outro arquivo e não rode comandos que modifiquem o git.
- Escreva em português do Brasil, mas mantenha os status em inglês (Proposed, Accepted, Rejected, Deprecated, Superseded), a marcação literal "Needs Input" (em inglês) e a data no formato AAAA-MM-DD.
- A data tem de ser a de um commit ou de um rastro (contexto/, docs/ARQUITETURA.md, docs/postmortems/) citado na própria ADR, dentro da janela da decisão (primeiro registro nas fontes até o último commit que a implementa). Nunca estime nem subtraia anos. Se houver mais de uma data possível, escreva as opções numa nota no fim.
- Seções: Contexto, Opções consideradas, Decisão, Consequências (positivas e negativas) e uma seção Evidências com os hashes curtos (conferidos com git cat-file -e), os caminhos de arquivo (existentes no HEAD ou em algum commit da main) e os rastros de onde sai o porquê.
- Motivos, alternativas e consequências só das fontes. Lacuna = "Needs Input: <o que falta saber>". Se as fontes divergem sobre o motivo, registre as duas versões com a fonte de cada uma e não escolha.
- Não decida status final nem relações com outras ADRs: proponha numa nota no fim, com a evidência.
- Não registre opinião nem riscos que você enxergar; isso vai em outro documento.
```

### Desenhar o C4

Rodou uma vez, depois do HLD pronto, que fez o papel do documento que o plugin pede.

```text
Generate C4 diagrams from <PASTA>/projeto/docs/HLD.md with output folder <PASTA>/work/c4-rascunho (no images)

Este é um RASCUNHO; estas regras prevalecem sobre as instruções padrão do gerador:
- A fonte é o HLD (não existe FDD). Confira containers e componentes no código em projeto/app, projeto/routes, projeto/config e projeto/docker-compose.yml. Se HLD e código não baterem, aponte no relatório em vez de escolher.
- Gere só horalis-c1.puml, horalis-c2.puml e horalis-c3.puml (não gere C4 de código) e um horalis-c4.md com a análise. Não crie nem altere nenhum outro arquivo e não rode comandos que modifiquem o git.
- Use !include <C4/C4_Context>, <C4/C4_Container> e <C4/C4_Component>, sem URL remota.
- Português do Brasil com acentos; tecnologias com o nome original.
- C1: pessoas e sistemas externos de hoje (equipe da clínica, paciente, app do paciente, WhatsApp Cloud API, Twilio, Sentry).
- C2: todos os containers de hoje (nginx, app, worker, scheduler, PostgreSQL, Redis, armazenamento S3). Toda relação com tecnologia ou protocolo no 4º argumento de Rel. Retrate produção pelo que as fontes citam (RDS, ElastiCache, S3) com uma nota de que em desenvolvimento o S3 é o adobe/s3mock.
- C3: componentes do container app (a aplicação que atende painel e API). Worker e scheduler são outros containers.
- Nada que deixou de existir aparece como atual: sem schema por clínica, canal de e-mail, MinIO, Meilisearch, VPS ou disco local para anexos.
- Não invente: cada elemento e cada relação precisa existir no HLD ou no código.
```

### Conferir se cada afirmação das ADRs tem prova

Rodou nas 16 ADRs, em quatro lotes.

```text
Leia as 16 ADRs em docs/adrs/ADR-*.md. Ignore generated/ e potential-adrs/, que são rascunhos. Trabalhe em lotes de 4, na ordem dos números, e pare no fim de cada lote.

Confira cada afirmação sobre:
- data da decisão;
- motivo;
- quem decidiu ou propôs;
- opções consideradas e por que foram descartadas;
- consequências;
- status e relação com outra ADR.

Abra a fonte antes de responder; não confie na citação:
- commit: use `git show <hash>` e leia o diff, não só a mensagem;
- rastro (contexto/, docs/ARQUITETURA.md, docs/postmortems/): abra o arquivo e copie o trecho;
- código: veja se a afirmação vale hoje (HEAD) ou só em um commit antigo.

Outra ADR, o README, o HLD e os rascunhos não servem como prova. Um commit prova o que mudou e quando. Ele só prova o motivo se o motivo estiver escrito na mensagem ou no diff.

Dê um veredito a cada afirmação:
- PROVADA: a fonte diz isso;
- PARCIAL: a fonte diz só uma parte, ou a ADR foi além;
- SEM PROVA: a fonte não diz isso;
- CONTRADITA: uma fonte diz outra coisa.

Confira também cada "Needs Input": procure a resposta em todas as fontes. Se achar, mostre onde. Se não achar, diga onde procurou. Se as fontes discordarem sobre um motivo, mostre as duas versões e não escolha.

Não altere arquivos, não rode comandos que mudem o git e não complete o que a fonte não diz.

Responda com uma tabela por ADR: ADR | afirmação | veredito | prova (hash ou arquivo:linha, com trecho curto) | o que falta ou diverge.
Inclua todas as afirmações. No fim do lote, liste só as que não são PROVADA e os "Needs Input" que têm resposta, dos mais graves aos menos graves.
```

### Procurar erros no HLD e no C4

```text
Compare docs/HLD.md e docs/c4/*.puml com o código de hoje (HEAD): app/, bootstrap/, routes/, config/, database/, resources/, public/, lang/, docker/, tests/, docker-compose.yml, .env.example e composer.json. Para o que o HLD diz da produção, confira contexto/ e docs/postmortems/.

Procure:
- o que o documento cita e não existe mais;
- o que existe e ficou de fora. Containers precisam estar todos no HLD e no C2. Nos componentes, aponte só o que muda o entendimento do sistema;
- o que existe, mas está descrito errado: quem chama quem, por qual protocolo, nome, versão ou valor padrão;
- o que não bate entre o HLD, o C1, o C2 e o C3;
- o que vale só no desenvolvimento e aparece como produção, ou o contrário;
- Needs Input que alguma fonte responde;
- trecho que fala de uma escolha com ADR vigente e não linka a ADR, ou linka a errada.

Abra o arquivo antes de responder. Classe, pacote ou configuração que existe pode não estar em uso: procure quem chama. Um documento não prova o outro, e comentário no código também não é prova.

Para cada caso, mostre o trecho do documento (arquivo:linha) e o arquivo que o contradiz (arquivo:linha, com o trecho). Se algo não existe ou ficou de fora, mostre a busca que você fez.

Se não tiver certeza, marque como DÚVIDA, separado dos erros. Diga o que procurou, onde e o que falta saber. Não escolha a resposta mais provável.

Responda com uma tabela: nº | tipo | trecho do documento | prova | ERRO ou DÚVIDA. Ponha os erros primeiro. No fim, liste o que você conferiu e estava certo, e o que não conseguiu conferir.

Não corrija nada, não altere arquivos e não rode comandos que mudem o git.
```

### Tentar derrubar a ADR-013

```text
Verifique a ADR-013 (docs/adrs/ADR-013-schema-unico-com-tenant-id.md) e tente provar que ela está errada.

Use só as fontes: git (mensagens, diffs e código de cada commit), contexto/ (conversas, atas e e-mails), docs/ARQUITETURA.md e docs/postmortems/. Não use outras ADRs, o HLD, o README nem os rascunhos como prova. Abra cada fonte; não confie na citação.

Considere que a ADR dá menos peso à mensagem da Helena, de 2023, porque ela não estava na reunião de 20/05/2022. Mas ela recebeu o e-mail da DPO de 03/05, que fala de uma call sobre juntar os dados das clínicas. Ela pode ter sabido do motivo antes da reunião? A decisão já estava tomada antes de 20/05, ou ainda era só uma ideia? O motivo da ata, o deploy, se sustenta?

Tente derrubar também: a data, as opções, a ligação com as ADR-003 e ADR-012, as consequências e cada Needs Input.

Só derrube algo com um trecho de fonte que mostre o erro. Falta de prova não prova erro: pode ser Needs Input. Se a dúvida não se confirmar, diga isso. Não force um erro.

Diga o que você conseguiu derrubar, o que resistiu e o que deveria estar como Needs Input. Em cada item, mostre a frase da ADR, a fonte (hash ou arquivo:linha) e o trecho. No que resistiu, diga como tentou derrubar. No Needs Input, diga o que falta saber e onde procurou. Aponte também os Needs Input que uma fonte já responde.

Não altere arquivos, não rode comandos que mudem o git e não complete o que a fonte não diz.
```

## Erros da IA e como foram pegos

### 1. Data errada na interface dos canais

O rascunho da ADR-006 dizia que o método `nome()` entrou na interface `CanalLembrete` em 2023, no commit `16d93d2`. Só que `git show 850b301:app/Lembretes/CanalLembrete.php` já mostra o `nome()` em 2020: o que o commit de 2023 acrescentou foi o `aceita()`. Na versão final, a [ADR-006](docs/adrs/ADR-006-sms-pelo-twilio-atras-da-interface-de-canal.md) trata o `nome()` como parte da interface de 2020, e o `aceita()` ficou na [ADR-014](docs/adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-sms.md), que é a de 2023.

### 2. Disco local removido um ano antes da hora

O mapeamento dava o disco local de anexos como removido em agosto de 2021, nos commits `1eec607` e `4e96d46`, que é quando os anexos e a sessão saíram do disco. Mas a configuração do disco continuou lá por mais um ano, até o `d7a7363` (2022-08-09), como mostra o diff. O índice dos candidatos e a [ADR-010](docs/adrs/ADR-010-anexos-no-s3-com-url-temporaria.md) usam essa data.

### 3. Período que deixava de fora um commit da própria lista

Para o schema por clínica, o mapeamento dizia que os primeiros commits iam de 2019-05-06 a 2019-05-14, mas incluía na lista o `47031f4`, que é de 2019-05-17 (`git log -1 47031f4`). O [índice dos candidatos](docs/adrs/potential-adrs-index.md) registra a data certa.

### 4. Ligações erradas no C3

O rascunho do C3 ligava a API à criptografia do CPF, embora nenhum controller da API use `HashCpf`, e mostrava só a API mandando erros ao Sentry, quando quem faz isso é `app/Exceptions/Handler.php`, para a aplicação inteira. Na versão final do [C3](docs/c4/horalis-c3.puml), a primeira ligação saiu, e a do Sentry passou a sair do tratamento de erros.

### 5. Destino errado dos logs no HLD

O HLD dizia que, por padrão, o log ia para um arquivo. Quem notou o problema foi o agente que desenhou o C4: o `.env.example` usa `LOG_CHANNEL=stderr`, que manda o log para a saída do contêiner. A seção de observabilidade do [HLD](docs/HLD.md) agora explica os dois casos.

### 6. API que perdeu campos "sem tirar nada"

A ADR-007 dizia que a API tinha crescido "sem tirar nada", até que meu prompt de revisão das ADRs foi aos diffs e achou duas mudanças que tiravam alguma coisa. O `5da94bb` apagou `profissional_id` e `servico_id` da resposta, e o `1cd87ff` passou a devolver a lista de consultas em páginas de 20. A [ADR-007](docs/adrs/ADR-007-api-rest-versionada-na-url.md) conta as duas e, como nenhuma fonte diz se o app foi avisado, deixa isso como Needs Input.

### 7. E-mail que a ADR-013 não contava

A ADR-013 adotou o motivo que está na ata da reunião e deu menos peso ao que a Helena escreveu em 2023, com o argumento de que ela não estava na reunião e que a mensagem era "um comentário de memória". Só que nenhuma fonte diz que foi de memória, e meu prompt sobre essa ADR mostrou que a Helena também recebeu o [e-mail da DPO](contexto/emails/2022-05-03-dpo-criptografia.md), que cita uma call da véspera sobre o assunto. Ela pode, então, ter ouvido o motivo antes da reunião, mas o e-mail não conta o que foi dito na call. Por isso a [ADR-013](docs/adrs/ADR-013-schema-unico-com-tenant-id.md) continua com o motivo da ata, agora contando o e-mail e deixando como Needs Input o que a Helena ouviu.

### Um erro evitado antes de rodar

Lendo as instruções do gerador de ADRs antes de usá-lo, apareceu uma regra para quando ele não acha a data: "Date Identified minus 1-2 years". Como isso criaria datas sem fonte, o prompt proibiu estimar.
