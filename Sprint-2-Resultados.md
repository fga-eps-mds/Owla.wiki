
### 1. Relato da _Sprint_


-------------------------

### 2. Fechamento da _Sprint_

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
     <th rowspan="5">[US2.1]</th> 
  </tr>
  <tr>
    <td>Criar método para banir membro</td>
    <th>:white_check_mark:</th>
  </tr>

   <tr>
    <td>Criar dropdown na pergunta e resposta com opção de banir membro</td>
    <th>:white_check_mark:</th>
  </tr>

 <tr>
    <td>Criar lista de membros banidos da sala</td>
    <th>:white_check_mark:</th>
  </tr>

  <tr>
    <td>Criar opção de reintegrar o membro na sala na lista de membros banidos para cada usuário</td>
    <th>:white_check_mark:</th>
  </tr>

 <th rowspan="3">[US3.1]</th>
  </tr>
  <tr>
    <td>Criar botão de favoritar pergunta</td>
    <th>:white_check_mark:</th>
  </tr>

   <tr>
    <td>Adaptar método para atualizar a lista de perguntas quando o usuário atualizar a página</td>
    <th>:white_check_mark:</th>
  </tr>

<th rowspan="2">[US5.1]</th>
  </tr>
  <tr>
    <td>Criar opção para criação de marcadores em uma pergunta</td>
     <th>:white_check_mark:</th>
  </tr>

<th rowspan="2">[US5.2]</th>
  </tr>
  <tr>
    <td>Criar opção para edição de marcadores</td>
    <th>:white_check_mark:</th>
  </tr>

<th rowspan="2">[US5.3]</th>
  </tr>
  <tr>
    <td>Criar permissão de edição e remoção para o moderador de sala</td>
    <th>:white_check_mark:</th>
  </tr>

 <th rowspan="2">[US5.4]</th>
  </tr>
  <tr>
    <td>Criar opção para remoção de um marcador na lista de marcadores</td>
    <th>:white_check_mark:</th>
  </tr>

 <th rowspan="3">[US8.1]</th>
  </tr>
  <tr>
    <td>Criar opção de denunciar pergunta</td>
    <th>:white_check_mark:</th>
  </tr>
<tr>
    <td>Restringir unicidade de denúncia por usuário em uma pergunta</td>
    <th>:white_check_mark:</th>
  </tr>

 <th rowspan="3">[US8.2]</th>
  </tr>
  <tr>
    <td>Criar opção de denunciar resposta</td>
    <th>:white_check_mark:</th>
  </tr>
<tr>
    <td>Restringir unicidade de denúncia por usuário em uma resposta</td>
    <th>:white_check_mark:</th>
  </tr>

<th rowspan="2">[TS10.1]</th>
  </tr>
  <tr>
    <td>Configurar ambiente dos membros com o novo banco de dados</td>
    <th>:x:</th>
  </tr>

<th rowspan="4">[TS10.2]</th>
  </tr>
  <tr>
    <td>Transferir formulário de criação das perguntas para a show do tópico</td>
    <th>:white_check_mark:</th>
  </tr>

 <tr>
    <td>Refatorar código do websocket</td>
    <th>:white_check_mark:</th>
  </tr>

 <tr>
    <td>Editar resposta e pergunta em tempo real</td>
    <th>:white_check_mark:</th>
  </tr>

</table>

</body>
</html>

**Pontos da _Sprint_:** 38

**Pontos Concluídos:** 33

-------------------------

### 3. _Burndown Chart_

![burndown-sprint-2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-2/burndown.png)

-------------------------

### 4. _Velocity_

![velocity-2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/sprint-2/velocity.png)

-------------------------

### 5. Retrospectiva da _Sprint_

| Pontos Positivos | Pontos Negativos | Pontos de Melhoria |
| :--------------: | :--------------: | :----------------: |
| Pareamentos físicos mais frequentes | Política de desenvolvimento imatura | Desenvolver cada funcionalidade com seu teste |
| | Pareamento MDS/MDS não foi efetivo | Evitar ao máximo pareamento MDS-MDS |
| | _Stand ups_ não efetivos | Desenvolvimento de uma nova política de _stand ups_ |

-------------------------

### 6. Métricas Coletadas

#### 6.1. Cobertura de código e GPA

![gpa-cov](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-2/gpa.png)

De acordo com o [plano de qualidade](https://github.com/fga-gpp-mds/2016.2-Owla/wiki/Plano-de-Gerenciamento-de-Qualidade), um resultado de GPA acima de 3 é aceitável. Portanto, temos um bom resultado na terceira _sprint_.

#### 6.2. _Churn_ vs Complexidade de Código

![churn-vs](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-2/churn-complexity.png)

De acordo com o [plano de qualidade](https://github.com/fga-gpp-mds/2016.2-Owla/wiki/Plano-de-Gerenciamento-de-Qualidade), um índice acima de 70 é aceitável. Portanto, temos um bom resultado na terceira _sprint_.

#### 6.3. Complexidade, código duplicado e _churn_

![c-d-c](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-2/general-metrics-1.png)
![c-d-c](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-2/general-metrics-2.png)
![c-d-c](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-2/general-metrics-3.png)
![c-d-c](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-2/general-metrics-4.png)

- Complexity: Mantendo o desempenho das _sprints_ anteriores, tem-se um bom desempenho aqui com a maioria dos arquivos com índice abaixo de 25.

- Duplication: Mantendo o desempenho das _sprints_ anteriores, tem-se um bom desempenho aqui com a maioria dos arquivos com índice abaixo de 25.

-------------------------

### 7. Quadro de Conhecimento



