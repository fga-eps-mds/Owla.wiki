# Plano de Gerenciamento de Qualidade

##Histórico de Revisão
| Data | Versão | Descrição | Autor |
| :----:| :----: | :---- | :----|
| 27/08/2016 | 0.1 | Criação das seções 1, 2, 3 e 4 | Luan Guimarães |
| 03/09/2016 | 0.2 | Criação das seções 5 e 6 | Luan Guimarães |


##1. Objetivo do Documento

A finalidade deste documento é descrever decisões que dizem respeito ao planejamento, a garantia e o controle de qualidade do produto de software proposto. Neste âmbito, será apresentada uma discussão sobre o processo de Gerenciamento de Qualidade, assim como a definição das métricas escolhidas, os intervalos de qualidade aceitáveis e quais as ferramentas a equipe utilizará para auxiliar no cumprimento das expectativas em relação a qualidade.  


##2. Gerenciamento da Qualidade

O gerenciamento da qualidade é a definição, uso, monitoramento, registro e avaliação de requisitos e/ou padrões de qualidade. Com base nos resultados obtidos nestas atividades, propõe-se mudanças necessárias para atingir a qualidade desejada (PMBOK, 2014. p227).  

A partir desta definição e tendo em vista o escopo do presente projeto, o gerenciamento de qualidade levará em conta uma série de padrões de qualidade que guiarão a equipe por todas as fases baseando tomadas de decisões estratégicas.  


##3. Processo de Gerenciamento da Qualidade

O gerenciamento da qualidade do projeto engloba os processos e as atividades da que determinam as políticas de qualidade, assim como os objetivos e as responsabilidades. Por conseguinte, projeto deve satisfazer plenamente as necessidades sobre as quais foi elaborado.  

O PMBoK apresenta uma série de definições referentes aos processos contidos no gerenciamento de qualidade de um produto. Podemos visualizar o momento adequado de cada um deles na Tabela 1.  

| Iniciação | Planejamento | Execução | Monitoramento e controle | Encerramento |
| :----: | :----: | :----: | :----: | :----: |
| - | Planejar o Gerenciamento da qualidade | Realizar a Garantia da Qualidade | Realizar o controle da qualidade | - |


* **Planejar o Gerenciamento da Qualidade** — O processo de identificação dos requisitos e/ou padrões da qualidade do projeto e de todas as suas entregas, além da documentação de como o projeto demonstrará a coerência e conformidade com os requisitos de qualidade.  


* **Realizar a Garantia da Qualidade** — O processo de auditoria dos requisitos de qualidade e dos resultados das medições do controle de qualidade para garantir o uso dos padrões de qualidade e das definições operacionais apropriadas.  


* **Realizar o Controle da Qualidade** — O processo de monitoramento e registro dos resultados da execução das atividades de qualidade  para avaliar o desempenho e recomendar as mudanças necessárias.  

##4. Métricas de Qualidade

Essa seção descreve as métricas que serão aplicadas ao projeto como padrão de qualidade.  

Para cada métrica será dada uma descrição do que é a métrica, seus respectivos indicadores interpretativos, os resultados esperados para o projeto e as melhorias propostas para reverter quadros desfavoráveis, isto é, possíveis medidas que a equipe deve tomar para obter índices positivos quando estes estiverem comprometidos.  



###4.1. Cobertura de código
####Descrição
Valor percentual que mede quanto do código é coberto pelos testes automatizados
####Indicadores
O indicador vai de 0% para um software não testado até 100% para um software testado completamente, o que não significa que não existem falhas não testadas e sim que para cada linha há ao menos um teste que a executa.
####Resultados aceitáveis
Maior ou igual a 30% para a Release 1 e 90% ou mais para a Release 2
####Melhorias sugeridas
* incentivar a criação de novos testes
* realizar treinamentos na ferramenta de testes
* dedicar uma ou mais reuniões aos sábados para criar testes



