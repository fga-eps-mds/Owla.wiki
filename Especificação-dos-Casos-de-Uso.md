# Especificação dos Casos de Uso

##Histórico de Revisão

| Data | Versão | Descrição | Autor |
| ---- | :----: | --------- | :---: |
|  30/08/2016 | 0.1 | Casos de Uso: Login | Thalissson Melo |

####CASO DE USO FAZER LOGIN

####1 - Fazer Login


####1.1  - Descrição: 
Permite que o usuário cadastrado tenha acesso às informações que estão armazenadas à conta
dele, como as perguntas que ele fez e os chats que ele está vinculado. Essa funcionalidade é utilizada por usuários e
admnistradores. Qualquer usuário precisa de senha e login para acessar sua conta.

####2 – Fluxo de Eventos

####2.1 – Fluxo Principal

Esse caso de uso tem seu inicio no momento em que o usuário digita nos devidos campos com seu e-mail e senha.




####2.1.1 -  Usuário na Página inicial abre a página de login.


####2.1.2 - Na página de login o usuário clica no campo de cadastro abrindo a rota especifica.


####2.1.3 - No campo de cadastro o usuário cria uma conta com e-mail e senha.


####2.1.4 - Nesse Campo há a validação do cadastro.


####2.1.5 - Após criada o usuário volta ao campo de login e digita sua senha e e-mail criados.


####2.1.6 - O sistema valida os campos de e-mail e senha.


####2.1.7 - O caso de uso se encerra.


####2.2 – Fluxo de Exceções

####2.2.1 - Validação do E-mail
Nos campos 2.1.4 e 2.1.6 o campo e-mail é válido, o e-mail tem que possuir "@" e um servidor válido,
nesse mesmo passo a validação é feita a nível de banco de dados buscando os dados da conta. Não validade o sistema
volta ao começo. Não validado o sistema volta ao tópico 2.1.2 para o tópico 2.1.4 e volta ao tópico 2.1.5 para o
2.1.6.
####2.2.2 - Validação da Senha
Nos campos 2.1.4 e 2.1.6  o campo de senha é validade, com todas as especificações de segurança e limites.
Não validado o sistema volta ao tópico 2.1.2 para o tópico 2.1.4 e volta ao tópico 2.1.5 para o 2.1.6.

####3. Regras de Negócio
####3.1. Validação de Informações
Um usuário é obrigado a possuir um e-mail e uma senha para logar com esse e-mail.

####4– Pré condições
####4.1 – Login do Usuário	
O usuário tem que estar logado para utilizar todos os recursos do software.
####5 – Pós condições
####5.1 – Recuperação de E-mail e senha
Os usuários podem vir a ter problemas caso esqueçam login e senha.