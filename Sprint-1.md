# Sprint 1

Essa sprint tem como o foco a atualização em tempo real, no qual será adaptado as entidades com mecanismo de atualização em tempo real, a moderação de sala, buscando definir as permissões que este terá e por fim a implementação do modo anônimo, onde ele permitirá que o usuário possa realizar perguntas sem ser identificado. A pontuação dessa _sprint_ foi realizada da seguinte for, pontuou-se as tarefas e a partir disso viu-se qual era o total de pontos da história que seria realizada. Segue-se abaixo as histórias e tasks da sprint:


<html>
<head>
<style>
table, th, td {
    border: 1px solid black;
}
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
    <td rowspan="7">[FT10] Atualização em tempo real</td>
    <td rowspan="5">[TS10.1] Adaptar entidades com o mecanismo de atualização em tempo real</td>
    <td>Configurar banco de dados com o Postgres</td>
    <td>1</td>
    <td rowspan="5">13</td>
    <td rowspan="5">Luan e M.Richard</td>
  </tr>
  <tr>
    <td>Configurar Redis com o objetivo de adaptar a arquitetura de banco de dados</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Configurar ambiente dos membris com o novo banco de dados</td>
    <td>5</td>
  </tr>
  <tr>
    <td>Refatorar o documento de arquitetura</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Refatorar código para adaptar o sistema para atualização em tempo real</td>
    <td>1</td>
  </tr>
<tr>

    <td rowspan="2">[TS10.3] Configurar Slack</td>
    <td>Configurar integrações com o GitHub, Travis e Code Climate</td>
    <td>1</td>
    <td rowspan="2">2</td>
    <td rowspan="2">Vitor e Thalisson</td>
  </tr>
  <tr>
    <td>Criar canais de discussão</td>
    <td>1</td>
  </tr>
   <tr>
    <td rowspan="12">[FT02] Moderar Sala</td>
    <td rowspan="6">[US2.2] Eu, como moderador de uma sala, desejo remover uma resposta pois esta contém alguma informação inapropriada ao ambiente</td>
    <td>Criar botão para moderar resposta</td>
    <td>1</td>
    <td rowspan="6">6</td>
    <td rowspan="6">M.Bernardo e Álax</td>
  </tr>
  <tr>
    <td>Criar permissão de visualização do botão de moderação somente para o moderador de sala</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Substituir conteúdo da resposta por uma mensagem de aviso para os integrantes</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Criar testes para a permissão de visualização do botão</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Criar testes para o botão de moderação de resposta</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Criar testes para a substituição do conteúdo da resposta</td>
    <td>1</td>
  </tr>
 
   <td rowspan="6">[US2.3] Eu, como moderador de uma sala, desejo excluir uma pergunta inadequada com o objetivo de regular o conteúdo abordado</td>
    <td>Criar botão para moderar resposta</td>
    <td>1</td>
    <td rowspan="6">6</td>
    <td rowspan="6">Victor e Lucas</td>
  </tr>
  <tr>
    <td>Criar permissão de visualização do botão de moderação somente para o moderador de sala</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Substituir conteúdo da resposta por uma mensagem de aviso para os integrantes</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Criar testes para a permissão de visualização do botão</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Criar testes para o botão de moderação de resposta</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Criar testes para a substituição do conteúdo da resposta</td>
    <td>1</td>
  </tr>

   <td rowspan="12">[FT04] Modo anônimo</td>
    <td rowspan="6">[US4.1] Eu, como membro de uma sala, desejo responder uma pergunta em anonimato pois não quero que outros membros saibam que realizei tal resposta</td>
    <td>Criar checkbox para marcação de resposta em anonimato</td>
    <td>1</td>
    <td rowspan="6">6</td>
    <td rowspan="6">Jéssica e M.Joranhezon</td>
  </tr>
   <tr>
    <td>Alterar o autor da mensagem na visualização da mensagem por outros usuários, exceto o moderador de sala e o próprio usuário</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Mostrar indicador de resposta em anonimato para o autor da resposta e para o moderador</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Criar testes para o checkbox de marcação de resposta em anonimato</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Criar testes para a alteração da mensagem para outros usuários</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Criar testes para o indicador de resposta em anonimato para o autor da resposta e para o moderado</td>
    <td>1</td>
  </tr>

  <td rowspan="6">[US4.2] Eu, como membro de uma sala, desejo fazer uma pergunta em anonimato pois não quero que outros membros saibam que realizei tal pergunta</td>
    <td>Criar checkbox para marcação de resposta em anonimato</td>
    <td>1</td>
    <td rowspan="6">6</td>
    <td rowspan="6">Vítor e Thalisson</td>
  </tr>
   <tr>
    <td>Alterar o autor da mensagem na visualização da mensagem por outros usuários, exceto o moderador de sala e o próprio usuário</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Mostrar indicador de resposta em anonimato para o autor da resposta e para o moderador</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Criar testes para o checkbox de marcação de resposta em anonimato</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Criar testes para a alteração da mensagem para outros usuários</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Criar testes para o indicador de resposta em anonimato para o autor da resposta e para o moderado</td>
    <td>1</td>
  </tr>
</table>

</body>
</html>

