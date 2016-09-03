# Especificação dos Casos de Teste

##Histórico de Revisão

| Data | Versão | Descrição | Autor |
| ---- | :----: | --------- | :---: |
| 30/08/2016 | 0.1 | Adicionando Caso de Uso 01 - Realizar _Login_| Matheus Joranhezon | 
| 30/08/2016 | 0.2 | Adicionando Caso de Uso 03 - Manter Sala| Matheus Joranhezon |
| 30/08/2016 | 0.3 | Adicionando Caso de Uso 04 - Cadastrar em Sala| Matheus Joranhezon |
| 30/08/2016 | 0.4 | Adicionando Caso de Uso 02 - Manter Usuário| Matheus Joranhezon |
| 30/08/2016 | 0.5 | Adicionando Caso de Uso 05 - Manter Pergunta| Matheus Richard |
| 30/08/2016 | 0.6 | Editando Caso de Uso 05 - Manter Pergunta| Matheus Richard |
| 31/08/2016 | 0.7 | Edições Gerais em Todo o Documento| Matheus Richard |
| 31/08/2016 | 0.8 | Adicionando Caso de Uso 06 - Manter Arquivo| Matheus Joranhezon |
| 31/08/2016 | 0.9 | Adicionando Caso de Uso 07 - Buscar| Matheus Joranhezon |
| 31/08/2016 | 1.0 | Adicionando Caso de Uso 08 - Pergunta em anônimo| Matheus Joranhezon |
| 31/08/2016 | 1.1 | Adicionando Caso de Uso 10 - Denunciar Pergunta| Matheus Joranhezon |
| 31/08/2016 | 1.2 | Adicionando Caso de Uso 11 - Favoritar Pergunta| Matheus Richard |
| 01/09/2016 | 1.3 | Adicionando Caso de Uso 12 - Manter _Tag_| Matheus Richard |
| 02/09/2016 | 1.4 | Corrigindo o Documento Como um Todo| Matheus Richard |
###Caso de Uso 01 - Realizar _Login_
####TC01 - Usuário Válido
- Descrição: O sistema verifica que os dados de _login_ inseridos existem no banco de dados.
- Pré-condições: O usuário deve estar cadastrado previamente. Além disso, as informações fornecidas pelo usuário devem ser válidas.
- Pós-Condições: O usuário terá acesso às funcionalidades da plataforma, como por exemplo a possibilidade de criar uma sala, fazer uma pergunta, etc.
- Dados Necessários: Nome, E-mail, Senha.

####TC02 - Usuário Inválido
- Descrição: O sistema checa no banco de dados se o usuário está cadastrado ou se ele tem alguma informação inválida.
- Pré-condições: O usuário não está cadastrado no sistema, ou preencheu incorretamente os campos de _login_.
- Pós-condições: O usuário receberá um aviso de que não está cadastrado no sistema, ou que preencheu os campos de forma incorreta.
- Dados Necessários: Nome, E-mail, Senha.

###Caso de Uso 02 - Manter Usuário

####TC03 - Usuário cadastrado com sucessso
- Descrição: O sistema testa a veracidade das informações fornecidas pelo usuário, cadastrando-o no sistema.
- Pré-condições: O usuário inseriu informações válidas (senha e _e-mail_).
- Pós-condições: O usuário poderá entrar em sua conta e usufruir das funcionalidades da plataforma.
- Dados Necessários: Nome, E-mail, Senha.

####TC04 - Erro no cadastro
- Descrição : O sistema aponta uma inconsistência nas informações fornecidas pelo usuário, após uma validação prévia.
- Pré-condições: Utilizar informações cadastradas no sistema, ou utilizar informações inválidas.
- Pós-condições: O usuário receberá uma mensagem de erro, informando-o de que seu cadastro não foi realizado com sucesso.
- Dados Necessários: Nome, E-mail, Senha. 

####TC05 - Erro na Edição de Cadastro
- Descrição: O usuário informa dados inconsistentes ao editar seu cadastro.
- Pré-condições: O usuário deve estar logado e deve inserir informações inconsistentes.
- Pós-condições: O usuário receberá uma mensagem informando-o do erro ocorrido.
- Dados Necessários: Nome, E-mail, Senha.

