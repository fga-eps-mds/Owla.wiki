# Especificação dos Casos de Teste

##Histórico de Revisão

| Data | Versão | Descrição | Autor |
| ---- | :----: | --------- | :---: |
| 30/08/2016 | 0.1 | Adicionando Caso de Uso 01 - Realizar _Login_| Matheus Joranhezon | 
| 30/08/2016 | 0.2 | Adicionando Caso de Uso 03 - Manter Sala| Matheus Joranhezon |
| 30/08/2016 | 0.3 | Adicionando Caso de Uso 04 - Cadastrar em Sala| Matheus Joranhezon |
| 30/08/2016 | 0.4 | Adicionando Caso de Uso 02 - Manter Membro| Matheus Joranhezon |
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
| 03/09/2016 | 1.5 | Corrigindo o Documento Como um Todo| Matheus Richard |
| 03/09/2016 | 1.6 | Adicionando um caso de teste em Manter Sala | Matheus Joranhezon |
| 03/09/2016 | 1.7 | Edição de Documento | Matheus Joranhezon |
| 03/09/2016 | 1.8 | Edição de Documento | Matheus Joranhezon |
| 03/09/2016 | 1.9 | Adicionando Caso de Uso Banir Membro | Matheus Joranhezon |
| 03/09/2016 | 2.0 | Adicionando Caso de Uso Visualizar Autores | Matheus Joranhezon |
| 03/09/2016 | 2.1 | Correções Ortográficas | Lucas Martins |
| 03/09/2016 | 2.2 | Adicionando Caso de Uso Manter Resposta | Lucas Martins |
| 03/09/2016 | 2.3 | Adicionando Caso de Uso Denunciar Resposta | Lucas Martins |
| 03/09/2016 | 2.4 | Adicionando Numeração Casos de Teste | Matheus Joranhezon |
| 03/09/2016 | 2.5 | Adicionando Links | Matheus Joranhezon |
| 04/09/2016 | 2.6 | Revisão Geral | Matheus de Sousa Bernardo |
| 10/09/2016 | 2.7 | Adicionando Caso de Uso Manter Tópico | Lucas Martins |
| 16/09/2016 | 2.8 | Edições Gerais | Matheus Joranhezon |

