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
|  16/09/2016 | 2.5 | Edição Geral| Matheus Joranhezon |
|  19/09/2016 | 2.6 | Correções no documento | Álax Alves |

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
Permite que o membro cadastrado tenha acesso às informações que estão armazenadas na conta dele, como as perguntas que ele fez e as salas que ele está vinculado. Essa funcionalidade é utilizada por membros e moderador.

####1.1.1. Atores

Membro e Moderador

####1.2. Fluxo de Eventos

####1.2.1. Fluxo Principal
Esse caso de uso tem seu início no momento em que o membro digita nos devidos campos com seu e-mail e senha.

1. Membros na Página inicial abre a página de login.

2. A pagina de login é aberta solicitando e-mail e senha já cadastrados.

3. O membro nos campos de login e senha digita as informações.

4. O sistema valida os campos de e-mail e senha.

5. O membro é redirecionado para o seu perfil.

6. O caso de uso se encerra.


####1.2.2. Fluxo de Exceções

####1.2.2.1. Validação do E-mail
No campo  2.1.3 campo de e-mail é validado, o e-mail tem que possuir “@” e um servidor válido, nesse mesmo passo a validação é feita a nível de banco de dados buscando os dados da conta. Não validado o sistema volta ao tópico 2.1.2.
####1.2.2.2. Validação da Senha
No campo 2.1.3 o campo de senha é validado, com base no banco de dados. Não validado o sistema volta ao tópico 2.1.
####1.3. Condições Prévias

####1.3.1. Estar cadastrado em uma sala
O membro deve estar cadastrado em uma sala para ter acesso ao _feed_ de mensagens e mantê-las.

####1.3.2. Possuir um login
Um membro é obrigado a possuir um e-mail e uma senha para logar no seu perfil. 

####1.4. Condições Posteriores
Ao finalizar o caso de uso, o membro será reconhecido pelo sistema como um usuário da aplicação, tendo assim acesso aos privilégios que a aplicação apresenta. Será criada assim uma sessão no banco de dados do sistema para o membro logado, de maneira que ele só terá acesso as funcionalidades da aplicação se estiver logado.

###2. UC02 - Manter Membro

####2.1. Descrição
Esse caso de uso permite que um membro seja criado, contendo um nome, _email_, apelido e senha. Além de ser criado, o membro poderá também ter suas informações registradas excluídas, visualizadas ou editadas, se desejar.

####2.1.1. Atores
Membro

####2.2. Fluxo de Eventos

####2.2.1. Fluxo Principal
Esse caso de uso tem seu início no momento em que o membro clica na pagina de login.

1. Membro na Página inicial abre a página de login. [FA01]

2. A pagina de login é aberta solicitando e-mail e senha já cadastrado.

3. Na página de login o membro clica no campo de cadastro abrindo a rota especifica.

4. No campo de cadastro o membro cria uma conta com e-mail e senha.

5. O sistema valida os campos de e-mail e senha.

6. O membro é redirecionado para a página de login novamente.

7. O caso de uso se encerra.

####2.2.2. Fluxos Alternativos

####2.2.2.1. FA01 – Página de login
1. O membro na página inicial abre direto a pagina de cadastro.

####2.3. Condições Prévias

####2.3.1. Ter um e-mail

Para poder se cadastrar o membro precisa ter um e-mail válido.

####2.4. Condições Posteriores
Encerrado o caso de uso o membro será criado no sistema, sendo possível editá-lo, excluí-lo e visualiza-lo. Ao editar o membro terá seus dados alterados no sistema, ao excluir o membro o sistema irá deletar todas as informações a respeito daquele membro.

###3. UC03 - Manter Sala


####3.1. Descrição
Esse caso de uso possibilita que um membro crie, edite, visualize ou exclua uma determinada sala. Sendo que ao criar, o membro se tornará o moderador de sala, assim sendo que apenas o moderador de sala poderá editar e/ou excluir a sala.

####3.1.1. Atores
Membro e Moderador.

####3.2. Fluxo de Eventos
####3.2.1. Fluxo Principal

