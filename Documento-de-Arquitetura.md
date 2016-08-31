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
|27/08/2016  | 0.7 | Editando "5.1 - Visão Geral" | Matheus Joranhezon|
|27/08/2016  | 0.8 | Editando "5.2 - Pacotes de design significativos no ponto de vista da arquitetura" | Thalisson Barreto|
|27/08/2016  | 0.9 | Editando "5.2 - Pacotes de design significativos no ponto de vista da arquitetura" | Matheus Joranhezon|
| 27/08/2016 | 1.0 | Editando "1.2 - Escopo" | Matheus Richard |
| 27/08/2016 | 1.1 | Editando "1.2 - Escopo" | Matheus Richard |
| 27/08/2016 | 1.2 | Editando "3 - Metas e Restrições da Arquitetura" | Álax Alves |
| 28/08/2016 | 1.3 | Editando "3 - Metas e Restrições da Arquitetura" | Álax Alves |
| 28/08/2016 | 1.4 | Editando "4 - Atores" | Álax Alves |
| 29/08/2016 | 1.5 | Editando "4.3 - Especificação dos Casos de Uso(Cadastro e Login" | Matheus Joranhezon |
| 29/08/2016 | 1.6 | Editando "4.3 - Especificação dos Casos de Uso(Manter Sala e Manter Pergunta)" | Matheus Joranhezon |
| 29/08/2016 | 1.7 | Editando "4.3 - Especificação dos Casos de Uso(Manter Arquivo e Buscar)" | Matheus Joranhezon |
| 29/08/2016 | 1.8 | Editando "6 - Tamanho e Desempenho" | Álax Alves |
| 29/08/2016 | 1.9 | Editando "7 - Qualidade" | Álax Alves |
| 30/08/2016 | 2.0 | Editando "4 - Especificação de Casos de Uso" | Thalisson Barreto |
| 31/08/2016 | 2.1 | Editando "4 - Especificação de Casos de Uso" | Álax Alves|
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
Este documento visa estabelecer de forma clara as especificidades sobre as decisões arquiteturais para que as consequências diminuam os riscos e que todo o time consiga evoluir e manter o software. O desenvolvedor pode ler esse documento e ter uma visão geral de como esse software está estruturado, além de uma visão dos casos de uso.

#### 1.2. Escopo
O _Owla_ é um _software_ projetado para a otimização do processo ensino-aprendizagem. Este documento especificará a arquitetura utilizada no projeto, visando uma padronização para as decisões que serão tomadas durante o desenvolvimento da plataforma, de forma a maximizar, assim, a objetividade do desenvolvimento.

O documento afetará toda a construção do programa: casos de uso, diagramas de classe, casos de teste, todo o prosseguimento do projeto tomará como base as arquiteturas aqui descritas.

#### 1.3. Visão Geral
A estrutura do documento é:
* Introdução
* Representação da Arquitetura
* Metas e Restrições de Arquitetura
* Visão de Casos de Uso
* Visão Lógica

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
Ao se usar a filosofia do Rails, temos diversos “princípios” que se aplicam ao sistema:

