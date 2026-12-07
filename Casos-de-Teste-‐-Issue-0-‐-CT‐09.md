- **ID:** `CT-09`
- **Título:** Impedir cadastro com senha de 5 caracteres (`#14`)
- **Técnica:** AVL (Imediatamente abaixo do limite mínimo de 6 caracteres)
- **Pré-condições:**
  - Sistema acessível; demais campos válidos.
- **Dados:**
  - Senha: `12345` (5 caracteres)
- **Ação/Passos:**
  1. Informar senha de 5 caracteres com os demais campos válidos.
  2. Submeter o cadastro.
- **Resultado Esperado:**
  1. O sistema lança `ValidacaoException` no campo `senha` (`"A senha deve ter no mínimo 6 caracteres."`).
  2. O usuário não é salvo.