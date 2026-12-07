# Estrutura do caso de Teste

ID: CT-01.

Título: Adicionar membro (bolsista/voluntário) com plano de trabalho válido dentro do limite

Pré-condições:
* O sistema deve estar acessível e o usuário autenticado.
* O projeto deve estar aberto na tela de gerenciamento de equipe/planos de trabalho.
* O projeto possui **0 a 2 planos** de trabalho cadastrados (dentro da classe válida).

Dados: 
* Nome: João Silva
* CPF: 291.933.817-00
* Função: Bolsista
* CH: 20h
* Plano de trabalho: plano\_bolsista1.pdf

Ação/Passos:
1. O usuário preenche os campos obrigatórios (Nome, CPF, Função, CH) e anexa o plano de trabalho.
2. O usuário clica no botão para adicionar/salvar o membro.

Resultado Esperado:
1. Os dados são preenchidos e o arquivo é anexado sem erros.
2. O sistema valida as informações, adiciona o membro e seu plano de trabalho à equipe, exibe mensagem de sucesso e atualiza a lista de membros.
