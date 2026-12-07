# Estrutura do caso de Teste

ID: CT-03.

Título: Impedir a adição do 5º plano de trabalho ao projeto (violação do limite máximo)

Pré-condições:
* O sistema deve estar acessível e o usuário autenticado.
* O projeto já possui **4 planos de trabalho** cadastrados (limite máximo atingido).
* O usuário está na tela de gerenciamento de equipe/planos de trabalho.

Dados: 
* Nome: Pedro Santos
* CPF: 179.201.200-47
* Função: Bolsista
* CH: 20h
* Plano de trabalho: plano\_bolsista5.pdf

Ação/Passos:
1. O usuário tenta preencher os dados de um 5º membro com plano de trabalho.
2. O usuário tenta confirmar a adição do 5º plano de trabalho.

Resultado Esperado:
1. Os campos aceitam a digitação (ou o botão de adicionar já se encontra desabilitado, conforme interface).
2. O sistema bloqueia a operação, **não salva** o 5º plano/membro e exibe mensagem de erro informando que o limite máximo de 4 planos foi atingido.
