# Design API Restful
## Introdução

Esta documentação descreve as decisões sobre o design adotado para a criação de uma API Restful de Gerenciamento de tarefas. O desenvolvimento levou em consideração a modelagem de ameaças baseada nas diretrizes do OWASP TOP 10 de 2021. 

O objetivo é fornecer uma visão sobre as medidas de segurança implementadas bem como explicar sobre as decisões que foram tomadas para mitigar as ameaças. 

## Modelagem de ameaças

Antes de iniciar o desenvolvimento da API, foi realizada uma modelagem de ameaças com o objetivo de identificar possíveis vulnerabilidades. Com base nesta análise, foram identificados os seguintes potenciais de ameaças:

1 – Injeção de código:
* Injeção de SQL: um atacante poderia inserir comando de SQL nas entradas da API objetivando manipular o banco de dados.

2 – Vazamento de informações sensíveis:
* O acesso não autorizado a informações confidenciais, como detalhes de usuários ou tarefas, representa uma ameaça em potencial de vazamento de dados sensíveis.

3 – Ameaças de autenticação e controle de acesso:
* Vazamento de informações sobre autenticação: um atacante interceptando ou obtendo acesso não autorizado às informações de autenticação.
* Ataque de força bruta: através de ferramentas automatizadas um atacante tenta adivinhar as credenciais de login de um usuário. 

## Decisão sobre o design

Com base na modelagem de ameaças, as seguintes decisões foram tomadas para mitigar as ameaças:

1 – Prevenção de injeção:
* Para proteção das consultas ao banco de dados, foram utilizados o framework Flash e a biblioteca Flask SQLAlchemy;
* A biblioteca Flash SQLAlchemy realiza sanitização automática dos dados, dessa forma previne ataques de injeção de SQL.

2 – Autenticação segura: 
* Foi implementada a autenticação baseada em tokens JSON Web Tokens (JWT), para proteger as rotas que exigem autenticação;
* Com o uso de tokens JWT o usuário autenticado recebe um token de acesso que é utilizado para autorizar solicitações subsequentes;
* A biblioteca Flash JWT Extended é utilizada para gerenciar a autenticação e a geração de tokens JWT;
* Foi utilizada a biblioteca Flash Bcrypt para criptografar as senhas dos usuários antes de armazenar no banco de dados.

3 – Controle de acesso:
* Através do token JWT, obtém-se a identidade do usuário para autorizá-lo no gerenciamento das tarefas criadas; 
* As rotas da API são protegidas por um decorator `@jwt_required()`, que exige que os usuários forneçam um token de acesso válido para acessar essas rotas.

4 – Proteção de informações sensíveis:
* A API não retorna informações confidenciais no corpo das respostas, como por exemplo senha;
* Os tokens de acesso JWT tem prazo de validade limitado e são gerados através de uma chave secreta exclusiva, desta forma mitiga o risco de vazamento de informações confidenciais. 

## Conclusão

A API de gerenciamento de tarefas foi projetada levando em consideração a modelagem de ameaças baseada nas normas do OWASP TOP 10 de 2021.
 
Foram implementadas medidas de segurança como prevenção de injeção, autenticação segura, controle de acesso e proteção de informações sensíveis. Todas essas decisões de design visaram a segurança da aplicação de forma a mitigar as ameaças identificadas e proteger os dados dos usuários.

É fundamental destacar que a segurança é um processo contínuo e em constante evolução. Recomenda-se a realização regular de testes de segurança e o acompanhamento das atualizações do OWASP TOP 10, a fim de assegurar que a API esteja constantemente protegida contra as mais recentes ameaças. 
