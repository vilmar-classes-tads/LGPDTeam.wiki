# Casos de Teste - Issue 2 - CT-01
- **ID:** `CT-01`
- **Título:** Cadastrar/submeter novo projeto com todos os dados válidos e termo aceito
- **Técnica:** PE (Classe Válida)
- **Pré-condições:**
  - Coordenador autenticado; Edital aberto para submissão.
- **Dados:**
  - Título: `Inclusão Digital`
  - Resumo: `Capacitação comunitária em informática`
  - Palavras-chave: `tecnologia, extensão`
  - Público-alvo: `Comunidade externa`
  - Área Temática: `Educação`
  - Campus: `Recife`
  - ODS: `ODS 4 - Educação de Qualidade`
  - Aceite Termo de Compromisso: `true`
  - Status inicial: `Rascunho`
- **Ação/Passos:**
  1. Preencher os dados básicos, selecionar a ODS e marcar o Termo de Compromisso.
  2. Salvar/submeter o projeto.
- **Resultado Esperado:**
  1. O projeto é persistido com todos os atributos, ODS vinculada e `aceiteTermoCompromisso = true`.

# Casos de Teste - Issue 2 - CT-02
- **ID:** `CT-02`
- **Título:** Bloquear submissão definitiva quando o Termo de Compromisso não é aceito ou ODS não é informada
- **Técnica:** PE (Classe Inválida)
- **Pré-condições:**
  - Coordenador no fluxo de submissão com Dados Básicos preenchidos.
- **Dados:**
  - ODS: *(em branco)*
  - Aceite Termo de Compromisso: `false`
- **Ação/Passos:**
  1. Deixar a ODS sem seleção e o termo desmarcado (`false`).
  2. Tentar concluir a submissão definitiva do projeto.
- **Resultado Esperado:**
  1. O sistema bloqueia a submissão, exibe mensagem informando obrigatoriedade da ODS e do Termo de Compromisso e não altera o status para `"Submetido"`.

# Casos de Teste - Issue 2 - CT-03
- **ID:** `CT-03`
- **Título:** Editar dados de projeto com status "Rascunho"
- **Técnica:** PE (Classe Válida)
- **Pré-condições:**
  - Projeto cadastrado no repositório com status `"Rascunho"`.
- **Dados:**
  - Novo Título: `Inclusão Digital v2`
  - Novo Resumo: `Resumo atualizado`
- **Ação/Passos:**
  1. Chamar `projetoService.editarProjeto(projeto, dadosAtualizados)`.
- **Resultado Esperado:**
  1. `ProjetoValidator.isStatusPermiteEdicao("Rascunho")` retorna `true`.
  2. Os dados do projeto são atualizados sem exceções e salvos no repositório.

# Casos de Teste - Issue 2 - CT-04
- **ID:** `CT-04`
- **Título:** Editar dados de projeto com status "Em Correção"
- **Técnica:** PE (Classe Válida — Exceção prevista na regra)
- **Pré-condições:**
  - Projeto cadastrado no repositório com status `"Em Correção"`.
- **Dados:**
  - Nova ODS: `ODS 10 - Redução das Desigualdades`
  - Novo Resumo: `Resumo corrigido`
- **Ação/Passos:**
  1. Chamar `projetoService.editarProjeto(projeto, dadosAtualizados)`.
- **Resultado Esperado:**
  1. A edição é permitida sem lançar exceções e as alterações são persistidas.

# Casos de Teste - Issue 2 - CT-05
- **ID:** `CT-05`
- **Título:** Impedir edição de projeto com status "Submetido"
- **Técnica:** PE (Classe Inválida)
- **Pré-condições:**
  - Projeto cadastrado no repositório com status `"Submetido"` e Título `"Projeto Original"`.
- **Dados:**
  - Tentativa de Novo Título: `Projeto Alterado`
- **Ação/Passos:**
  1. Chamar `projetoService.editarProjeto(projeto, dadosAtualizados)`.
- **Resultado Esperado:**
  1. O sistema lança `ValidacaoException` (`"Não é permitido editar projetos com status diferente de 'Rascunho' ou 'Em Correção'. Status atual: Submetido"`).
  2. O projeto permanece apenas para visualização com o Título `"Projeto Original"` intacto.

# Casos de Teste - Issue 2 - CT-06
- **ID:** `CT-06`
- **Título:** Rejeitar tentativa de edição quando projeto é nulo ou está com status "Aprovado"/nulo
- **Técnica:** PE (Classe Inválida)
- **Pré-condições:**
  - `ProjetoService` e `ProjetoValidator` inicializados.
- **Dados:**
  - Caso A: `projeto = null`
  - Caso B: `projeto` com `status = "Aprovado"`
- **Ação/Passos:**
  1. Chamar `projetoService.editarProjeto(null, dadosAtualizados)`.
  2. Chamar `projetoService.editarProjeto(projetoAprovado, dadosAtualizados)`.
- **Resultado Esperado:**
  1. Em ambos os casos o sistema lança `ValidacaoException` (`"Projeto não pode ser nulo."` no Caso A e erro de status não editável no Caso B) sem alterar o repositório.