###Caso de Uso 03 - Manter Sala

####TC06 - Sala Válida
- Descrição: O sistema verifica que usuário preencheu corretamente todos os campos.
- Pré-condições: O usuário deve estar logado em sua conta previamente.
- Pós-condições: O usuário poderá fazer perguntas, fazer _upload_ de arquivos, curtir perguntas, etc. Além disso, é possível que outros usuários se cadastrem na sala criada.
- Dados Necessários: Matéria, Tópico.

####TC07 - Sala Inválida
- Descrição: O usuário preencheu as informações da sala de maneira incorreta, ou o usuário não está logado.
- Pré-condições: O usuário não está logado no sistema ou as informações da sala estão equivocadas.
- Pos-condições: O sistema informará ao usuário que as informações preenchidas estão inválidas, ou que o usuário não está logado.
- Dados Necessários: Matéria, Tópico.

####TC08 - Edição de Sala Inválida
- Descrição: Ao mudar as informações de uma sala, o usuário preencheu as informações de maneira incorreta.
- Pré-condições: O usuário está logado no sistema e inseriu informações inválidas na edição.
- Pós-condições: O usuário receberá uma mensagem informando-o do erro.
- Dados Necessários: Matéria, Tópico.

###Caso de Uso 04 - Cadastrar em Sala

####TC09 - Cadastrado com sucesso
- Descrição: O usuário pode se cadastrar em quaisquer salas criadas na plataforma, independente se o assunto se relaciona com a área que ele estuda.
- Pré-condições: O usuário deve estar logado em sua conta previamente. A sala deve ter sido criada antecipadamente por outro usuário.
- Pós-condições: O usuário poderá fazer perguntas, fazer _upload_ arquivos, curtir perguntas, etc.
- Dados Necessários: N/A.

####TC10 - Falha no Cadastro
- Descrição: O usuário não conseguiu se cadastrar em uma sala. Isso acontece quando o usuário não está logado em sua conta.
- Pré-condição: O usuário não está logado em sua conta.
- Pós-condição: O usuário receberá uma mensagem de erro, informando-o que ele não está logado.
- Dados Necessários: N/A.

###Caso de Uso 05 - Manter Pergunta

####TC11 - Pergunta criada com sucesso
- Descrição: O sistema verifica se o usuário preencheu corretamente todos os campos.
- Pré-condição: O usuário deve estar cadastrado, logado e precisa fazer parte de uma sala.
- Pós-condição: O usuário poderá receber respostas e curtidas em sua pergunta. 
- Dados Necessários:  Conteúdo da pergunta, _Tag_(s).

####TC12 - Falha na Criação de Pergunta
- Descrição: O usuário não preencheu corretamente todos os campos ou não está cadastrado na sala. 
- Pré-condição: O usuário está logado e inseriu informações inválidas.
- Pós-condição: O usuário receberá uma mensagem de erro, informando-o de que não preencheu corretamente os campos.
- Dados Necessários: N/A.

####TC13 - Edição Feita com Sucesso
- Descrição: O usuário preencheu corretamente os campos desejados e o sistema atualizou a pergunta. 
- Pré-condição: O usuário está logado, fez uma pergunta previamente e inseriu informações válidas.
- Pós-condição: O usuário receberá uma mensagem confirmando o sucesso da edição realizada.
- Dados Necessários: Conteúdo da pergunta.

####TC14 - Falha na Edição
- Descrição: O usuário não preencheu corretamente os campos e o sistema não pôde atualizar a pergunta. 
- Pré-condição: O usuário está logado, fez uma pergunta previamente e não inseriu informações válidas.
- Pós-condição: O usuário receberá uma mensagem de erro, informando-o da falha na edição realizada.
- Dados Necessários: N/A.

####TC15 - Exclusão Feita com Sucesso
- Descrição: O sistema verificará a escolha do usuário e apagará a pergunta selecionada do banco de dados. 
- Pré-condição: O usuário está logado e fez uma pergunta previamente.
- Pós-condição: O usuário receberá uma mensagem confirmando o sucesso da exclusão realizada.
- Dados Necessários: N/A.

