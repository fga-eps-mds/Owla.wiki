## 1. EVM Agile

### 1.1. Dados Fixos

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

### 1.2. EVM
![evm-geral](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/evm/evm-geral.png)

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

Abaixo é possível visualizar a comparação entre o valor planejado, o valor agregado e valor real de toda a segunda release:
![evm-geral](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/evm/evm.png)

Como é possível visualizar no gráfico acima, o valor agregado terminou acima do valor planejado, pois novas funcionalidades foram adicionadas à aplicação durante a release. Entretanto, isto não significa que todo o _product backlog_ foi implementado na solução (para fins de consideração, duas histórias do _product backlog_ não foram implementadas).

É interessante notar que o valor planejado coincide com o valor real durante toda a release, pois, de acordo com o aprendizado sobre a cultura ágil adquirido durante a disciplina, pode-se afirmar que estes valores sempre são iguais, visto que o valor planejado com o cliente é pago integralmente, não sendo considerado o esforço da equipe.

## 2. Índices

### 2.1. CPI x SPI

![evm-geral](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/evm/cpi-spi.png)

É possível observar no gráfico acima que o Índice de Desempenho do Custo (CPI) e o Índice de Desempenho do Prazo (SPI) coincidem durante toda a release. Isto se dá pelo fato de que o CPI é calculado como a razão entre o valor agregado e o valor planejado e o SPI é calculado como a razão entre o valor agregado e o valor real. Como explicado no tópico anterior, o valor planejado é igual ao valor real. Portanto, os índices coincidem.

Sobre o resultado dos índices, é possível perceber que, na primeira sprint, o índice CPI permanece abaixo de 1, pois o valor agregado nesta sprint ficou abaixo do valor planejado. Já no resto das sprints, o índice subiu a valores maiores que 1, indicando que o valor agregado passou o valor planejado. De forma análoga acontece com o índice SPI, relacionando o valor agregado com o real.

### 2.1. CV x SV

![evm-geral](https://github.com/fga-gpp-mds/2016.2-owla/wiki/images/evm/cv-sv.png)

É possível observar no gráfico acima que a variação do custo (CV) e a variação do prazo (SV) coincidem pois a variação do custo (CV) é a subtração entre o valor agregado e o valor real e a variação do prazo (SV) é a subtração entre o valor agregado e o valor planejado. Como o valor planejado e o valor real coincidem durante toda a release, os índices também coincidem.

Sobre o resultado deste índice, é possível perceber que a variação do custo (CV) é negativa na primeira _sprint_, já que o valor agregado terminou abaixo do valor real. Porém nas outras _sprints_ o índice fica positivo, indicando que o valor agregado terminou acima do valor real. De forma análoga, a variação do prazo (SV) termina negativa na primeira _sprint_ e positiva nas _sprints_ seguintes.