
### 1. Relato da _Sprint_

Sendo esta última sprint do projeto, as últimas funcionalidades descritas no _product backlog_ foram realizadas. Sendo estas:

- Realizar busca de questões (por palavras-chave e por marcadores) e tópicos
- Modo apresentação (em parte)

Houve uma funcionalidade extra que a equipe sentiu ser interessante implementar nesta última _sprint_ (modo anônimo geral). Porém, no decorrer da mesma, a equipe percebeu que haviam questões mais prioritárias e essa funcionalidade já está presente na aplicação, de certa forma. 

Além dessa acima, outras duas funcionalidades não foram implementadas na _sprint_, relacionadas ao modo apresentação. É interessante notar que o modo apresentação consiste na apresentação de slides apenas em tela cheia. A apresentação de slides dentro da aplicação foi implementada e funciona normalmente. 

Além das funcionalidades propostas no _sprint backlog_, foi adotado um novo [sistema de _issues_](https://github.com/crabsolutions/2016.2-owla/issues), onde foram catalogados todos os _bugs_ e inconsistências encontrados na aplicação por qualquer um dos membros. Esse sistema foi bastante efetivo por permitir que os membros escolhessem quais problemas desejavam responder e com quem queriam parear, ou mesmo se não queriam parear. O ótimo resultado dessa prática pôde ser visto no fato de que 28 _issues_ já foram resolvidas. 

-------------------------

### 2. Fechamento da _Sprint_

| Histórias | Status |
| ------- | :----: |
| __[US1.2]__ Eu, como membro de uma sala, desejo buscar tópicos de meu interesse com o objetivo de contribuir com uma discussão  | :white_check_mark: |
| __[US1.3]__ Eu, como membro de uma sala, desejo buscar questões com o objetivo de sanar determinada dúvida | :white_check_mark: |
| __[US1.4]__ Eu, como membro de uma sala, desejo buscar perguntas baseado em marcadores com o objetivo de achar itens de forma mais rápida | :white_check_mark: |
| __[US4.3]__ Eu, como membro, desejo ativar o modo anônimo na aplicação com o objetivo de não revelar minha identidade | :x: |
| __[US7.1]__ Eu, como moderador de uma sala, desejo iniciar o modo apresentação para que a interação entre membros da tópico possa ser iniciada | :x: |
| __[US7.2]__ Eu, como membro de uma sala, desejo acompanhar uma apresentação de slides ao vivo para assimilar o conteúdo mais facilmente | :white_check_mark: |
| __[US7.3]__ Eu, como membro de uma sala, desejo perguntar no feed da página de um slide pois tenho duvida nesse determinado conteúdo | :white_check_mark: |
| __[US7.4]__ Eu, como membro de uma sala, desejo responder no feed da página de um slide para sanar determinada dúvida | :white_check_mark: |
| __[US7.5]__ Eu, como moderador de uma sala, desejo visualizar as perguntas e respostas mais favoritadas primeiro em cada página da apresentação com o objetivo de sanar as dúvidas mais relevantes | :x: |


* __Pontuação total:__ 65 pontos
* __Pontos Concluídos:__ 41 pontos

----------------------------------------

### 3. _Burndown Chart_

![burndown-sprint-2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-4/burndown.png)

É interessante notar que os pontos pararam de ser queimados aproximadamente no meio da _sprint_, pois representa as funcionalidades que a equipe não decidiu implementar e não conseguiu terminar. Porém, isso não significa que a equipe parou de trabalhar na aplicação. Como supracitado no relato, implementamos um novo [sistema de _issues_](https://github.com/crabsolutions/2016.2-owla/issues) para resolver _bugs_ que não foram mapeados no planejamento, não refletindo no _burndown_ portanto.

-------------------------

### 4. _Velocity_

![velocity-4](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-4/velocity.png)

-------------------------

### 5. Retrospectiva da _Sprint_

| Pontos Positivos | Pontos Negativos | Pontos de Melhoria |
| :--------------: | :--------------: | :----------------: |
| Pareamento flexível | O Luan foi para Espanha |  |
| Alocação flexível de histórias | Issues complexas demais |  |
| Amadurecimento do time |  |  |

-------------------------

### 6. Métricas Coletadas

#### 6.1. Cobertura de código e GPA

![gpa-cov](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-4/gpa.png)

#### 6.2. _Churn_ vs Complexidade de Código

![churn-vs](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-4/churn-complexity.png)

#### 6.3. Código duplicado e _Churn_

![c-d-c](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-4/general-metrics-1.png)
![c-d-c](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-4/general-metrics-2.png)
![c-d-c](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-4/general-metrics-3.png)

Devido a esforços de refatoração feitos nesta sprint, os arquivos de _controller_ tiveram uma redução de duplicação significativa, sendo que alguns destes arquivos entraram no nível aceitável definido no [plano de qualidade](https://github.com/fga-gpp-mds/2016.2-Time03-Owla/wiki/Plano-de-Gerenciamento-de-Qualidade).

### 6.4. Complexidade

![flog-1](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-4/flog-1.png)
![flog-2](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-4/flog-2.png)
![flog-3](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-4/flog-3.png)

Devido a esforços de refatoração feitos nesta sprint, os métodos de denúncia de questão e resposta tiveram seus scores diminuídos, de forma a levar seus valores a níveis aceitáveis. Além disso, outros três métodos permaneceram a níveis pouco acima do aceitável. De forma geral, a complexidade do código está excelente.

-------------------------

### 7. Quadro de Conhecimento

![conhecimento](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-4/conhecimento.png)
