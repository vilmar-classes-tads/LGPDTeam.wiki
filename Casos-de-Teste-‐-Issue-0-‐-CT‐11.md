- **ID:** `CT-11`
- **Título:** Manter campos preenchidos e exibir erro claro no formulário em falha de validação (`#17`)
- **Técnica:** PE (Tratamento de erro na interface)
- **Pré-condições:**
  - Já existe um usuário cadastrado com CPF `529.982.247-25`.
- **Dados:**
  - Nome Completo: `Carlos Souza`
  - CPF: `529.982.247-25` *(duplicado)*
  - E-mail: `carlos@ifpe.edu.br`
  - Campus: `Olinda`
  - Área de Formação: `Computação`
  - Titulação: `DOUTORADO`
- **Ação/Passos:**
  1. Enviar `POST /cadastro` (`application/x-www-form-urlencoded`) com os dados acima.
- **Resultado Esperado:**
  1. O sistema retorna HTTP `400` renderizando o formulário novamente com banner de erro claro sobre CPF duplicado.
  2. Os campos Nome, CPF, E-mail, Campus, Área e Titulação permanecem preenchidos (exceto a senha).