# Especificação dos Casos de Uso

##Histórico de Revisão

| Data | Versão | Descrição | Autor |
| ---- | :----: | --------- | :---: |
|  30/08/2016 | 0.1 | Casos de Uso: Login | Thalissson Melo |
|  30/08/2016 | 0.2 | Casos de Uso: Banimento de Usuários | Álax Alves |
|  30/08/2016 | 0.2 | Casos de Uso: Perguntar em Anônimo | Álax Alves |
|  30/08/2016 | 0.2 | Casos de Uso: Denunciar Pergunta | Álax Alves |
|  30/08/2016 | 0.2 | Casos de Uso: Favoritar Pergunta | Álax Alves |
|  30/08/2016 | 0.2 | Casos de Uso: Tags | Álax Alves |

###UC - 01
####1 - Fazer Login


####1.1  - Descrição: 
Permite que o usuário cadastrado tenha acesso às informações que estão armazenadas à conta
dele, como as perguntas que ele fez e os chats que ele está vinculado. Essa funcionalidade é utilizada por usuários e
admnistradores. Qualquer usuário precisa de senha e login para acessar sua conta.

####1.2 – Fluxo de Eventos

####1.2.1 – Fluxo Principal

Esse caso de uso tem seu inicio no momento em que o usuário digita nos devidos campos com seu e-mail e senha.




####1.2.1.1 -  Usuário na Página inicial abre a página de login.


####1.2.1.2 - Na página de login o usuário clica no campo de cadastro abrindo a rota especifica.


####1.2.1.3 - No campo de cadastro o usuário cria uma conta com e-mail e senha.


####1.2.1.4 - Nesse Campo há a validação do cadastro.


####1.2.1.5 - Após criada o usuário volta ao campo de login e digita sua senha e e-mail criados.


####1.2.1.6 - O sistema valida os campos de e-mail e senha.


####1.2.1.7 - O caso de uso se encerra.


####1.2.2 – Fluxo de Exceções

####1.2.2.1 - Validação do E-mail
Nos campos 1.2.1.4 e 1.2.1.6 o campo e-mail é válido, o e-mail tem que possuir "@" e um servidor válido,
nesse mesmo passo a validação é feita a nível de banco de dados buscando os dados da conta. Não validade o sistema
volta ao começo. Não validado o sistema volta ao tópico 1.2.1.2 para o tópico 1.2.1.4 e volta ao tópico 1.2.1.5 para o
1.2.1.6.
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


###UC 07 - Perguntar em Anônimo

####1. PERGUNTAR EM ANÔNIMO

####1.1 Descrição:
O caso de uso da Pergunta Anônima visa atender os usuários que pretendem fazer algum tipo de questionamento sem que sejam identificados.
 
####1.2 Atores:
- Usuário

####2 FLUXO DE EVENTOS

####2.1 Fluxo Principal: 
Esse caso de uso é opcional ao usuário, sendo que se selecionada essa opção:

1. Cadastrado em uma sala, o usuário irá selecionar o _link_ para fazer uma pergunta.

2. O usuário formula a sua pergunta.

3. Seleciona o campo indicado para perguntar em anônimo.

4. Clica no _link_ para enviar sua pergunta.

5. Após enviar a pergunta em anônimo o usuário poderá:

	1. Fazer outra pergunta[FA_01]

	2. Retornar ao _feed_ da sala[FA_02]

6. Encerra-se o caso de uso.

####2.2 Fluxo Alternativo:

####FA_01 – Fazer outra pergunta
1. O usuário seleciona o _link_ para perguntar novamente

2. Selecionado o _link_, o usuário retorna ao campo para perguntar.

3. Encerra-se o caso de uso de uso.

####FA_02 – Retornar ao _feed_ 
1. O usuário seleciona o _link_ para retornar ao _feed_ da sala.

2. O usuário retorna para o _feed_ contendo as perguntas feitas na sala.

3. Encerra-se o caso de uso.

####3 CONDIÇÕES PRÉVIAS

####3.1. Realizar _Login_:
Para poder perguntar em anônimo o usuário deverá ter feito o _Login_ com a sua conta cadastrada.

####3.2. Cadastrar em Sala:
Para perguntar em anônimo o usuário deve estar cadastrado em uma sala.

####4 CONDIÇÕES POSTERIORES

####4.1. Redirecionar a pergunta feita
Encerrado o caso de uso “Perguntar em anônimo”, a aplicação irá redirecionar o usuário para a pergunta que ele fez.
###8 Banir Usuários

####8.1.1 Descrição: 
Esse caso de uso só poderá ser realizado por um administrador, de maneira que o administrador poderá remover qualquer usuário da sala criada.

####8.1.2 Atores:
- Administrador

####8.2 FLUXO DE EVENTOS

####8.2.1 Fluxo Principal: 
Esse caso de uso é opcional, sendo é iniciado após o administrador selecionar a opção de banir usuário da sala.

1. No _feed_ de perguntas da sala, o administrador visualiza o usuário que deseja banir.

2. O administrador clica na opção de banir usuário.

3. O usuário selecionado é removido da sala.

4. Encerra-se o caso de uso.

