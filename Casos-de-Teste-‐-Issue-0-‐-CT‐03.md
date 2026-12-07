- **ID:** `CT-03`
- **Título:** Rejeitar cadastro quando campos obrigatórios não são preenchidos (`#10`)
- **Técnica:** PE (Classe Inválida)
- **Pré-condições:**
  - Sistema acessível na rota `/cadastro`.
- **Dados:**
  - Nome Completo: *(em branco)*
  - Campus: *(em branco)*
  - Área de Formação: *(em branco)*
  - Titulação: *(em branco)*
- **Ação/Passos:**
  1. Enviar requisição de cadastro deixando os campos obrigatórios em branco.
  2. Acionar `CadastroServidorService.cadastrar(req)` (ou `POST /cadastro`).
- **Resultado Esperado:**
  1. O sistema lança `ValidacaoException` (HTTP `400`).
  2. O usuário não é persistido e são exibidas mensagens de erro para cada campo obrigatório ausente.