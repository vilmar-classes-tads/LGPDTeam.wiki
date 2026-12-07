# Casos de Teste - Issue 3 - CT-01
- **ID:** `CT-01`
- **Título:** Adicionar 3º membro/plano de trabalho dentro do limite permitido
- **Técnica:** AVL (Imediatamente abaixo do limite = 3) / PE (Classe Válida)
- **Pré-condições:**
  - Projeto em status `"Rascunho"` já possuindo exatamente **2 planos de trabalho** cadastrados.
- **Dados:**
  - Nome: `João Silva`
  - CPF: `291.933.817-00`
  - Função: `Bolsista`
  - CH: `20h`
  - Plano de trabalho: `plano_bolsista3.pdf`
- **Ação/Passos:**
  1. Informar os dados do 3º membro e anexar o plano de trabalho.
  2. Chamar `adicionarPlano(novoBolsista)` (ou confirmar adição).
- **Resultado Esperado:**
  1. O sistema valida os dados, adiciona o membro e seu plano à equipe sem erros.
  2. O projeto passa a possuir **3 planos** cadastrados.

# Casos de Teste - Issue 3 - CT-02
- **ID:** `CT-02`
- **Título:** Adicionar o 4º plano de trabalho atingindo o limite máximo permitido
- **Técnica:** AVL (Limite exato = 4) / PE (Classe Válida)
- **Pré-condições:**
  - Projeto em status `"Rascunho"` já possuindo exatamente **3 planos de trabalho** cadastrados.
- **Dados:**
  - Nome: `Maria Oliveira`
  - CPF: `933.010.285-94`
  - Função: `Voluntário`
  - CH: `10h`
  - Plano de trabalho: `plano_voluntario4.pdf`
- **Ação/Passos:**
  1. Informar os dados do 4º membro e anexar o plano de trabalho.
  2. Chamar `adicionarPlano(novoVoluntario)`.
- **Resultado Esperado:**
  1. O sistema aceita o cadastro atingindo o limite máximo permitido e exibe confirmação de sucesso.
  2. O projeto passa a possuir **4 planos** cadastrados.

# Casos de Teste - Issue 3 - CT-03
- **ID:** `CT-03`
- **Título:** Bloquear a adição de 5º plano de trabalho ao projeto (violação do limite máximo)
- **Técnica:** AVL (Imediatamente acima do limite = 5) / PE (Classe Inválida)
- **Pré-condições:**
  - Projeto em status `"Rascunho"` já possuindo **4 planos de trabalho** cadastrados.
- **Dados:**
  - Nome: `Pedro Santos`
  - CPF: `179.201.200-47`
  - Função: `Bolsista`
  - CH: `20h`
  - Plano de trabalho: `plano_bolsista5.pdf`
- **Ação/Passos:**
  1. Informar os dados de um 5º membro com plano de trabalho.
  2. Tentar executar `adicionarPlano(quintoMembro)`.
- **Resultado Esperado:**
  1. O sistema lança exceção de limite excedido (ex.: `LimiteBolsistasExcedidoException` / `ValidacaoException` informando limite máximo de 4 planos).
  2. O 5º membro **não é salvo** e o projeto permanece com exatamente **4 planos**.

# Casos de Teste - Issue 3 - CT-04
- **ID:** `CT-04`
- **Título:** Validar limite inferior de carga horária (CH `0h` e `-2h`)
- **Técnica:** AVL (`-2h` e `0h` inválidos; CH positiva coberta nos CTs anteriores)
- **Pré-condições:**
  - Projeto em status `"Rascunho"` com menos de 4 planos.
- **Dados:**
  - Nome: `Ana Lima`, CPF: `111.222.333-44`, Função: `Bolsista`, Plano: `plano.pdf`
  - CH: `0h` (e repetir com `-2h`)
- **Ação/Passos:**
  1. Informar os dados válidos do membro com CH `0h` e tentar adicionar.
  2. Repetir informando CH `-2h`.
- **Resultado Esperado:**
  1. Em ambos os casos o sistema rejeita o cadastro com mensagem de validação no campo CH.
  2. O membro não é salvo.

