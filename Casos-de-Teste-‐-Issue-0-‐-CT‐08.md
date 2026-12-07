- **ID:** `CT-08`
- **Título:** Bloquear cadastro com e-mail já existente no sistema (case-insensitive) (`#13`)
- **Técnica:** PE (Classe Inválida — Unicidade)
- **Pré-condições:**
  - Já existe um servidor cadastrado com e-mail `maria@ifpe.edu.br`.
- **Dados:**
  - E-mail: `MARIA@IFPE.EDU.BR`
  - CPF: `987.654.321-00` *(demais campos válidos)*
- **Ação/Passos:**
  1. Preencher novo cadastro com CPF inédito e o e-mail já existente em maiúsculas.
  2. Submeter o cadastro.
- **Resultado Esperado:**
  1. O sistema normaliza o e-mail para minúsculas, detecta duplicidade e lança `ValidacaoException` (`"E-mail institucional já cadastrado no sistema."`).
  2. O usuário não é salvo.