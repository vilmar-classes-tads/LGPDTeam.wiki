- **ID:** `CT-I01-06`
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