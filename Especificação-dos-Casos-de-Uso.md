# Especificação dos Casos de Uso

##Histórico de Revisão

| Data | Versão | Descrição | Autor |
| ---- | :----: | --------- | :---: |
|  30/08/2016 | 0.1 | Casos de Uso: Login | Thalissson Melo |
|  30/08/2016 | 0.2 | Casos de Uso: Banimento de Usuários | Álax Alves |
|  30/08/2016 | 0.3 | Casos de Uso: Perguntar em Anônimo | Álax Alves |
|  30/08/2016 | 0.4 | Casos de Uso: Denunciar Pergunta | Álax Alves |
|  30/08/2016 | 0.5 | Casos de Uso: Favoritar Pergunta | Álax Alves |
|  30/08/2016 | 0.6 | Casos de Uso: Tags | Álax Alves |
|  30/08/2016 | 0.7 | Casos de Uso: Manter Pergunta | Lucas Martins |
|  31/08/2016 | 0.8 | Casos de Uso: Manter Arquivo | Lucas Martins |
|  31/08/2016 | 0.9 | Casos de Uso: Buscar | Lucas Martins |
|  31/08/2016 | 1.0 | Formatação do Documento | Lucas Martins |
|  01/09/2016 | 1.1 | Casos de Uso: Realizar Cadastro | Thalissson Melo |
|  01/09/2016 | 1.2 | Casos de Uso: Manter Sala | Thalissson Melo |
|  02/09/2016 | 1.3 | Correções Gerais no Documento | Matheus Richard |
|  03/09/2016 | 1.4 | Formatação do Documento | Lucas Martins |
|  03/09/2016 | 1.5 | Correções Gerais no Documento| Matheus de Sousa Bernardo |
|  03/09/2016 | 1.6 | Adicionando Caso de Uso: Cadastrar em Sala| Matheus Joranhezon |
|  03/09/2016 | 1.7 | Adicionando Caso de Uso: Visualizar Autores| Matheus Joranhezon |
|  03/09/2016 | 1.8 | Edições Gerais no Documento| Matheus Joranhezon |
|  03/09/2016 | 1.9 | Adicionando link no Documento| Matheus Joranhezon |
|  03/09/2016 | 2.0 | Adicionando link no Documento| Matheus Joranhezon |
|  03/09/2016 | 2.1 | Revisão de Ortografia| Lucas Martins |
|  04/09/2016 | 2.2 | Revisão Geral| Matheus de Sousa Bernardo |
|  10/09/2016 | 2.3 | Casos de Uso: Manter Tópico | Lucas Martins |
|  10/09/2016 | 2.4 | Revisão Geral| Matheus Richard |
|  10/09/2016 | 2.5 | Edição Geral| Matheus Joranhezon |
------------------------------------------------------------------------------------------
* [UC01 - Realizar Login](#1-uc01---realizar-login)
* [UC02 - Manter Membro](#2-uc02---manter-membro)
* [UC03 - Manter Sala](#3-uc03---manter-sala)
* [UC04 - Manter Pergunta](#4-uc04---manter-pergunta)
* [UC05 - Manter Arquivo](#5-uc05---manter-arquivo)
* [UC06 - Realizar Busca](#6-uc06---realizar-busca)
* [UC07 - Perguntar em Anonimato](#7-uc07---perguntar-em-anonimato)
* [UC08 - Banir Membro](#8-uc08---banir-membro)
* [UC09 - Denunciar Pergunta](#9-uc09---denunciar-pergunta)
* [UC10 - Favoritar Pergunta](#10-uc10---curtir-pergunta)
* [UC11 - Manter Tags](#11-uc11---manter-tags)
* [UC12 - Manter Resposta](#12-uc12---manter-resposta)
* [UC13 - Denunciar Resposta](#13-uc13---denunciar-resposta)
* [UC14 - Cadastrar em Sala](#14-uc14---cadastrar-em-sala)
* [UC15 - Visualizar Autores](#15-uc15---visualizar-autores)
* [UC16 - Manter Tópico](#16-uc16---manter-t%C3%B3pico)


------------------------------------------------------------------------------------------

###1. UC01 - Realizar Login


####1.1. Descrição
Permite que o usuário cadastrado tenha acesso às informações que estão armazenadas na conta dele, como as perguntas que ele fez e os chats que ele está vinculado. Essa funcionalidade é utilizada por usuários e administradores. Qualquer usuário precisa de senha e _e-mail_ para acessar sua conta.

####1.1.1. Atores

Usuário 

####1.2. Fluxo de Eventos

####1.2.1. Fluxo Principal
Esse caso de uso tem seu início no momento em que o usuário digita nos devidos campos com seu e-mail e senha.

1. Usuário na Página inicial abre a página de login.

2. A pagina de login é aberta solicitando e-mail e senha já cadastrado.

3. o usuário nos campos de login e senha digita as informações.

4. O sistema valida os campos de e-mail e senha.

5. O usuário é redirecionado para o seu perfil.

6. O caso de uso se encerra.


####1.2.2. Fluxo de Exceções

####1.2.2.1. Validação do E-mail
No campo  2.1.3 campo de e-mail é validado, o e-mail tem que possuir “@” e um servidor válido, nesse mesmo passo a validação é feita a nível de banco de dados buscando os dados da conta. Não validado o sistema volta ao tópico 2.1.2.
####1.2.2.2. Validação da Senha
No campo 2.1.3 o campo de senha é validado, com base no banco de dados. Não validado o sistema volta ao tópico 2.1.
####1.3. Condições Prévias

####1.3.1. Estar cadastrado em uma sala
O usuário deve estar cadastrado em uma sala para ter acesso ao _feed_ de mensagens e mantê-las.

####1.3.2. Possuir um login
Um usuário é obrigado a possuir um e-mail e uma senha para logar no seu perfil. 

####1.4. Condições Posteriores
####1.4.1. Recuperação de E-mail e senha
Os usuários podem vir a ter problemas caso esqueçam login e senha.


###2. UC02 - Manter Membro

####2.1. Descrição
Permite que usuários se cadastrem para possuir uma conta com a qual pode participar de salas criadas por terceiros fazendo e respondendo perguntas nela, podendo também após o cadastro, criar sua própria sala. Essa funcionalidade é usada por usuários e qualquer usuário precisa criar uma senha e um e-mail para conseguir realizar o cadastro com sucesso.

####2.1.1. Atores
Usuário 

####2.2. Fluxo de Eventos

####2.2.1. Fluxo Principal
Esse caso de uso tem seu início no momento em que o usuário clica na pagina de login.

1. Usuário na Página inicial abre a página de login. [FA01]

2. A pagina de login é aberta solicitando e-mail e senha já cadastrado.

3. Na página de login o usuário clica no campo de cadastro abrindo a rota especifica.

4. No campo de cadastro o usuário cria uma conta com e-mail e senha.

5. O sistema valida os campos de e-mail e senha.

6. o usuário é redirecionado para a página de login novamente.

7. O caso de uso se encerra.

####2.2.2. Fluxos Alternativos

####2.2.2.1. FA01 – Página de login
1. O usuário na página inicial abre direto a pagina de cadastro.

####2.3. Condições Prévias

####2.3.1. Ter um e-mail

Para poder se cadastrar o usuário precisa ter um e-mail válido.

####2.4. Condições Posteriores

####2.4.1. Usuário Cadastrado
Após o cadastro o usuário poderá fazer perguntas e poderá responder perguntas também.

###3. UC03 - Manter Sala


####3.1. Descrição

Permite que o usuário crie uma sala, se tornando o administrador da sala, pergunte e responda nela, remova usuários da sala e  excluir a sala, ou seja CRUD(Create, Read, Update, Delete) da sala. Além disso, ele pode criar tópicos para sala livremente.
####3.1.1. Atores
Usuário e Administrador

####3.2. Fluxo de Eventos
####3.2.1. Fluxo Principal

Esse caso de uso tem seu início no momento em que o usuário cria uma sala.

1. O Usuário clica em criar sala na sua pagina de perfil.

2. Após clicar em criar sala o usuário é redirecionado para pagina de criação.

3. Na página de criação o usuário escolhe o nome da sala e clica em criar.

4. Após clicar em criar o usuário confirma a criação.

5. O sistema valida o nome.

6. Qualquer outro usuário pode participar da sala.[FA01]

7. O administrador, que criou a sala pode banir qualquer pessoa da sala.[FA02]

8. O administrador pode excluir a sala.[FA03]

9. O administrador pode criar tópicos para a sala.

9. O caso de uso se encerra.

####3.2.2. Fluxos Alternativos

####3.2.2.1. FA01 – Página de login//TODO

1. O usuário pesquisa pelo nome da sala.

2. Após encontrar o usuário clica na sala.

3. O usuário será redirecionado para a página da sala.

4. O usuário clica em participar da sala.

5. O usuário confirma a participação.

####3.2.2.2. FA02 – Página de login//TODO
1. O administrador seleciona a pessoa.

2. O administrador seleciona banir pessoa da sala.

3. O administrador confirma o banimento.

####3.2.2.3. FA03 – Página de login//TODO

1.  O administrador clica em excluir sala.

2.  O administrador confirma a exclusão.

####3.3. Condições Prévias

####3.3.1. Possuir Cadastro

O usuário tem que estar cadastrado para criar sala.

####3.4. Condições Posteriores

####3.4.1. Permissão de Administrador

O usuário tem permissão de administrador na sala criada.


###4. UC04 - Manter Pergunta


####4.1. Descrição
Este caso de uso é executado por um usuário que esteja cadastrado em alguma sala, além de estar dentro de um tópico de tal sala. Nele pode-se criar, visualizar, atualizar ou excluir uma pergunta.

####4.1.1. Atores
Usuário

####4.2. Fluxo de Eventos

####4.2.1. Fluxo Principal
Este caso de uso se inicia assim que um usuário entra em uma sala. Nela é possível escrever uma nova pergunta, editar e/ou deletar uma pergunta previamente realizada pelo usuário, além de visualizar todas as suas perguntas no _feed_.

1. O usuário entra em uma sala.

2. O usuário entra em um tópico.

3. O _feed_ onde o usuário pode visualizar as perguntas feitas por ele ou por outros usuários é renderizado.

4. O usuário clica na barra de edição de texto para escrever uma pergunta.

5. O usuário escreve a nova pergunta.

6. O usuário clica no botão 'Enviar Pergunta'.

7. A pergunta é enviada ao _feed_.

8. Ao clicar na pergunta enviada ao _feed_ as seguintes opções aparecem para o usuário:

	1. Editar Pergunta [FA01]

	2. Deletar Pergunta [FA02]

9. Caso o usuário deixe a sala o caso de uso é encerrado

10. Caso o usuário continue na sala o caso de uso é reiniciado

####4.2.2. Fluxos Alternativos

####4.2.2.1. FA01 – Editar Pergunta

1. O usuário clica na opção 'Editar Pergunta'.

2. A pergunta aparece na barra de edição de texto, editável.

3. O usuário altera a pergunta como desejar.

4. O usuário clica no botão 'Enviar Pergunta'.

5. A nova pergunta é enviada ao _feed_.

6. O sistema prossegue para o Passo 8 do Fluxo Principal.

####4.2.2.2. FA02 – Deletar Pergunta

1. O usuário clica na opção 'Excluir Pergunta'.

2. O usuário confirma a exclusão da pergunta.

3. A pergunta é excluída do _feed_.

4. O sistema prossegue para o passo 8 do Fluxo Principal.

####4.3. Condições Prévias

####4.3.1. Estar cadastrado em uma sala
O usuário deve estar cadastrado em uma sala para ter acesso ao _feed_ de mensagens e mantê-las.

####4.4. Condições Posteriores

####4.4.1. Manter Pergunta
Ao final do caso de uso, se o usuário ainda estiver na sala, o caso de uso é reiniciado. 

####4.4.2. Redirecionamento para a página principal
Ao sair da sala o usuário é redirecionado para a página inicial do Owla.

###5. UC05 - Manter Arquivo

####5.1. Descrição
Este caso de uso se inicia quando o usuário deseja anexar um arquivo a uma pergunta. O usuário pode também visualizar um arquivo já anexado a uma pergunta,  alterá-lo ou excluí-lo.

####5.1.1. Atores
Usuário

####5.2. Fluxo de Eventos

####5.2.1. Fluxo Principal
Este caso de uso se inicia quando o usuário deseja anexar um arquivo a uma pergunta e enviá-la para o _feed_

1. O usuário clica no botão 'Anexar Arquivo'.

2. Surge uma janela para escolha de arquivo.

3. O usuário seleciona o arquivo desejado.

4. O arquivo selecionado é carregado.

5. Ao fim do upload o usuário clica no botão 'Enviar mensagem'.

6. O arquivo é anexado à mensagem e postado no feed.

7. Ao clicar ao arquivo postado no feed o usuário pode:

	1. Visualizar arquivo [FA01]

	2. Alterar arquivo [FA02]

	3. Excluir arquivo [FA03]

8. O caso de uso se encerra

####5.2.2. Fluxos Alternativos

####5.2.2.1. FA01 – Visualizar arquivo

1. Ao clicar na opção 'Visualizar Arquivo', o arquivo é carregado.

2. O arquivo é aberto para leitura do usuário.

3. Ao fechar o arquivo o usuário é redirecionado ao feed.

4. O caso de uso se encerra.

####5.2.2.2. FA02 – Alterar arquivo

1. Surge uma janela de seleção de arquivo.

2. O usuário escolhe o arquivo que irá substituir o antigo.

3. O arquivo selecionado é carregado.

4. Ao fim do upload o arquivo substitui o que anteriormente estava anexado à pergunta.

5. O usuário é redirecionado ao feed.

6. O caso de uso se encerra.

####5.2.2.3. FA03 – Excluir arquivo

1. Uma mensagem surge questionando se o usuário realmente deseja excluir o arquivo.

2. Caso o usuário confirme, o arquivo é excluído da mensagem.

3. O usuário é redirecionado ao feed.

4. O caso de uso se encerra.

####5.3. Condições Prévias

####5.3.1. Estar cadastrado em uma sala:
O usuário deve estar cadastrado em uma sala para fazer uma pergunta e anexar um arquivo a ela.

####5.4. Condições Posteriores

####5.4.1. Redirecionamento ao _feed_ de mensagens
Ao final do caso de uso o usuário é redirecionado ao feed de mensagens

###6. UC06 - Realizar Busca

####6.1. Descrição
Este caso de uso tem como objetivo a busca por salas cujos tópicos interessem o usuário, ou por perguntas que contenham um assunto ou uma tag que também seja de seu interesse. Essa busca é realizada por meio de palavras chave.

####6.1.1. Atores
Usuário

####6.2. Fluxo de Eventos

####6.2.1. Fluxo Principal 

Este caso de uso se inicia quando um usuário deseja buscar uma sala/pergunta por meio de palavras-chave

1. Na página principal da aplicação ou dentro de uma sala existe um campo para pesquisa. O usuário clica neste campo.

2. O usuário escreve as palavras-chave no campo para pesquisa.

3. O usuário clica no botão "buscar".

4. O sistema pesquisa pelas palavras-chave [FE01].

5. Uma lista com as salas/perguntas que contém as palavras-chave são mostradas ao usuários.

6. O caso de uso se encerra.

####6.2.2. Fluxo de Exceção

####6.2.2.1. FE01 – Palavras-chave não encontradas

O sistema verifica se as palavras-chave não constam na base de dados. O sistema retorna ao passo 2 do Fluxo Principal.

####6.3. Condições Prévias

####6.3.1. Realizar Login
Para pesquisar uma sala o usuário deve efetuar um login no sistema.

####6.3.2. Estar cadastrado em uma sala
Para pesquisar uma pergunta p usuário deve estar cadastrado em uma sala.

####6.4. Condições Posteriores

####6.4.1. Redirecionamento a uma lista de resultados
O usuário é redirecionado para uma página com salas/perguntas relacionadas às palavras-chave pesquisadas 

###7. UC07 - Perguntar em Anonimato


####7.1. Descrição
Este caso de uso visa atender os usuários que pretendem fazer algum tipo de questionamento sem que sejam identificados.
 
####7.1.1. Atores
Usuário

####7.2. Fluxo de Eventos

####7.2.1. Fluxo Principal
Esse caso de uso é opcional ao usuário, sendo que se selecionada essa opção:

1. Cadastrado em uma sala, o usuário irá clicar na opção para fazer uma pergunta.

2. O usuário formula a sua pergunta.

3. Seleciona o campo indicado para perguntar em anônimo.

4. O usuário clica na opção para enviar sua pergunta.

5. Após enviar a pergunta em anônimo o usuário poderá:

	1. Fazer outra pergunta [FA01]

	2. Retornar ao _feed_ da sala [FA02]

6. Encerra-se o caso de uso.

####7.2.2. Fluxos Alternativos

####7.2.2.1. FA01 – Fazer outra pergunta
1. O usuário seleciona o _link_ para perguntar novamente

2. Selecionado o _link_, o usuário retorna ao campo para perguntar.

3. Encerra-se o caso de uso de uso.

####7.2.2.2. FA02 – Retornar ao _feed_ 
1. O usuário seleciona o _link_ para retornar ao _feed_ da sala.

2. O usuário retorna para o _feed_ contendo as perguntas feitas na sala.

3. Encerra-se o caso de uso.

####7.3. Condições Prévias

####7.3.1. Realizar _Login_
Para poder perguntar em anônimo o usuário deverá ter feito o _Login_ com a sua conta cadastrada.

####7.3.2. Cadastrar em Sala
Para perguntar em anônimo o usuário deve estar cadastrado em uma sala.

####7.4. Condições Posteriores

####7.4.1. Redirecionamento a pergunta feita
Encerrado o caso de uso “Perguntar em anônimo”, a aplicação irá redirecionar o usuário para a pergunta que ele fez.

###8. UC08 - Banir Membro

####8.1. Descrição
Esse caso de uso só poderá ser realizado por um moderador de sala, de maneira que o administrador poderá remover qualquer usuário da sala criada.

####8.1.1. Atores
Moderador de sala

####8.2. Fluxo de Eventos

####8.2.1. Fluxo Principal
Esse caso de uso é opcional, sendo é iniciado após o administrador selecionar a opção de banir usuário da sala.

1. No _feed_ de perguntas da sala, o administrador visualiza o usuário que deseja banir.

2. O administrador clica na opção de banir usuário.

3. O usuário selecionado é removido da sala.

4. Encerra-se o caso de uso.

####8.3. Condições Prévias

####8.3.1. Realizar _Login_
Para poder banir um usuário, o administrador deverá estar previamente cadastrado e logado no sistema.

####8.3.2. Manter Sala
Para banir algum usuário da sala, o administrador deverá ter criado a sala em questão.

####8.4. Condições Posteriores

####8.4.1. Redirecionamento ao _feed_ de perguntas
Ao final do caso de uso, o administrador será redirecionado para o _feed_ de perguntas da sua sala.

###9. UC09 - Denunciar Pergunta

####9.1. Descrição
Esse caso de uso refere-se ao poder que possuem demais usuários de denunciar alguma pergunta feita por outro usuário. De maneira que o usuário irá sinalizar na pergunta que deseja denunciar.

####9.1.1. Atores
Usuário e Administrador

####9.2. Fluxo de Eventos

####9.2.1. Fluxo Principal
Esse caso de uso é opcional, sendo que o usuário o inicia ao sinalizar na pergunta que deseja denunciar.

1. O usuário visualiza no _feed_ a pergunta que deseja denunciar.

2. O usuário clica no _link_ para denunciar.

3. O usuário recebe uma confirmação da denúncia:

	1. Cancelar a denúncia. [FA01] 

	2. Confirmar a denúncia. [FA02] 

4. Encerra-se o caso de uso.

####9.2.2. Fluxos Alternativos

####9.2.2.1. FA01 – Cancelar Denúncia
1. O usuário clica no _link_ para cancelar denúncia.

2. Retorna ao caminho da pergunta.

3. Encerra-se o caso de uso.

####9.2.2.2. FA02 – Confirmar denúncia
1. O usuário clica no _link_ para confirmar denúncia.

2. A pergunta fica sinalizada como uma pergunta denunciada.

3. O administrador da sala recebe uma notificação que houve uma pergunta denunciada em sua sala.

4. Encerra-se caso de uso.

####9.3. Condições Prévias

####9.3.1. Realizar _Login_
O usuário deveŕa ter previamente feito _login_ no sistema para poder denunciar alguma pergunta.

####9.4. Condições Posteriores

####9.4.1. Redirecionamento para a pergunta
Após confirmada a denuncia a aplicação redireciona o usuário para a pergunta a qual ele denunciou.

####9.5. Pontos de Extensão

####9.5.1. Visualizar _feed_
Confirmada a denuncia, o usuário terá a opção de visualizar o _feed_ de perguntas da sala.

###10. UC10 - Favoritar Pergunta


####10.1. Descrição
Esse caso de uso refere-se a opção quando o usuário sinaliza as pergunta que mais lhe interessam.

####10.1.1. Atores
Usuário

####10.2. Fluxo de Eventos

####10.2.1. Fluxo Principal 
Esse caso é opcional e se iniciará quando o usuário desejar favoritar uma pergunta.

1. No _feed_ de perguntas, o usuário irá visualizar a pergunta que for de seu interesse.

2. O usuário sinaliza a pergunta que deseja favoritar através de um _link_.

3. A pergunta favoritada é salva em um formulário a parte.

4. Encerra-se o caso de uso.

####10.3. Condições Prévias

####10.3.1. Realizar _Login_
Para favoritar uma pergunta o usuário deverá estar devidamente logado no sistema.

####10.4. Condições Posteriores

####10.4.1. Visualizar _feed_ 
Após o usuário ter favoritado uma pergunta, este será redirecionado para o _feed_ de perguntas daquela sala.

###11. UC11 - Manter _Tags_


####11.1. Descrição
Esse caso de uso realizado por administradores e usuários será realizado logo após os mesmos terem registrado alguma pergunta na sala, estas _tags_ serão usadas para uma posterior busca por assunto.

####11.1.1. Atores
Membro e Moderador de Sala

####11.2. Fluxo de Eventos

####11.2.1 Fluxo Principal: 
Esse caso de uso será iniciado após o caso de uso Realizar Pergunta.

1. O usuário irá detalhar, logo após a pergunta que deseja fazer, o assunto da pergunta e temas relacionados.

2. O usuário irá registrar sua pergunta no _feed_.

3. Encerra-se o caso de uso.

####11.3. Condições Prévias

####11.3.1. Realizar _Login_
Para que o usuário possa manter pergunta e manter as _tags_, deveŕa estar previamente logado no sistema.

####11.3.2. Manter Pergunta
Para que sejam mantidas as _tags_, o administrador/usuário deverá manter primeiramente uma pergunta.

####11.4. Condições Posteriores

####11.4.1. Redirecionamento ao _feed_ de perguntas
Logo após mantidas a pergunta e a(s) _tag(s)_ o usuário/administrador será redirecionado para o _feed_ de perguntas da sala.

####11.5. Pontos de Extensão 

####11.5.1. Realizar pergunta
Após mantidas as _tags_ o usuário terá a opção de Realizar uma nova pergunta.

###12. UC12 - Manter Resposta


####12.1. Descrição

O caso de uso Manter Resposta visa atender membros de sala que gostariam de responder uma pergunta.

####12.1.1. Atores
Membro

####12.2. Fluxo de Eventos

####12.2.1. Fluxo Principal

Esse caso de uso é opcional ao usuário, sendo que se selecionada essa opção:

1. Cadastrado em uma sala, o usuário irá selecionar o _link_ para fazer uma pergunta.
2. O usuário tem a opção de responder uma pergunta com um campo de texto.
3. Digita a sua resposta e envia.
4. Após enviar a resposta poderá:
  1. Fazer outra pergunta [FA01]
  2. Fazer outra Resposta [FA02]
  3. Retornar ao _feed_ da sala [FA03]
5. Encerra-se o caso de uso.

####12.2.2. Fluxos Alternativos

####12.2.2.1. FA01 – Fazer outra pergunta

1. O usuário seleciona o _link_ para perguntar novamente
2. Selecionado o _link_, o usuário retorna ao campo para perguntar.
3. Encerra-se o caso de uso de uso.

####12.2.2.2. FA02 – Fazer outra resposta

1. O Membro digita novamente no campo de resposta.

1. O Membro enviar a resposta.

####12.2.2.3. FA03 – Retornar ao _feed_

1. O usuário seleciona o _link_ para retornar ao _feed_ da sala.
2. O usuário retorna para o _feed_ contendo as perguntas feitas na sala.
3. Encerra-se o caso de uso.

####12.3. Condições Prévias

####12.3.1. Realizar Login

Para poder perguntar em anônimo o usuário deverá ter feito o _Login_ com a sua conta cadastrada.

####12.3.2. Cadastrar em Sala

Para perguntar em anônimo o usuário deve estar cadastrado em uma sala.

####12.4. Condições Posteriores

####12.4.1. Redirecionamento para a pergunta feita

Encerrado o caso de uso Manter Resposta, a aplicação irá redirecionar o membro para a resposta que ele fez.

###13. UC13 - Denunciar Resposta

####13.1. Descrição
  Esse caso de uso refere-se ao poder que possuem demais usuários de denunciar alguma resposta feita por outro usuário. De maneira que o usuário irá sinalizar na resposta que deseja denunciar.

####13.1.1. Atores
Membro e Moderador de Sala

####13.2. Fluxo de Eventos

####13.2.1. Fluxo Principal

  Esse caso de uso é opcional, sendo que o usuário o inicia ao sinalizar na resposta que deseja denunciar.

  1. O usuário visualiza no _feed_ a resposta que deseja denunciar.
  2. O usuário clica no _link_ para denunciar.
  3. O usuário recebe uma confirmação da denuncia:
    1. Cancelar a denúncia. [FA01]
    2. Confirmar a denúncia. [FA02]
  4. Encerra-se o caso de uso.

####13.2.2. Fluxos Alternativos

####13.2.2.1. FA01 – Cancelar Denúncia

  1. O usuário clica no _link_ para cancelar denúncia.
  2. Retorna ao caminho da resposta.
  3. Encerra-se o caso de uso.

####13.2.2.2. FA02 – Confirmar denúncia.

  1. O usuário clica no _link_ para confirmar denuncia.
  2. A resposta fica sinalizada como uma resposta denunciada.
  3. O moderador da sala recebe uma notificação que houve uma resposta denunciada em sua sala.
  4. Encerra-se caso de uso.

####13.3. Condições Prévias

####13.3.1. Realizar Login

  O usuário deveŕa ter previamente feito _login_ no sistema para poder denunciar alguma resposta.
####13.4. Condições Posteriores

####13.4.1. Redirecionamento para a resposta

  Após confirmada a denuncia a aplicação redireciona o usuário para a resposta a qual ele denunciou.

####13.5. Pontos de Extensão

####13.5.1. Visualizar feed

  Confirmada a denuncia, o usuário terá a opção de visualizar o _feed_ de respostas da sala.

###14. UC14 - Cadastrar em Sala  

####14.1. Descrição
Esse caso de uso tem como funcionalidade o cadastro do membro em uma sala.

####14.1.1. Atores 
Membro

####14.2. Fluxo de Eventos

####14.2.1. Fluxo Principal
O caso de uso se inicia quando o usuário deseja se cadastrar em uma sala.

1. O usuário clica em Cadastrar em Sala.
2. O usuário é redirecionado para sala em que foi cadastrado.
3. O caso de uso se encerra.

####14.3. Condições Prévias

####14.3.1. Estar logado em sua conta
O usuário deve estar logado em sua conta para se cadastrar em uma sala.

####14.4. Condições Posteriores

####14.4.1. Redirecionamento ao feed da sala
O usuário é redirecionado para o feed da sala

####14.5. Pontos de Extensão

####14.5.1. Realizar Pergunta
Após se cadastrar na sala o usuário é capaz de fazer perguntar.
####14.5.2. Fazer Upload de Arquivo
O usuário pode fazer upload de arquivos na sala.
####14.5.3. Realizar Resposta
O usuário pode responder à uma pergunta feita na sala. 


###15. UC15 - Visualizar Autores

####15.1. Descrição
Essa funcionalidade é utilizada para que o moderador de sala possa visualizar os membros que estão cadastrados em sua sala.

####15.1.1. Atores
Moderador de Sala

####15.2. Fluxo de Eventos
####15.2.1. Fluxo Principal
O caso se uso se inicia quando o moderador de sala quer visualizar os membros que estão cadastrados na sala

1. Moderador clica em “Visualizar Membros”
2. Moderador é redirecionado para a página em que mostra os membros que estão cadastrados na sala.

####15.3. Condições Prévias
####15.3.1. Estar logado em sua conta
O moderador de sala que quiser visualizar os membros da sala deve estar logado em sua conta.
####15.3.2. Ser Moderador da Sala
O usuário que quiser visualizar os membros deve ser o moderador de sala da sala em questão.

####15.4. Condições Posteriores
####15.4.1. Visualizar Membros
O moderador da sala é redirecionado para uma página que mostra as informações dos membros de sala

###16. UC16 - Manter Tópico

####16.1. Descrição
Essa funcionalidade é utilizada para que o Moderador de Sala possa organizá-la em determinados assuntos. O Moderador pode, além de criar um novo tópico, editar ou excluir um tópico previamente criado.

####16.1.1. Atores
Moderador de Sala

####16.2. Fluxo de Eventos
####16.2.1. Fluxo Principal
Este caso de uso se inicia quando o Moderador de Sala deseja criar um novo tópico para discução de um determinado assunto.

1. Moderador clica no _link_ para criar um novo tópico"
2. O Moderador é redirecionado para uma página com o formulário de criação de tópico
3. O Moderador preenche os campos adequadamente
4. O Moderador clica no _link_ para confirmar a criação do tópico"
5. O Moderador é redirecionado para a página do novo tópico criado
6. Na página de um tópico, o Moderador de Sala pode:
  1. Editar tópico[FA_01]
  2. Excluir tópico[FA_02]
7. O caso de uso se encerra

####16.2.2. Fluxos Alternativos

####16.2.2.1. FA01 – Editar Tópico

  1. O usuário clica no _link_ para editar o tópico.
  2. O Moderador é redirecionada para o formulário para a edição das informações do tópico.
  3. O Moderador preenche o formulário com as informações desejadas
  4. O Moderador clica no _link_ para confirmar a edição
  5. O caso de uso se encerra

####16.2.2.2. FA02 – Excluir Tópico

  1. O Moderador clica no _link_ para excluir o tópico
  2. O Moderador clica no _link_ para confirmar a exclusão do tópico
  3. O tópico é excluído
  4. O Moderador é redirecionado para a página principal da sala
  5. Encerra-se caso de uso.

####16.3. Condições Prévias

####16.3.1. Realizar Login
O moderador de sala que quiser criar, editar ou excluir um tópico deve estar logado em sua conta.

####16.3.2. Manter sala
Para criar, editar ou excluir um tópico o membro da plataforma deve ter criado a sala em questão, ou seja, deverá ser o Moderador da sala.

