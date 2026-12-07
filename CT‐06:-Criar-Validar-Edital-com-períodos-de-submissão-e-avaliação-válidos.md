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

***Ações/Passos***
1. O usuário/sistema instancia ou preenche o Edital com todos os campos obrigatórios e datas válidas.
2. O método de validação de datas é acionado e o Edital é salvo no repositório em memória.

***Resultado Esperado***
1. Os atributos do Edital são atribuídos corretamente.
2. A validação retorna sucesso (sem exceção), e o Edital é armazenado na lista em memória.