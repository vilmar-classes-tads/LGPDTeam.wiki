# Casos de Testes - Issue 1 - CT-01
- **ID:** `CT-01`
- **Título:** Cadastrar edital com datas cronológicas válidas (folga de +1 dia entre períodos)
- **Técnica:** PE (Classe Válida) / AVL (Acima do limite)
- **Pré-condições:**
  - `EditalService` inicializado; não existe edital `01/2026`.
- **Dados:**
  - Título: `Edital de Pesquisa 2026`
  - Número: `01`
  - Ano: `2026`
  - Data Início Submissão: `01/03/2026`
  - Data Fim Submissão: `15/03/2026`
  - Data Início Avaliação: `16/03/2026`
  - Data Fim Avaliação: `30/03/2026`
- **Ação/Passos:**
  1. Instanciar `EditalRequest` com os dados informados.
  2. Chamar `editalService.cadastrar(req)`.
- **Resultado Esperado:**
  1. A validação de datas e unicidade passa sem exceções.
  2. O edital é salvo no repositório em memória e retorna `EditalResponse` com `sucesso = true` (`"Edital cadastrado com sucesso."`).

# Casos de Testes - Issue 1 - CT-02
- **ID:** `CT-02`
- **Título:** Permitir cadastro de edital quando datas de início e fim coincidem no mesmo dia
- **Técnica:** AVL (Limite exato: `fimSub == iniSub == iniAval == fimAval`)
- **Pré-condições:**
  - Não existe edital `02/2026`.
- **Dados:**
  - Título: `Edital Relâmpago 2026`
  - Número: `02`
  - Ano: `2026`
  - Todas as 4 datas: `15/03/2026`
- **Ação/Passos:**
  1. Criar `EditalRequest` com todas as datas iguais a `15/03/2026`.
  2. Chamar `editalService.cadastrar(req)`.
- **Resultado Esperado:**
  1. O sistema aceita o limite exato sem lançar exceções e persiste o edital.

# Casos de Testes - Issue 1 - CT-03
- **ID:** `CT-03`
- **Título:** Bloquear período de submissão invertido (`dataFimSubmissao < dataInicioSubmissao`)
- **Técnica:** AVL (1 dia abaixo do limite) / PE (Classe Inválida)
- **Pré-condições:**
  - `EditalService` inicializado.
- **Dados:**
  - Data Início Submissão: `15/03/2026`
  - Data Fim Submissão: `14/03/2026`
  - Data Início Avaliação: `16/03/2026`
  - Data Fim Avaliação: `30/03/2026`
- **Ação/Passos:**
  1. Criar `EditalRequest` com fim da submissão anterior ao início.
  2. Chamar `editalService.cadastrar(req)`.
- **Resultado Esperado:**
  1. O sistema lança `ValidacaoException` no campo `dataFimSubmissao` (`"Período de submissão inválido..."`).
  2. O edital não é salvo.

# Casos de Testes - Issue 1 - CT-04
- **ID:** `CT-04`
- **Título:** Bloquear início da avaliação anterior ao fim da submissão (`dataInicioAvaliacao < dataFimSubmissao`)
- **Técnica:** AVL (1 dia abaixo do limite) / PE (Classe Inválida)
- **Pré-condições:**
  - `EditalService` inicializado.
- **Dados:**
  - Data Início Submissão: `01/03/2026`
  - Data Fim Submissão: `15/03/2026`
  - Data Início Avaliação: `14/03/2026`
  - Data Fim Avaliação: `30/03/2026`
- **Ação/Passos:**
  1. Criar `EditalRequest` com início da avaliação 1 dia antes do fim da submissão.
  2. Chamar `editalService.cadastrar(req)`.
- **Resultado Esperado:**
  1. O sistema lança `ValidacaoException` no campo `dataInicioAvaliacao` (`"Inversão de períodos: a data de início da avaliação não pode ser anterior à data de fim da submissão."`).
  2. O edital não é salvo.

# Casos de Testes - Issue 1 - CT-05
- **ID:** `CT-05`
- **Título:** Bloquear período de avaliação invertido (`dataFimAvaliacao < dataInicioAvaliacao`)
- **Técnica:** AVL (1 dia abaixo do limite) / PE (Classe Inválida)
- **Pré-condições:**
  - `EditalService` inicializado.