Esse caso de uso tem seu início no momento em que o membro cria uma sala.

1. O Membro clica em criar sala na sua página de perfil.

2. Após clicar em 'Criar sala' o membro é redirecionado para pagina de criação.

3. Na página de criação o membro escolhe o nome da sala e clica em criar.

4. Após clicar em criar o membro confirma a criação.

5. O sistema valida o nome.

6. Qualquer outro membro pode participar da sala.[FA01]

7. O moderador, que criou a sala pode banir qualquer pessoa da sala.[FA02]

8. O moderador pode excluir a sala.[FA03]

9. O moderador pode criar tópicos para a sala.

9. O caso de uso se encerra.

####3.2.2. Fluxos Alternativos

####3.2.2.1. FA01 – Página de login

1. O membro pesquisa pelo nome da sala.

2. Após encontrar o membro clica na sala.

3. O membro será redirecionado para a página da sala.

4. O membro clica em participar da sala.

5. O membro confirma a participação.

####3.2.2.2. FA02 – Página de login
1. O moderador seleciona a pessoa.

2. O moderador seleciona banir pessoa da sala.

3. O moderador confirma o banimento.

####3.2.2.3. FA03 – Página de login

1.  O moderador clica em excluir sala.

2.  O moderador confirma a exclusão.

####3.3. Condições Prévias

####3.3.1. Possuir Cadastro

O membro tem que estar cadastrado para criar sala.

####3.4. Condições Posteriores
No sistema, o membro terá permissão de um moderador apenas na sala criada por ele. De modo que a aplicação permitirá apenas que o moderador exclua ou edite a sala criada. Ao editar a sala o moderador irá alterar os atributos de sala, ao excluir a sala, esta será removida do sistema.

###4. UC04 - Manter Pergunta


####4.1. Descrição
Este caso de uso é executado por um membro que esteja cadastrado em alguma sala, após ter selecionado um tópico da sala. Nele se poderá criar, visualizar, atualizar ou excluir uma pergunta.

####4.1.1. Atores
Membro

####4.2. Fluxo de Eventos

####4.2.1. Fluxo Principal
Este caso de uso se inicia assim que um membro entra em uma sala. Nela é possível escrever uma nova pergunta, editar e/ou deletar uma pergunta previamente realizada pelo membro, além de visualizar todas as suas perguntas no _feed_.

1. O membro entra em uma sala.

2. O membro entra em um tópico.

3. O _feed_ onde o membro pode visualizar as perguntas feitas por ele ou por outros membros é renderizado.

4. O membro clica na barra de edição de texto para escrever uma pergunta.

5. O membro escreve a nova pergunta.

6. O membro clica no botão 'Enviar Pergunta'.

7. A pergunta é enviada ao _feed_.

8. Ao clicar na pergunta enviada ao _feed_ as seguintes opções aparecem para o membro:

	1. Editar Pergunta [FA01]

	2. Deletar Pergunta [FA02]

9. Caso o membro deixe a sala o caso de uso é encerrado.

10. Caso o membro continue na sala o caso de uso é reiniciado.

####4.2.2. Fluxos Alternativos

####4.2.2.1. FA01 – Editar Pergunta

1. O membro clica na opção 'Editar Pergunta'.

2. A pergunta aparece na barra de edição de texto, editável.

3. O membro altera a pergunta como desejar.

4. O membro clica no botão 'Enviar Pergunta'.

5. A nova pergunta é enviada ao _feed_.

6. O sistema prossegue para o Passo 8 do Fluxo Principal.

####4.2.2.2. FA02 – Deletar Pergunta

1. O membro clica na opção 'Excluir Pergunta'.

2. O membro confirma a exclusão da pergunta.

3. A pergunta é excluída do _feed_.

4. O sistema prossegue para o passo 8 do Fluxo Principal.

####4.3. Condições Prévias

####4.3.1. Estar cadastrado em uma sala
O membro deve estar cadastrado em uma sala para ter acesso ao _feed_ de mensagens e mantê-las.

