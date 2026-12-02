# ADR-XXX: Criptografia de campo para CPF e notas clínicas, com hash HMAC do CPF para busca

**Status:** Proposed
**Date:** 2022-05-04

## Contexto

Em 2022-05-02 a equipe (Rafael Lima e Helena Duarte) consultou a DPO (Paula Mendes, consultoria externa) sobre deixar de separar cada clínica em um schema próprio e passar a guardar os dados de todas juntos, com identificação da clínica em cada registro. A call não tem ata; só é citada no e-mail da DPO de 2022-05-03 ("call de ontem").

Até então, o isolamento por schema era o controle de LGPD adotado no kickoff de 2019-04-02, por orientação do advogado da empresa, e é o que `docs/ARQUITETURA.md` ainda descreve.

Segundo o e-mail da DPO, a unificação não é proibida pela LGPD, mas muda o nível de proteção que "vem de graça" pela separação. Ela aponta que:

- as notas clínicas são dado de saúde (sensível) e o CPF é identificador;
- a criptografia em repouso do banco gerenciado (RDS) já está ativa e deve continuar, mas protege contra outro risco (levar o disco ou um backup). Não protege contra acesso pela aplicação, nem contra consultas: qualquer pessoa ou rotina com acesso ao banco, ou uma consulta mal escrita que traga registros de outra clínica, vê o texto claro;
- a recepção busca paciente por CPF "o tempo todo", e um CPF cifrado não pode ser pesquisado diretamente.

## Opções consideradas

1. **Criptografia de campo pela aplicação (CPF e notas clínicas), com um hash com chave do CPF numa coluna paralela para a busca.** Orientação da DPO (itens 1 e 3 do e-mail), aceita por Rafael Lima em 2022-05-04.
2. **Manter só a criptografia em repouso do RDS.** Rejeitada pela DPO no e-mail (item 2), pelos motivos acima.
3. **Unificar as bases primeiro e criptografar depois.** Rejeitada pela DPO (item 4): recomenda unificar só depois que a criptografia estiver em produção e os dados existentes convertidos, sem fazer as duas coisas ao mesmo tempo.

Não há registro, nas fontes, de comparação com outras formas de criptografar nem com outras construções para a busca. Needs Input: por que o cast `encrypted` do Laravel e não outra abordagem, quem escolheu e se houve avaliação de alternativas. Needs Input: por que HMAC-SHA256 e não outra construção, e por que só busca por CPF completo, sem alternativa de busca parcial.

## Decisão

Gravar `cpf` (Paciente) e `notas_clinicas` (Agendamento) criptografados pela aplicação, campo a campo, com o cast `encrypted` do Laravel. A coluna `cpf` passou a `text` para caber o texto cifrado. Os dados existentes foram convertidos por um comando de uso único.

Para a busca por CPF, guardar ao lado dele a coluna `cpf_hash`, calculada com HMAC-SHA256 sobre os dígitos do CPF (a normalização remove os não dígitos) e uma chave própria, `CPF_HASH_KEY`, separada da chave da aplicação. O hash é recalculado quando o CPF muda. A busca por CPF da recepção e a checagem de CPF duplicado no cadastro comparam o hash. A busca por nome segue em texto claro.

A DPO pediu que a migração para a base única só acontecesse depois disso, e a ata de 2022-05-20 registra essa exigência como condição para a unificação por `tenant_id`.

Motivo, segundo as fontes: o e-mail da DPO (2022-05-03) e a ata de 2022-05-20 coincidem; a ata repete a exigência, atribui-a à DPO e acrescenta só que "a separação física deixa de existir, o que aumenta o peso dos dados sensíveis em texto claro". Não há divergência de motivo entre as fontes que tratam do tema.

## Consequências

Positivas:

- quem olha a tabela diretamente vê texto cifrado; só a aplicação, com a chave, lê os valores (e-mail da DPO, item 1);
- a busca por CPF continua funcionando por igualdade exata, e "529.982.247-25" e "52998224725" geram o mesmo hash;
- `cpf` e `cpf_hash` ficam ocultos na serialização do model `Paciente`.

Negativas (observáveis no código; não são motivos declarados nas fontes):