- **Dados:**
  - Data Início Submissão: `01/03/2026`
  - Data Fim Submissão: `15/03/2026`
  - Data Início Avaliação: `20/03/2026`
  - Data Fim Avaliação: `19/03/2026`
- **Ação/Passos:**
  1. Criar `EditalRequest` com fim da avaliação anterior ao início da avaliação.
  2. Chamar `editalService.cadastrar(req)`.
- **Resultado Esperado:**
  1. O sistema lança `ValidacaoException` no campo `dataFimAvaliacao` (`"Período de avaliação inválido..."`).
  2. O edital não é salvo.

# Casos de Testes - Issue 1 - CT-06
- **ID:** `CT-06`
- **Título:** Impedir cadastro de edital com título/número/datas ausentes ou ano inválido
- **Técnica:** PE (Classe Inválida) / AVL (`ano = 0`)
- **Pré-condições:**
  - `EditalService` inicializado.
- **Dados:**
  - Título: `""`
  - Número: `""`
  - Ano: `0`
  - Datas: `null`
- **Ação/Passos:**
  1. Enviar `EditalRequest` com campos obrigatórios vazios e ano `0`.
  2. Chamar `editalService.cadastrar(req)`.
- **Resultado Esperado:**
  1. O sistema lança `ValidacaoException` contendo erros para `titulo`, `numero`, `ano` e as 4 datas obrigatórias.
  2. Nenhum edital é salvo.

# Casos de Testes - Issue 1 - CT-07
-**ID*:* `CT-07`
- **Título:** Bloquear cadastro de segundo edital com mesmo número e ano
- **Técnica:** PE (Classe Inválida — Unicidade)
- **Pré-condições:**
  - Edital Número `01`, Ano `2026` já está cadastrado no repositório.
- **Dados:**
  - Título: `Edital Duplicado`
  - Número: `01`
  - Ano: `2026`
  - Datas válidas
- **Ação/Passos:**
  1. Chamar `editalService.cadastrar(req)` com mesmo número e ano de um edital existente.
- **Resultado Esperado:**
  1. O sistema lança `ValidacaoException` no campo `numero` (`"Já existe um edital cadastrado com este número e ano."`).
  2. O edital original permanece inalterado.

# Casos de Testes - Issue 1 - CT-08
- **ID:** `CT-08`
- **Título:** Atualizar edital existente mantendo datas válidas
- **Técnica:** PE (Classe Válida)
- **Pré-condições:**
  - Edital `01/2026` já cadastrado.
- **Dados:**
  - Título: `Edital Retificado 2026`
  - Número: `01`
  - Ano: `2026`
  - Data Fim Avaliação: `05/04/2026` *(demais datas válidas)*
- **Ação/Passos:**
  1. Chamar `editalService.editar(req)` com os dados atualizados.
  2. Consultar via `editalService.buscarPorNumeroEAno("01", 2026)`.
- **Resultado Esperado:**
  1. Retorna `EditalResponse` com `sucesso = true` (`"Edital atualizado com sucesso."`).
  2. O edital armazenado reflete o novo título e a nova data final de avaliação.

# Casos de Testes - Issue 1 - CT-09
- **ID:** `CT-09`
- **Título:** Bloquear edição quando o edital informado não existe no repositório
- **Técnica:** PE (Classe Inválida)
- **Pré-condições:**
  - Não existe edital `99/2026`.
- **Dados:**
  - Número: `99`, Ano: `2026` *(demais campos válidos)*
- **Ação/Passos:**
  1. Chamar `editalService.editar(req)`.
- **Resultado Esperado:**
  1. O sistema lança `ValidacaoException` (`"Edital não encontrado para o número e ano informados."`).
  2. Nenhum novo registro é inserido.

# Casos de Testes - Issue 1 - CT-10
- **ID:** `CT-10`
- **Título:** Retornar todos os editais cadastrados na listagem administrativa
- **Técnica:** PE (Classe Válida)
- **Pré-condições:**
  - Dois editais (`01/2026` e `02/2026`) cadastrados no repositório.
- **Dados:**
  - *(consulta sem parâmetros)*
- **Ação/Passos:**
  1. Chamar `editalService.listarTodos()`.
- **Resultado Esperado:**
  1. O sistema retorna uma lista contendo exatamente os 2 editais cadastrados com todos os seus atributos íntegros.