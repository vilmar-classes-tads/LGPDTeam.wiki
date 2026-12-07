# Estrutura de Teste

ID: CT-02.

Título: Adicionar o 4º plano de trabalho ao projeto (limite máximo válido)

**Pré-condições:**

* O sistema deve estar acessível e o usuário autenticado.
* O projeto já possui **3 planos de trabalho** (bolsistas/voluntários) cadastrados.
* O usuário está na tela de gerenciamento de equipe/planos de trabalho.

**Dados:**

* Nome: Maria Oliveira
* CPF: 933.010.285-94
* Função: Voluntário
* CH: 10h
* Plano de trabalho: plano\_voluntario4.pdf

**Ação/Passos:**

1. O usuário preenche os dados do 4º membro e anexa o plano de trabalho.
2. O usuário confirma a adição do membro e do plano de trabalho.

**Resultado Esperado:**
1. Os dados são preenchidos corretamente.
2. O sistema aceita o cadastro (atingindo o limite de 4 planos), salva o novo membro na equipe e exibe confirmação de sucesso