####TC16 - Falha na Exclusão
- Descrição: O sistema avaliou a requisição do usuário e não pôde excluir a pergunta. 
- Pré-condição: O usuário não está logado ou não está mantendo a pergunta que desejou excluir.
- Pós-condição: O usuário receberá uma mensagem de erro, informando-o da falha na exclusão.
- Dados Necessários: N/A.

###Caso de Uso 06 - Manter Arquivo

####TC17 - Anexo de arquivo feito com sucesso
- Descrição: O sistema anexou o arquivo à mensagem com sucesso.
- Pré-condição: O usuário deve estar logado e cadastrado em uma sala.
- Pós-condição: O usuário poderá enviar a mensagem com o arquivo anexado.
- Dados Necessários: N/A

####TC18 - Exclusão de arquivo feito com sucesso
- Descrição: O sistema apaga o arquivo anexado à mensagem.
- Pré-condição: O usuário deve estar logado, cadastrado em uma sala, além de ser o proprietário da mensagem a qual o arquivo está anexado.
- Pós-condição: O usuário é redirecionado ao feed.
- Dados Necessários: N/A

####TC19 - Alteração de arquivo
- Descrição: O sistema substitui o arquivo anexado anteriormente pelo novo arquivo que o usuário forneceu.
- Pré-condição: O usuário deve estar logado, cadastrado em uma sala, além de ser o proprietário da mensagem a qual o arquivo está anexado.
- Pós-condição: O usuário é redirecionado ao feed.
- Dados Necessários: N/A

####TC20 - Falha no anexo de um arquivo
- Descrição: O sistema não foi capaz de anexar o arquivo à mensagem, devido à uma falha ocorrida no upload.
- Pré-condição: O usuário deve estar logado e cadastrado em uma sala.
- Pós-condição: Uma mensagem de erro é demonstrada para o usuário, de maneira à informa-lo sobre o erro.
- Dados Necessários: N/A

####TC21 - Falha na edição de um arquivo.
- Descrição: O sistema não foi capaz de anexar o novo arquivo à mensagem, devido à uma falha ocorrida no upload.
- Pré-condição: O usuário deve estar logado e cadastrado em uma sala.
- Pós-condição: Uma mensagem de erro é demonstrada para o usuário, de maneira à informa-lo sobre o erro.
- Dados Necessários: N/A

###Caso de Uso 07 - Buscar

####TC22 - Busca realizada com sucesso
- Descrição: O sistema foi capaz de encontrar salas relacionadas ao assunto que o usuário procurou.
- Pré-condição: O usuário deve estar logado. Além disso, uma sala relacionada ao tópico pesquisado deve ter sido criada previamente.
- Pós-condição: O usuário é redirecionado até uma página com as salas relacionadas ao tópico.
- Dados Necessários: PalavraChave.

####TC23 - Falha na busca
- Descrição: Não foi possível encontrar páginas relacionadas à palavra chave que o usuário forneceu.
- Pré-condição: O usuário deve estar logado. Além disso, não devem existir salas relacionadas ao tópico pesquisado.
- Pós-condição: O usuário é redirecionado até uma página que o informa da falta de salas sobre o assunto pesquisado.
- Dados Necessários: PalavraChave.

###Caso de Uso 08 - Perguntar em Anônimo

####TC24 - Pergunta em anônimo feita com sucesso.
- Descrição: O usuário fez uma pergunta em anônimo com sucesso.
- Pré-condição: O usuário deve estar logado e dentro de uma sala.
- Pós-condição: A mensagem será postada no feed de maneira anônima.
- Dados Necessários:  Conteúdo da pergunta, _Tag_(s).

####TC25 - Falha na pergunta em anônimo
- Descrição: O usuário não foi capaz de fazer a pergunta em anônimo pois preencheu os campos obrigatórios de maneira insatisfatória. Além disso, o usuário pode não estar cadastrado na sala ou não logado.
- Pré condição: O usuário não está logado, não preencheu os campos obrigatórios de maneira satisfatória ou não está cadastrado na sala.
- Pós-condição: O usuário receberá uma mensagem de erro informando-o sobre o problema.
- Dados Necessários:  Conteúdo da pergunta, _Tag_(s).

###Caso de Uso 10 - Denunciar Pergunta