####4.4. Condições Posteriores
Ao final do caso de uso, o membro terá uma pergunta salva no sistema, sendo possível visualizá-la, editá-la ou excluí-la. Ao editar, a pergunta será modificada no banco de dados da aplicação, ao excluir, a pergunta será removida do banco.

###5. UC05 - Manter Arquivo

####5.1. Descrição
Esse caso de uso torna possível anexar um arquivo a outros casos de uso da aplicação, como 'Manter Pergunta' e 'Manter Resposta', de modo que posteriormente será possível visualizar, editar ou excluir o arquivo.

####5.1.1. Atores
Membro

####5.2. Fluxo de Eventos

####5.2.1. Fluxo Principal
Este caso de uso se inicia quando o membro deseja anexar um arquivo a uma pergunta e enviá-la para o _feed_.

1. O membro clica no botão 'Anexar Arquivo'.

2. Surge uma janela para escolha de arquivo.

3. O membro seleciona o arquivo desejado.

4. O arquivo selecionado é carregado.

5. Ao fim do upload o membro clica no botão 'Enviar'.

6. O arquivo é anexado à mensagem e postado no _feed_.

7. Ao clicar ao arquivo postado no feed o membro pode:

	1. Visualizar arquivo [FA01].

	2. Alterar arquivo [FA02].

	3. Excluir arquivo [FA03].

8. O caso de uso se encerra.

####5.2.2. Fluxos Alternativos

####5.2.2.1. FA01 – Visualizar arquivo

1. Ao clicar na opção 'Visualizar Arquivo', o arquivo é carregado.

2. O arquivo é aberto para a visualização do membro.

3. Ao fechar o arquivo o membro é redirecionado ao _feed_.

4. O caso de uso se encerra.

####5.2.2.2. FA02 – Alterar arquivo

1. Surge uma janela de seleção de arquivo.

2. O membro escolhe o arquivo que irá substituir o antigo.

3. O arquivo selecionado é carregado.

4. Ao fim do upload o arquivo substitui o que anteriormente estava anexado à pergunta.

5. O membro é redirecionado ao feed.

6. O caso de uso se encerra.

####5.2.2.3. FA03 – Excluir arquivo

1. Uma mensagem surge questionando se o membro realmente deseja excluir o arquivo.

2. Caso o membro confirme, o arquivo é excluído da mensagem.

3. O membro é redirecionado ao _feed_.

4. O caso de uso se encerra.

####5.3. Condições Prévias

####5.3.1. Estar cadastrado em uma sala:
O usuário deve estar cadastrado em uma sala para fazer uma pergunta e anexar um arquivo a ela.

####5.4. Condições Posteriores
Após o caso de uso ficará salvo no sistema um arquivo associado a pergunta ou a resposta, dependendo de onde foi feito o anexo do arquivo. Sendo que ao ser excluído será removido do sistema, e ao ser editado será alterado no banco de dados do sistema os atributos de pergunta.

###6. UC06 - Realizar Busca

####6.1. Descrição
Este caso de uso tem como objetivo a busca por salas cujos tópicos interessem o membro, ou por perguntas que contenham um assunto ou uma _tag_ que também seja de seu interesse. Essa busca é realizada por meio de palavras chave.

####6.1.1. Atores
Membro

####6.2. Fluxo de Eventos

####6.2.1. Fluxo Principal 

Este caso de uso se inicia quando um membro deseja buscar uma sala/pergunta por meio de palavras-chave.

1. Na página principal da aplicação ou dentro de uma sala existe um campo para pesquisa. O membro clica neste campo.

2. O membro escreve as palavras-chave no campo para pesquisa.

3. O membro clica no botão "buscar".

4. O sistema pesquisa pelas palavras-chave [FE01].

5. Uma lista com as salas/perguntas que contém as palavras-chave são mostradas ao membros.

6. O caso de uso se encerra.

####6.2.2. Fluxo de Exceção

####6.2.2.1. FE01 – Palavras-chave não encontradas

O sistema verifica se as palavras-chave não constam na base de dados. O sistema retorna ao passo 2 do Fluxo Principal.

