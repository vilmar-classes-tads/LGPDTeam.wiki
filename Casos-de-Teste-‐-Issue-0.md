# Estrutura do caso de Teste

**ID:** Identificador único (ex: CT-01).

**Título:** O que está sendo testado (ex: CT-01: Tentar adicionar 5 bolsistas ao projeto).

**Pré-condições:** O estado do sistema antes do teste (ex: Projeto deve estar em status "Rascunho" e já possuir 4 bolsistas cadastrados).

**Dados:** Dados que serão utilizados no preenchimento das informações
* listar dados (No mínimo os Obrigatórios)

**Ação/Passos:** O que será feito (ex: Chamar o método adicionarPlano(novoBolsista)).

**Resultado Esperado:** O comportamento correto exigido pela regra (ex: O sistema deve lançar a exceção LimiteBolsistasExcedidoException e não salvar o 5º membro).

# EXEMPLO

**ID:** CT-01

**Título:** Tentativa de adição de um 5º plano de trabalho (Acima do limite)

**Pré-condições:** O projeto deve estar com o status "Rascunho" e já possuir exatamente 4 planos de trabalho cadastrados.

**Dados:**
* Nome: Discente 1
* CPF: 222.222.222-22
* Função: Colaborador
* CH: 2h
* Plano de trabalho: plano.pdf

**Ação/Passos**
1. Tentar instanciar ou cadastrar os dados do 5º bolsista.	
2. Chamar o método _adicionarPlanoTrabalho_ passando o 5º bolsista.	
3. Verificar o estado final do projeto.

**Resultado Esperado**
1. Os dados do bolsista são recebidos temporariamente.
2. O sistema intercepta a ação e realiza a validação do limite atual.
3. A ação é bloqueada, a exceção _LimiteExcedidoException_ é lançada e o projeto continua com apenas 4 membros.

# Casos de Teste - Issue 0 - CT-01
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

# Casos de Teste ‐ Issue 0 ‐ CT‐02
- **ID:** `CT-02`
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

# Casos de Teste ‐ Issue 0 ‐ CT‐03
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

# Casos de Teste ‐ Issue 0 ‐ CT‐04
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

Casos de Teste ‐ Issue 0 ‐ CT‐05
- **ID:** `CT-05`
- **Título:** Validar limite superior de dígitos do CPF com 12 dígitos (`#12`)
- **Técnica:** AVL (Imediatamente acima do limite de 11 dígitos; limite exato de 11 dígitos coberto no `CT-01`)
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

# Casos de Teste ‐ Issue 0 ‐ CT‐06
- **ID:** `CT-06`
- **Título:** Bloquear cadastro com CPF já existente no sistema, mesmo com formatação diferente (`#12`)
- **Técnica:** PE (Classe Inválida — Unicidade)
- **Pré-condições:**
  - Já existe um servidor cadastrado com CPF `52998224725`.
- **Dados:**
  - CPF: `529.982.247-25`
  - E-mail: `novo@ifpe.edu.br` *(demais campos válidos)*
- **Ação/Passos:**
  1. Preencher novo cadastro usando o CPF já existente com pontuação.
  2. Submeter o cadastro.
- **Resultado Esperado:**
  1. O sistema normaliza o CPF, identifica duplicidade e lança `ValidacaoException` (`"CPF já cadastrado no sistema."`).
  2. Nenhum registro duplicado é criado.

# Casos de Teste ‐ Issue 0 ‐ CT‐07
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

# Casos de Teste ‐ Issue 0 ‐ CT‐08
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

# Casos de Teste ‐ Issue 0 ‐ CT‐09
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

# Casos de Teste ‐ Issue 0 ‐ CT‐10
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

# Casos de Teste ‐ Issue 0 ‐ CT‐11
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


