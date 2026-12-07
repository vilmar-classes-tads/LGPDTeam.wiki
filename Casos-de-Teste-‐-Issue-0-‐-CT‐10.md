- **ID:** `CT-I01-10`
- **Título:** Permitir cadastro com senha no limite mínimo exato de 6 caracteres e gerar hash SHA-256 (`#14`)
- **Técnica:** AVL (Limite mínimo exato = 6; acima do limite coberto pelo `CT-01`)
- **Pré-condições:**
  - Sistema acessível; CPF e e-mail inéditos.
- **Dados:**
  - Senha: `123456` (6 caracteres) *(demais campos válidos)*
- **Ação/Passos:**
  1. Informar senha de 6 caracteres e submeter o cadastro.
  2. Consultar o servidor persistido no repositório.
- **Resultado Esperado:**
  1. O cadastro é aceito com sucesso.
  2. O campo `senhaHash` salvo contém hash SHA-256 diferente de `"123456"` e `SenhaValidator.verificarSenha("123456", senhaHash)` retorna `true`.