####6.3. Condições Prévias

####6.3.1. Realizar Login
Para pesquisar uma sala o usuário deve efetuar login no sistema.

####6.3.2. Estar cadastrado em uma sala
Para pesquisar uma pergunta o membro deve estar cadastrado em uma sala.

####6.4. Condições Posteriores
Não há condição posterior para esse caso de uso.

###7. UC07 - Perguntar em Anonimato

####7.1. Descrição
Esse caso de uso torna possível que o membro cadastrado em uma sala possa fazer uma pergunta em anônimo, de maneira que não seja possível que os demais membros da sala identifiquem o autor da pergunta, apenas o membro moderador.
 
####7.1.1. Atores
Membro

####7.2. Fluxo de Eventos

####7.2.1. Fluxo Principal
Esse caso de uso é opcional ao membro, sendo que se selecionada essa opção:

1. Cadastrado em uma sala, o membro irá clicar na opção para fazer uma pergunta.

2. O membro formula a sua pergunta.

3. Seleciona o campo indicado para perguntar em anônimo.

4. O membro clica na opção para enviar sua pergunta.

5. Após enviar a pergunta em anônimo o membro poderá:

	1. Fazer outra pergunta [FA01]

	2. Retornar ao _feed_ da sala [FA02]

6. Encerra-se o caso de uso.

####7.2.2. Fluxos Alternativos

####7.2.2.1. FA01 – Fazer outra pergunta
1. O membro seleciona o _link_ para perguntar novamente.

2. Selecionado o _link_, o membro retorna ao campo para perguntar.

3. Encerra-se o caso de uso de uso.

####7.2.2.2. FA02 – Retornar ao _feed_ 
1. O membro seleciona o _link_ para retornar ao _feed_ da sala.

2. O membro retorna para o _feed_ contendo as perguntas feitas na sala.

3. Encerra-se o caso de uso.

####7.3. Condições Prévias

####7.3.1. Realizar _Login_
Para poder perguntar em anônimo o membro deverá ter feito o _Login_ com a sua conta cadastrada.

####7.3.2. Cadastrar em Sala
Para perguntar em anônimo o membro deve estar cadastrado em uma sala.

####7.4. Condições Posteriores
O sistema não pertimirá que os demais membros vejam quem foi o autor da pergunta em anônimo, sendo a pergunta anônima salva com uma ressalva. Se a pergunta anônima for excluída, esta será removida do banco, se editada será modificada no banco de dados do sistema.

###8. UC08 - Banir Membro

####8.1. Descrição
Esse caso de uso será realizado apenas pelo Moderador de maneira que consiste em que algum membro poderá ser banido, ou expulso, da sala em questão, isso implicará que o membro banido fica impossibilitado de regressar a sala da qual ele foi banido.

####8.1.1. Atores
Moderador

####8.2. Fluxo de Eventos

####8.2.1. Fluxo Principal
Esse caso de uso é opcional, sendo é iniciado após o moderador selecionar a opção de banir usuário da sala.

1. No _feed_ de perguntas da sala, o moderador visualiza o membro que deseja banir.

2. O moderador clica na opção de banir membro.

3. O membro selecionado é removido da sala.

4. Encerra-se o caso de uso.

####8.3. Condições Prévias

####8.3.1. Realizar _Login_
Para poder banir um membro, o moderador deverá estar previamente cadastrado e logado no sistema.

####8.3.2. Manter Sala
Para banir algum membro da sala, o moderador deverá ter criado a sala em questão.

####8.4. Condições Posteriores
Após o caso de uso o membro banido fica impossibilitado pelo sistema de entrar novamente na sala da qual ele foi banido.

###9. UC09 - Denunciar Pergunta

####9.1. Descrição
Esse caso de uso refere-se ao poder que possuem demais membros de denunciar alguma pergunta feita por outro membro. De maneira que o membro irá sinalizar na pergunta que deseja denunciar.

####9.1.1. Atores
Membro e Moderador

####9.2. Fluxo de Eventos