# Casos de Teste - Issue 3 - CT-05
- **ID:** `CT-05`
- **Título:** Rejeitar adição de membro sem Nome, Função ou Plano de Trabalho
- **Técnica:** PE (Classe Inválida)
- **Pré-condições:**
  - Projeto em status `"Rascunho"` com menos de 4 planos.
- **Dados:**
  - Nome: *(em branco)*
  - CPF: `111.222.333-44`
  - Função: *(em branco)*
  - CH: `10h`
  - Plano de trabalho: *(não anexado)*
- **Ação/Passos:**
  1. Deixar Nome, Função e Plano vazios mantendo CPF e CH válidos.
  2. Tentar salvar o membro.
- **Resultado Esperado:**
  1. O sistema bloqueia o salvamento, destaca os campos obrigatórios ausentes e mantém a lista de membros inalterada.

# Casos de Teste - Issue 3 - CT-06
- **ID:** `CT-06`
- **Título:** Rejeitar membro com CPF inválido ou já vinculado ao mesmo projeto
- **Técnica:** PE (Classe Inválida)
- **Pré-condições:**
  - Projeto em status `"Rascunho"` com menos de 4 planos e membro `291.933.817-00` já cadastrado na equipe.
- **Dados:**
  - Caso A: CPF `12345` *(inválido)*
  - Caso B: CPF `291.933.817-00` *(duplicado na equipe)*
- **Ação/Passos:**
  1. Tentar adicionar membro com CPF `12345`.
  2. Tentar adicionar novo membro com o CPF `291.933.817-00`.
- **Resultado Esperado:**
  1. O sistema rejeita ambos os cadastros com mensagem específica de CPF inválido/duplicado.

# Casos de Teste - Issue 3 - CT-07
- **ID:** `CT-07`
- **Título:** Remover membro da equipe reduzindo de 4 para 3 planos e permitir nova adição
- **Técnica:** PE (Classe Válida) / AVL (Retorno abaixo do limite)
- **Pré-condições:**
  - Projeto em status `"Rascunho"` com **4 planos** cadastrados (limite cheio).
- **Dados:**
  - CPF para remoção: `933.010.285-94` *(membro existente)*
  - Novo membro válido para inserção posterior
- **Ação/Passos:**
  1. Acionar `removerMembro("933.010.285-94")`.
  2. Verificar a quantidade de planos restantes.
  3. Adicionar um novo membro/plano válido.
- **Resultado Esperado:**
  1. O membro e seu plano são removidos, reduzindo o total de **4 para 3 planos**.
  2. A adição subsequente do novo plano é aceita com sucesso (voltando a **4 planos**).

# Casos de Teste - Issue 3 - CT-08
- **ID:** `CT-08`
- **Título:** Rejeitar remoção de membro que não pertence à equipe do projeto
- **Técnica:** PE (Classe Inválida)
- **Pré-condições:**
  - Projeto em status `"Rascunho"` com 2 membros cadastrados.
- **Dados:**
  - CPF não vinculado: `999.999.999-99`
- **Ação/Passos:**
  1. Acionar `removerMembro("999.999.999-99")`.
- **Resultado Esperado:**
  1. O sistema retorna erro informando que o membro não foi encontrado no projeto.
  2. Os 2 membros originais permanecem intactos.

# Casos de Teste - Issue 3 - CT-09
- **ID:** `CT-09`
- **Título:** Impedir alteração de equipe quando projeto está em status "Submetido"
- **Técnica:** PE (Classe Inválida — Integração com regra da Issue `#3`)
- **Pré-condições:**
  - Projeto com status `"Submetido"` e 2 planos cadastrados.
- **Dados:**
  - Novo membro válido para adição / CPF de membro existente para remoção
- **Ação/Passos:**
  1. Tentar adicionar um 3º membro/plano válido ao projeto.
  2. Tentar remover um dos 2 membros existentes.
- **Resultado Esperado:**
  1. Ambas as operações são bloqueadas com `ValidacaoException` (projeto não editável).
  2. A equipe permanece inalterada.