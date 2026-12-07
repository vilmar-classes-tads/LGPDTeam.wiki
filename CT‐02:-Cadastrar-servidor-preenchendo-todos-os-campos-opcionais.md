
- **ID:** `CT-I01-02`
- **Título:** Cadastrar servidor com campos opcionais válidos e opção Sexo "Outro" (`#11`)
- **Técnica:** PE (Classe Válida)
- **Pré-condições:**
  - Sistema acessível; CPF e E-mail não cadastrados.
- **Dados:**
  - Campos obrigatórios válidos +
  - Nome Social: `Alex`
  - Sexo: `OUTRO`
  - Link do Lattes: `http://lattes.cnpq.br/1234567890123456`
  - Telefone: `(81) 98765-4321`
- **Ação/Passos:**
  1. Preencher todos os campos obrigatórios e opcionais.
  2. Submeter o cadastro.
- **Resultado Esperado:**
  1. O cadastro é concluído com sucesso preservando todos os campos opcionais informados.
  2. O sistema redireciona para `/login` com mensagem de sucesso.