####TC26 - Denúncia feita com sucesso
- Descrição: A denúncia da pergunta foi feita com sucesso.
- Pré-condição: O usuário deve estar logado, além de participar da sala cuja pergunta foi feita.
- Pós-condição: O usuário será redirecionado ao _feed_, além de receber uma mensagem informando-o de que a denúncia foi feita com sucesso.
- Dados Necessários: Conteúdo da denúncia.

####TC27 - Falha na denúncia
- Descrição: Houve um erro ao se fazer a denúncia da pergunta, isso pode ser ocasionado por três motivos, sendo eles: o usuário não estava logado, o usuário não preencheu corretamente os campos obrigatórios, ou o usuário não faz parte da sala em que a pergunta está inserida.
- Pré-condição: O usuário não estava logado, o usuário não preencheu corretamente os campos obrigatórios, ou o usuário não faz parte da sala em que a pergunta está inserida.
- Pós-condição: O usuário receberá uma mensagem informando-o do erro ocorrido ao se processar a denúncia.
- Dados Necessários: Conteúdo da denúncia.

###Caso de Uso 11 - Favoritar Pergunta

####TC28 - Pergunta Favoritada com Sucesso
- Descrição: A pergunta foi favoritada com sucesso.
- Pré-condição: O usuário deve estar logado e cadastrado na sala em que a pergunta foi feita.
- Pós-condição: O usuário receberá uma mensagem informando-o que a pergunta foi favoritada com sucesso. 
- Dados Necessários: N/A.

####TC29 - Falha Favoritação de Pergunta 
- Descrição: A pergunta não pôde ser favoritada.
- Pré-condição: O usuário não está logado ou cadastrado na sala em que a pergunta foi feita.
- Pós-condição: O usuário receberá uma mensagem informando-o que a pergunta não pôde ser favoritada. 
- Dados Necessários: N/A.

###Caso de Uso 12 - Manter _Tag_

####TC30 - _Tag_ Adicionada com Sucesso
- Descrição: A _tag_ foi adicionada com sucesso.
- Pré-condição: O usuário deve estar logado, cadastrado na sala e mantendo uma pergunta.
- Pós-condição: O usuário receberá uma mensagem informando-o que a _tag_ foi adicionada com sucesso e será redirecionado ao _feed_ de perguntas. 
- Dados Necessários: _Tag(s)_.

####TC31 - Falha Adição de _Tag_ 
- Descrição: A _tag_ não pôde ser adicionada com sucesso.
- Pré-condição: O usuário não está logado, cadastrado na sala ou não preencheu corretamente todos os campos.
- Pós-condição: O usuário receberá uma mensagem informando-o que a _tag_ não pôde ser adicionada. 
- Dados Necessários: _Tag(s)_.

####TC32 - Edição de _Tag_ Feita com Sucesso
- Descrição: O usuário preencheu corretamente os campos desejados e o sistema atualizou a _tag_. 
- Pré-condição: O usuário está logado, está mantendo uma pergunta e inseriu informações válidas.
- Pós-condição: O usuário receberá uma mensagem confirmando o sucesso da edição realizada.
- Dados Necessários: _Tag_(s).

####TC33 - Falha na Edição de _Tag_
- Descrição: O usuário não preencheu corretamente os campos e o sistema não pôde atualizar a _tag_. 
- Pré-condição: O usuário está logado, está mantendo uma pergunta e não inseriu informações válidas.
- Pós-condição: O usuário receberá uma mensagem de erro, informando-o da falha na edição realizada.
- Dados Necessários: N/A.

####TC34 - Exclusão de _Tag_ Feita com Sucesso
- Descrição: O sistema verificará a escolha do usuário e apagará do banco de dados a _tag_ selecionada. 
- Pré-condição: O usuário está logado está mantendo uma pergunta.
- Pós-condição: O usuário receberá uma mensagem confirmando o sucesso da exclusão realizada.
- Dados Necessários: N/A.

####TC35 - Falha na Exclusão de _Tag_
- Descrição: O sistema avaliou a requisição do usuário e não pôde excluir a _tag_. 
- Pré-condição: O usuário não está logado ou não está mantendo a pergunta a qual a _tag_ pertence.
- Pós-condição: O usuário receberá uma mensagem de erro, informando-o da falha na exclusão.
- Dados Necessários: N/A.