- **ID:** `CT-05`
- **Título:** Validar limite superior de dígitos do CPF com 12 dígitos (`#12`)
- **Técnica:** AVL (Imediatamente acima do limite de 11 dígitos; limite exato de 11 dígitos coberto no `CT-I01-01`)
- **Pré-condições:**
  - Sistema acessível; demais campos válidos.
- **Dados:**
  - CPF: `123456789012` (12 dígitos)
- **Ação/Passos:**
  1. Preencher os dados válidos informando o CPF de 12 dígitos.
  2. Submeter o cadastro.
- **Resultado Esperado:**
  1. O sistema lança `ValidacaoException` no campo `cpf`.
  2. O usuário não é salvo.