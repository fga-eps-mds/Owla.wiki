### 1. Objetivo

Sendo esta a primeira _sprint_ do projeto com duração prolongada (duas semanas), o foco será dado tanto em implementar mais funcionalidades à aplicação quanto melhorar as funcionalidades já implementadas nas _sprints_ anteriores. Pontanto, ficará a cargo de todos os membros da equipe realizar duas atividades (em paralelo com as histórias alocadas para cada dupla): 

* Implementar testes incompletos e melhorar qualidade dos testes já escritos, com o objetivo de levar a cobertura de testes a 90%
* Mapear e corrigir _bugs_ do sistema de atualização em tempo real

Juntamente com a implementação e melhora de testes, haverá um foco em melhorar a qualidade do código já produzido. Para isso, haverão esforços de refatoração em todo o código com o objetivo de melhorar o valor das métricas coletadas durante o projeto.

Nesta _sprint_ será utilizada a técnica de _test driven development_, em que os testes devem ser feitos antes de implementar a funcionalidade. Isso permite que uma funcionalidade atenda, desde sua origem, todos os critérios de aceitação impostos pelo cliente, visto que os mesmos são incorporados à aplicação em forma de testes, que restringem a funcionalidade a ser criada. Além do mais, outro benefício é a cobertura de testes de 100% das funcionalidades implementadas, visto que a mesma é escrita de forma a atender os testes. As histórias escolhidas para a _sprint_ foram:

- Realizar Busca
- Administrar arquivos
- Sistema de notificações

---------

### 2. Papéis

* __Product Owner__: Victor Navarro
* __Scrum Master__: Jéssica Cristina

---------

### 3. Tamanho da sprint

* __Data de início__: 22/10
* __Data de término__: 05/11
* __Duração__: 15 dias

---------

### 4. Pareamento

![par](https://github.com/fga-gpp-mds/2016.2-Owla/wiki/images/sprint-3/pareamento.png)

---------

### 5. Sprint Backlog

A _milestone_ correspondente a esta sprint se encontra [aqui](https://github.com/fga-gpp-mds/2016.2-Owla/milestone/4).

_Observação_: Os membros alocados e a pontuação de cada história se encontra na sua respectiva issue.


* __Histórias de Usuário__

  * __[FT01]__ Realizar Busca
    * [__[US1.1]__ Eu, como membro de uma sala, desejo buscar salas de meu interesse com o objetivo de aumentar meu conhecimento](https://github.com/fga-gpp-mds/2016.2-Owla/issues/95)

  * __[FT06]__ Administrar arquivos
    * [__[US6.1]__ Eu, como membro de uma sala, desejo anexar um arquivo a uma pergunta com o objetivo de deixar mais claro o que estou perguntando](https://github.com/fga-gpp-mds/2016.2-Owla/issues/96)
    * [__[US6.2]__ Eu, como membro de uma sala, desejo anexar um arquivo a uma resposta com o objetivo de deixar mais clara a minha resposta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/97)

  * __[FT07]__ Modo apresentação
    * (História adicionada) [__[TS7.1]__ Estudar viabilidade de implementação de um modo de apresentação que aceite slides e incorpore todos os recursos do sistema para cada folha do slide carregado](https://github.com/fga-gpp-mds/2016.2-Owla/issues/98)

  * __[FT09]__ Notificações
    * [__[US9.1]__ Eu, como moderador de uma sala, desejo ser notificado quando uma pergunta ou resposta for denunciada a fim de manter o controle dos tópicos da sala](https://github.com/fga-gpp-mds/2016.2-Owla/issues/99)
    * [__[US9.2]__ Eu, como membro de uma sala, desejo ser notificado quando uma pergunta feita por mim foi respondida com o objetivo de sanar minha dúvida](https://github.com/fga-gpp-mds/2016.2-Owla/issues/100)
    * [__[US9.3]__ Eu, como membro de uma sala, desejo ser notificado se uma pergunta ou resposta de minha autoria foi moderada com o objetivo de avaliar minha conduta](https://github.com/fga-gpp-mds/2016.2-Owla/issues/101)
    * [__[US9.4]__ Eu, como moderador de uma sala, desejo notificar um membro caso este seja banido de uma determinada sala com o objetivo de informá-lo de sua saída](https://github.com/fga-gpp-mds/2016.2-Owla/issues/102)

* __Histórias Técnicas__

  * (Dívida técnica da sprint 2) __[TUS10]__ Adaptar entidades com o mecanismo de atualização em tempo real

    * [__[T10.3]__ Configurar ambiente dos membros](https://github.com/fga-gpp-mds/2016.2-Owla/issues/88)

---------

### 6. Pontuação da sprint

* __Pontos de dívida técnica__: 5 pontos
* __Pontos adicionados__: 8 pontos
* __Pontos planejados__: 35 pontos
* __Pontuação total__: 48 pontos

---------

### 7. Mudanças nesta sprint

#### 7.1. Em relação ao Processo

* __Pontuação de histórias__: De acordo com os pontos de melhoria identificados na [retrospectiva da sprint passada](https://github.com/fga-gpp-mds/2016.2-Owla/wiki/Sprint-2-Resultados#5-retrospectiva-da-sprint), a partir desta sprint (até o final do projeto) serão pontuadas as histórias de usuário, ao invés de pontuar as tarefas (como estava sendo feito nas últimas duas sprints). Optou-se por voltar a pontuar as histórias pelo fato de que o esforço gerado para construir e pontuar as tarefas não agregava tanto ao projeto.

* __Pareamento com três integrantes__: o número de funcionalidades definidas para esta _sprint_ não foi igual ao número de duplas do projeto (5 duplas). Isto se deu pelo fato de que as próximas funcionalidades a serem implementadas (e que se encontram no [product backlog](https://github.com/fga-gpp-mds/2016.2-Owla/wiki/Product-Backlog)) precisarão que as funcionalidades desta _sprint_ estejam em funcionamento. Com isso, duas funcionalidades desta _sprint_ foram alocadas para três membros.

#### 7.2. Em relação ao Produto

* Não houve nenhuma mudança em relação ao escopo da aplicação.

#### 7.3. Em relação as Métricas

* Nesta sprint haverá um esforço para refatorar a funcionalidade de denúncia, pois dois métodos desta funcionalidade apresentaram valores de complexidade acima do aceitável. Além disso, o esforço para melhora da cobertura de código da aplicação continuará a ser aplicado.