####9.2.1. Fluxo Principal
Esse caso de uso é opcional, sendo que o membro o inicia ao sinalizar na pergunta que deseja denunciar.

1. O membro visualiza no _feed_ a pergunta que deseja denunciar.

2. O membro clica no _link_ para denunciar.

3. O membro recebe uma confirmação da denúncia:

	1. Cancelar a denúncia. [FA01] 

	2. Confirmar a denúncia. [FA02] 

4. Encerra-se o caso de uso.

####9.2.2. Fluxos Alternativos

####9.2.2.1. FA01 – Cancelar Denúncia
1. O membro clica no _link_ para cancelar denúncia.

2. Retorna ao caminho da pergunta.

3. Encerra-se o caso de uso.

####9.2.2.2. FA02 – Confirmar denúncia
1. O membro clica no _link_ para confirmar denúncia.

2. A pergunta fica sinalizada como uma pergunta denunciada.

3. O moderador da sala recebe uma notificação que houve uma pergunta denunciada em sua sala.

4. Encerra-se caso de uso.

####9.3. Condições Prévias

####9.3.1. Realizar _Login_
O membro deveŕa ter previamente feito _login_ no sistema para poder denunciar alguma pergunta.

####9.4. Condições Posteriores
Após realizado o caso de uso, a pergunta denunciada irá ser salva com uma ressalva pelo sistema, até que se acumule certo número de denuncias, de maneira que o Moderador deverá tomar providencias após atingir o número limite estabelecido.

####9.5. Pontos de Extensão

####9.5.1. Visualizar _feed_
Confirmada a denúncia, o membro terá a opção de visualizar o _feed_ de perguntas da sala.

###10. UC10 - Favoritar Pergunta

####10.1. Descrição
Esse caso de uso refere-se a opção quando o membro sinaliza as perguntas que mais lhe interessam.

####10.1.1. Atores
Membro

####10.2. Fluxo de Eventos

####10.2.1. Fluxo Principal 
Esse caso é opcional e se iniciará quando o membro desejar favoritar uma pergunta.

1. No _feed_ de perguntas, o membro irá visualizar a pergunta que for de seu interesse.

2. O membro sinaliza a pergunta que deseja favoritar através de um _link_.

3. A pergunta favoritada é salva em um formulário a parte.

4. Encerra-se o caso de uso.

####10.3. Condições Prévias

####10.3.1. Realizar _Login_
Para favoritar uma pergunta o membro deverá estar devidamente logado no sistema.

####10.4. Condições Posteriores
Não há condição posterior para esse caso de uso.

####10.4.1. Visualizar _feed_ 
Após o membro ter favoritado uma pergunta, este será redirecionado para o _feed_ de perguntas daquela sala.

###11. UC11 - Manter _Tags_


####11.1. Descrição
Esse caso refere-se a criação de _tags_ que irão auxiliar na classificação de perguntas em assuntos. Torna possível a criação, edição e exclusão de uma _tag_.

####11.1.1. Atores
Membro e Moderador de Sala

####11.2. Fluxo de Eventos

####11.2.1 Fluxo Principal: 
Esse caso de uso será iniciado após o caso de uso Realizar Pergunta.

1. O membro irá detalhar, logo após a pergunta que deseja fazer, o assunto da pergunta e temas relacionados.

2. O membro irá registrar sua pergunta no _feed_.

3. Encerra-se o caso de uso.

####11.3. Condições Prévias

####11.3.1. Realizar _Login_
Para que o membro possa manter pergunta e manter as _tags_, deveŕa estar previamente logado no sistema.

####11.3.2. Manter Pergunta
Para que sejam mantidas as _tags_, o moderador/membro deverá manter primeiramente uma pergunta.

####11.4. Condições Posteriores
Após o caso de uso estarão salvas no sistema as _tags_ criadas, bem como será possível excluí-las, editá-las e visualizá-las. Ao editar, a _tag_ terá suas informações alteradas no sistema, ao excluir a _tag_ esta será removida do banco de dados do sistema.

####11.5. Pontos de Extensão 

####11.5.1. Realizar pergunta
Após mantidas as _tags_ o membro terá a opção de Realizar uma nova pergunta.

