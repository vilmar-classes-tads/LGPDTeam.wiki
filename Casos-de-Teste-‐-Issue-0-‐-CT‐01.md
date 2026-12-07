
**ID:** CT-01

- **Título:** Cadastrar servidor apenas com campos obrigatórios válidos (`#10`, `#15`, `#16`)
- **Técnica:** PE (Classe Válida)
- **Pré-condições:**
  - Sistema acessível na rota `/cadastro`.
  - CPF e E-mail informados não existem no repositório.
- **Dados:**
  - Nome Completo: `Maria Silva`
  - CPF: `529.982.247-25`
  - E-mail: `maria@ifpe.edu.br`
  - Senha: `senha123`
  - Campus: `Recife`
  - Área de Formação: `TI`
  - Titulação: `MESTRADO`
  - Campos opcionais: *(em branco)*
- **Ação/Passos:**
  1. Preencher os campos obrigatórios com os dados informados.
  2. Deixar os campos opcionais em branco.
  3. Submeter o cadastro (`POST /cadastro`).
- **Resultado Esperado:**
  1. O usuário é salvo com os perfis padrão `ROLE_COORDENADOR` e `ROLE_AVALIADOR`.
  2. A senha é armazenada em hash SHA-256 (não em texto puro).
  3. Ocorre redirecionamento para `/login` com a mensagem `"Cadastro realizado com sucesso! Faça login para acessar a plataforma."`.