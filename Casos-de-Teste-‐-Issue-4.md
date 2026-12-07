# Casos de Teste - Issue 4 - CT-01
- **ID:** `CT-01`
- **Título:** Listar todos os projetos para perfil Admin Geral sem filtros aplicados
- **Técnica:** PE (Classe Válida)
- **Pré-condições:**
  - Projetos cadastrados nos campi `Recife` e `Olinda`, em editais, áreas e status distintos (`Rascunho`, `Submetido`, `Em Correção`, `Aprovado`).
  - Usuário autenticado como `Admin Geral`.
- **Dados:**
  - Filtros: *(nenhum)*
- **Ação/Passos:**
  1. Acessar a listagem administrativa de projetos sem preencher filtros.
- **Resultado Esperado:**
  1. O sistema retorna **todos** os projetos cadastrados de todos os campi, editais, áreas e status.

# Casos de Teste - Issue 4 - CT-02
- **ID:** `CT-02`
- **Título:** Filtrar projetos por Edital, Campus, Área e Status como Admin Geral
- **Técnica:** PE (Classe Válida) / AVL (`0` resultados vs `>= 1` resultado)
- **Pré-condições:**
  - Projetos variados cadastrados; usuário autenticado como `Admin Geral`.
- **Dados:**
  - Consulta A: Edital `01/2026`, Campus `Recife`, Área `Tecnologia`, Status `Submetido`
  - Consulta B: Campus `Garanhuns`, Status `Aprovado` *(sem correspondência)*
- **Ação/Passos:**
  1. Aplicar os filtros da Consulta A.
  2. Aplicar os filtros da Consulta B.
- **Resultado Esperado:**
  1. Na Consulta A, retorna exclusivamente os projetos que satisfazem todos os filtros simultaneamente.
  2. Na Consulta B, retorna lista vazia (`0` itens) com mensagem amigável, sem erro.

# Casos de Teste - Issue 4 - CT-03
- **ID:** `CT-03`
- **Título:** Restringir listagem de Gestor/Diretor ao próprio Campus e status pertinentes à sua etapa
- **Técnica:** PE (Classe Válida — Escopo restrito)
- **Pré-condições:**
  - Existem projetos em `Recife` (status `Submetido` e `Rascunho`) e em `Olinda` (status `Submetido`).
  - Usuário autenticado como `Gestor/Diretor` do Campus `Recife`.
- **Dados:**
  - Filtros: *(nenhum)*
- **Ação/Passos:**
  1. Acessar a listagem administrativa de projetos.
- **Resultado Esperado:**
  1. O sistema exibe **somente** projetos do Campus `Recife` em status pertinentes à etapa do Gestor (ex.: `Submetido`).
  2. Projetos de `Olinda` e rascunhos fora da etapa não são exibidos.

# Casos de Teste - Issue 4 - CT-04
- **ID:** `CT-04`
- **Título:** Garantir que Gestor/Diretor não visualize projetos de outro Campus ao forçar filtro
- **Técnica:** PE (Classe Inválida — Tentativa de vazamento de escopo)
- **Pré-condições:**
  - Usuário autenticado como `Gestor/Diretor` do Campus `Recife`; existem projetos no Campus `Olinda`.
- **Dados:**
  - Filtro forçado: `campus=Olinda`
- **Ação/Passos:**
  1. Enviar requisição de listagem passando explicitamente `campus=Olinda`.
- **Resultado Esperado:**
  1. O sistema ignora ou rejeita o filtro de outro campus (lista vazia ou erro de acesso negado).
  2. Nenhum projeto do Campus `Olinda` é exposto.

# Casos de Teste - Issue 4 - CT-05
- **ID:** `CT-05`
- **Título:** Negar acesso à listagem administrativa para usuário sem perfil Admin ou Gestor
- **Técnica:** PE (Classe Inválida — Controle de Acesso)
- **Pré-condições:**
  - Usuário autenticado apenas com `ROLE_COORDENADOR` e `ROLE_AVALIADOR`.
- **Dados:**
  - Rota/endpoint da listagem administrativa
- **Ação/Passos:**
  1. Tentar acessar a listagem administrativa de projetos.
- **Resultado Esperado:**
  1. O sistema nega o acesso retornando HTTP `403 Forbidden` e não expõe dados dos projetos.

# Casos de Teste - Issue 4 - CT-06
- **ID:** `CT-06`
- **Título:** Baixar anexos e planos de trabalho de projeto de terceiros com perfil administrativo autorizado
- **Técnica:** PE (Classe Válida)
- **Pré-condições:**
  - Projeto do coordenador `Maria` (Campus `Recife`) possui anexo `projeto.pdf` e plano `plano_bolsista1.pdf`.
  - Usuários `Admin Geral` e `Gestor/Diretor` (`Recife`) **não** são donos do projeto.
- **Dados:**
  - Arquivos: `projeto.pdf` e `plano_bolsista1.pdf`
- **Ação/Passos:**
  1. Autenticado como `Admin Geral`, clicar no botão/endpoint de download do anexo e do plano.
  2. Repetir o download autenticado como `Gestor/Diretor` do Campus `Recife`.
- **Resultado Esperado:**
  1. Em ambos os perfis o download é autorizado (HTTP `200 OK`).
  2. Os arquivos são baixados íntegros mesmo sem o usuário ser o dono do projeto.

# Casos de Teste - Issue 4 - CT-07
- **ID:** `CT-07`
- **Título:** Impedir download fora do Campus do Gestor e tratar tentativa de download de anexo inexistente
- **Técnica:** PE (Classe Inválida)
- **Pré-condições:**
  - Projeto do Campus `Recife` com anexo `projeto.pdf`.
  - Usuário `Gestor/Diretor` vinculado ao Campus `Olinda`.
- **Dados:**
  - Caso A: `projeto.pdf` (Campus `Recife`) solicitado por Gestor de `Olinda`
  - Caso B: ID de anexo inexistente solicitado por `Admin Geral`
- **Ação/Passos:**
  1. Tentar baixar `projeto.pdf` como Gestor de `Olinda`.
  2. Como `Admin Geral`, solicitar download de um arquivo inexistente.
- **Resultado Esperado:**
  1. No Caso A, o sistema bloqueia o download com HTTP `403 Forbidden`.
  2. No Caso B, o sistema retorna erro tratado de arquivo não encontrado (HTTP `404 Not Found`).