----------------------------------------------------------------------------------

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
* [UC11 - Manter Tags](#11-uc11---manter-tag)
* [UC12 - Manter Resposta](#12-uc12---manter-resposta)
* [UC13 - Manter Resposta](#13-uc13---denunciar-resposta)
* [UC14 - Cadastrar em Sala](#14-uc14---cadastrar-em-sala)
* [UC15 - Visualizar Autores](#15-uc15--visualizar-autores)
* [UC16 - Manter Tópico](#16-uc16---manter-t%C3%B3pico)

----------------------------------------------------------------------------------


###1. UC01 - Realizar _Login_

####TC01 - Membro Válido
- Descrição: O sistema verifica que os dados de _login_ inseridos existem no banco de dados.
- Pré-condições: O membro deve estar cadastrado previamente. Além disso, as informações fornecidas pelo membro devem ser válidas.
- Pós-Condições: O membro terá acesso às funcionalidades da plataforma, como por exemplo a possibilidade de criar uma sala, fazer uma pergunta, etc.
- Dados Necessários: Nome, E-mail, Senha.

####TC02 - Membro Inválido
- Descrição: O sistema checa no banco de dados se o membro está cadastrado ou se ele tem alguma informação inválida.
- Pré-condições: O membro não está cadastrado no sistema, ou preencheu incorretamente os campos de _login_.
- Pós-condições: O membro receberá um aviso de que não está cadastrado no sistema, ou que preencheu os campos de forma incorreta.
- Dados Necessários: Nome, E-mail, Senha.

###2. UC02 - Manter Membro

####TC03 - Membro cadastrado com sucessso
- Descrição: O sistema testa a veracidade das informações fornecidas pelo membro, cadastrando-o no sistema.
- Pré-condições: O membro inseriu informações válidas (senha e _e-mail_).
- Pós-condições: O membro poderá entrar em sua conta e usufruir das funcionalidades da plataforma.
- Dados Necessários: Nome, E-mail, Senha.

####TC04 - Erro no cadastro
- Descrição : O sistema aponta uma inconsistência nas informações fornecidas pelo membro, após uma validação prévia.
- Pré-condições: Utilizar informações cadastradas no sistema, ou utilizar informações inválidas.
- Pós-condições: O membro receberá uma mensagem de erro, informando-o de que seu cadastro não foi realizado com sucesso.
- Dados Necessários: Nome, E-mail, Senha. 

####TC05 - Erro na Edição de Cadastro
- Descrição: O membro informa dados inconsistentes ao editar seu cadastro.
- Pré-condições: O membro deve estar logado e deve inserir informações inconsistentes.
- Pós-condições: O membro receberá uma mensagem informando-o do erro ocorrido.
- Dados Necessários: Nome, E-mail, Senha.

####TC06 - Edição de Cadastro feita com Sucesso
- Descrição: O membro informa dados consistentes ao editar seu cadastro.
- Pré-condições: O membro deve estar logado e deve inserir informações consistentes.
- Pós-condições: O membro será redirecionado para sua página de perfil.
- Dados Necessários: Nome, E-mail, Senha.


###3. UC03 - Manter Sala

####TC07 - Sala Válida
- Descrição: O sistema verifica que membro preencheu corretamente todos os campos.
- Pré-condições: O membro deve estar logado em sua conta previamente.
- Pós-condições: O membro poderá criar tópicos, para então fazer perguntas, fazer _upload_ de arquivos, curtir perguntas, etc. Além disso, é possível que outros membros se cadastrem na sala criada. Além disso, o membro se tornará o moderador da sala.
- Dados Necessários: Matéria, Tópico.

####TC08 - Sala Inválida
- Descrição: O membro preencheu as informações da sala de maneira incorreta, ou o membro não está logado.
- Pré-condições: O membro não está logado no sistema ou as informações da sala estão equivocadas.
- Pos-condições: O sistema informará ao membro que as informações preenchidas estão inválidas, ou que o membro não está logado.
- Dados Necessários: Matéria, Tópico.

####TC09 - Edição de Sala Inválida
- Descrição: Ao mudar as informações de uma sala, o membro preencheu as informações de maneira incorreta.
- Pré-condições: O membro está logado no sistema e inseriu informações inválidas na edição, além disso, o membro deve ser o moderador de sala.
- Pós-condições: O moderador receberá uma mensagem informando-o do erro.
- Dados Necessários: Matéria, Tópico.

####TC10 - Edição de Sala feita com Sucesso
- Descrição: A sala foi editada utilizando campos válidos.
- Pré-condições: O membro está logado no sistema e inseriu informações válidas na edição, além disso, o membro deve ser o moderador de sala.
- Pós-condições: O moderador será redirecionado para dentro da sala
- Dados Necessários: Matéria, Tópico.

####TC11- Exclusão de Sala feita com Sucesso.
- Descrição : O moderador de sala excluiu a sala com sucesso.
- Pré-condições: O moderador está logado no sistema.
- Pós-condições: O moderador será redirecionado para a página inicial da plataforma, com uma mensagem informando-o de que a sala foi excluida com sucesso.
- Dados Necessários: N/A.

###4. UC04 - Manter Pergunta

####TC12 - Pergunta criada com sucesso
- Descrição: O sistema verifica se o membro preencheu corretamente todos os campos.
- Pré-condição: O membro deve estar cadastrado, logado e precisa fazer parte de uma sala e estar dentro de um tópico.
- Pós-condição: O membro poderá receber respostas e curtidas em sua pergunta. 
- Dados Necessários:  Conteúdo da pergunta, _Tag_(s).

####TC13 - Falha na Criação de Pergunta
- Descrição: O membro não preencheu corretamente todos os campos ou não está cadastrado na sala. 
- Pré-condição: O membro está logado e inseriu informações inválidas.
- Pós-condição: O membro receberá uma mensagem de erro, informando-o de que não preencheu corretamente os campos.
- Dados Necessários: N/A.

####TC14 - Edição Feita com Sucesso
- Descrição: O membro preencheu corretamente os campos desejados e o sistema atualizou a pergunta. 
- Pré-condição: O membro está logado, fez uma pergunta previamente e inseriu informações válidas.
- Pós-condição: O membro receberá uma mensagem confirmando o sucesso da edição realizada.
- Dados Necessários: Conteúdo da pergunta.

####TC15 - Falha na Edição
- Descrição: O membro não preencheu corretamente os campos e o sistema não pôde atualizar a pergunta. 
- Pré-condição: O membro está logado, fez uma pergunta previamente e não inseriu informações válidas.
- Pós-condição: O membro receberá uma mensagem de erro, informando-o da falha na edição realizada.
- Dados Necessários: N/A.

####TC16 - Exclusão Feita com Sucesso
- Descrição: O sistema verificará a escolha do membro e apagará a pergunta selecionada do banco de dados. 
- Pré-condição: O membro está logado e fez uma pergunta previamente.
- Pós-condição: O membro receberá uma mensagem confirmando o sucesso da exclusão realizada.
- Dados Necessários: N/A.

####TC17 - Falha na Exclusão
- Descrição: O sistema avaliou a requisição do membro e não pôde excluir a pergunta. 
- Pré-condição: O membro não está logado ou não está mantendo a pergunta que desejou excluir.
- Pós-condição: O membro receberá uma mensagem de erro, informando-o da falha na exclusão.
- Dados Necessários: N/A.

###5. UC05 - Manter Arquivo

####TC18 - Anexo de arquivo feito com sucesso
- Descrição: O sistema anexou o arquivo à mensagem com sucesso.
- Pré-condição: O membro deve estar logado e cadastrado em uma sala, além de estar dentro de um tópico.
- Pós-condição: O membro poderá enviar a mensagem com o arquivo anexado.
- Dados Necessários: N/A

####TC19 - Exclusão de arquivo feito com sucesso
- Descrição: O sistema apaga o arquivo anexado à mensagem.
- Pré-condição: O membro deve estar logado, cadastrado em uma sala, além de estar dentro de um tópico ser o proprietário da mensagem a qual o arquivo está anexado.
- Pós-condição: O membro é redirecionado ao feed.
- Dados Necessários: N/A

####TC20 - Alteração de arquivo
- Descrição: O sistema substitui o arquivo anexado anteriormente pelo novo arquivo que o membro forneceu.
- Pré-condição: O membro deve estar logado, cadastrado em uma sala e estar dentro de um tópico, além de ser o proprietário da mensagem a qual o arquivo está anexado.
- Pós-condição: O membro é redirecionado ao feed.
- Dados Necessários: N/A

####TC21 - Falha no anexo de um arquivo
- Descrição: O sistema não foi capaz de anexar o arquivo à mensagem, devido à uma falha ocorrida no upload.
- Pré-condição: O membro deve estar logado e cadastrado em uma sala, além de estar dentro de um tópico.
- Pós-condição: Uma mensagem de erro é demonstrada para o membro, de maneira à informa-lo sobre o erro.
- Dados Necessários: N/A

####TC22 - Falha na edição de um arquivo.
- Descrição: O sistema não foi capaz de anexar o novo arquivo à mensagem, devido à uma falha ocorrida no upload.
- Pré-condição: O membro deve estar logado e cadastrado em uma sala, além de estar dentro de um tópico.
- Pós-condição: Uma mensagem de erro é demonstrada para o membro, de maneira à informa-lo sobre o erro.
- Dados Necessários: N/A

###6. UC06 - Realizar Busca

####TC23 - Busca realizada com sucesso
- Descrição: O sistema foi capaz de encontrar salas relacionadas ao assunto que o membro procurou.
- Pré-condição: O membro deve estar logado. Além disso, uma sala relacionada ao tópico pesquisado deve ter sido criada previamente.
- Pós-condição: O membro é redirecionado até uma página com as salas relacionadas ao tópico.
- Dados Necessários: PalavraChave.

####TC24 - Falha na busca
- Descrição: Não foi possível encontrar páginas relacionadas à palavra chave que o membro forneceu.
- Pré-condição: O membro deve estar logado. Além disso, não devem existir salas relacionadas ao tópico pesquisado.
- Pós-condição: O membro é redirecionado até uma página que o informa da falta de salas sobre o assunto pesquisado.
- Dados Necessários: PalavraChave.

###7. UC07 - Perguntar em Anonimato

####TC25 - Pergunta em anonimato feita com sucesso.
- Descrição: O membro fez uma pergunta em anonimato com sucesso.
- Pré-condição: O membro deve estar logado e dentro de uma sala.
- Pós-condição: A mensagem será postada no feed de maneira anônima.
- Dados Necessários:  Conteúdo da pergunta, _Tag_(s).

####TC26 - Falha na pergunta em anonimato
- Descrição: O membro não foi capaz de fazer a pergunta em anonimato pois preencheu os campos obrigatórios de maneira insatisfatória. Além disso, o membro pode não estar cadastrado na sala ou não logado.
- Pré-condição: O membro não está logado, não preencheu os campos obrigatórios de maneira satisfatória ou não está cadastrado na sala.
- Pós-condição: O membro receberá uma mensagem de erro informando-o sobre o problema.
- Dados Necessários:  Conteúdo da pergunta, _Tag_(s).

###8. UC08 - Banir Membro

####TC27 - Membro Banido com sucesso
- Descrição: O moderador de sala excluiu um membro de sala com sucesso.
- Pré-condição: O membro deve estar logado em sua conta, além disso, ele deve ser o moderador de sala.
- Pós-condição: O moderador receberá uma mensagem na tela mostrando que o membro foi excluido da sala, sendo redirecionado para o feed.
- Dados Necessários: N/A.

###9. UC09 - Denunciar Pergunta

####TC28 - Denúncia feita com sucesso
- Descrição: A denúncia da pergunta foi feita com sucesso.
- Pré-condição: O membro deve estar logado, além de participar da sala cuja pergunta foi feita.
- Pós-condição: O membro será redirecionado ao _feed_, além de receber uma mensagem informando-o de que a denúncia foi feita com sucesso.
- Dados Necessários: Conteúdo da denúncia.

####TC29 - Falha na denúncia
- Descrição: Houve um erro ao se fazer a denúncia da pergunta, isso pode ser ocasionado por três motivos, sendo eles: o membro não estava logado, o membro não preencheu corretamente os campos obrigatórios, ou o membro não faz parte da sala em que a pergunta está inserida.
- Pré-condição: O membro não estava logado, o membro não preencheu corretamente os campos obrigatórios, ou o membro não faz parte da sala em que a pergunta está inserida.
- Pós-condição: O membro receberá uma mensagem informando-o do erro ocorrido ao se processar a denúncia.
- Dados Necessários: Conteúdo da denúncia.

###10. UC10 - Curtir Pergunta

####TC30 - Pergunta Curtida com Sucesso
- Descrição: A pergunta foi Curtida com sucesso.
- Pré-condição: O membro deve estar logado e cadastrado na sala em que a pergunta foi feita.
- Pós-condição: O membro receberá uma mensagem informando-o que a pergunta foi curtida com sucesso. 
- Dados Necessários: N/A.

####TC31 - Falha ao curtir Pergunta 
- Descrição: A pergunta não pôde ser curtida.
- Pré-condição: O membro não está logado ou cadastrado na sala em que a pergunta foi feita.
- Pós-condição: O membro receberá uma mensagem informando-o que a pergunta não pôde ser curtida. 
- Dados Necessários: N/A.

###11. UC11 - Manter _Tag_

####TC32 - _Tag_ Adicionada com Sucesso
- Descrição: A _tag_ foi adicionada com sucesso.
- Pré-condição: O membro deve estar logado, cadastrado na sala e mantendo uma pergunta.
- Pós-condição: O membro receberá uma mensagem informando-o que a _tag_ foi adicionada com sucesso e será redirecionado ao _feed_ de perguntas. 
- Dados Necessários: _Tag(s)_.

####TC33 - Falha Adição de _Tag_ 
- Descrição: A _tag_ não pôde ser adicionada com sucesso.
- Pré-condição: O membro não está logado, cadastrado na sala ou não preencheu corretamente todos os campos.
- Pós-condição: O membro receberá uma mensagem informando-o que a _tag_ não pôde ser adicionada. 
- Dados Necessários: _Tag(s)_.

####TC34 - Edição de _Tag_ Feita com Sucesso
- Descrição: O membro preencheu corretamente os campos desejados e o sistema atualizou a _tag_. 
- Pré-condição: O membro está logado, está mantendo uma pergunta e inseriu informações válidas.
- Pós-condição: O membro receberá uma mensagem confirmando o sucesso da edição realizada.
- Dados Necessários: _Tag_(s).

####TC35 - Falha na Edição de _Tag_
- Descrição: O membro não preencheu corretamente os campos e o sistema não pôde atualizar a _tag_. 
- Pré-condição: O membro está logado, está mantendo uma pergunta e não inseriu informações válidas.
- Pós-condição: O membro receberá uma mensagem de erro, informando-o da falha na edição realizada.
- Dados Necessários: N/A.

####TC36 - Exclusão de _Tag_ Feita com Sucesso
- Descrição: O sistema verificará a escolha do membro e apagará do banco de dados a _tag_ selecionada. 
- Pré-condição: O membro está logado está mantendo uma pergunta.
- Pós-condição: O membro receberá uma mensagem confirmando o sucesso da exclusão realizada.
- Dados Necessários: N/A.

####TC37 - Falha na Exclusão de _Tag_
- Descrição: O sistema avaliou a requisição do membro e não pôde excluir a _tag_. 
- Pré-condição: O membro não está logado ou não está mantendo a pergunta a qual a _tag_ pertence.
- Pós-condição: O membro receberá uma mensagem de erro, informando-o da falha na exclusão.
- Dados Necessários: N/A.

###12. UC12 - Manter Resposta

####TC38 - Resposta efetuada com sucesso
- Descrição: O sistema verifica se o membro preencheu corretamente todos os campos.
- Pré-condição: Deve existir uma pergunta a ser respondida, o membro deve estar cadastrado, logado e precisa fazer parte de uma sala.
- Pós-condição: A resposta será vinculada à respectiva pergunta e postada no _feed_. 
- Dados Necessários:  Conteúdo da resposta.

####TC39 - Falha ao efetuar resposta
- Descrição: O membro não preencheu corretamente todos os campos ou não está cadastrado na sala. 
- Pré-condição: Não existe pergunta referente a esta resposta, o membro não está logado ou inseriu informações inválidas.
- Pós-condição: O membro receberá uma mensagem de erro, informando-o de que não preencheu corretamente os campos.
- Dados Necessários: N/A.

####TC40 - Edição Feita com Sucesso
- Descrição: O membro preencheu corretamente os campos desejados e o sistema atualizou a resposta. 
- Pré-condição: O membro está logado e cadastrado em uma sala, efetuou uma resposta anteriormente e inseriu informações válidas para edição.
- Pós-condição: O membro receberá uma mensagem confirmando o sucesso da edição realizada.
- Dados Necessários: Conteúdo da resposta.

####TC41 - Falha na Edição
- Descrição: O membro não preencheu corretamente os campos e o sistema não pôde atualizar a resposta. 
- Pré-condição: O membro está logado, efetuou uma resposta anteriormente mas não inseriu informações válidas.
- Pós-condição: O membro receberá uma mensagem de erro, informando-o da falha na edição realizada.
- Dados Necessários: N/A.

####TC42 - Exclusão Feita com Sucesso
- Descrição: O sistema verificará a escolha do membro e apagará a resposta selecionada do banco de dados. 
- Pré-condição: O membro está logado e efetuou uma resposta anteriormente.
- Pós-condição: O membro receberá uma mensagem confirmando o sucesso da exclusão realizada.
- Dados Necessários: N/A.

####TC43 - Falha na Exclusão
- Descrição: O sistema avaliou a requisição do membro e não pôde excluir a resposta. 
- Pré-condição: O membro não está logado ou não está mantendo a resposta que desejou excluir.
- Pós-condição: O membro receberá uma mensagem de erro, informando-o da falha na exclusão.
- Dados Necessários: N/A.

###13. UC13 - Denunciar Resposta

####TC44 - Denúncia efetuada com sucesso
- Descrição: A denúncia da resposta foi efetudada com sucesso.
- Pré-condição: O membro deve estar logado e cadastrado na sala cuja resposta foi feita.
- Pós-condição: O membro será redirecionado ao _feed_, e receberá uma mensagem informando que a denúncia foi feita com sucesso.
- Dados Necessários: Conteúdo da denúncia.

####TC45 - Falha na denúncia
- Descrição: Houve um erro ao denunciar a resposta. Três motivos podem causar isso, sendo eles: o membro não estava logado, o membro não preencheu corretamente os campos obrigatórios, ou o membro não está cadastrado na sala em que a resposta foi feita.
- Pré-condição: O membro não estava logado, o membro não preencheu corretamente os campos obrigatórios, ou o membro não está cadastrado na sala em que a resposta foi feita.
- Pós-condição: O membro receberá uma mensagem informando-o do erro ocorrido ao se processar a denúncia.
- Dados Necessários: Conteúdo da denúncia.

###14. UC14 - Cadastrar em Sala

####TC46 - Cadastrado com sucesso
- Descrição: O membro pode se cadastrar em quaisquer salas criadas na plataforma, independente se o assunto se relaciona com a área que ele estuda.
- Pré-condições: O membro deve estar logado em sua conta previamente. A sala deve ter sido criada antecipadamente por outro membro.
- Pós-condições: O membro poderá fazer perguntas, fazer _upload_ arquivos, curtir perguntas, etc.
- Dados Necessários: N/A.

####TC47 - Falha no Cadastro
- Descrição: O membro não conseguiu se cadastrar em uma sala. Isso acontece quando o membro não está logado em sua conta.
- Pré-condição: O membro não está logado em sua conta.
- Pós-condição: O membro receberá uma mensagem de erro, informando-o que ele não está logado.
- Dados Necessários: N/A.

###15. UC15 – Visualizar Autores

####TC48 – Autores visualizados com sucesso
- Descrição: O moderador  foi capaz de acessar a sala de .
- Pré-condições: O moderador de sala deve estar logado em sua conta.
- Pós-condições: O moderador pode banir membros da sala.
- Dados Necessários: N/A.

####TC49 – Incapaz de visualizar autores
- Descrição: Não foi possível acessar a página em que se encontram as informações dos membros de sala.
- Pré-condições: O membro não deve ser o moderador de sala, ou o moderador não estar logado em sua conta.
- Pós-condições: Uma mensagem informando o erro aparecerá para o usuário.
- Dados Necessários: N/A.

###16. UC16 - Manter Tópico

####TC50 - Tópico criado com sucesso
- Descrição: O sistema verifica se o membro preencheu corretamente todos os campos.
- Pré-condição: O membro deve estar logado e precisa ser Moderador da Sala.
- Pós-condição: O tópico será criado e adicionado à sala. 
- Dados Necessários: Assunto do Tópico, Informações sobre o tópico.

####TC51 - Falha ao criar tópico
- Descrição: O membro não preencheu corretamente todos os campos, não está logado ou não é moderador da sala. 
- Pré-condição: O membro não é o Moderador da sala, não está logado ou inseriu informações inválidas.
- Pós-condição: O membro receberá uma mensagem de erro, informando-o de que a criação do tópico não foi realizada.
- Dados Necessários: N/A.

####TC52 - Edição Feita com Sucesso
- Descrição: O moderador preencheu corretamente os campos desejados e o sistema atualizou o tópico 
- Pré-condição: O membro está logado, é Moderador da sala, criou um tópico anteriormente e inseriu informações válidas para edição.
- Pós-condição: O membro receberá uma mensagem confirmando o sucesso da edição realizada.
- Dados Necessários: Assunto do Tópico, Informações sobre o tópico.

####TC53 - Falha na Edição
- Descrição: O membro não preencheu corretamente todos os campos, não está logado ou não é moderador da sala.  
- Pré-condição: O membro não é o Moderador da sala, não está logado ou inseriu informações inválidas.
- Pós-condição: O membro receberá uma mensagem de erro, informando-o da falha na edição realizada.
- Dados Necessários: N/A.

####TC54 - Exclusão Feita com Sucesso
- Descrição: O sistema verificará a escolha do Moderador e apagará o tópico selecionada do banco de dados. 
- Pré-condição: O membro deve estar logado e precisa ser Moderador da Sala.
- Pós-condição: O Moderador receberá uma mensagem confirmando o sucesso da exclusão realizada.
- Dados Necessários: N/A.

####TC55 - Falha na Exclusão
- Descrição: O sistema avaliou a requisição do membro e não pôde excluir a resposta. 
- Pré-condição: O membro não é o Moderador da sala, não está logado ou o tópico desejado não existe.
- Pós-condição: O membro receberá uma mensagem de erro, informando-o da falha na exclusão.
- Dados Necessários: N/A.