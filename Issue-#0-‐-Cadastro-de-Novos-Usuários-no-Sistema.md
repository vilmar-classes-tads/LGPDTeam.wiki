CT-I01-01: Cadastrar servidor com campos obrigatórios, perfis padrão e redirecionamento

**ID:** CT-I01-01

**Título:** Cadastrar servidor apenas com campos obrigatórios válidos (#10, #15, #16)

**Técnica:** PE (Classe Válida)

**Pré-condições:** Sistema acessível na rota /cadastro; CPF e E-mail informados não existem no repositório.

**Ação/Passos:**
1. Informar os campos obrigatórios: Nome Completo "Maria Silva", CPF "529.982.247-25", E-mail "maria@ifpe.edu.br", Senha "senha123" (8 chars), Campus "Recife", Área de Formação "TI", Titulação "MESTRADO".
2. Deixar os campos opcionais em branco.
3. Submeter o cadastro (POST /cadastro).

**Resultado Esperado: **
O usuário é salvo com os perfis padrão ROLE_COORDENADOR e ROLE_AVALIADOR, a senha é armazenada em hash SHA-256 (não em texto puro) e ocorre redirecionamento para /login com a mensagem "Cadastro realizado com sucesso! Faça login para acessar a plataforma.".