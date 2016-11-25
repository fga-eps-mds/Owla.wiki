### 1. Objetivo

Essa sprint tem como foco:

* Favoritar perguntas e respostas
* Administrar marcadores
* Denunciar perguntas e respostas
* Adaptação da aplicação para o mecanismo de atualização em tempo real

---------

### 2. Papéis

* __Product Owner__: Vítor Barbosa
* __Scrum Master__: Luan Guimarães

---------

### 3. Tamanho da sprint

* __Data de início__: 15/10
* __Data de término__: 22/10
* __Duração__: 8 dias

---------

### 4. Pareamento

![par](https://github.com/fga-gpp-mds/2016.2-Owla/wiki/images/sprint-2/pareamento.png)

---------

### 5. Sprint Backlog

A _milestone_ correspondente a esta sprint se encontra [aqui](https://github.com/fga-gpp-mds/2016.2-Owla/milestone/3).

_Observação_: Os membros alocados e a pontuação da tarefa se encontram na issue correspondente à mesma.

* __Histórias de Usuário__

  * __[FT02]__ Moderar sala

    * __[US2.1]__ Eu, como moderador de uma sala, desejo banir um membro com o objetivo de manter o ambiente educacional saudável

      * [__[T2.1.1]__ Criar método para banir membro](https://github.com/fga-gpp-mds/2016.2-Owla/issues/72)
      * [__[T2.1.2]__ Criar dropdown na pergunta e resposta com opção de banir membro](https://github.com/fga-gpp-mds/2016.2-Owla/issues/73)
      * [__[T2.1.3]__ Criar lista de membros banidos da sala](https://github.com/fga-gpp-mds/2016.2-Owla/issues/74)
      * [__[T2.1.4]__ Criar opção de reintegrar o membro banido](https://github.com/fga-gpp-mds/2016.2-Owla/issues/75)

  * __[FT03]__ Favoritar contribuição
    * __[US3.1]__ Eu, como membro de uma sala, desejo favoritar uma pergunta com o objetivo de demonstrar meu interesse sobre o que foi questionado

      * [__[T3.1.1]__ Criar botão de favoritar pergunta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/76)
      * [__[T3.1.2]__ Adaptar método para atualizar lista de perguntas quando o usuário atualizar a página](https://github.com/fga-gpp-mds/2016.2-Owla/issues/77)

    * __[US3.2]__ Eu, como membro de uma sala, desejo favoritar uma resposta com o objetivo de mostrar aos outros membros do tópico que a resposta foi de grande ajuda

      * [__[T3.2.1]__ Criar botão de favoritar resposta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/78)
      * [__[T3.2.2]__ Adaptar método para atualizar lista de respostas quando o usuário atualizar a página](https://github.com/fga-gpp-mds/2016.2-Owla/issues/79)

  * __[FT05]__ Administrar marcadores
    * __[US5.1]__ Eu, como membro de uma sala, desejo criar um marcador com o objetivo de agrupar perguntas com assuntos parecidos

      * [__[T5.1.1]__ Criar opção para criação de marcadores em uma pergunta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/80)

    * __[US5.2]__ Eu, como membro de uma sala, desejo editar o nome de um marcador criado por mim com o objetivo de expressar melhor o conteúdo de perguntas a serem agrupadas por este marcador

      * [__[T5.2.1]__ Criar opção para edição de marcadores](https://github.com/fga-gpp-mds/2016.2-Owla/issues/81)

    * __[US5.3]__ Eu, como membro de uma sala, desejo visualizar o marcador em uma pergunta com o objetivo de saber a qual categoria esta pergunta pertence

      * [__[T5.3.1]__ Criar permissão de edição e remoção para o moderador de sala](https://github.com/fga-gpp-mds/2016.2-Owla/issues/82)

    * __[US5.4]__ Eu, como membro de uma sala, desejo remover um marcador criado por mim com o objetivo de organizar os marcadores

      * [__[T5.4.1]__ Criar opção para remoção de um marcador na lista de marcadores](https://github.com/fga-gpp-mds/2016.2-Owla/issues/83)

  * __[FT08]__ Reportar

    * __[US8.1]__ Eu, como membro de uma sala, desejo denunciar uma pergunta ofensiva ou que está fora do contexto do tópico a fim de manter um ambiente saudável

      * [__[T8.1.1]__ Criar opção para denunciar pergunta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/84)
      * [__[T8.1.2]__ Restringir unicidade de denúncia por usuário em uma pergunta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/85)

    * __[US8.2]__ Eu, como membro de uma sala, desejo denunciar uma resposta ofensiva ou que está fora do contexto do tópico a fim de manter um ambiente saudável

      * [__[T8.2.1]__ Criar opção para denunciar resposta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/86)
      * [__[T8.2.2]__ Restringir unicidade de denúncia por usuário em uma resposta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/87)


* __Histórias Técnicas__

  * (Dívida técnica da sprint 1) __[TUS10]__ Adaptar entidades com o mecanismo de atualização em tempo real

    * [__[T10.3]__ Configurar ambiente dos membros](https://github.com/fga-gpp-mds/2016.2-Owla/issues/88)

  * (História adicionada) __[TUS12]__ Redefinir sistema de perguntas e respostas com o Websocket

    * [__[T12.1]__ Transferir formulário de criação das perguntas para a show do tópico](https://github.com/fga-gpp-mds/2016.2-Owla/issues/89)
    * [__[T12.2]__ Refatorar código do websocket](https://github.com/fga-gpp-mds/2016.2-Owla/issues/90)
    * [__[T12.3]__ Editar resposta e pergunta em tempo real](https://github.com/fga-gpp-mds/2016.2-Owla/issues/91)

---------

### 6. Pontuação da sprint

* __Pontos de dívida técnica__: 5 pontos
* __Pontos adicionados__: 13 pontos
* __Pontos planejados__: 20 pontos
* __Pontuação total__: 38 pontos

---------

### 7. Observações da sprint

De acordo com os pontos de melhoria apontados na [sprint passada](https://github.com/fga-gpp-mds/2016.2-Owla/wiki/Sprint-1-Resultados#5-retrospectiva-da-sprint), foram feitas as seguintes mudanças para esta _sprint_:

* __Mudança na política de standups__: A partir desta sprint, os standups ocorrerão todos os dias, exceto sexta-feira e domingo, por causa da disponibilidade dos integrantes em se reunir presencialmente

* __Melhor divisão dos pontos das tarefas__: na sprint passada, foi notado pela equipe que algumas tarefas estavam simples demais para serem pontuadas, além de que estava sendo feita a separação de tarefas de criação de funcionalidades e tarefas de testes destas funcionalidades, o que não condizia com o conceito de funcionalidade pronta, proposto pela equipe, que diz que uma funcionalidade pronta tem estar codificada e testada.

