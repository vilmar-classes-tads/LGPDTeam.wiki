- **ID:** `CT-07`
- **Título:** Rejeitar e-mail institucional malformado (`#13`)
- **Técnica:** PE (Classe Inválida)
- **Pré-condições:**
  - Sistema acessível; demais campos válidos.
- **Dados:**
  - E-mail: `maria.ifpe.edu.br` *(sem `@`)*
- **Ação/Passos:**
  1. Preencher o cadastro informando e-mail sem formato válido.
  2. Submeter o cadastro.
- **Resultado Esperado:**
  1. O sistema lança `ValidacaoException` no campo `email` (`"E-mail institucional inválido."`).
  2. O usuário não é persistido.