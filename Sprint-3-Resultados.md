### 1. Relato da _Sprint_

Sendo essa a primeira sprint de duas semanas do projeto, o resultado final foi bastante proveitoso. Utilizando o TDD (_Test Driven Development_), três features foram implementadas, sendo essas:
- Realizar Busca
- Administrar arquivos
- Sistema de notificações

É importante notar que as mesmas foram realizadas com todos os benefícios da técnica descritos na [página de planejamento](https://github.com/fga-gpp-mds/2016.2-Owla/wiki/Planejamento-Sprint-3). Isto é, essas funcionalidades apresentam 100% de cobertura de testes, por exemplo. Outra vantagem a ser comentada é que a implementação corresponde exatamente ao esperado pela equipe, visto que os critérios de aceitação foram a base para a criação do código.

Além disso, foi realizado um estudo de viabilidade para a implementação do modo de apresentação de slides que incorporasse todos os recursos do sistema para cada página do slide.

Todas as funcionalidades propostas para esta sprint foram implementadas, exceto a dívida técnica de "Configurar ambiente dos membros", pois houveram impedimentos que impossibilitaram a configuração do ambiente de todos os membros para o novo modelo de arquitetura do projeto.

--------

### 2. Fechamento da _Sprint_

| História | Status |
| -------- | :----: |
| [US1.1] Eu, como membro de uma sala, desejo buscar salas de meu interesse com o objetivo de aumentar meu conhecimento | :white_check_mark: |
| [US6.1] Eu, como membro de uma sala, desejo anexar um arquivo a uma pergunta com o objetivo de deixar mais claro o que estou perguntando | :white_check_mark: |
| [US6.2] Eu, como membro de uma sala, desejo anexar um arquivo a uma resposta com o objetivo de deixar mais clara a minha resposta | :white_check_mark: |
| [TS7.1] Estudar viabilidade de implementação de um modo de apresentação que aceite slides e incorpore todos os recursos do sistema para cada folha do slide carregado | :white_check_mark: |
| [US9.1] Eu, como moderador de uma sala, desejo ser notificado quando uma pergunta ou resposta for denunciada a fim de manter o controle dos tópicos da sala | :white_check_mark: |
| [US9.2] Eu, como membro de uma sala, desejo ser notificado quando uma pergunta feita por mim foi respondida com o objetivo de sanar minha dúvida | :white_check_mark: |
| [US9.3] Eu, como membro de uma sala, desejo ser notificado se uma pergunta ou resposta de minha autoria foi moderada com o objetivo de avaliar minha conduta | :white_check_mark: |
| [US9.4] Eu, como moderador de uma sala, desejo notificar um membro caso este seja banido de uma determinada sala com o objetivo de informá-lo de sua saída | :white_check_mark: |

| Dívida Técnica | Status |
| -------------- | :----: |
| [T10.3] Configurar ambiente dos membros | :white_check_mark: |

* __Pontuação total__: 48 pontos
* __Pontos Concluídos__: 48 pontos

--------

### 3. _Burndown Chart_

![burndown](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-3/burndown.png)

--------

### 4. _Velocity_

![velocity](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-3/velocity.png)

--------

### 5. Retrospectiva da _Sprint_

| Pontos Positivos | Pontos Negativos | Pontos de Melhoria |
| :--------------: | :---------------: | :----------------: |
| TDD efetivo nas funcionalidades | Pareamentos físicos não frequentes | Situação extraordinária, não necessita de melhora |
| Regularidade dos standups (terças e quintas) | Perda da reunião presencial mais importante da semana devido ao ENEM | Situação extraordinária, não necessita de melhoria |
| | Falta de pontualidade da equipe com as reuniões | Se ocorrer de o membro se ausentar, avisar com antecedência |
| | Atraso no fechamento das histórias | Maior planejamento das atividades por parte dos pares |

--------

### 6. Métricas Coletadas

#### 6.1. Cobertura de código e GPA

![gpa](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-3/gpa.jpg)

#### 6.2. Churn vs. Complexidade de Código

![cvc](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-3/churn-complexity.png)

#### 6.3. Código duplicado e Churn

![gm1](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-3/general-metrics-1.png)
![gm2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-3/general-metrics-2.png)

Seguindo o exemplo da sprint passada, somente os arquivos de _controller_ manteram um índice acima de 25, indicando que, de forma geral, a complexidade do código está em um nível aceitável. 

#### 6.4. Complexidade

![flog-1](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-3/flog-1.png)
![flog-2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-3/flog-2.png)

Nesta sprint temos um aumento de complexidade em alguns métodos, visto que as funcionalidades existentes foram incrementadas, e, portanto, ficaram mais complexas. Esses métodos serão alvos de refatoração na sprint seguinte.

--------

### 7. Quadro de Conhecimento

![conhecimento](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-3/conhecimento.png)