###4.2. Flog
####Descrição
Mede a complexidade do código. Verifica o número de atribuições, ramificações e condicionais
para uma unidade unidade de código.
####Indicadores
Graduação crescente começando no 0 para códigos com baixíssima complexidade.
####Resultados aceitáveis
Os resultados devem apresentar índices abaixo de 25, o que indica um código com complexidade moderadamente baixa.
###Melhorias sugeridas
A solução mais comum é tornar aquele trecho um método. Obviamente, dependendo da situação, uma refatoração mais robusta é necessária. Nessas ocasiões, o time de GPP deve intervir e resolver rapidamente o problema, explicando a situação para que não se repita.


###4.3. Flay
####Descrição
Procura por duplicações de código e similaridades estruturais, isto é, árvores
sintáticas iguais ou com pequenas alterações pontuais.
####Indicadores
Graduação crescente começando no 0 para códigos com baixíssima duplicação de código.
####Resultados aceitáveis
Os resultados devem apresentar índices abaixo de 25, o que indica um código com pouquíssima duplicação de código e potencialmente manutenível.
####Melhorias sugeridas
Deve-se unificar códigos ambíguos em helpers ou outros tipos de métodos de forma que o código fique limpo e manutenível.  
Logicamente, algumas duplicações podem e devem ser toleradas, isto é, se tratando de um framework com uma estrutura relativamente rígida, por vezes, duplicações como controladoras devem ser mantidas para facilitar a compreensão da estrutura como um todo e não inventar um código complexo para unificar dois elementos duplicados.


###4.4. Churn
####Descrição
Quantifica o número de vezes que um arquivo sofreu alterações. Essa avaliação é importante quando a premissa básica para arquivos altamente voláteis é: tendem a apresentar uma quantidade maior de erros e correções.
####Indicadores
O número de vezes que aquele arquivo foi alterado (de 1 até n). Quando n é um valor muito elevado, este arquivo pode estar sendo um gargalo no desenvolvimento da aplicação que deve ser corrigido.
####Resultados aceitáveis
Não há uma regra estabelecida, por exemplo, um arquivo de configuração pode ser alterado várias vezes. Entretanto, verificado que o arquivo não corresponde a essas características excepcionais, um valor de n muito maior pode indicar uma falha de conhecimento técnico da equipe.
####Melhorias sugeridas
* Realizar diagrama de causa e efeito para encontrar a raiz do problema
* Promover treinamentos se a causa for limitações de conhecimento técnico


###4.5. Churn x Complexidade
####Descrição
É uma comparação visual entre o Churn e a Complexidade.
####Indicadores
O resultado dessa comparação pode ser apresentado em formato de tabela em um plano cartesiano cujos eixos seriam exatamente as métricas: Churn x Complexidade;
* i.  Quadrante superior direita: alta complexidade e alto churn
* ii. Quadrante superior esquerda: alta complexidade e baixo churn
* iii.Quadrante inferior direita: baixa complexidade e alto churn
* iv. Quadrante inferior esquerda: baixa complexidade e baixo churn

####Resultados aceitáveis
Permanecer sempre que for possível nos quadrantes inferiores, sendo que o aceitável é um _score_ acima de 70.

####Melhorias sugeridas
* i. refatoração visando melhorar a manutenibilidade
* ii. melhorias sugeridas do Flog
* III. depende do tipo do arquivo


###4.6. GPA
####Descrição
É uma média ponderada das análises de complexidade.
#### Indicadores
* i. De A até F, com A = 4.0 e F = 0.0

#### Resultados aceitáveis
Maior ou igual a 3.0
#### Melhorias sugeridas
Como essa métrica é baseada nas métricas previamente descritas (e outras que não serão coletadas), será necessário fazer o _tracking_ das classes e métodos que não possuem um resultado aceitável e, com base nisso, realizar esforços de refatoração do código em cima destes arquivos.

### 5. Referências


Um Guia Do Conhecimento Em Gerenciamento de Projetos - Guia PMBOK (PMI). Quinta Edição, 2014.