###12. UC12 - Manter Resposta


####12.1. Descrição
Esse caso de uso torna possível a criação, visualização, edição e exclusão de respostas. Sendo essas respostas relacionadas a uma pergunta.

####12.1.1. Atores
Membro

####12.2. Fluxo de Eventos

####12.2.1. Fluxo Principal

Esse caso de uso é opcional ao membro, sendo que se selecionada essa opção:

1. Cadastrado em uma sala, o membro irá selecionar o _link_ para fazer uma pergunta.
2. O membro tem a opção de responder uma pergunta com um campo de texto.
3. Digita a sua resposta e envia.
4. Após enviar a resposta poderá:
  1. Fazer outra pergunta [FA01]
  2. Fazer outra Resposta [FA02]
  3. Retornar ao _feed_ da sala [FA03]
5. Encerra-se o caso de uso.

####12.2.2. Fluxos Alternativos

####12.2.2.1. FA01 – Fazer outra pergunta

1. O membro seleciona o _link_ para perguntar novamente.
2. Selecionado o _link_, o membro retorna ao campo para perguntar.
3. Encerra-se o caso de uso de uso.

####12.2.2.2. FA02 – Responder novamente

1. O membro digita novamente no campo de resposta.

1. O membro envia a resposta.

####12.2.2.3. FA03 – Retornar ao _feed_

1. O membro seleciona o _link_ para retornar ao _feed_ da sala.
2. O membro retorna para o _feed_ contendo as perguntas feitas na sala.
3. Encerra-se o caso de uso.

####12.3. Condições Prévias

####12.3.1. Realizar Login

Para poder responder o membro deverá ter feito o _Login_ com a sua conta cadastrada.

####12.3.2. Cadastrar em Sala

Para responder o membro deve estar cadastrado em uma sala.

####12.4. Condições Posteriores
Realizado o caso de uso o sistema irá salvar a resposta, sendo posteriormente possível o membro editar, visualizar e excluir a resposta. Ao editar a resposta, o membro irá alterar os dados da resposta no sistema e ao excluir, a resposta ele será removida do sistema.

###13. UC13 - Denunciar Resposta

####13.1. Descrição
  Esse caso de uso refere-se ao poder que possuem demais membros de denunciar alguma resposta feita por outro membro. De maneira que o membro irá sinalizar na resposta que deseja denunciar.

####13.1.1. Atores
Membro e Moderador

####13.2. Fluxo de Eventos

####13.2.1. Fluxo Principal

  Esse caso de uso é opcional, sendo que o membro o inicia ao sinalizar na resposta que deseja denunciar.

  1. O membro visualiza no _feed_ a resposta que deseja denunciar.
  2. O membro clica no _link_ para denunciar.
  3. O membro recebe uma confirmação da denuncia:
    1. Cancelar a denúncia. [FA01]
    2. Confirmar a denúncia. [FA02]
  4. Encerra-se o caso de uso.

####13.2.2. Fluxos Alternativos

####13.2.2.1. FA01 – Cancelar Denúncia

  1. O membro clica no _link_ para cancelar denúncia.
  2. Retorna ao caminho da resposta.
  3. Encerra-se o caso de uso.

####13.2.2.2. FA02 – Confirmar denúncia.

  1. O membro clica no _link_ para confirmar denúncia.
  2. A resposta fica sinalizada como uma resposta denunciada.
  3. O moderador da sala recebe uma notificação que houve uma resposta denunciada em sua sala.
  4. Encerra-se caso de uso.

####13.3. Condições Prévias

####13.3.1. Realizar Login
O membro deverá ter previamente feito _login_ no sistema para poder denunciar alguma resposta.

####13.4. Condições Posteriores

####13.5. Pontos de Extensão

####13.5.1. Visualizar _feed_
Confirmada a denúncia, o usuário terá a opção de visualizar o _feed_ de respostas da sala.

