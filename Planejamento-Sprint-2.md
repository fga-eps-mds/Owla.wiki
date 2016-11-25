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

### 7. Mudanças nesta _sprint_

#### 7.1. Em relação ao Processo

* __Melhor divisão dos pontos das tasks__: Anteriormente, as tarefas estavam sendo divididas entre tarefas de implementação e testes. A equipe percebeu que isso estava errado, visto que uma funcionalidade e seu teste são indissociáveis. Dessa forma, a pontuação para uma tarefa já inclui o esforço relativo ao seu teste.

* __Melhorar política de _standups___: Os _standups_ foram reduzidos à quantidade de três por semana, ocorrendo nas terças, quintas e sábados. Isso está relacionado à falta de efetividade dos _standups_.

#### 7.2. Em relação ao Produto

* Não houve nenhuma mudança em relação ao escopo da aplicação.

#### 7.3. Em relação as Métricas

* Nesta sprint o único esforço relacionado a metricas será o aumento da cobertura de testes, pois os resultados coletados das outras métricas esta satisfatório.

