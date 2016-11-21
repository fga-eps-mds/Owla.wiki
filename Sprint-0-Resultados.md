### 1. Relato da _Sprint_

A _sprint_ 0 começou após a apresentação da primeira _release_. Por isso, seu foco principal foi em refatorar a documentação de acordo com o _feedback_ dado no encontro. Porém, ainda assim houveram histórias relacionadas à código e programação, como a adaptação das entidades do sistema com o mecanismo de tempo real e a elaboração de testes de exclusão das próprias entidades.

Além disso, por ser a primeira _sprint_, foi um momento em que dojos foram elaborados para explicar aos membros de MDS o que significava a metodologia ágil e suas diferenças em relação à forma tradicional de desenvolvimento. Assim sendo, foi uma transição para os membros se adaptarem aos novos eventos e formas de desenvolvimento de _software_.

------------

### 2. Fechamento da _Sprint_

| Histórias | Status |
| ------- | :----: |
| Refatorar Plano de Custos e Relatório de Custos | :white_check_mark: |
| Refatorar Plano de Qualidade e Relatório de Extração das Métricas | :white_check_mark: |
| Refatorar Plano de Aquisições | :white_check_mark: |
| Refatorar Plano de Tempo | :white_check_mark: |
| Refatorar Diagrama de Casos de Uso | :white_check_mark: |
| Avaliar coerência dos relacionamentos explícitos no Diagrama de Classes com o código produzido na _release_ 1 | :white_check_mark: |
| Adicionar testes relacionados à exclusão de entidades | :white_check_mark: |
| Adaptar entidades do sistema com o mecanismo de atualização em tempo real | :white_check_mark: |
| Refatorar matriz de rastreabilidade | :white_check_mark: |

* __Pontuação total:__ 20 pontos
* __Pontos Concluídos:__ 20 pontos

-------------

### 3. _Burndown Chart_

![burndown-sprint-2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-0/burndown.png)

---------------

### 4. Velocity 

![burndown-sprint-2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-0/velocity.png)

-------------

### 5. Retrospectiva da _Sprint_

| Pontos Positivos | Pontos Negativos | Pontos de melhoria |
| :----: | :----: | :-----: |
| Pareamentos efetivos | Ausência de um dos membros | Não deixar pra última hora |
| Conclusão de todas as histórias | Incompatibilidade de horários dos pares | Mais respeito aos horários |
| Rotatividade do conhecimento | Tamanho da sprint | Mais foco nas reuniões |
| Produtividade nas reuniões | Standup diário não tão efetivo |  |

----------------

### 6. Métricas Coletadas

#### 6.1. Cobertura de Código e GPA

![gpa](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-0/gpa.jpg)

De acordo com o [plano de qualidade](https://github.com/fga-gpp-mds/2016.2-Owla/wiki/Plano-de-Gerenciamento-de-Qualidade), um resultado de GPA acima de 3 é aceitável. Portanto, temos um bom resultado na primeira _sprint_.
 
#### 6.2. _Churn_ vs Complexidade de Código

![churn](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-0/churn-complexity.png)

De acordo com o [plano de qualidade](https://github.com/fga-gpp-mds/2016.2-Owla/wiki/Plano-de-Gerenciamento-de-Qualidade), um _score_ acima de 70 é aceitável. Portanto, temos um bom resultado na primeira _sprint_.

#### 6.3. Complexidade, Código Duplicado e _Churn_
 
![general-1](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-0/general-metrics-1.png)
![general-2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-0/general-metrics-2.png)
![general-3](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-0/general-metrics-3.png)

Nessas métricas, deve-se estabelecer uma análise mais cuidadosa. Para isso, cada métrica vai ser avaliada individualmente. Antes, porém, deve-se comentar que as métricas de _churn_ deve ser avaliada indivualmente de acordo com o sentimento da equipe em relação ao arquivo em questão. Isso porque, quantidade de vezes que um arquivo foi alterado PODE identificar uma lógica mal-escrita, porém pode ser apenas parte natural do processo de desenvolvimento. Por conta disso, no plano não foram definidos valores exatos para aceitar essa métrica e a equipe deve debater sobre os arquivos para analisar se o mesmo está mal escrito ou apenas sendo incrementado.

- Complexity: De acordo com o plano, a complexidade deve ter um índice menor que 25. Tirando os arquivos de teste, que não são avaliados no CodeClimate, tem-se um bom resultado nessa _sprint_. Poucos arquivos superam o índice de 25. 

- Duplication: De forma análoga à métrica acima, um índice aceitável para a duplicação é um menor que 25. Tirando os arquivos de teste, que não são avaliados no CodeClimate, nessa _sprint_ temos bons resultados. A maioria dos arquivos contém um valor inferior ao que é definido como aceitável.

------------

### 7. Quadro de Conhecimento

![conhecimento-sprint-1](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/quadro-conhecimento-sprint-1.png)