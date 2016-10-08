# Extração de Métricas

## __1. Iteração 0__

Nesta iteração não foram coletadas métricas pelo fato de não haver codificação nesta iteração, e, de acordo com o plano de gerenciamento de qualidade, as métricas coletadas estão somente relacionadas à análise estática de código.

## __2. Iteração 1__

Pelo mesmo motivo da iteração anterior, não houve coleta de métricas nesta iteração.

## __3. Iteração 2__

Nesta iteração foram implementados dois casos de uso (__UC01 - Realizar Login__ e __UC02 - Manter Membro__), porém não foram coletadas as métricas relacionadas ao código escrito nesta iteração, pelo fato de que o objetivo desta iteração era produzir um código funcional que seria refatorado na iteração seguinte.

## __4. Iteração 3__

Abaixo se encontram as métricas relativas à iteração 3, no qual foram elaborados os seguintes casos de uso:
* __UC03 - Manter Sala__
* __UC04 - Manter Pergunta__
* __UC12 - Manter Resposta__
* __UC14 - Cadastrar em Sala__
* __UC16 - Manter Tópico__

#### __4.1. Cobertura de Código e GPA__
![code-climate](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/coverage.png)

Ao final da iteração 3, a cobertura de código chegou a 75%. O resultado aceitável para esta métrica ao fim da primeira _release_ era de 30%, portanto o resultado final superou positivamente o esperado.

Ao fim da primeira _release_, o _score_ relativo ao GPA terminou em 3.84, valor este que está dentro dos indicadores aceitáveis para esta métrica. Mesmo com o valor estando dentro dos indicadores aceitáveis, serão alocados esforços para que este indicador alcance, durante a segunda _release_, seu valor máximo (4.0), com o objetivo de expressar um nível de qualidade alto do projeto.

Como esta métrica é um apanhado geral das a serem coletadas (e de outras que não serão coletadas neste projeto), é necessário, para se obter um _score_ dentro dos valores aceitáveis, monitorar atentamente as outras métricas.


#### **4.2. _Churn_ vs. Complexidade de código**
![code-climate](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/churn-vs-compl.png)

Ao fim da primeira _release_, alguns arquivos (principalmente arquivos que correspondem a testes unitários e funcionais do sistema) permaneceram no quadrante superior direito, indicando que estes foram largamente modificados e possuem uma complexidade alta. A partir da _sprint_ 0 da segunda _release_ esforços serão alocados com o objetivo de trazer estes arquivos ao quadrante inferior esquerdo, onde a complexidade é baixa e o número de modificações também é baixo.


#### **4.3. Complexidade, código duplicado e _churn_**
![metricas-1](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/files.png)

Houveram alguns arquivos que apresentaram uma complexidade acima do aceitável especificado no [plano de gerenciamento de qualidade](https://github.com/fga-gpp-mds/2016.2-Time03-Owla/wiki/Plano-de-Gerenciamento-de-Qualidade). Como explicado na métrica anterior, esforços serão alocados a partir da _sprint_ 0 da segunda _release_ para melhorar o _score_ destes arquivos.

Em relação à duplicação de código, houveram algumas estruturas similares encontradas pela ferramenta _Code Climate_. Estas estruturas foram encontradas principalmente em arquivos de _controllers_. Neste caso, essas estruturas terão que permanecer duplicadas, pelo fato de que o custo-benefício para realizar um esforço de refatoração destes arquivos e remoção dessas duplicações será muito baixo, e, também, caso sejam realizados, há a possibilidade da coesão da aplicação se tornar alta demais.

Já em relação a outros arquivos em que foram encontradas duplicações, as notas dadas a alguns destes arquivos superaram o valor aceitável para a métrica, que é 25 (por exemplo, há arquivos que estão com um _score_ de 103). A partir da _sprint_ 0 da segunda _release_ será alocado um esforço de refatoração destes arquivos, com o objetivo de levá-los ao patamar aceitável desta métrica. 

Houveram alguns arquivos que apresentaram um número alto de modificações, porém, em alguns destes arquivos, há a necessidade de uma constante modificação durante o projeto. Ainda assim, deve haver um esforço para a diminuição da quantidade de modificações que estes arquivos tem, com o intuito de levar estes indicadores aos seus níveis aceitáveis.