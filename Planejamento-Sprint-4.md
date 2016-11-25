### 1. Objetivo

Esta é a segunda _sprint_ de duração prolongada (15 dias). O foco será mantido no desenvolvimento de funcionalidades essênciais para o sucesso da aplicação e agora também na correção de bugs e normalização da interface de usuário.

A _sprint_ anterior ficou marcada pela união de recursos em tempo real ao código principal, gerando uma série de conflitos e erros já esperados. Haverá portanto um esforço maior em melhorar a qualidade do código, aproximar a realidade dos testes de uma aplicação em tempo real e rastrear, mapear e já corrigir alguns bugs inseridos.  

As atividades dessa _sprint_ são:  

* Implementar testes incompletos e melhorar qualidade dos testes já escritos, com o objetivo de levar a cobertura de testes a 90%
* Mapear e corrigir _bugs_ do sistema de atualização em tempo real
* Criar funcionalidades para o modo de apresentação de slides
* Mapear e corrigir possíveis erros de exibição na interface de usuário

Os esforços de refatoração em todo o código com o objetivo de melhorar o valor das métricas coletadas durante o projeto continuarão vigorando durante essa _sprint_. 

---------

### 2. Papéis

* __Product Owner__: Vitor Barbosa
* __Scrum Master__: Victor Navarro

---------

### 3. Tamanho da sprint

* __Data de início__: 05/11
* __Data de término__: 19/11
* __Duração__: 15 dias

---------

### 4. Sprint Backlog

A _milestone_ correspondente a esta sprint se encontra [aqui](https://github.com/fga-gpp-mds/2016.2-Owla/milestone/5).

_Observação_: A pontuação de cada história se encontra na sua respectiva issue.

* __Histórias de Usuário__

  * __[FT01]__ Realizar Busca

    * [__[US1.2]__ Eu, como membro de uma sala, desejo buscar tópicos de meu interesse com o objetivo de contribuir com uma discussão](https://github.com/fga-gpp-mds/2016.2-Owla/issues/114)
    * [__[US1.3]__ Eu, como membro de uma sala, desejo buscar questões com o objetivo de sanar determinada dúvida](https://github.com/fga-gpp-mds/2016.2-Owla/issues/103)
    * [__[US1.4]__ Eu, como membro de uma sala, desejo buscar perguntas baseado em marcadores com o objetivo de achar itens de forma mais rápida](https://github.com/fga-gpp-mds/2016.2-Owla/issues/104)

  * __[FT04]__ Modo Anônimo

    * (História adicionada) [__[US4.3]__ Eu, como membro, desejo ativar o modo anônimo na aplicação com o objetivo de não revelar minha identidade](https://github.com/fga-gpp-mds/2016.2-Owla/issues/109)

  * __[FT07]__ Modo apresentação

    * [__[US7.1]__ Eu, como moderador de uma sala, desejo iniciar o modo apresentação para que a interação entre membros da tópico possa ser iniciada](https://github.com/fga-gpp-mds/2016.2-Owla/issues/105)
    * [__[US7.2]__ Eu, como membro de uma sala, desejo acompanhar uma apresentação de slides ao vivo para assimilar o conteúdo mais facilmente](https://github.com/fga-gpp-mds/2016.2-Owla/issues/106)
    * [__[US7.3]__ Eu, como membro de uma sala, desejo perguntar no feed da página de um slide pois tenho duvida nesse determinado conteúdo](https://github.com/fga-gpp-mds/2016.2-Owla/issues/107)
    * [__[US7.4]__ Eu, como membro de uma sala, desejo responder no feed da página de um slide para sanar determinada dúvida](https://github.com/fga-gpp-mds/2016.2-Owla/issues/108)
    * [__[US7.5]__ Eu, como moderador de uma sala, desejo visualizar as perguntas e respostas mais favoritadas primeiro em cada página da apresentação com o objetivo de sanar as dúvidas mais relevantes](https://github.com/fga-gpp-mds/2016.2-Owla/issues/110)

---------

### 5. Pontuação da sprint

* __Pontos de dívida técnica__: 0 pontos
* __Pontos adicionados__: 3 pontos
* __Pontos planejados__: 62 pontos
* __Pontuação total__: 65 pontos

---------

### 6. Mudanças nesta _sprint_

#### 6.1. Em relação ao Processo

* __Pareamento flexível__: foi definido que os pareamentos dessa sprint serão abertos, isto é, os membros poderão se comunicar e decidir trabalhar em determinada feature sem necessariamente estarem alocados para ela. Logicamente, haverá um trabalho de supervisão do membro que possui um nível técnico maior na tecnologia utilizada para construção ou evolução da funcionalidade. Esta abordagem foi adotada tendo em vista a grande demanda por conhecimento em áreas específicas do desenvolvimento, como Ajax, Javascript e web sockets, por parte de toda a equipe sendo que o prazo final da disciplina não daria a oportunidade de algumas pessoas terem contato com tais recursos.

* __Issues paralelas__: já havia sido adotado um sistema de issues paralelas no repositório oficial da Organização do time. Nesse sistema, issues sobre bugs e melhorias são criadas a qualquer momento e por qualquer pessoa, assim como os membros podem auto assinar ou marcar outro para trabalhar na issue. Há um controle de prioridades dessas issues através de tags do próprio Github, como por exemplo, "bug", "critical" ou "layout". A utilização desse sistema será intensificada durante essa sprint. Essa estratégia foi adotada em frente a demanda por agilidade na correção de bugs, melhoria do layout e aplicação de técnicas de DevOps necessárias para agilizar os processos dentro do time tendo em vista a aproximação do prazo de entrega. Essas issues podem ser visualizadas aqui.

#### 6.2. Em relação ao Produto

* Foi adicionada uma história relacionada ao modo anônimo geral da aplicação. Essa funcionalidade tem como objetivo permitir que o usuário configure apenas uma vez o anonimato em suas perguntas e respostas.

#### 6.3. Em relação as Métricas

* O esforço para refatoração da funcionalidade de denúncia continuará, além do esforço para aumentar a cobertura de testes. Nas _controllers_, será objetivada a redução de duplicação de código.
