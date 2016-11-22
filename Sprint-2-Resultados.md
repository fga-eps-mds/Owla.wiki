
### 1. Relato da _Sprint_

Essa sprint foi marcada pela adição de features que tinham como objetivo a interação entre usuários, além das perguntas e respostas. Isso consistiu de adicionar a opção de favoritar uma pergunta ou resposta, denunciar uma pergunta ou resposta e até mesmo remover um membro de uma sala por comportamento inadequado.

Além disso, houve a dívida técnica da sprint 1 de configurar o ambiente dos membros com o novo banco de dados que será utilizado para adotar a tecnologia realtime. Porém, mesmo nessa sprint, não foi alcançado o fechamento desta dívida, sendo repassada para a próxima sprint.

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

Além disso, houve o aumento de 2% na cobertura de código desde a sprint passada, consistindo um sólido avanço.

#### 6.2. _Churn_ vs Complexidade de Código

![churn-vs](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-2/churn-complexity.png)

De acordo com o [plano de qualidade](https://github.com/fga-gpp-mds/2016.2-Owla/wiki/Plano-de-Gerenciamento-de-Qualidade), um índice acima de 70 é aceitável. Portanto, temos um bom resultado na terceira _sprint_.

#### 6.3. Código duplicado e _Churn_

![c-d-c-1](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-2/general-metrics-1.png)
![c-d-c-2](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-2/general-metrics-2.png)

Nesta _sprint_ temos um bom resultado, visto que a maioria dos arquivos não possui nenhuma duplicação de código. Os arquivos que possuem um score de duplicação acima de 25 são arquivos de controller. Seguindo o princípio do framework Rails de convenção sobre configuração, estes arquivos contém uma estrutura básica, não indicando, assim, um mal resultado da métrica.

#### 6.4. Complexidade

![flog-1](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-2/flog-1.png)
![flog-2](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-2/flog-2.png)

Nesta sprint, tem-se um bom resultado geral. Percebe-se o aumento da complexidade de 2 arquivos que ultrapassa o valor aceitável definido no plano de qualidade. Isso os torna, portanto, centro de futuras refatorações para que voltem a ter um valor aceitável.

-------------------------

### 7. Quadro de Conhecimento

![conhecimento](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/sprint-2/conhecimento.png)
