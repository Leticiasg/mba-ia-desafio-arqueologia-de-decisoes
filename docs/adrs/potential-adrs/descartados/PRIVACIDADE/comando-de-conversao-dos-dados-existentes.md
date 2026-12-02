# Não é matéria de ADR: comando `pacientes:criptografar` e ordem "criptografar antes de unificar"

**Module**: PRIVACIDADE
**Category**: Migração de dados / processo
**Priority**: Descartado (Score estimado: ~45, abaixo de 75). Sugestão: citar como nota dentro do ADR de criptografia de campo.
**Date Identified**: 2026-12-01

---

## Janela

- Primeiro registro: 2022-05-03 (e-mail da DPO, item 4: migrar só depois de converter). Ata 2022-05-20: prazo 2022-05-27 para Juliana Prado confirmar a conversão.
- Commits: `1896d92` (2022-05-17, comando original, por schema); `827b1b7` (2022-06-28, reescrito para o schema único). Ambos conferidos com `git cat-file -e`.
- Caminhos: `app/Console/Commands/CriptografarDadosPacientes.php`, `tests/Feature/CriptografiaTest.php`.

## O que foi identificado

Um comando artisan idempotente (testa `Crypt::decryptString` para ver se o valor já está cifrado) que cifra `cpf` e `notas_clinicas` antigos e preenche `cpf_hash`. Usa `DB::table`, fora do escopo global de tenant (já apontado no mapping como ponto de atenção de TENANCY). Junto vem a regra de ordem da DPO: criptografar e converter antes de unificar.

## Por que não é ADR (3 Es)

- **Estrutural**: não; é script de migração de dados, usado uma vez.
- **Evidente**: pouco; depois da conversão ninguém precisa conhecer o comando para trabalhar.
- **Estável**: não é o ponto; o comando só é útil enquanto houver dado antigo em texto claro.
- A ordem "criptografia antes da unificação" é convenção de processo/sequenciamento de um projeto de migração; o lugar dela é o ADR de TENANCY (como consequência/condição) e a ata, não um ADR próprio.

## Needs Input

- A conversão foi concluída em todos os schemas? A ata de 2022-05-20 deixa isso como pendência (prazo 2022-05-27) e nenhuma fonte posterior confirma. A janela de sábado (Slack 2022-06-27) só confirma as contagens da cópia entre schemas, não a conversão.
- O comando ainda pode ser executado com segurança? (O código é idempotente, mas ninguém registrou se foi ou será usado de novo.)

## Related
- [Criptografia de campo](../../must-document/PRIVACIDADE/criptografia-de-campo-cpf-e-notas-clinicas.md)
- [Hash HMAC do CPF](../../must-document/PRIVACIDADE/hash-hmac-do-cpf-para-busca.md)
