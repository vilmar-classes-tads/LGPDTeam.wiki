- **ID:** `CT-04`
- **Título:** Validar limite inferior de dígitos do CPF com 10 dígitos (`#12`)
- **Técnica:** AVL (Imediatamente abaixo do limite de 11 dígitos)
- **Pré-condições:**
  - Sistema acessível; demais campos válidos.
- **Dados:**
  - CPF: `1234567890` (10 dígitos)
- **Ação/Passos:**
  1. Preencher os dados válidos informando o CPF de 10 dígitos.
  2. Submeter o cadastro.
- **Resultado Esperado:**
  1. O sistema lança `ValidacaoException` no campo `cpf` (`"CPF inválido. Deve conter 11 dígitos numéricos."`).
  2. O usuário não é salvo.