- colunas cifradas não são pesquisáveis por SQL; a busca por CPF só aceita o número completo;
- escrita via `DB::table` ignora o cast (o comando de conversão faz isso de propósito);
- a mesma `CPF_HASH_KEY` precisa existir em todos os ambientes, senão a busca deixa de achar registros; trocar a chave exige recalcular o hash de todos os pacientes (inferência do código; nenhuma fonte trata de rotação);
- a migration do hash não cria índice único em `cpf_hash`; a unicidade é checada por consulta no controller, e o model usa o escopo global de tenant, então a checagem é por clínica.

Lacunas:

- Needs Input: onde a `APP_KEY` (chave do cast, padrão do framework) e a `CPF_HASH_KEY` de produção são guardadas, quem tem acesso e se há plano de rotação. O e-mail diz apenas que as chaves devem ficar separadas do banco.
- Needs Input: se CPF repetido em clínicas diferentes é intencional.
- Needs Input: se o RIPD foi atualizado (a DPO ofereceu; Rafael ficou de avisá-la) e se o acesso direto ao banco de produção foi restringido e registrado (recomendações da DPO). Nenhuma fonte confirma.
- Needs Input: data real de deploy de cada commit. A ata de 2022-05-20 diz que casts e `cpf_hash` "já estão em produção desde 17/05"; o git mostra o cast em `1be1d22` (05-10), o hash em `98ff77d` (05-12) e o backfill em `1896d92` (05-17). A ata também trata o código como em produção antes dos testes (`0b019de`, 05-24). Needs Input: se foi a produção sem testes ou se havia testes fora do histórico.

## Evidências

Commits (conferidos com `git cat-file -e`):

- `1be1d22` (2022-05-10, Rafael Lima): cast `encrypted` em `Paciente.cpf` e `Agendamento.notas_clinicas`; migration que muda `cpf` para `text`.
- `98ff77d` (2022-05-12, Juliana Prado): `HashCpf`, coluna `cpf_hash`, `CPF_HASH_KEY` em `config/app.php` e `.env.example`, busca por CPF no controller.
- `1896d92` (2022-05-17, Rafael Lima): comando que converte os dados antigos e grava `cpf_hash` neles.
- `0b019de` (2022-05-24, Marcos Teixeira): `CriptografiaTest` e `HashCpfTest`. Último commit que implementa.
- `827b1b7` (2022-06-28, Rafael Lima): só adaptou o comando de conversão à remoção do schema por clínica (contexto, não decisão).
- `396964c` (2022-06-07): escopo global de tenant, posterior ao cast, coerente com a ordem pedida.

Arquivos (existentes no HEAD):

- `app/Models/Paciente.php`
- `app/Models/Agendamento.php`
- `app/Criptografia/HashCpf.php`
- `app/Http/Controllers/PacienteController.php`
- `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`
- `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`
- `tests/Feature/CriptografiaTest.php`, `tests/Unit/HashCpfTest.php`

Rastros do porquê:

- `contexto/emails/2022-05-03-dpo-criptografia.md` (fonte primária; aceite de Rafael Lima em 2022-05-04 no mesmo thread)
- `contexto/atas/2022-05-20-reuniao-tenancy.md`, seção "Condição para a migração"
- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3, e `docs/ARQUITETURA.md` (isolamento por schema como controle anterior; o segundo está desatualizado desde `827b1b7`)
- Sem discussão no Slack (`contexto/slack/arquitetura.md`) e sem explicação nas mensagens de commit (todas de uma linha).

## Notas

**Datas possíveis** (janela: primeiro registro 2022-05-03 até o último commit, 2022-05-24): 2022-05-03 (e-mail da DPO, pedido); 2022-05-04 (aceite de Rafael Lima, escolhida como data da decisão por ser o primeiro registro da decisão tomada); 2022-05-10 (primeiro commit de código, `1be1d22`); 2022-05-20 (ata que formaliza a condição).

**Status proposto:** Accepted, pelo aceite de 2022-05-04 e por o código estar estável no HEAD desde 2022-05 (sem commit posterior alterando o cast). Não decidido aqui.

**Relações propostas (não decididas):** relaciona-se com a ADR do módulo TENANCY sobre unificação por `tenant_id` (ata de 2022-05-20 declara esta decisão condição prévia dela). Não há ADR gerada ainda para citar; `docs/ARQUITETURA.md` (isolamento por schema) está desatualizado em relação a esta e à decisão de tenancy.

**Fusão:** os dois potenciais ADRs (criptografia de campo e hash HMAC) foram fundidos aqui por serem uma única decisão (e-mail da DPO, itens 1 e 3, aceitos juntos em 2022-05-04).