####8.3 CONDIÇÕES PRÉVIAS

####8.3.1. Realizar _Login_: 
Para poder banir algum usuário, o administrador deverá estar previamente cadastrado e logado no sistema da aplicação.

####8.3.2. Manter Sala: 
Para banir algum usuário da sala, o administrador deverá ter criado a sala em questão.

####8.4 CONDIÇÕES POSTERIORES

####8.4.1. Redirecionar ao _feed_ de perguntas
Ao final do caso de uso, o administrador será redirecionado para o _feed_ de perguntas da sua sala.
	
###9 Denunciar Pergunta

####9.1.1 Descrição: 
Esse caso de uso refere-se ao poder que possuem demais usuários de denunciar alguma pergunta feita por outro usuário. De maneira que o usuário irá sinalizar na pergunta que deseja denunciar.

####9.1.2 Atores:
- Usuário
- Administrador

####9.3 FLUXO DE EVENTOS

####9.3.1 Fluxo Principal: 
Esse caso de uso é opcional, sendo que o usuário o inicia ao sinalizar na pergunta que deseja denunciar.

1. O usuário visualiza no _feed_ a pergunta que deseja denunciar.

2. O usuário clica no _link_ para denunciar.

3. O usuário recebe uma confirmação da denuncia:

	1. [FA01] Cancelar a denuncia.

	2. [FA02] Confirmar a denuncia.

4. Encerra-se o caso de uso.

####9.3.2 Fluxo Alternativo: 

####FA01 – Cancelar Denuncia:
1. O usuário clica no _link_ para cancelar denuncia.

2. Retorna ao caminho da pergunta.

3. Encerra-se o caso de uso.

####FA02 – Confirmar denuncia.
1. O usuario clica no _link_ para confirmar denuncia.

2. A pergunta fica sinalizada como uma pergunta denunciada.

3. O administrador da sala recebe uma notificação que houve uma pergunta denunciada em sua sala.

4. Encerra-se caso de uso.

####9.4 CONDIÇÕES PREVIAS

####9.4.1. Realizar _Login_
O usuário deveŕa ter previamente feito _login_ no sistema para poder denunciar alguma pergunta.

####9.5 CONDIÇÕES POSTERIORES

####9.5.1. Redirecionar para a pergunta
Após confirmada a denuncia a aplicação redireciona o usuario para a pergunta a qual ele denunciou.

####9.6 PONTOS DE EXTENSÃO

####9.6.1. Visualizar _feed_
Confirmada a denuncia, o usuario terá a opção de visualizar o _feed_ de perguntas da sala.


###10 Favoritar Pergunta

####10.1.1 Descrição: 
Esse caso de uso refere-se a opção quando o usuário sinaliza as pergunta que mais lhe interessam.

####10.1.2 Atores:
- Usuário

####10.2 FLUXO DE EVENTOS

####10.3 Fluxo Principal: 
Esse caso é opcional e se iniciará quando o usuário desejar favoritar uma pergunta.

1. No _feed_ de perguntas, o usuário irá visualizar a pergunta que for de seu interesse.

2. O usuário sinaliza a pergunta que deseja favoritar através de um _link_.

3. A pergunta favoritada é salva em um formulário a parte.

4. Encerra-se o caso de uso.

####10.4 CONDIÇÕES PREVIAS

####10.4.1. Realizar _Login_
Para favoritar uma pergunta o usuário deverá estar devidamente logado no sistema.

####10.5 CONDIÇÕES POSTERIORES

####10.5.1. Visualizar _feed_ 
Após o usuário ter favoritado uma pergunta, este será redirecionado para o _feed_ de perguntas daquela sala.

###11 Manter _Tags_

####11.1.1 Descrição: 
Esse caso de uso realizado por administradores e usuários será realizado logo após os mesmos terem registrado alguma pergunta na sala, estas _tags_ serão usadas para uma posterior busca por assunto.

####11.1.2 Atores:
- Usuários
- Administradores

####11.2 FLUXO DE EVENTOS

####11.2.1 Fluxo Principal: 
Esse caso de uso será iniciado após o caso de uso Realizar Pergunta.

1. O usuario irá detalhar, logo após a pergunta que deseja fazer, o assunto da pergunta e temas relacionados.

2. O usuário irá regitrar sua pergunta no _feed_.

3. Encerra-se o caso de uso.

####11.3CONDIÇÕES PRÉVIAS

####11.3.1. Realizar _Login_
Para que o usuario possa manter pergunta e manter as _tags_, deveŕa estar previamente logado no sistema.

####11.3.2. Manter Pergunta
Para que sejam mantidas as _tags_, o administrador/usuário deverá manter primeiramente uma pergunta.

####11.4 CONDIÇÕES POSTERIORES

####11.4.1. Redirecionar ao _feed_ de perguntas
Logo após mantidas a pergunta e a(s) _tag(s)_ o usuário/administrador será redirecionado para o _feed_ de perguntas da sala.

####11.5 PONTOS DE EXTENSÃO 

####11.5.1. Realizar pergunta
Após mantidas as _tags_ o usuário terá a opção de Realizar uma nova pergunta.