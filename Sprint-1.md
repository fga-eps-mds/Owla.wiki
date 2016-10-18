## 1. _Sprint Backlog_

Essa sprint tem como o foco:

1. A atualização em tempo real, no qual serão adaptadas as entidades com mecanismo de atualização em tempo real;
2. A moderação de sala;
3. A implementação do modo anônimo, onde permitirá que o usuário possa realizar perguntas sem ser identificado por outros usuários. 

### Papéis

* _Product Owner_: Jéssica Cristina
* _Scrum Master_: Victor Navarro

<html>
<head>
<style>
table, th, td {
    border: 1px solid black;}
</style>
</head>
<body>

<table>
  <tr>
    <th>Feature</th>
    <th>História</th>
    <th>Tarefas</th>
    <th>Pontos das tarefas</th>
    <th>Pontos da história</th>
    <th>Membros Alocados</th>
  </tr>
  <tr>
    <td rowspan="7"><strong>[FT10]</strong> Atualização em tempo real</td>
    <td rowspan="5"><strong>[TS10.1]</strong> Adaptar entidades com o mecanismo de atualização em tempo real</td>
    <td><strong>[T10.1.1]</strong> Configurar novo banco de dados com o Postgres</td>
    <td>1</td>
    <td rowspan="5">13</td>
    <td rowspan="5">Luan e M.Richard</td>
  </tr>
  <tr>
    <td><strong>[T10.1.2]</strong> Configurar Redis com o objetivo de adaptar a arquitetura de banco de dados</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T10.1.3]</strong> Configurar ambiente dos membris com o novo banco de dados</td>
    <td>5</td>
  </tr>
  <tr>
    <td><strong>[T10.1.4]</strong> Refatorar o documento de arquitetura</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T10.1.5]</strong> Refatorar código para adaptar o sistema para atualização em tempo real</td>
    <td>1</td>
  </tr>
<tr>

    <td rowspan="2"><strong>[TS10.3]</strong> Configurar Slack</td>
    <td><strong>[T10.3.1]</strong> Configurar integrações com o GitHub, Travis e Code Climate</td>
    <td>1</td>
    <td rowspan="2">2</td>
    <td rowspan="2">Vitor e Thalisson</td>
  </tr>
  <tr>
    <td><strong>[T10.3.2]</strong> Criar canais de discussão</td>
    <td>1</td>
  </tr>
   <tr>
    <td rowspan="12"><strong>[FT02]</strong> Moderar Sala</td>
    <td rowspan="6"><strong>[US2.2]</strong> Eu, como moderador de uma sala, desejo remover uma resposta pois esta contém alguma informação inapropriada ao ambiente</td>
    <td><strong>[T2.2.1]</strong> Criar botão para moderar resposta</td>
    <td>1</td>
    <td rowspan="6">6</td>
    <td rowspan="6">M.Bernardo e Álax</td>
  </tr>
  <tr>
    <td><strong>[T2.2.2]</strong> Criar permissão de visualização do botão de moderação somente para o moderador de sala</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T2.2.3]</strong> Substituir conteúdo da resposta por uma mensagem de aviso para os integrantes</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T2.2.4]</strong> Criar testes para a permissão de visualização do botão</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T2.2.5]</strong> Criar testes para o botão de moderação de resposta</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T2.2.6]</strong> Criar testes para a substituição do conteúdo da resposta</td>
    <td>1</td>
  </tr>
 
   <td rowspan="6"><strong>[US2.3]</strong> Eu, como moderador de uma sala, desejo excluir uma pergunta inadequada com o objetivo de regular o conteúdo abordado</td>
    <td><strong>[T2.3.1]</strong> Criar botão para moderar resposta</td>
    <td>1</td>
    <td rowspan="6">6</td>
    <td rowspan="6">Victor e Lucas</td>
  </tr>
  <tr>
    <td><strong>[T2.3.2]</strong> Criar permissão de visualização do botão de moderação somente para o moderador de sala</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T2.3.3]</strong> Substituir conteúdo da resposta por uma mensagem de aviso para os integrantes</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T2.3.4]</strong> Criar testes para a permissão de visualização do botão</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T2.3.5]</strong> Criar testes para o botão de moderação de resposta</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T2.3.6]</strong> Criar testes para a substituição do conteúdo da resposta</td>
    <td>1</td>
  </tr>

   <td rowspan="12"><strong>[FT04]</strong> Modo anônimo</td>
    <td rowspan="6"><strong>[US4.1]</strong> Eu, como membro de uma sala, desejo responder uma pergunta em anonimato pois não quero que outros membros saibam que realizei tal resposta</td>
    <td><strong>[T4.1.1]</strong> Criar checkbox para marcação de resposta em anonimato</td>
    <td>1</td>
    <td rowspan="6">6</td>
    <td rowspan="6">Jéssica e M.Joranhezon</td>
  </tr>
   <tr>
    <td><strong>[T4.1.2]</strong> Alterar o autor da mensagem na visualização da mensagem por outros usuários, exceto o moderador de sala e o próprio usuário</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T4.1.3]</strong> Mostrar indicador de resposta em anonimato para o autor da resposta e para o moderador</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T4.1.4]</strong> Criar testes para o checkbox de marcação de resposta em anonimato</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T4.1.5]</strong> Criar testes para a alteração da mensagem para outros usuários</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T4.1.6]</strong> Criar testes para o indicador de resposta em anonimato para o autor da resposta e para o moderado</td>
    <td>1</td>
  </tr>

  <td rowspan="6"><strong>[US4.2]</strong> Eu, como membro de uma sala, desejo fazer uma pergunta em anonimato pois não quero que outros membros saibam que realizei tal pergunta</td>
    <td><strong>[T4.2.1]</strong> Criar checkbox para marcação de resposta em anonimato</td>
    <td>1</td>
    <td rowspan="6">6</td>
    <td rowspan="6">Vítor e Thalisson</td>
  </tr>
   <tr>
    <td><strong>[T4.2.2]</strong> Alterar o autor da mensagem na visualização da mensagem por outros usuários, exceto o moderador de sala e o próprio usuário</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T4.2.3]</strong> Mostrar indicador de resposta em anonimato para o autor da resposta e para o moderador</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T4.2.4]</strong> Criar testes para o checkbox de marcação de resposta em anonimato</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T4.2.5]</strong> Criar testes para a alteração da mensagem para outros usuários</td>
    <td>1</td>
  </tr>
  <tr>
    <td><strong>[T4.2.6]</strong> Criar testes para o indicador de resposta em anonimato para o autor da resposta e para o moderado</td>
    <td>1</td>
  </tr>
  <tr>
    <td align="center" colspan="5"><strong>TOTAL</strong></td>
    <td align="center"><strong>39</strong></td>
  </tr>
</table>

</body>
</html>

## 2. _Burndown Chart_

## 3. Retrospectiva da _Sprint_

| Pontos Positivos | Pontos Negativos | Pontos de Melhoria |
| :--------------: | :--------------: | :----------------: |
| Produtividade da equipe | Gerenciamento do tempo | Melhor divisão dos pontos das tasks | 
| Disposição da equipe | Nova política de _standups_ | Melhorar política de _standups_ |
| | Atrasos | Melhor divisão das tarefas para a equipe |

## 4. Métricas Coletadas

## 5. Quadro de Conhecimento

![conhecimento-sprint-1](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/quadro-conhecimento-sprint-1.png)


