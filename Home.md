# Wiki de casos de teste
Documentação de modelagem e especificação de testes baseada em Partição de Equivalência (PE) e Análise de Valor Limite (AVL).

## Estrutura do caso de Teste

**ID:** Identificador único (ex: CT-01).

**Título:** O que está sendo testado (ex: CT-01: Tentar adicionar 5 bolsistas ao projeto).

**Pré-condições:** O estado do sistema antes do teste (ex: Projeto deve estar em status "Rascunho" e já possuir 4 bolsistas cadastrados).

**Dados:** Dados que serão utilizados no preenchimento das informações
* listar dados (No mínimo os Obrigatórios)

**Ação/Passos:** O que será feito (ex: Chamar o método adicionarPlano(novoBolsista)).

**Resultado Esperado:** O comportamento correto exigido pela regra (ex: O sistema deve lançar a exceção LimiteBolsistasExcedidoException e não salvar o 5º membro).

## EXEMPLO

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

# Sumário
* [### ISSUE 0 - Cadastro de Novos Usuários no Sistema (Closed)](https://github.com/vilmar-classes-tads/LGPDTeam/wiki/Casos-de-Teste-%E2%80%90-Issue-0)

* [### ISSUE 1 - Cadastro, Edição e Listagem de Editais (Closed)](https://github.com/vilmar-classes-tads/LGPDTeam/wiki/Casos-de-Teste-%E2%80%90-Issue-1)

* [### ISSUE 2 - Submissão e Edição de Projetos (Closed)](https://github.com/vilmar-classes-tads/LGPDTeam/wiki/Casos-de-Teste-%E2%80%90-Issue-2)

* [### ISSUE 3 - Adicionar/Remover Membros e Limite de 4 Planos (Open)](https://github.com/vilmar-classes-tads/LGPDTeam/wiki/Casos-de-Teste-%E2%80%90-Issue-3)

* [### ISSUE 4 - Listagem Administrativa com Filtros e Downloads (Open)](https://github.com/vilmar-classes-tads/LGPDTeam/wiki/Casos-de-Teste-%E2%80%90-Issue-4)