####13.6. Condições Posteriores
Após realizado o caso de uso, a pergunta denunciada irá ser salva com uma ressalva pelo sistema, até que se acumule certo número de denuncias, de maneira que o Moderador deverá tomar providencias após atingir o número limite estabelecido.

###14. UC14 - Cadastrar em Sala  

####14.1. Descrição
Esse caso de uso tem como funcionalidade o cadastro do membro em uma sala, de maneira que cadastrado em uma sala o membro passa a ter acesso as funcionalidades propostas.

####14.1.1. Atores 
Membro

####14.2. Fluxo de Eventos

####14.2.1. Fluxo Principal
O caso de uso se inicia quando o membro deseja se cadastrar em uma sala.

1. O membro clica em Cadastrar em Sala.
2. O membro é redirecionado para sala em que foi cadastrado.
3. O caso de uso se encerra.

####14.3. Condições Prévias

####14.3.1. Estar logado em sua conta
O membro deve estar logado em sua conta para se cadastrar em uma sala.

####14.4. Condições Posteriores
Após o caso de uso o sistema irá associar todos os membros presentes em uma sala, bem como acessar as salas que possui um único membro.

####14.5. Pontos de Extensão

####14.5.1. Realizar Pergunta
Após se cadastrar na sala o membro é capaz de realizar pergunta.

####14.5.2. Fazer Upload de Arquivo
O membro pode fazer upload de arquivos na sala.

####14.5.3. Realizar Resposta
O membro pode responder à uma pergunta feita na sala. 

###15. UC15 - Visualizar Autores

####15.1. Descrição
Essa funcionalidade é utilizada para que o moderador possa visualizar os membros que estão cadastrados em sua sala.

####15.1.1. Atores
Moderador 

####15.2. Fluxo de Eventos
####15.2.1. Fluxo Principal
O caso se uso se inicia quando o moderador de sala quer visualizar os membros que estão cadastrados na sala.

1. Moderador clica em “Visualizar Membros”
2. Moderador é redirecionado para a página em que mostra os membros que estão cadastrados na sala.

####15.3. Condições Prévias
####15.3.1. Estar logado em sua conta
O moderador de sala que quiser visualizar os membros da sala deve estar logado em sua conta.

####15.3.2. Ser Moderador da Sala
O usuário que quiser visualizar os membros deve ser o moderador de sala da sala em questão.

####15.4. Condições Posteriores
Não há condições posteriores para o sistema nesse caso de uso.

###16. UC16 - Manter Tópico

####16.1. Descrição
Essa funcionalidade é utilizada para que o Moderador possa organizá-la em determinados assuntos. O Moderador pode, além de criar um novo tópico, editar ou excluir um tópico previamente criado.

####16.1.1. Atores
Moderador

####16.2. Fluxo de Eventos
####16.2.1. Fluxo Principal
Este caso de uso se inicia quando o Moderador de Sala deseja criar um novo tópico para discussão de um determinado assunto.

1. Moderador clica no _link_ para criar um novo tópico".
2. O Moderador é redirecionado para uma página com o formulário de criação de tópico.
3. O Moderador preenche os campos adequadamente.
4. O Moderador clica no _link_ para confirmar a criação do tópico".
5. O Moderador é redirecionado para a página do novo tópico criado.
6. Na página de um tópico, o Moderador de Sala pode:
  1. Editar tópico[FA_01]
  2. Excluir tópico[FA_02]
7. O caso de uso se encerra.

####16.2.2. Fluxos Alternativos

####16.2.2.1. FA01 – Editar Tópico

  1. O membro clica no _link_ para editar o tópico.
  2. O Moderador é redirecionado para o formulário para a edição das informações do tópico.
  3. O Moderador preenche o formulário com as informações desejadas.
  4. O Moderador clica no _link_ para confirmar a edição.
  5. O caso de uso se encerra.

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

####16.4. Condições Posteriores
Ao criar um tópico, o moderador irá instanciar no sistema um tópico, sendo agora possível editá-lo, excluí-lo e visualizá-lo. Ao editar o tópico, o moderador irá alterar os dados do tópico no sistema e ao excluir o tópico, este será removido do banco de dados do sistema.