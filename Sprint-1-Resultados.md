------

[1. Relato da _Sprint_](#1-relato-da-sprint)

[2. Fechamento da _Sprint_](#1-fechamento-da-sprint)

[3. _Burndown_](#2-burndown)

[4. _Velocity_](#3-velocity)

[5. Retrospectiva](#4-retrospectiva)

[6. Métricas](#6-métricas)

[7. Quadro de Conhecimento](#5-quadro-de-conhecimento)



------

## 1. Relato da _Sprint_

## 2. Fechamento da _Sprint_

<html>
<head>
<style>
table, th, td {
    border: 1px solid black;
    border-collapse: collapse;
}
th, td {
    padding: 5px;
    text-align: left;
}
</style>
</head>
<body>


<table style="width:100%">
  <tr>
    <th>História</th>
    <th>Tarefa</th>
    <th>Status</th>
  </tr>
 
 <tr>
     <th rowspan="6">[TS10.1]</th> 
  </tr>
  <tr>
    <td>Configurar novo banco de dados com o Postgres</td>
    <th>Concluída</th>
  </tr>

   <tr>
    <td>Configurar Redis com o objetivo de adaptar a arquitetura de banco de dados</td>
    <th>Concluída</th>
  </tr>

 <tr>
    <td>Configurar ambiente dos membros com o novo banco de dados</td>
    <th>Concluída</th>
  </tr>

  <tr>
    <td>Refatorar o documento de arquitetura</td>
    <th>Concluída</th>
  </tr>

  <tr>
    <td>Refatorar código para adaptar o sistema para a atualização em tempo real</td>
    <th>Concluída</th>
  </tr>


 <tr>
     <th rowspan="3">[TS10.3]</th> 
  </tr>
  <tr>
    <td>Configurar integrações com o Github, Travis e Code Climate</td>
    <th>Concluída</th>
  </tr>

   <tr>
    <td>Criar canais de discussão</td>
    <th>Concluída</th>
  </tr>

<th rowspan="7">[US2.2]</th>
  </tr>
  <tr>
    <td>Criar botão para moderar resposta</td>
     <th>Concluída</th>
  </tr>

  <tr>
    <td>Criar permissão de visualização do botão de moderação somente para o moderador de sala</td>
     <th>Concluída</th>
  </tr>


<tr>
    <td>Substituir conteúdo da resposta por uma mensagem de aviso para os integrantes</td>
     <th>Concluída</th>
  </tr>

  <tr>
    <td>Criar testes para a permissão de visualização do botão</td>
     <th>Concluída</th>
  </tr>

  <tr>
    <td>Criar testes para o botão de moderação de resposta</td>
     <th>Concluída</th>
  </tr>

  <tr>
    <td>Criar testes para a substituição do conteúdo da resposta</td>
     <th>Concluída</th>
  </tr>

<tr>
     <th rowspan="7">[US2.3]</th> 
  </tr>
  <tr>
    <td>Criar botão para moderar pergunta</td>
    <th>Concluída</th>
  </tr>

   <tr>
    <td>Criar permissão de visualização do botão de moderação somente para o moderador de sala</td>
    <th>Concluída</th>
  </tr>

 <tr>
    <td>Substituir conteúdo da pergunta por uma mensagem de aviso para os integrantes </td>
    <th>Concluída</th>
  </tr>

  <tr>
    <td>Criar testes para a permissão de visualização do botão</td>
    <th>Concluída</th>
  </tr>

  <tr>
    <td> Criar testes para o botão de moderação de pergunta</td>
    <th>Concluída</th>
  </tr>

<tr>
    <td> Criar testes para a substituição do conteúdo da pergunta</td>
    <th>Concluída</th>
  </tr>

<tr>
     <th rowspan="6">[US4.1]</th> 
  </tr>
  <tr>
    <td>Alterar o autor da mensagem na visualização da mensagem por outros usuários, exceto o moderador de sala e o próprio usuário</td>
    <th>Concluída</th>
  </tr>

 <tr>
    <td>Mostrar indicador de resposta em anonimato para o autor da resposta e para o moderador </td>
    <th>Concluída</th>
  </tr>

  <tr>
    <td>Criar testes para o checkbox de marcação de resposta em anonimato</td>
    <th>Concluída</th>
  </tr>

  <tr>
    <td> Criar testes para a alteração da mensagem para outros usuários</td>
    <th>Concluída</th>
  </tr>

<tr>
    <td> Criar testes para o indicador de resposta em anonimato para o autor da resposta e para o moderador  </td>
    <th>Concluída</th>
  </tr>


<tr>
     <th rowspan="7">[US4.2]</th> 
  </tr>
  <tr>
    <td>Criar checkbox para marcação de pergunta em anonimato</td>
    <th>Concluída</th>
  </tr>

   <tr>
    <td>Alterar o autor da mensagem na visualização da mensagem por outros usuários, exceto o moderador de sala e o próprio usuário</td>
    <th>Concluída</th>
  </tr>

 <tr>
    <td>Criar testes para o checkbox de marcação de pergunta em anonimato </td>
    <th>Concluída</th>
  </tr>

  <tr>
    <td>Criar testes para a alteração da mensagem para outros usuários</td>
    <th>Concluída</th>
  </tr>

  <tr>
    <td> Mostrar indicador de pergunta em anonimato para o autor da pergunta e para o moderador</td>
    <th>Concluída</th>
  </tr>

<tr>
    <td> Testar indicador de pergunta em anonimato para o autor da pergunta e para o moderador  </td>
    <th>Concluída</th>
  </tr>



</table>

</body>
</html>

**Pontos Planejados:** 39

**Pontos Concluídos:** 39

## 3. _Burndown Chart_

![burndown-sprint-1](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/burndown-sprint-1.png)

## 4. _Velocity_
## 5. Retrospectiva da _Sprint_

| Pontos Positivos | Pontos Negativos | Pontos de Melhoria |
| :--------------: | :--------------: | :----------------: |
| Produtividade da equipe | Gerenciamento do tempo | Melhor divisão dos pontos das tasks | 
| Disposição da equipe | Nova política de _standups_ | Melhorar política de _standups_ |
| | Atrasos | Melhor divisão das tarefas para a equipe |

## 6. Métricas Coletadas


### 6.1. Cobertura de código e GPA

![gpa-cov](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-1/gpa-sprint-1.png)

### 6.2. _Churn_ vs. Complexidade de Código

![churn-vs](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-1/churn-vs-complexity-sprint-1.png)

### 6.3. Complexidade, código duplicado e _churn_

![c-d-c](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-1/general-sprint-1.png)
![c-d-c](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-1/general-2-sprint-1.png)
![c-d-c](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-1/general-3-sprint-1.png)
![c-d-c](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-1/general-4-sprint-1.png)

## 7. Quadro de Conhecimento

![conhecimento-sprint-1](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/quadro-conhecimento-sprint-1.png)

