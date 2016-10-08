# Matriz de Rastreabilidade de Requisitos

## Histórico de Revisões

| Data | Versão | Descrição | Autor |
| ---- | :----: | --------- | :---: |
| 17/09/2016 | 0.1 | Requisitos funcionais | Jéssica Cristina |
| 07/10/2016 | 0.2 | Adicionando Matriz de Rastreabilidade | Matheus Bernardo |
| 07/10/2016 | 0.3 | ID e Descrição do problema, necessidade, característica, requisito e caso de uso | Jéssica Cristina |

------------------------------------

* [1. Matriz de Rastreabilidade](#1-matriz de Rastreabilidade)
* [2. Descrição dos elementos da matriz](#2-descrição dos elementos da matriz)

------------------------------------

### 1. Matriz de Rastreabilidade
![](http://res.cloudinary.com/dwdnsnrrp/image/upload/v1475881805/Matriz_de_Rastreabilidade_zlich6.png)

### 2. Descrição dos elementos da matriz

Nas tabelas abaixo estão listados o problema, as necessidades, características, requisitos e os casos de usos referentes ao projeto Owla. Cada elemento é composto pelo seu identificador e sua descrição. Esses elementos foram aplicados na matriz de rastreabilidade. 

#### 2.1. Problema

| ID | Problema | Descrição | 
| :--: | :----------: | :------: |
|P1 |A comunicação arcaica no ensino.  | A interação entre os vários envolvidos no processo de ensino é arcaico e não ajuda a colaboração e a inovação, assim prejudicando os  estudantes, professores e envolvidos em meios acadêmicos. Com isso, o impacto que afeta esses, são o desinteresse dos alunos e uma má formação que não atende a demanda do mercado para inovação. |  

#### 2.2. Necessidades

| ID | Necessidade | Descrição | 
| :--: | :----------: | :------: |
|N1.1 | Incentivar a interação entre o professor e aluno | Atualmente o processo de ensino é mais uma via unidirecional de professor para aluno e existe a necessidade de incentivar a interação nos dois lados |
|N1.2  | Facilitar a colaboração de todos os envolvidos no ensino |A colaboração deve ser facilitada e fomentada, entre todos os envolvidos em ensino, para um melhor aprendizado | 
 

#### 2.3. Características

| ID | Característica | Descrição | 
| :--: | :----------: | :------: |
|C1.1.1 |Identificar Usuário  | Atribuir dados aos usuários, possibilitando assim o controle de suas ações no sistema | 
|C1.1.2 | Agrupamento de conteúdos  | Permite a criação de perguntas e respostas para a melhor interação entre os usuários | 
|C1.1.3  | Facilitadores no processo de ensino | Permite a criação de salas e tópicos referentes a matéria que será lecionada |
|C1.2.1  | Envio de perguntas e respostas de forma aberta | Permite a colaboração entre qualquer usuário que participa de uma sala em perguntas e respostas |
|C1.2.2  | Possibilidade de envio de arquivos | O envio de arquivos facilita a troca de informações e a colaboratividade |  

#### 2.4. Requisitos

| ID | Requisito | Descrição | 
| :--: | :----------: | :------: |
|R1.1.1.1 | Cadastro de usuários | O sistema deve permitir que o usuário se cadastre para que ele possa ter acesso às sala e conteúdos passados em aula | 
|R1.1.1.2 | Autenticação dos usuários | O sistema deve autenticar os usuário para que eles possam logar para acessar o software |  
|R1.1.2.1  | Criação de salas | O sistema deve permitir que moderadores criem salas para que se possa disponibilizar conteúdos referentes à matéria | 
|R1.1.3.1 | Busca por assuntos de interesse do usuários | O sistema deve guiar os usuários para que ele possa buscar os assuntos que eles têm interesse da matéria que ele deseja estudar | 
|R1.1.2.1  | Criação de tópicos relacionados à um assunto | O sistema deve permitir a criação de tópicos que serão relacionados com os conteúdos disponíveis nas salas | 
|R1.1.2.2 | Moderação de usuários | O sistema deve dar permissões de moderador para o usuário que criar uma sala, para que ele possa manter o ambiente agradável da mesma |  
|R1.1.2.3 | Criação de perguntas e respostas | O sistema deve permitir que o usuário possa criar perguntas e respostas referentes aos conteúdos que está sendo lecionado  na sala que ele está cadastrado |
|R1.2.1.1  | Compartilhamento de arquivos | O sistema deve guiar o usuário para o realizamento de compartilhamento de arquivos que estão relacionados aos assuntos da matéria da sala |  
|R1.2.2.2 |Interação entre usuários  | O sistema deve auxiliar na interação dos usuários, sejam eles professores e alunos, alunos e alunos ou alunos e monitores. Assim, eles poderam compartilhar conhecimento e dúvidas | 

#### 2.5. Casos de Uso

| ID | Caso de Uso | Descrição | 
| :--: | :----------: | :------: |
| UC01 | Realizar Login | Permite que o membro cadastrado tenha acesso às informações que estão armazenadas na conta dele, como as perguntas que ele fez e as salas que ele está vinculado. Essa funcionalidade é utilizada por membros e moderador |
| UC02 | Manter Membro | Esse caso de uso permite que um membro seja criado. Além de ser criado, o membro poderá também ter suas informações registradas excluídas, visualizadas ou editadas, se desejar |
| UC03 | Manter Sala | Esse caso de uso possibilita que um membro crie, edite, visualize ou exclua uma determinada sala. Sendo que ao criar, o membro se tornará o moderador de sala, assim sendo que apenas o moderador de sala poderá editar e/ou excluir a sala |
| UC04 | Manter Pergunta | Este caso de uso é executado por um membro que esteja cadastrado em alguma sala, após ter selecionado um tópico da sala. Nele se poderá criar, visualizar, atualizar ou excluir uma pergunta |
| UC05 | Manter Arquivo | Esse caso de uso torna possível anexar um arquivo a outros casos de uso da aplicação, como 'Manter Pergunta' e 'Manter Resposta', de modo que posteriormente será possível visualizar, editar ou excluir o arquivo. |
| UC06 | Realizar Busca | Este caso de uso tem como objetivo a busca por salas cujos tópicos interessem o membro, ou por perguntas que contenham um assunto ou uma tag que também seja de seu interesse. Essa busca é realizada por meio de palavras chave |
| UC07 | Perguntar em Anonimato | Esse caso de uso torna possível que o membro cadastrado em uma sala possa fazer uma pergunta em anônimo, de maneira que não seja possível que os demais membros da sala identifiquem o autor da pergunta, apenas o membro moderador |
| UC08 | Banir Membro | O moderador poderá banir um membro da sala, implicando que o membro banido fica impossibilitado de regressar a sala da qual ele foi banid |
| UC09 | Denunciar Pergunta | Esse caso de uso refere-se ao poder que possuem demais membros de denunciar alguma pergunta feita por outro membro. De maneira que o membro irá sinalizar na pergunta que deseja denunciar |
| UC10 | Favoritar Pergunta | Esse caso de uso refere-se a opção quando o membro sinaliza as perguntas que mais lhe interessam |
| UC11 | Manter Tags | Esse caso refere-se a criação de tags que irão auxiliar na classificação de perguntas em assuntos. Torna possível a criação, edição e exclusão de uma tag |
| UC12 | Manter Resposta | Esse caso de uso torna possível a criação, visualização, edição e exclusão de respostas. Sendo essas respostas relacionadas a uma pergunta |
| UC13 | Denunciar Resposta | Esse caso de uso refere-se ao poder que possuem demais membros de denunciar alguma resposta feita por outro membro. De maneira que o membro irá sinalizar na resposta que deseja denunciar |
| UC14 | Cadastrar em Sala | Esse caso de uso tem como funcionalidade o cadastro do membro em uma sala, de maneira que cadastrado em uma sala o membro passa a ter acesso as funcionalidades propostas |
| UC15 | Visualizar Autores | Essa funcionalidade é utilizada para que o moderador possa visualizar os membros que estão cadastrados em sua sala |
| UC16 | Manter Tópico | Essa funcionalidade é utilizada para que o Moderador possa organizá-la em determinados assuntos. O moderador pode, além de criar um novo tópico, editar ou excluir um tópico previamente criado |