- _DRY_ (Don't Repeat Yourself”):  A expressão sugere que escrever o mesmo código diversas vezes é algo ruim. Esse conceito é o que está por trás da técnica de desenvolvimento de escrever uma porção de código apenas uma vez e se necessário reaproveitar essa porção. De modo que possibilita uma economia de esforço e também de tempo além de facilitar a manutenção do código e evitar que exista o problema de lógica duplicada.

- _REST_(“Representational State Transfer”): De maneira geral, é o estilo natural quando se fala em arquitetura de aplicações web, sendo que o Rails torna essa prática ainda mais natural. Resumidamente, _REST_ é um apanhado de princípios que definem como os padrões da Web devem ser usados, tais como atribuir uma identidade (_ID_) a tudo, usar métodos padronizados, representação múltipla de recursos, etc.

- “Convention Over Configuration”:  Em suma, esse princípio rege que existem convenções pré-estabelecidas que são facilitadores ao se trabalhar em uma aplicação. De maneira que essas convenções se propõem a otimizar o tempo de desenvolvimento, manter a legibilidade de código entre outros, assim fazendo com que o desenvolvedor se atente ao que realmente importa.

Quanto as metas, pode-se dizer:

No que se refere a usabilidade, a proposta é que a aplicação seja intuitiva, de maneira que o usuário tenha facilidade ao usar o sistema. 

Dentro de Segurança, objetiva-se que aplicação deva oferecer certa segurança ao usuário quanto aos seus dados pessoais. Também é necessário que seja ofertado a persistência dos dados armazenados, bem como manter a integridade dos mesmos.

A aplicação se propõe a ficar disponível 7 dias da semana, 24 horas por dia, sendo possível acessar  suas funcionalidades a qualquer momento que o for solicitado. Respeitando certo tempo limite para a execução de suas requisições.

A arquitetura MVC facilita a manutenibilidade de código, estabelecendo padrões, que possibilita a possível inclusão de novas funcionalidades e correções.

Objetiva-se também que a aplicação deva ser capaz de rodar em diversas plataformas.

### 4. Visão de Casos de Uso

#### 4.1. Atores

####4.1.1 Usuário
Esse ator representa o usuário padrão que irá acessar o sistema, tendo algumas restrições de permissão.

####4.1.2 Administrador
Esse ator representa o usuário que possui as permissões que o usuário padrão não tem, não tendo nenhuma restrição de dados.

#### 4.2 Especificação de Casos de Uso

####4.2.1 Realizar Cadastro
Essa função permite que um usuário afilie-se à plataforma, de maneira que seus dados serão guardados no banco de dados no sistema. Isso permite que o usuário salve suas informações relevantes, como os chats de matérias que ele está participando.

####4.2.2 Realizar Login 
Tem como objetivo permitir que o usuário cadastrado tenha acesso às informações que estão armazenadas à conta dele, como as perguntas que ele fez e os chats que ele está vinculado. Essa funcionalidade é utilizada por usuários e admnistradores.

####4.2.3 Manter Sala
Essa funcionalidade permite que o usuário crie uma sala relacionada à um tópico do qual ele gostaria de discutir. Além disso, esse usuário tem o poder de editar as especificações da sala, como seu nome. O usuário que criou a sala, assim como o admnistrador geral, possuem o poder de excluir tal sala. Essa funcionalidade é utilizada por usuários e administradores.

####4.2.4 Manter Pergunta
Essa funcionalidade tem como objetivo a criação, edição e exclusão de uma pergunta. A pergunta pode ser feita por qualquer usuário cadastrado em qualquer sala que ele faça parte. Pode ser utilizada por usuários e administradores.

####4.2.5 Manter Arquivo
Utilizada por usuários e administradores, essa funcionalidade tem como objetivo a criação, edição e exclusão de um arquivo. Dessa maneira, os usuários são capazes de compartilhar arquivos que sejam relevantes para o tópico sendo discutido no chat.

####4.2.6 Buscar
Essa funcionalidade é destinada para usuários e administradores, que poderão utiliza-la para procurar por salas de tópicos que sejam de seu interesse por meio do uso de palavras chaves.

####4.2.7 Perguntar em Anônimo
Usada somente por usuários essa funcionalidade permite que os alunos façam suas perguntas de forma a manter o anonimato, este modo é uma escolha de quem quiser perguntar e apesar de ser anonimo para todos os outros usuários, o administrador pode ver quem fez a pergunta.

####4.2.8 Banir Usuários
Usado somente por administradores, essa ferramente permite que o administrador da sala retire qualquer usuário da sala diretamente

####4.2.9 Denunciar Pergunta
Usada exclusivamente por usuários, essa funcionalidade permite que seja adicionado a pergunta um sinal indicando que a pergunta está fora do contexto atual da disciplina, sendo que muitos desses sinais podem indicar ao usuário perguntas fora de contexto. 

####4.2.10 Favoritar Pergunta
Usada exclusivamente por usuários, essa funcionalidade permite que o usuário que desejar  adicione um sinal positivo a uma pergunta, quanto mais a pergunta for favoritada, mais ela sobre na lista de perguntas de um determinado tópico de aula.

####4.2.11 Manter _Tags_
Usada  por usuários e administradores, as tags ajudam a definir o tema da pergunta podendo posteriormente tanto os usuários como os administradores pesquisarem perguntas feitas pelas tags adicionadas nas mesmas.

### 5. Visão Lógica

#### 5.1 Visão Geral

O diagrama de pacote do projeto é dividido da seguinte maneira:

[[images/diagramadepacotes.jpeg]]

<p>1 – App : Nessa pasta está localizado o núcleo do projeto, englobando as pastas da Model, View e Controller.</p>
<p>2 – DB: Nessa pasta estão localizados os bancos de dados, que ficam na pasta migrate. Além disso, a estruturação dos dados do banco estão nessa pasta.</p>
<p>3 – Config: O foco dessa pasta é a configuração geral das aplicações. As rotas e o banco de dados utilizado são exemplos de configurações que essa pasta definem.</p>
<p>4 – Test : Nessa pasta estão localizados os testes que serão realizados para a validação da plataforma. Os testes estão divididos de maneira que existem validações para os três núcleos do projeto, ou seja, a MVC(Model – View – Controller).</p>

#### 5.2. Pacotes de Design Significativos no Ponto de Vista da Arquitetura

#### 5.2.1 View(Visão)
A view é responsável pela interação do usuário com o sistema, ou seja, com o backend do sistema. Por exemplo, a página principal da aplicação Owla será localizada na pasta View. Por uma padronização do rails, cada view é feita de maneira equivalente à uma model, que estará localizado na pasta Model.

#### 5.2.2 Model(Modelo)
Essa pasta tem como objetivo a abstração das entidades do mundo real utilizadas na plataforma. Por exemplo, um usuário no Owla deverá possuir inúmeros campos obrigatórios, como  nome e idade. Dessa maneira, essa pasta é responsável por armazenar uma entidade que faz a representação desse usuário no sistema. Essa pasta também é responsável pela comunicação com o banco de dados.

#### 5.2.3 Controller(Controladora)
Essa pasta tem como objetivo fazer a conexão entre a view e a model, de maneira que são utilizados métodos para fazer tal interação. Por exemplo, um login é realizado na view, passando pelo método correspondente à tal ação na controller e finalmente chegando até a model, que fará a conexão com o banco de dados. Por padrão, cada controladora tem o padrão "_controller" no final do arquivo.

#### 5.2.4 Database(Banco de Dados)

Contém salvo as informações de todos os usuarios do software bem como as perguntas e respostas deles que serão utilizadas em algum momento, esse diretório não chega a ser utilizado pelo framework. O database contém as migrations, que controlam o versionamento do banco de dados atualizando as questões e  respostas, novos usuários e usuários excluidos. Durante o processo de desenvolvimento o database é muito importante pois armazena tudo que acontece na aplicação.

#### 5.2.5 Test(Teste)

Contém arquivos de teste que serão usados em todo programa para realizar testes de aplicação e de controles de aplicação como os testes no login para ter certeza de que nenhum usuário será cadastrado incorretamente, testes nas perguntas e respostas para evitar qualquer tipo de problema futuro e testes em todas as outras funcionalidades ligadas direta ou indiretamente aos usuários.  

### 6. Tamanho e Desempenho

A aplicação Owla objetiva atingir positivamente o maior número possível de usuários. De maneira que isso envolve diversos fatores como bom desempenho e rapidez no sistema, assim a construção do _software_ visa ser otimimzada para atender tais expectativas.

### 7. Qualidade

Como visto, a arquitetura escolhida foi a MVC, de maneira que esta contribui bastante na qualidade esperada da aplicação final. Tal arquitetura facilita no rastreamento de possíveis erros, facilita a manutenibilidade, bem como na adição de novas funcionalidades à aplicação. Como é dividida em camadas "independentes", a arquitetura permite que o desenvolvedor altere uma ou mais camadas, sendo que as demais camadas não serão interferidas. Portanto, por esses e mais motivos não citados, conclui-se que a arquitetura MVC é a mais adequada para o projeto.