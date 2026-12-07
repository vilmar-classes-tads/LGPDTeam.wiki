# Estrutura do caso de Teste

ID: CT-04.

Título: Impedir cadastro de membro com CPF inválido ou campos obrigatórios em branco

Pré-condições:
* O sistema deve estar acessível e o usuário autenticado.
* O projeto possui menos de 4 planos cadastrados.
* O usuário está na tela de cadastro de membro na equipe.

Dados: 
* Nome: *(em branco)*
* CPF: 000.000.000-00 *(ou formato incompleto)*
* Função: Bolsista
* CH: -2h *(valor negativo inválido)*
* Plano de trabalho: *(não anexado)*

Ação/Passos:
1. O usuário deixa campos obrigatórios em branco e/ou informa valores inválidos (CPF inválido, CH negativa).
2. O usuário clica no botão para adicionar/salvar o membro.

Resultado Esperado:
1. Os campos exibem os valores inválidos digitados.
2. O sistema impede o salvamento, destaca os campos inválidos/obrigatórios e exibe mensagens de validação correspondentes.
