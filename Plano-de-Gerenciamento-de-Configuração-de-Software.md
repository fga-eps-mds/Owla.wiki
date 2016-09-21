# Plano de Gerenciamento de Configuração de Software
  
## Histórico de Revisões

| Data | Versão | Descrição | Autor |
| ---- | :----: | --------- | :---: |
| 30/08/2016 | 0.1 | Práticas de Gerência de Configuração Adotadas | Vítor Barbosa |
| 30/08/2016 | 0.2 | Introdução e Ferramentas utilizadas | Jéssica Cristina |
| 30/08/2016 | 0.3 | Política de _branches_ | Vítor Barbosa |

------------------------------------

* [1. Introdução](#1-introdução)
* [2. Práticas de Gerência de Configuração Adotadas](#2-práticas-de-gerência-de-configuração-adotadas)
* [3. Ferramentas utilizadas](#3-ferramentas-utilizadas)
* [4. Política de _branches_](#4-política-de-branches)

------------------------------------

## 1. Introdução

  Neste documento serão abordados os tópicos relacionados à gerência e configuração da aplicação a ser implementada. Além da política de branches a ser utilizada, serão explanados abaixo informações sobre as ferramentas a serem utilizadas tanto para o versionamento do código quanto para a integração contínua do projeto.

## 2. Práticas de Gerência de Configuração Adotadas

A principal prática de gerenciamento e configuração de software que será utilizada no decorrer do projeto será a integração contínua. A integração contínua é uma prática que tem como objetivo integrar versões implementadas do software de maneira frequente. Este processo de integração consiste de uma verificação automatizada das funcionalidades implementadas (utilizando os testes realizados para fazer esta verificação).

Ocorrendo essa integração frequente, é possível visualizar problemas na integração das funcionalidades do software de forma mais rápida, sendo possível consertar esses erros o mais cedo possível.

## 3. Ferramentas Utilizadas

| Ferramenta | Descrição |
| ---- | :----: |
|Git|Ferramenta utilizada para o controle e versionamento do código|
|GitHub|Plataforma onde será hospedado o repositório do código da aplicação|
|Travis CI|Ferramenta responsável por realizar a integração contínua das funcionalidades realizadas|

## 4. Política de _branches_

A política de branches seguirá o esquema a seguir:

![Política de Branches](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Owla/images/politica-branches.png)

Primeiramente, haverão dois repositórios: o primeiro é o [repositório oficial do projeto](https://github.com/fga-gpp-mds/2016.2-Owla), que será mantido pela equipe de gestão; já o segundo é o [repositório que será utilizado pela equipe de desenvolvimento](https://github.com/crabsolutions/2016.2-Owla/), que será criado a partir de um _fork_ do repositório oficial. Além destes repositórios, cada membro da equipe terá um repositório local do projeto.

A política de branches que será utilizada no decorrer do projeto seguirá o modelo descrito na imagem acima: para cada funcionalidade a ser implementada será criada uma _branch_ a partir da _branch devel_, que estará em constante atualização com a _branch master_ do repositório _fork_.

Assim que cada funcionalidade for completada, será aberto um _pull request_ (feito pela equipe de desenvolvimento) da branch correspondente à funcionalidade para a branch devel, para que esta seja aprovada. Caso esta seja de fato aprovada, será aberto outro _pull request_ (por parte da equipe de gestão) a partir da _branch devel_ do repositório _fork_ para a _branch devel_ do repositório oficial, para que as funcionalidades implementadas sejam integradas ao repositório oficial.

O servidor de integração contínua estará funcionando em cima da _branch master_ do repositório oficial. Ao fim de cada iteração, é realizado um _merge_ da _branch devel_ do repositório oficial para a _branch master_ e então será realizado o processo de integração contínua do projeto, e caso a _build_ verificada estiver passando, é realizado um _pull_ da _branch master_ do repositório _fork_ em cima da _branch master_ do repositório oficial, para que a _branch master_ do repositório _fork_ esteja em sincronia com o que já foi implementado até o momento e que não ocorram conflitos. E juntamente com a atualização da _branch master_ do repositório _fork_ a _branch devel_ será atualizada com a _branch master_ deste mesmo repositório, para que as próximas funcionalidades a serem implementadas tenham sempre o projeto mais atualizado possível.
