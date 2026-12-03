---
status: Accepted
date: 2022-05-04
---

# ADR-012: Criptografia de campo para CPF e notas clínicas, com hash do CPF para a busca

- **Status:** Accepted
- **Data:** 2022-05-04

## Contexto

Depois do incidente de abril de 2022, o time passou a avaliar a troca do schema por clínica por uma base única ([ADR-013](ADR-013-schema-unico-com-tenant-id.md)). Rafael e Helena consultaram a DPO, Paula Mendes, numa call em 2022-05-02. No dia seguinte, ela mandou a orientação por e-mail.

Segundo a DPO, juntar os dados não é proibido pela LGPD, mas muda o nível de proteção que hoje "vem de graça" pela separação. Ela registrou três pontos:

- as notas clínicas são dado de saúde, portanto sensível;
- a criptografia de disco do banco gerenciado já estava ativa e deveria continuar, mas protege contra outro risco: alguém levar o disco ou um backup. Ela não protege contra acesso pela aplicação nem contra uma consulta mal escrita que traga registros de outra clínica;
- a recepção busca paciente por CPF "o tempo todo", e um CPF criptografado não pode ser pesquisado diretamente.

## Opções consideradas

1. **Criptografar CPF e notas clínicas na aplicação, campo a campo, e guardar ao lado do CPF um hash com chave para a busca.** É a orientação da DPO (itens 1 e 3 do e-mail).
2. **Contar só com a criptografia em repouso do banco.** A DPO descarta: "não basta".
3. **Unificar primeiro e criptografar depois.** A DPO também descarta: "Não recomendo fazer as duas coisas ao mesmo tempo nem 'criptografar depois'".

Needs Input: por que o cast `encrypted` do Laravel e o HMAC-SHA256, e se outras formas de criptografar ou de buscar foram comparadas. As fontes só tratam das opções acima.

## Decisão

Em 2022-05-04, Rafael respondeu à DPO: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu". No mesmo dia ele repassou a resposta ao time.

No código, a decisão saiu assim:

- **Criptografia (`1be1d22`):** `cpf` (em `Paciente`) e `notas_clinicas` (em `Agendamento`) passaram a ser gravados com o cast `encrypted` do Laravel. A coluna `cpf` virou `text` para caber o valor cifrado.
- **Hash do CPF (`98ff77d`):** a nova coluna `cpf_hash` guarda um HMAC-SHA256 dos dígitos do CPF, com uma chave própria, `CPF_HASH_KEY`, separada da chave da aplicação. A busca por CPF compara esse hash.
- **Conversão (`1896d92`):** um comando foi criado para converter os dados que já existiam.
- **Testes (`0b019de`):** a criptografia e a busca ganharam testes.

A ata de 2022-05-20 registra essa criptografia como condição para começar a unificação.

## Consequências

### Positivas

- Quem olha a tabela vê só texto cifrado. Só a aplicação, com a chave, lê o valor, como a DPO pedia.
- A busca por CPF continua funcionando, por igualdade, sem guardar o número em texto claro.
- A unificação pôde seguir. A ata de 2022-05-20 diz que os casts e o `cpf_hash` estavam em produção desde 17/05.

### Negativas

- Os campos cifrados não podem ser pesquisados por SQL. A busca por CPF só funciona com o número completo.
- Needs Input: onde ficam as chaves de produção, quem tem acesso e se existe plano de rotação. O e-mail só diz que a chave deve ficar separada do banco.
- Needs Input: se a conversão rodou em todos os schemas sem pendência. A ata deixou essa confirmação para 2022-05-27, e nenhuma fonte posterior registra o resultado.
- Needs Input: se o RIPD foi atualizado e se o acesso direto ao banco foi restringido, como a DPO recomendou.

## Evidências

- Commits:
  - `1be1d22` (2022-05-10, criptografia de CPF e notas clínicas);
  - `98ff77d` (2022-05-12, busca por CPF com hash);
  - `1896d92` (2022-05-17, conversão dos dados existentes);
  - `0b019de` (2022-05-24, testes).
- Arquivos:
  - `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`;
  - `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`;
  - `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Rastros:
  - `contexto/emails/2022-05-03-dpo-criptografia.md`, com o pedido da DPO e o aceite do Rafael em 2022-05-04;
  - `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração").
- As fontes concordam sobre o motivo. A ata adota como condição a recomendação da DPO e acrescenta que, sem a separação física, "aumenta o peso dos dados sensíveis em texto claro".
- Há uma diferença de datas que fica registrada. A ata diz que os casts e o `cpf_hash` estavam em produção desde 17/05, e o git mostra a criptografia em 05-10, o hash em 05-12 e a conversão em 05-17.
- A data é a do aceite do Rafael, primeiro registro da decisão tomada. A implementação vai até `0b019de` (2022-05-24).
