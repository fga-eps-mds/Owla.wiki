# Plano de Gerenciamento de Configuração de Software
  
## Histórico de Revisões

| Data | Versão | Descrição | Autor |
| ---- | :----: | --------- | :---: |
| 30/08/2016 | 0.1 | Práticas de Gerência de Configuração Adotadas | Vítor Barbosa |
| 30/08/2016 | 0.1 | Introdução e Ferramentas utilizadas | Jéssica Cristina |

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