Links diretos para casos testes

### ISSUE 0
-> [CT-01 | ISSUE 0: Adicionar membro à equipe com plano de trabalho válido](https://github.com/vilmar-classes-tads/LGPDTeam/wiki/CT%E2%80%9001:-Adicionar-membro-%C3%A0-equipe-com-plano-de-trabalho-v%C3%A1lido)

-> [CT‐02 | ISSUE 0: Adicionar o 4º plano de trabalho](https://github.com/vilmar-classes-tads/LGPDTeam/wiki/CT%E2%80%9002:-Adicionar-o-4%C2%BA-plano-de-trabalho)

-> [CT‐03 | ISSUE 0: Tentar adicionar o 5º plano de trabalho](https://github.com/vilmar-classes-tads/LGPDTeam/wiki/CT%E2%80%9003:-Tentar-adicionar-o-5%C2%BA-plano-de-trabalho)

-> [CT‐04 | ISSUE 0: Tentar adicionar membro com dados obrigatórios ausentes ou inválidos](https://github.com/vilmar-classes-tads/LGPDTeam/wiki/CT%E2%80%9004:-Tentar-adicionar-membro-com-dados-obrigat%C3%B3rios-ausentes-ou-inv%C3%A1lidos)

### ISSUE 1

### **CT-06: Criar/Validar Edital com períodos de submissão e avaliação válidos (PE - Classe Válida)**

**ID:** CT-06

**Título:** Validar cadastro de Edital com datas de submissão e avaliação em ordem cronológica correta

**Pré-condições:**

* O sistema (ou serviço de Editais em memória) está inicializado e acessível.

**Dados:**

* Título: Edital de Pesquisa 2026
* Número: 01
* Ano: 2026
* Data Início Submissão: 01/03/2026
* Data Fim Submissão: 15/03/2026
* Data Início Avaliação: 16/03/2026
* Data Fim Avaliação: 30/03/2026

| Passo | Ação/Passos                                                                                        | Resultado Esperado                                                                      |
| ----- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| 1     | O usuário/sistema instancia ou preenche o Edital com todos os campos obrigatórios e datas válidas. | Os atributos do Edital são atribuídos corretamente.                                     |
| 2     | O método de validação de datas é acionado e o Edital é salvo no repositório em memória.            | A validação retorna sucesso (sem exceção), e o Edital é armazenado na lista em memória. |

---

### **CT-07: Validar Edital no limite exato de datas iguais no mesmo período (AVL - Limite)**

**ID:** CT-07

**Título:** Verificar comportamento do validador quando Data Início e Data Fim são iguais (fronteira exata)

**Pré-condições:**

* O sistema (ou serviço de Editais em memória) está acessível.

**Dados:**

* Título: Edital Relâmpago
* Número: 02
* Ano: 2026
* Data Início Submissão: 10/04/2026
* Data Fim Submissão: 10/04/2026 *(mesmo dia — valor limite)*
* Data Início Avaliação: 11/04/2026
* Data Fim Avaliação: 11/04/2026 *(mesmo dia — valor limite)*

| Passo | Ação/Passos                                                                                           | Resultado Esperado                                                                                                                                                                        |
| ----- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | O usuário/sistema informa datas de início e fim idênticas para o período de submissão e/ou avaliação. | Os dados são recebidos pelo objeto `Edital`.                                                                                                                                              |
| 2     | O método de validação de datas é executado.                                                           | O sistema aplica a regra de fronteira configurada (aceita se o período de 1 dia for permitido, ou rejeita com erro de validação caso exija intervalo mínimo de 1 dia entre início e fim). |

---

### **CT-08: Impedir inversão de datas no período de Submissão (AVL / PE - Classe Inválida)**

**ID:** CT-08

**Título:** Rejeitar Edital quando a Data Fim Submissão for anterior à Data Início Submissão

**Pré-condições:**

* O sistema (ou serviço de Editais em memória) está acessível.

**Dados:**

* Título: Edital Inválido Submissão
* Número: 03
* Ano: 2026
* Data Início Submissão: 15/03/2026
* Data Fim Submissão: 14/03/2026 *(1 dia antes do início — limite inválido)*
* Data Início Avaliação: 16/03/2026
* Data Fim Avaliação: 30/03/2026

| Passo | Ação/Passos                                                                                              | Resultado Esperado                                                                                                                                      |
| ----- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | O usuário/sistema preenche os dados do Edital com a Data Fim Submissão anterior à Data Início Submissão. | Os valores são informados para validação.                                                                                                               |
| 2     | O método de validação de datas é acionado ao tentar criar/salvar o Edital.                               | O sistema bloqueia a operação, lança exceção/mensagem informando a inversão no período de submissão e **não salva** o Edital no repositório em memória. |

---

### **CT-09: Impedir inversão de datas no período de Avaliação (AVL / PE - Classe Inválida)**

**ID:** CT-09

**Título:** Rejeitar Edital quando a Data Fim Avaliação for anterior à Data Início Avaliação

**Pré-condições:**

* O sistema (ou serviço de Editais em memória) está acessível.

**Dados:**

* Título: Edital Inválido Avaliação
* Número: 04
* Ano: 2026
* Data Início Submissão: 01/03/2026
* Data Fim Submissão: 15/03/2026
* Data Início Avaliação: 30/03/2026
* Data Fim Avaliação: 29/03/2026 *(1 dia antes do início — limite inválido)*

| Passo | Ação/Passos                                                                                                                 | Resultado Esperado                                                                                                                                      |
| ----- | --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | O usuário/sistema informa um período de submissão válido, mas define a Data Fim Avaliação anterior à Data Início Avaliação. | Os valores são informados para validação.                                                                                                               |
| 2     | O método de validação de datas é acionado ao tentar criar/salvar o Edital.                                                  | O sistema bloqueia a operação, lança exceção/mensagem informando a inversão no período de avaliação e **não salva** o Edital no repositório em memória. |

---

### **CT-10: Impedir início da Avaliação antes do período de Submissão (PE - Classe Inválida)**

**ID:** CT-10

**Título:** Rejeitar Edital quando o período de Avaliação iniciar antes do término da Submissão

**Pré-condições:**

* O sistema (ou serviço de Editais em memória) está acessível.

**Dados:**

* Título: Edital Períodos Invertidos
* Número: 05
* Ano: 2026
* Data Início Submissão: 10/03/2026
* Data Fim Submissão: 20/03/2026
* Data Início Avaliação: 19/03/2026 *(anterior ao fim da submissão)*
* Data Fim Avaliação: 30/03/2026

| Passo | Ação/Passos                                                                                    | Resultado Esperado                                                                                                        |
| ----- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| 1     | O usuário/sistema informa o período de avaliação começando antes do encerramento da submissão. | Os valores são informados para validação.                                                                                 |
| 2     | O método de validação de datas é executado.                                                    | O sistema impede o cadastro e exibe erro/exceção indicando conflito ou inversão entre as etapas de submissão e avaliação. |

---

### **CT-11: Listar Editais cadastrados no repositório/serviço em memória**

**ID:** CT-11

**Título:** Listar todos os Editais armazenados no serviço/repositório em memória

**Pré-condições:**

* O serviço/repositório em memória está inicializado.
* Existem **2 Editais válidos** previamente cadastrados em memória (`Edital 01/2026` e `Edital 02/2026`).

**Dados:**

* Lista em memória contendo 2 objetos `Edital`

| Passo | Ação/Passos                                                                     | Resultado Esperado                                                                                                               |
| ----- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 1     | O usuário/sistema chama o método de listagem do serviço/repositório em memória. | A consulta é executada sem erros.                                                                                                |
| 2     | O retorno do método é verificado.                                               | O sistema retorna exatamente os **2 Editais** cadastrados, mantendo todos os seus campos (Título, Número, Ano e datas) íntegros. |

---

### **CT-12: Editar Edital existente no repositório/serviço em memória**

**ID:** CT-12

**Título:** Editar os dados de um Edital existente com novas informações e datas válidas

**Pré-condições:**

* O serviço/repositório em memória possui o `Edital 01/2026` cadastrado.

**Dados:**

* Edital alvo: Número `01`, Ano `2026`
* Novos dados: Título = `"Edital de Pesquisa 2026 - Retificado"`, Data Fim Submissão = `20/03/2026`, Data Início Avaliação = `21/03/2026`, Data Fim Avaliação = `05/04/2026`

| Passo | Ação/Passos                                                                                                    | Resultado Esperado                                                                                            |
| ----- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 1     | O usuário/sistema aciona o método de edição do serviço informando o Edital existente e os novos dados válidos. | O sistema localiza o Edital em memória e executa a validação das novas datas.                                 |
| 2     | O usuário/sistema consulta novamente a listagem de Editais.                                                    | O Edital aparece na lista com o novo Título e as novas datas atualizadas, sem duplicar o registro na memória. |

---

### **CT-13: Impedir edição de Edital quando as novas datas estiverem invertidas (PE - Classe Inválida)**

**ID:** CT-13

**Título:** Manter dados originais caso a tentativa de edição informe datas inválidas

**Pré-condições:**

* O serviço/repositório em memória possui o `Edital 01/2026` cadastrado com datas válidas originais.

**Dados:**

* Edital alvo: Número `01`, Ano `2026`
* Dados inválidos na edição: Data Início Avaliação = `25/03/2026`, Data Fim Avaliação = `10/03/2026`

| Passo | Ação/Passos                                                                  | Resultado Esperado                                                                                               |
| ----- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| 1     | O usuário/sistema tenta editar o Edital existente passando datas invertidas. | O método de validação intercepta a inversão de período.                                                          |
| 2     | O usuário/sistema verifica o registro na listagem em memória.                | A edição é rejeitada com erro/exceção e o Edital mantém intactos os seus dados originais anteriores à tentativa. |

