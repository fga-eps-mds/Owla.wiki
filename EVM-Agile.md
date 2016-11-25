## EVM

## Dados Fixos

<table>
  <tr>
    <th colspan="3">Dados Fixos</th>
  </tr>
  <tr>
    <th>Identificador</th>
    <th>Descrição</th>
    <th>Valor</th>
  </tr>
  <tr>
    <td align="center"><strong>BAC</strong></td>
    <td align="center">Orçamento disponível para a segunda <i>release</i></td>
    <td align="center">R$ 20.332,52</td>
  </tr>
  <tr>
    <td align="center"><strong>L</strong></td>
    <td align="center">Tamanho da sprint em dias</td>
    <td align="center">7/14</td>
  </tr>
  <tr>
    <td align="center"><strong>PS</strong></td>
    <td align="center">Total de sprints planejadas</td>
    <td align="center">5</td>
  </tr>
  <tr>
    <td align="center"><strong>SD</strong></td>
    <td align="center">Data de início</td>
    <td align="center">01/10/2016</td>
  </tr>
  <tr>
    <td align="center"><strong>PRP</strong></td>
    <td align="center">Pontos planejados para a segunda <i>release</i>
    <td align="center">161</td>
  </tr>
</table>

É importante notar que alteramos algumas formas de calcular valores do EVM para adequar melhor ao nosso projeto. Por isso, é necessário uma explicação acerca de cada valor encontrado nele:

* __PRP__: O PRP foi modificado para ser a soma de todos os pontos reavaliados das histórias.
* __RPC__: De forma análoga, o RPC é avaliado como o somatório dos pontos concluídos até a _sprint_ atual.
* __PPC__: Esse valor é o somatório da razão entre a duração da _sprint_ atual sobre o número de _sprints_ da _release_ até a _sprint_ atual.
* __APC__: Esse valor é obtido pela razão entre o RPC da _sprint_ e o PRP.
* __PP__: Pontos que foram planejados para cada _sprint_.
* __PA__: Funcionalidades novas que foram adicionadas ao projeto.
* __PDT__: Pontos relacionados a dívidas técnicas deixadas pelas _sprints_ anteriores.
* __PC__: Quantos pontos foram efetivamente completados na _sprint_.
* __PV__: O valor planejado é obtido através da multiplicação do PPC pelo orçamento do projeto.
* __AC__: É conseguido através da multiplicação do PPC pelo orçamento também, visto que no projeto ágil o valor real é sempre igual ao planejado.
* __EV__: É resultado da multiplicação da APC pelo orçamento do projeto, de forma a aferir o valor do que foi efetivamente entregue.
* __CV__: É a subtração do EV pelo AC.
* __SV__: É a subtração do EV pelo PV.
* __CPI__: É a divisão de EV por AC.
* __SPI__: É a divisão de EV por PV.
