# Documento de Arquitetura

## Histórico de Revisões

| Data | Versão | Descrição | Autor |
| ---- | :----: | --------- | :---: |
| 26/08/2016 | 0.1 | Editando "1 - Introdução" | Matheus Joranhezon | 
| 26/08/2016 | 0.2 | Editando "1.2 - Escopo" | Matheus Joranhezon | 
| 26/08/2016 | 0.3 | Editando "1.3 - Visão Geral" | Matheus Joranhezon | 
| 26/08/2016 | 0.4 | Editando "2 - Representação da Arquitetura" | Álax Alves |
|26/08/2016  | 0.5 | Editando "2- Representação da Arquitetura" | Matheus de Sousa Bernardo|
|27/08/2016  | 0.6 | Editando "1.1 -  Finalidade" | Matheus de Sousa Bernardo|
|27/08/2016  | 0.7 | Editando "5 - Visão Lógica" | Matheus Joranhezon|
------------------------------------

1. [Introdução](#1-introdu%C3%A7%C3%A3o)
2. [Representação da Arquitetura](#2-representa%C3%A7%C3%A3o-da-arquitetura)
3. [Metas e Restrições de Arquitetura](#3-metas-e-restri%C3%A7%C3%B5es-de-arquitetura)
4. [Visão e Casos de Uso](#4-vis%C3%A3o-de-casos-de-uso)
5. [Visão Lógica](#5-vis%C3%A3o-l%C3%B3gica)
6. [Tamanho e Desempenho](#6-tamanho-e-desempenho)
7. [Qualidade](#7-qualidade)

------------------------------------

### 1. Introdução
O objetivo desse documento é apresentar e detalhar a arquitetura que será utilizada na plataforma _Owla_. Dessa maneira, visa-se atingir um entendimento mútuo entre os desenvolvedores do projeto, de forma que seja entendida a estrutura utilizada para desenvolver o software, além das consequências que a escolha de tal arquitetura implica.

#### 1.1. Finalidade
O objetivo desse documento é apresentar e detalhar a arquitetura que será utilizada na plataforma _Owla_. Dessa maneira, visa-se atingir um entendimento mútuo entre os desenvolvedores do projeto, de forma que seja entendida a estrutura utilizada para desenvolver o software, além das consequências que a escolha de tal arquitetura implica.

Este documento visa estabelecer de forma clara as especificidades sobre as decisões arquiteturais para que as consequências diminuam os riscos e que todo o time consiga evoluir e manter o software. O desenvolvedor pode ler esse documento e ter uma visão geral de como esse software está estruturado, além de uma visão dos casos de uso.

#### 1.1. Escopo
Esse documento especificará a arquitetura utilizada no projeto, visando uma padronização para as decisões que serão tomadas durante o desenvolvimento da plataforma _Owla_.  Essa padronização tem como objetivo maximizar a qualidade do projeto, de maneira que os desenvolvedores tenham uma visão objetiva do que deve ser implementado na plataforma.

#### 1.2. Visão Geral
Por meio desse documento, espera-se que a decisão de arquitetura utilizada no projeto fique clara, de maneira que todos os membros da equipe de desenvolvimento possuam uma mesma visão sobre como o projeto deverá ser implementado. Além disso, este documento visa estabelecer os possíveis atores da plataforma, assim como os casos de uso da mesma.

### 2. Representação da Arquitetura
No modelo arquitetural adotado pelo framework Rails, no caso MVC (_Model-View-Controller_), existem três partes, ou camadas, que o compõem:

1. _MODEL_: Contém dados ou Informações sobre a aplicação, além do estado da mesma, juntamente com as regras do negócio;

2. _VIEW_: Interface para ver e modificar os dados/informações. É passiva – o que quer dizer que não processa nada;

3. _CONTROLLER_: Realiza operações ou manipulações nos dados/informações interagindo com a _Model_ e interpreta os eventos realizados na _View_.
	
	Resumidamente, a _Model_ representará as informações ou dados abstraídos do mundo real, de modo que esta também não depende da _Controller_ ou _View_. 
	A _View_ mostrará o dados contidos na _Model_ e pode também obter e/ou atualizar os dados da mesma e envia as ações executadas pelo usuário para a Controller. 
	A  _Controller_ proverá os dados contidos na _Model_ para a _View_, além de interpretar as ações do usuário – como clicar em um botão, funciona como um _link_ entre o usuário e o próprio sistema em si. 


[[images/railsmvc.png]]


### 3. Metas e Restrições de Arquitetura

### 4. Visão de Casos de Uso
O diagrama de pacote do projeto é dividido da seguinte maneira:

1 – App : Nessa pasta está localizado o núcleo do projeto, englobando as pastas da Model, View e Controller.
2 – DB: Nessa pasta estão localizados os bancos de dados, que ficam na pasta migrate. Além disso, a estruturação dos dados do banco estão nessa pasta. 
3 – Config: O foco dessa pasta é a configuração geral das aplicações. As rotas e o banco de dados utilizado são exemplos de configurações que essa pasta definem.
4 – Test : Nessa pasta estão localizados os testes que serão realizados para a validação da plataforma. Os testes estão divididos de maneira que existem validações para os três núcleos do projeto, ou seja, a MVC(Model – View – Controller).

#### 4.1. Atores

#### 4.2. Casos de Uso

#### 4.3. Especificação de Casos de Uso

### 5. Visão Lógica

### 6. Tamanho e Desempenho

### 7. Qualidade