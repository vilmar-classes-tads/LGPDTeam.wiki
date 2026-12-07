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

Casos de Teste ‐ Issue 0 ‐ CT‐02


Casos de Teste ‐ Issue 0 ‐ CT‐03


Casos de Teste ‐ Issue 0 ‐ CT‐04

Casos de Teste ‐ Issue 0 ‐ CT‐05

Casos de Teste ‐ Issue 0 ‐ CT‐06

Casos de Teste ‐ Issue 0 ‐ CT‐07

Casos de Teste ‐ Issue 0 ‐ CT‐08

Casos de Teste ‐ Issue 0 ‐ CT‐09

Casos de Teste ‐ Issue 0 ‐ CT‐10

Casos de Teste ‐ Issue 0 ‐ CT‐11



