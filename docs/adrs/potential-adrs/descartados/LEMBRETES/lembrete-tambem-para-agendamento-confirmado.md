# Não é ADR: lembrete para agendamentos confirmados

**Module**: LEMBRETES
**Veredito**: regra de negócio / bug fix. Não é ADR.

- **Commits (conferidos, na `main`)**: `c068e49` (2025-04-15, "fix: lembrete para agendamento confirmado"); antecedente `4115d91` (2019-07-05, não mandar lembrete para cancelado).
- **Arquivos (HEAD)**: `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Models/Agendamento.php` (`ativo()`).
- **Fontes**: nenhuma discussão encontrada; só o commit.
- **Motivo**: Needs Input. O commit diz "fix": sugere que agendamentos `confirmado` ficavam sem lembrete, mas nenhuma fonte descreve o incidente ou quem pediu.
- **3 Es**: Red Flag 2 (regra de negócio) e Red Flag 4 (3 arquivos, sem mudança de contrato). Não estrutural.
