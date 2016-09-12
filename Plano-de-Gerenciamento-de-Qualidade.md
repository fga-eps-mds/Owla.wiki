# Plano de Gerenciamento de Qualidade

##Histórico de Revisão
| Data | Versão | Descrição | Autor |
| :----:| :----: | :---- | :----|
| 27/08/2016 | 0.0 | Criação das seções 1, 2, 3 e 4 | Luan Guimarães |
| 03/09/2016 | 0.1 | Criação das seções 5 e 6 | Luan Guimarães |


##Objetivo do Documento

A finalidade deste documento é descrever decisões que dizem respeito ao planejamento, a garantia e o controle de qualidade do produto de software proposto. Neste âmbito, será apresentada uma discussão sobre o processo de Gerenciamento de Qualidade, assim como a definição das métricas escolhidas, os intervalos de qualidade aceitáveis e quais as ferramentas a equipe utilizará para auxiliar no cumprimento das expectativas em relação a qualidade.  


##Gerenciamento da Qualidade

O gerenciamento da qualidade é a definição, uso, monitoramento, registro e avaliação de requisitos e/ou padrões de qualidade. Com base nos resultados obtidos nestas atividades, propõe-se mudanças necessárias para atingir a qualidade desejada (PMBOK, 2014. p227).  

A partir desta definição e tendo em vista o escopo do presente projeto, o gerenciamento de qualidade levará em conta uma série de padrões de qualidade que guiarão a equipe por todas as fases baseando tomadas de decisões estratégicas.  


##Processo de Gerenciamento da Qualidade

O gerenciamento da qualidade do projeto engloba os processos e as atividades da que determinam as políticas de qualidade, assim como os objetivos e as responsabilidades. Por conseguinte, projeto deve satisfazer plenamente as necessidades sobre as quais foi elaborado.  

O PMBoK apresenta uma série de definições referentes aos processos contidos no gerenciamento de qualidade de um produto. Podemos visualizar o momento adequado de cada um deles na Tabela 1.  

| Iniciação | Planejamento | Execução | Monitoramento e controle | Encerramento |
| :----: | :----: | :----: | :----: | :----: |
| - | Planejar o Gerenciamento da qualidade | Realizar a Garantia da Qualidade | Realizar o controle da qualidade | - |


* **Planejar o Gerenciamento da Qualidade** — O processo de identificação dos requisitos e/ou padrões da qualidade do projeto e de todas as suas entregas, além da documentação de como o projeto demonstrará a coerência e conformidade com os requisitos de qualidade.  


* **Realizar a Garantia da Qualidade** — O processo de auditoria dos requisitos de qualidade e dos resultados das medições do controle de qualidade para garantir o uso dos padrões de qualidade e das definições operacionais apropriadas.  


* **Realizar o Controle da Qualidade** — O processo de monitoramento e registro dos resultados da execução das atividades de qualidade  para avaliar o desempenho e recomendar as mudanças necessárias.  

##Métricas de Qualidade

Essa seção descreve as métricas que serão aplicadas ao projeto como padrão de qualidade.  

Para cada métrica será dada uma descrição do que é a métrica, seus respectivos indicadores interpretativos, os resultados esperados para o projeto e as melhorias propostas para reverter quadros desfavoráveis, isto é, possíveis medidas que a equipe deve tomar para obter índices positivos quando estes estiverem comprometidos.  


Métrica
Cobertura de código
Descrição
é a porcentagem de quanto do código é coberto pela suíte de testes
Indicadores
0% até 100%
Resultados aceitáveis
maior ou igual a 30% para a Release 1 e 90% ou mais para a Release 2
Melhorias sugeridas
incentivar a criação de novos testes
realizar treinamentos na ferramenta de testes
dedicar uma ou mais reuniões aos sábados para criar testes




Métrica
Flog
Descrição
mede a complexidade, é como a métrica ABC (agrega o número de atribuições,
branches e condicionais em uma unidade de código) mas específica para Ruby.
Indicadores
crescente, começando no 0
Resultados aceitáveis
abaixo de 25
Melhorias sugeridas
a solução mais comum é Extrair Método. Mas dependendo do problema, cabe uma Remodelagem do Domínio


Métrica
Flay
Descrição
identifica duplicação de código e similaridades estruturais, ou seja, árvores
sintáticas iguais e código que só difere de outro por identificadores específicos
Indicadores
crescente, começando no 0
Resultados aceitáveis
abaixo de 25
Melhorias sugeridas
aplicar o princípio DRY (every piece of knowledge must have a single,
unambiguous, authoritative representation within a system.)
Informações extras
Algumas duplicações são aceitáveis, como por exemplo controladoras
simples do Rails. É melhor deixar a duplicação lá do que inventar código difícil de ler
simplesmente por eliminar a duplicação


Métrica
Churn
Descrição
Informa a quantidade de vezes que um arquivo foi modificado
durante o desenvolvimento do projeto. Arquivos muito voláteis tendem a
ser mais problemáticos.
Indicadores
O número de vezes que aquele arquivo foi alterado (de 1 até n)
Resultados aceitáveis
Depende do tipo de arquivo
Melhorias sugeridas
Depende do tipo de arquivo
Informações extras
Simplesmente o número de vezes que um arquivo foi alterado
não tem informações o suficiente sobre a causa das modificações. Por exemplo,
um arquivo de configuração ou um README tende a ser modificado bastante, mas
não necessariamente é uma coisa ruim.


Métrica
Churn x Complexity
Descrição
É uma comparação direta entre o Churn e a Complexidade.
Indicadores
O resultado é um gráfico plotado Churn x Complexity.
Quadrante superior direita: alta complexidade e alto churn
Quadrante superior esquerda: alta complexidade e baixo churn
Quadrante inferior direita: baixa complexidade e alto churn
Quadrante inferior esquerda: baixa complexidade e baixo churn
Resultados aceitáveis
Geralmente quadrantes inferiores
Melhorias sugeridas
Quadrante superior direita: refatoração visando melhorar a manutenibilidade
Quadrante superior esquerda: melhorias sugeridas do Flog
Quadrante inferior direita: depende do tipo do arquivo.


Métrica
GPA
Descrição
é uma média ponderada das análises de complexidade
Indicadores
De A até F, com A = 4.0 e F = 0.0
Resultados aceitáveis
Maior ou igual a 3.0
Melhorias sugeridas
Depende de quais classes foram acusadas e por quê


Métrica
Bad Smells
Descrição
Pontos do código onde pode ser difícil de ler, manter ou evoluir. Reek Code Smells
Indicadores
Trechos de código onde bad smells foram identificados.
Resultados aceitáveis
Depende dos bad smells presentes. Geralmente, nenhum bad smell é aceitável.
Melhorias sugeridas
A eliminação dos bad smells.

5. Referências


Um Guia Do Conhecimento Em Gerenciamento de Projetos - Guia PMBOK (PMI). Quinta Edição, 2014.
