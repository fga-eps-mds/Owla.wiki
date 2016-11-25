### 1. Objetivo

Essa sprint tem como foco:

* Adaptação da aplicação para o mecanismo de atualização em tempo real
* Moderação de sala
* Modo anônimo

---------

### 2. Papéis

* __Product Owner__: Jéssica Cristina
* __Scrum Master__: Victor Navarro

---------

### 3. Tamanho da sprint

* __Data de início__: 08/10
* __Data de término__: 15/10
* __Duração__: 8 dias

---------

### 4. Pareamento

![par](https://github.com/fga-gpp-mds/2016.2-Owla/wiki/images/sprint-1/pareamento.png)

---------

### 5. Sprint Backlog

A _milestone_ correspondente a esta sprint se encontra [aqui](https://github.com/fga-gpp-mds/2016.2-Owla/milestone/2).

_Observação_: Os membros alocados e a pontuação da tarefa se encontram na issue correspondente à mesma.

* __Histórias de Usuário__

  * __[FT02]__ Moderar sala
    * __[US2.2]__ Eu, como moderador de uma sala, desejo remover uma resposta pois esta contém alguma informação inapropriada ao ambiente
      * [__[T2.2.1]__ Criar botão para moderar resposta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/46)
      * [__[T2.2.2]__ Criar permissão de visualização do botão somente para o moderador de sala](https://github.com/fga-gpp-mds/2016.2-Owla/issues/47)
      * [__[T2.2.3]__ Substituir conteúdo da resposta por uma mensagem de aviso](https://github.com/fga-gpp-mds/2016.2-Owla/issues/48)
      * [__[T2.2.4]__ Criar testes para a permissão de visualização do botão](https://github.com/fga-gpp-mds/2016.2-Owla/issues/49)
      * [__[T2.2.5]__ Criar testes para o botão de moderação de resposta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/50)
      * [__[T2.2.6]__ Criar testes para a substituição do conteúdo da resposta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/51)

    * __[US02.3]__ Eu, como moderador de uma sala, desejo excluir uma pergunta inadequada com o objetivo de regular o conteúdo abordado
      * [__[T2.3.1]__ Criar botão para moderar pergunta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/52)
      * [__[T2.3.2]__ Criar permissão de visualização do botão somente para o moderador de sala](https://github.com/fga-gpp-mds/2016.2-Owla/issues/53)
      * [__[T2.3.3]__ Substituir conteúdo da pergunta por uma mensagem de aviso](https://github.com/fga-gpp-mds/2016.2-Owla/issues/54)
      * [__[T2.3.4]__ Criar testes para a permissão de visualização do botão](https://github.com/fga-gpp-mds/2016.2-Owla/issues/55)
      * [__[T2.3.5]__ Criar testes para o botão de moderação de pergunta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/56)
      * [__[T2.3.6]__ Criar testes para a substituição do conteúdo da pergunta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/57)

  * __[FT04]__ Modo anônimo

    * __[US4.1]__ Eu, como membro de uma sala, desejo responder uma pergunta em anonimato pois não quero que outros membros saibam que realizei tal resposta
      * [__[T4.1.1]__ Criar checkbox para resposta em anonimato](https://github.com/fga-gpp-mds/2016.2-Owla/issues/58)
      * [__[T4.1.2]__ Alterar autor da mensagem anônima](https://github.com/fga-gpp-mds/2016.2-Owla/issues/59)
      * [__[T4.1.3]__ Mostrar indicador de resposta anônima para o autor e moderador](https://github.com/fga-gpp-mds/2016.2-Owla/issues/60)
      * [__[T4.1.4]__ Criar testes para o checkbox](https://github.com/fga-gpp-mds/2016.2-Owla/issues/61)
      * [__[T4.1.5]__ Criar testes para alteração da mensagem](https://github.com/fga-gpp-mds/2016.2-Owla/issues/62)
      * [__[T4.1.6]__ Criar testes para o indicador de resposta anônima](https://github.com/fga-gpp-mds/2016.2-Owla/issues/63)

    * __[US4.2]__ Eu, como membro de uma sala, desejo fazer uma pergunta em anonimato pois não quero que outros membros saibam que realizei tal pergunta
      * [__[T4.2.1]__ Criar checkbox para pergunta em anonimato](https://github.com/fga-gpp-mds/2016.2-Owla/issues/64)
      * [__[T4.2.2]__ Alterar autor da mensagem anônima](https://github.com/fga-gpp-mds/2016.2-Owla/issues/65)
      * [__[T4.2.3]__ Mostrar indicador de pergunta anônima para o autor e moderador](https://github.com/fga-gpp-mds/2016.2-Owla/issues/68)
      * [__[T4.2.4]__ Criar testes para o checkbox](https://github.com/fga-gpp-mds/2016.2-Owla/issues/66)
      * [__[T4.2.5]__ Criar testes para alteração da mensagem](https://github.com/fga-gpp-mds/2016.2-Owla/issues/67)
      * [__[T4.2.6]__ Criar testes para o indicador de pergunta anônima](https://github.com/fga-gpp-mds/2016.2-Owla/issues/69)

* __Histórias Técnicas__

  * (História adicionada) __[TUS10]__ Adaptar entidades com o mecanismo de atualização em tempo real
    * [__[T10.1]__ Configurar banco de dados com o Postgres](https://github.com/fga-gpp-mds/2016.2-Owla/issues/39)
    * [__[T10.2]__ Configurar Redis](https://github.com/fga-gpp-mds/2016.2-Owla/issues/40)
    * [__[T10.3]__ Configurar ambiente dos membros](https://github.com/fga-gpp-mds/2016.2-Owla/issues/41)
    * [__[T10.4]__ Refatorar o documento de arquitetura](https://github.com/fga-gpp-mds/2016.2-Owla/issues/42)
    * [__[T10.5]__ Refatorar código para adaptar o sistema](https://github.com/fga-gpp-mds/2016.2-Owla/issues/43)
  * (História adicionada) __[TUS11]__ Configurar Slack
    * [__[T11.1]__ Configurar integrações com o Github, Travis e CodeClimate](https://github.com/fga-gpp-mds/2016.2-Owla/issues/44)
    * [__[T11.2]__ Criar canais de discussão](https://github.com/fga-gpp-mds/2016.2-Owla/issues/45)

---------

### 6. Pontuação da sprint

* __Pontos de dívida técnica__: 0 pontos
* __Pontos adicionados__: 15 pontos
* __Pontos planejados__: 24 pontos
* __Pontuação total__: 39 pontos

---------

### 7. Mudanças nesta _sprint_

#### 7.1. Em relação ao Processo

* __Mudança na pontuação das funcionalidades__: nesta sprint serão pontuadas as tarefas de cada história, ao invés da história em si
* __Mudança no valor de um ponto__: nesta sprint, um ponto para a equipe significa realizar um CRUD básico sem as views		
* __Mudança na construção das issues__: nesta sprint cada issue estará relacionada a uma tarefa 
* __Mudança na construção do burndown__: nesta sprint o burndown é relativo a tarefas, e não a histórias		
* __Nova política de standups__: os standups ocorrerão às terças, quartas e quintas somente, pelo fato da disponibilidade dos membros ser reduzida
* __Mudança na ferramenta de comunicação__: A partir da sprint o _Rocket.Chat_ será trocado pelo __*Slack*__ como a ferramenta principal de comunicação da equipe. Foi decidido isso pelo fato de que o aplicativo do _Rocket.Chat_ para celular ainda estava em desenvolvimento, apresentava lentidão e não exibia as novas mensagens recebidas. Por causa dessa mudança, foi adicionada à esta _sprint_ a história técnica "__[TUS11]__ Configurar Slack".

#### 7.2. Em relação ao Produto

* Não houveram mudanças em relação ao escopo do produto a ser desenvolvido nesta sprint

#### 7.3.Em relação as métricas

* Nesta _sprint_ o único esforço relacionado a metricas será o aumento da cobertura de testes, pois os resultados coletados das outras métricas esta satisfatório. 