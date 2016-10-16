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
| 31/08/2016 | 2.1 | Editando "4 - Especificação de Casos de Uso" | Álax Alves |
| 02/09/2016 | 2.2 | Correções ortográficas em todo o documento | Álax Alves |
| 03/09/2016 | 2.3 | Correções no documento em geral | Matheus Joranhezon |
| 03/09/2016 | 2.4 | Edições no documento | Lucas Martins |
| 03/09/2016 | 2.5 | Adição de Especificações de Casos de Uso | Lucas Martins |
| 10/09/2016 | 2.6 | Adição de Novo Caso de Uso | Lucas Martins |
| 14/09/2016 | 2.7 | Correções ortográficas | Matheus Joranhezon |
| 14/09/2016 | 2.8 | Correções gerais | Matheus Joranhezon |
| 21/09/2016 | 2.9 | Excluindo tópicos 06 e 07 e incorporando-os no corpo do texto | Matheus Richard |
| 15/10/2016 | 3.0 | Alterando Representação de Arquitetura | Matheus Richard |
------------------------------------

1. [Introdução](#1-introdu%C3%A7%C3%A3o)
2. [Representação da Arquitetura](#2-representa%C3%A7%C3%A3o-da-arquitetura)
3. [Metas e Restrições de Arquitetura](#3-metas-e-restri%C3%A7%C3%B5es-de-arquitetura)
4. [Visão e Casos de Uso](#4-vis%C3%A3o-de-casos-de-uso)
5. [Visão Lógica](#5-vis%C3%A3o-l%C3%B3gica)

------------------------------------

### 1. Introdução
O objetivo desse documento é apresentar e detalhar a arquitetura que será utilizada na plataforma _Owla_. Dessa maneira, visa-se atingir um entendimento mútuo entre os desenvolvedores do projeto, de forma que seja entendida a estrutura utilizada para desenvolver o _software_, além das consequências que a escolha de tal arquitetura implica.

#### 1.1. Finalidade
Este documento visa estabelecer de forma clara as especificidades sobre as decisões arquiteturais para que as consequências diminuam os riscos e que todo o time consiga evoluir e manter o _software_. O desenvolvedor que ler esse documento obterá uma visão geral de como esse software está estruturado, assim como os casos de uso abordados.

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
O modelo arquitetural adotado pelo _framework_ _Rails_, ou seja, MVC, consiste em três partes ou camadas: _Model_, _View_ e _Controller_. Porém, para a utilização da tecnologia de _real time_, algumas outras camadas foram adicionadas e estão explicitadas a seguir.

1. _MODEL_: Contém dados ou Informações sobre a aplicação, além do estado da mesma, juntamente com as regras do negócio, ou seja, representa os dados do sistema a partir de informações abstraídos do mundo real.;

2. _VIEW_: Interface da aplicação, renderizando formulários, páginas, informações, etc. É passiva, ou seja, não faz processamento lógico dos dados.

3. _CONTROLLER_: Realiza operações ou manipulações nos dados/informações interagindo com a _Model_ e interpretando os eventos realizados na _View_. Dessa maneira, essa camada é responsável por fazer a interação entre o usuário e o sistema.
	
4. _RACK_: Interface para o desenvolvimento de aplicações _Web_, controlando as requisições e respostas HTTP. Por um lado, mantêm a conexão entre o _browser_ e as _controllers_ normalmente, através do padrão requisição/resposta HTTP. Por outro lado, abre e mantêm uma conexão persistente com o servidor, para cada instância da aplicação que necessita de atuar em _real time_.

5. _REDIS_: Estrutura de armazenamento de dados _open source_ utilizada como banco de dados, cache e/ou organizador de fluxo de mensagens. Atua aqui como banco de dados à nível de memória, guardando as informações mais voláteis (perguntas e respostas em tempo real), enviando pacotes de dados, de tempos em tempos, para a gravação persistente.

6. _ACTION CABLE CHANNEL_: É o canal onde ocorre a comunicação persistente, que liga o servidor ao usuário utilizando-se do _Rack_ e _Redis_.


[[images/railsmvc.png]]



### 3. Metas e Restrições de Arquitetura

Quanto as metas, pode-se dizer:

O _framework_ _rails_ promove alguns princípios, sendo um deles _DRY_ (Don't Repeat Yourself”) este sugere que o desenvolvedor não escreva o mesmo código diversas vezes, de maneira à minimizar o trabalho e a redundância no código, a aplicação Owla deve priorizar esse principio em sua arquitetura.

A aplicação Owla toma decisões arquiteturais baseadas no REST, REST(“Representational State Transfer”) é um apanhado de princípios que definem como os padrões da Web devem ser aplicados, tais como atribuir uma identidade (ID) a todas as classes, usar métodos padronizados, representação múltipla de recursos, etc. 

Rails valoriza _Convention Over Configuration_ isso permite que o tempo de desenvolvimento seja reduzido, com padrões para nomes de classes, etc. A aplicação tem como meta seguir as convenções arquiteturais do framework rails.
 
No que se refere a usabilidade, a proposta é que a aplicação seja intuitiva, de maneira que o usuário tenha facilidade ao usar o sistema. 

Dentro de Segurança, objetiva-se que a aplicação deva oferecer certa segurança ao usuário quanto aos seus dados pessoais. Também é necessário que seja ofertado a persistência dos dados armazenados, bem como manter a integridade dos mesmos.

A aplicação se propõe a ficar disponível 7 dias da semana, 24 horas por dia, sendo possível acessar  suas funcionalidades a qualquer momento que o for solicitado. Respeitando certo tempo limite para a execução de suas requisições.

A arquitetura _MVC_ facilita a manutenibilidade de código, estabelecendo padrões, que possibilita a possível inclusão de novas funcionalidades e correções.

A aplicação Owla objetiva atingir positivamente o maior número possível de usuários, disponibilizando um _software_ com bom desempenho e rapidez, para atender as expectativas destes.

Objetiva-se também que a aplicação deva ser capaz de rodar em diversas plataformas.

### 4. Visão de Casos de Uso

#### 4.1. Atores

####4.1.1 Membro
Esse ator representa o usuário padrão que irá acessar o sistema, tendo algumas restrições de permissão.

####4.1.2 Moderador de Sala
Esse ator representa o usuário que possui as permissões que o usuário padrão não tem, não tendo nenhuma restrição de dados.

#### 4.2 Especificação de Casos de Uso

####4.2.1 Manter Membro
Essa função permite que uma pessoa cadastre-se na plataforma, tornando-se um membro, de maneira que seus dados serão guardados no banco de dados no sistema. Isso permite que o usuário salve suas informações relevantes, como as salas de matérias que ele está participando.

####4.2.2 Realizar Login 
Tem como objetivo permitir que o membro cadastrado tenha acesso às informações que estão armazenadas à conta dele, como as perguntas que ele fez e as salas que ele está vinculado. Essa funcionalidade é utilizada por membros e pelo moderador de sala.

####4.2.3 Manter Sala
Essa funcionalidade permite que um membro crie uma sala relacionada à um tópico do qual ele gostaria de discutir. Além disso, ele tem o poder de editar as especificações da sala, como seu nome. O membro que criou a sala torna-se o moderador de sala, possuindo o poder de excluir tal sala. Essa funcionalidade pode ser utilizada pelos membros.

####4.2.4 Manter Pergunta
Essa funcionalidade tem como objetivo a criação, edição e exclusão de uma pergunta. A pergunta pode ser feita por qualquer membro de sala cadastrado em qualquer tópico de uma sala que ele faça parte. Pode ser utilizada por membros e pelo moderador de sala.

####4.2.5 Manter Arquivo
Utilizada por membros e moderadores de sala, essa funcionalidade tem como objetivo a criação, edição e exclusão de um arquivo. Dessa maneira, os membros são capazes de compartilhar arquivos que sejam relevantes para o tópico sendo discutido na sala.

####4.2.6 Realizar Busca
Essa funcionalidade é destinada para membros, que poderão utiliza-la para procurar por salas que contenham tópicos que sejam de seu interesse por meio do uso de palavras chaves.

####4.2.7 Perguntar em Anônimato
Usada pelos membros e moderadores de sala, essa funcionalidade permite que os atores citados façam suas perguntas de forma a manter o anonimato. O anônimato é mantido apenas para membros comuns da sala, de maneira que o moderador possa identificar o autor da pergunta.

####4.2.8 Banir Membro
Usado somente por moderadores de sala, essa ferramente permite que o moderador da sala retire qualquer membro da sala diretamente.

####4.2.9 Denunciar Pergunta
Usada exclusivamente por membros, essa funcionalidade permite que seja adicionado a pergunta um sinal indicando que a pergunta está fora do contexto atual da disciplina.

####4.2.10 Curtir Pergunta
Usada exclusivamente por membros, essa funcionalidade permite que o membro dê um incremento na relevância da pergunta, de maneira que ela suba sua posição no feed.

####4.2.11 Manter _Tags_
Usada  por membros e moderadores de sala, as _tags_ ajudam a definir o tema da pergunta.

####4.2.12 Manter Resposta
Esta função permite que os moderadores de sala e membros possam responder perguntas, além de editá-las ou excluí-las. É possível também a visualização de todas as respostas de uma sala nos _feeds_ dos tópicos. 

####4.2.13 Denunciar Resposta
Por meio desta função, os membros podem denunciar respostas consideradas inadequadas ou fora de contexto.
Um grande número de denúncias podem indicar uma resposta inapropriada para aquela sala.

####4.2.14 Visualizar Autores
Esta funcionalidade é de uso exclusivo do moderador de sala. Ela permite a visualização dos autores de todas as perguntas e respostas daquela sala, inclusive as realizadas em anonimato.

####4.2.15 Cadastrar em Sala
Permite que qualquer membro da plataforma se torne membro de uma sala previamente criada, podendo, assim, visualizar os _feeds_ dos tópicos, perguntar e responder.

####4.2.16 Manter Tópico
Organiza uma sala em vários tópicos, de maneira que cada tópico irá tratar de um assunto específico referente ao assunto principal da sala. Esta funcionalidade permite criar, visualizar, editar ou apagar um tópico.

### 5. Visão Lógica

#### 5.1 Visão Geral

O diagrama de pacotes do projeto é dividido da seguinte maneira:

[[images/diagramadepacotes.jpeg]]

<p>1 – App : Nessa pasta está localizado o núcleo do projeto, englobando as pastas da Model, View e Controller.</p>
<p>2 – DB: Nessa pasta esta localizado arquivos de configuração relacionados ao banco de dados alem das _migrations_ que são representações das tabelas.</p>
<p>3 – Config: O foco dessa pasta é a configuração geral das aplicações. As rotas e o banco de dados utilizado são exemplos de configurações que essa pasta definem.</p>
<p>4 – Test : Nessa pasta estão localizados os testes que serão realizados para a validação da plataforma. Os testes estão divididos de maneira que existem validações para os três núcleos do projeto, ou seja, a MVC(Model – View – Controller).</p>

#### 5.2. Pacotes de Design Significativos no Ponto de Vista da Arquitetura

#### 5.2.1 _View_(Visão)
É a parte visual do sistema onde acontece a interação do usuário com o sistema. Em rails ela inclui arquivos .html.erb que são templates que definem a forma como os dados serão exibidos para o usuário.

#### 5.2.2 _Model_(Modelo)
Essa pasta tem como objetivo a abstração das entidades do mundo real utilizadas na plataforma. Por exemplo, um membro no Owla deverá possuir inúmeros campos obrigatórios, como  nome e e-mail. Dessa maneira, essa pasta é responsável por armazenar a definição de uma entidade que faz a representação desse membro no sistema. As modeos também são responsáveis pela comunicação com o banco de dados.

#### 5.2.3 _Controller_(Controladora)
Essa pasta tem como objetivo fazer a conexão entre a _view_ e a _model_, de maneira que são utilizados métodos para fazer tal interação. Por exemplo, um login é realizado na _view_, passando pelo método correspondente à tal ação na _controller_ e finalmente chegando até a _model_, que fará a conexão com o banco de dados. Por padrão, cada controladora tem o padrão "_controller_" no final do arquivo.

#### 5.2.4 _Database_(Banco de Dados)
O pacote _database_ tem o schema que é uma imagem do estado atual do banco, além de arquivos de configurações do banco. O pacote também _database_ contém as _migrations_, que controlam o versionamento do estado das tabelas do banco.

#### 5.2.5 _Test_(Teste)
Contém arquivos de teste que serão usados em todo programa para realizar testes de aplicação e de controles de aplicação, como por exemplo os testes no _login_ para ter certeza de que nenhum usuário será cadastrado incorretamente, testes nas perguntas e respostas para evitar qualquer tipo de problema futuro e testes em todas as outras funcionalidades ligadas direta ou indiretamente aos usuários.  
