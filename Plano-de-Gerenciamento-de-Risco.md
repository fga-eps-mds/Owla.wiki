# Plano de Gerenciamento de Risco

## Histórico de Revisões

| Data | Versão | Descrição | Autor |
| ---- | :----: | --------- | :---: |
| 31/08/2016 | 0.1 | Identificação dos riscos | Vítor Barbosa |
|01/09/2016|0.2|Objetivo e Definição de Probabilidade e Impacto dos Riscos| Jéssica Cristina |
| 03/09/2016 | 0.3 | Adição do tópico de técnicas para o planejamento e adicionado os riscos restantes | Victor Navarro |
| 19/09/2016 | 0.4 | Adição dos responsáveis aos riscos identificados | Vítor Barbosa |

------------------------------------

* [1. Objetivo](#1-objetivo)
* [2. Definição de Probabilidade e Impacto dos Riscos](#2-definição-de-probabilidade-e-impacto-dos-riscos)
* [3. Técnicas para o Planejamento de Resposta ao Risco](#3-técnicas-para-o-planejamento-de-resposta-ao-risco)
* [4. Identificação dos riscos](#4-identificação-dos-riscos)

------------------------------------

## 1. Objetivo

O seguinte documento tem por objetivo esclarecer o tratamento dado para os riscos dentro do projeto do Owla, identificando os principais acontecimentos que podem impactar negativamente no andamento do desenvolvimento.
Dessa forma, é de entendimento da equipe que o papel dos gestores do projeto é evitar eventos cujo impacto sejam negativos na aplicação e aproveitar eventos imprevistos que podem ser de auxílio ao produto.

## 2. Definição de Probabilidade e Impacto dos Riscos

A probabilidade da ocorrência do risco acontecer ao projeto foi dividida em cinco níveis, como mostra a tabela abaixo:

| Probabilidade | Definição | Porcentagem de certeza da ocorrência do risco | 
| ---- | :----: | --------- | :---: |
|Muito baixa|é extremamente improvável de ocorrer, não sendo o foco de ações preventivas.|0-20|
|Baixa|pouco provável de ocorrer, porém tendo mais atenção no tratamento e prevenção.|21-40|
|Média|razoável chance de ocorrer, necessitando de acompanhamento do risco e pondo em práticas ações preventivas.|41-60|
|Alta|chances alarmantes de ocorrência, necessitando de acompanhamento constante e ações preventivas e mitigadoras.|61-80|
|Muito alta|evento quase certo de ocorrer. Necessita de acompanhamento urgente e todo o tipo de tratamento possível|81-100|

## 3. Técnicas para o Planejamento de Resposta ao Risco

As técnicas a serem aplicadas ao projeto com o objetivo de dar uma resposta ao risco que possa vir a acontecer são quatro: evitar, transferir, mitigar e aceitar. Abaixo, então explanadas de forma mais detalhada cada técnica.

| Técnica | Definição |
| :-----: | :-------: |
| Evitar | Consiste em alterar o planejamento do projeto de forma a evitar que alguns riscos possam acontecer. |
| Transferir | Consiste em realizar a transferência tanto do risco quanto da resposta associada a este para um outro núcleo do projeto. É importante ressaltar que esta técnica não elimina o risco causado. |
| Mitigar | Consiste em tentar reduzir a consequência de um risco de um nível crítico para um nível que seja aceitável nos temos do projeto. |
| Aceitar | Consiste em aceitar a ocorrência do risco, não alterando o planejamento do projeto e nem tentando reduzir as consequências deste risco. |

## 4. Identificação dos riscos

| Risco | Efeito | Probabilidade | Impacto | Ação | Estratégia | Responsável |
| :--: | :--: | :--: | :--: | :--: | :--: | :---: |
| Baixo domínio sobre a tecnologia | Implementações incorretas, necessitando de refatorações e aumentando o custo do projeto | Média | Alto | Treinamentos constantes sobre os diversos aspectos da tecnologia empregada | Mitigar | Todos |
| Saída de um integrante da equipe de desenvolvimento | Sobrecarga de trabalho para os demais membros | Média | Alto | Encorajamento e comunicação constante entre a equipe | Mitigar | Vítor |
| Saída de um integrante da equipe de gerência | Sobrecarga de trabalho para os demais membros | Baixa | Alto | Compensação com os membros restantes | Aceitar | Victor |
| Baixo entendimento do escopo do projeto | Desenvolvimento do produto incorreto | Baixa | Alto | Comunicação constante entre os membros para manter o alinhamento da equipe | Mitigar | Luan |
| Funcionalidades com maior dificuldade que o esperado | Aumento do tempo de desenvolvimento do projeto, aumentando o custo | Alta | Alto | Estudo prévio sobre as tecnologias mais desafiadoras relativas ao projeto | Mitigar | Luan |
| Baixa compreensão e aplicação da metodologia | Desenvolvimento mal orientado, levando a retrabalho e aumento de custo e tempo | Alta | Alto | Alinhamento sobre os objetivos de cada metodologia, bem como suas práticas | Mitigar | Jéssica |
| Baixa motivação de ambas as equipes | Desenvolvimento atrasado, aumentando custo e tempo do projeto | Média | Alto | Observação por parte da equipe de gerência de cada indivíduo da equipe de desenvolvimento, de forma a fornecer todo suporte necessário | Mitigar | Victor |
| Não respeito aos prazos e cronogramas | Atraso no desenvolvimento das atividades e entregas | Alta | Alto | Comunicação constante entre os membros para manter o alinhamento as atividades e datas de entrega. | Mitigar | Vítor |
| Grande ausência de membros do grupo | Atraso no desenvolvimento do projeto | Baixa | Alto | Comunicação entre os membros da equipe e motivação da equipe | Evitar | Luan |
| Falta de entrosamento entre os integrantes da equipe | Possível desorganização do projeto e má concepção do software | Baixa | Alto | Motivação da equipe em relação ao software a ser implementado | Evitar | Jéssica |
| Baixa comunicação entre a equipe | Falta de integração entre as funcionalidades do software | Baixa | Alto | Maior motivação da equipe | Evitar | Victor |
| Incompatibilidade de horários durante a semana | Baixa transferência de conhecimento entre a equipe  e baixa integração entre as funcionalidades do software | Média | Médio | Reuniões não presenciais, reuniões com menos integrantes, onde cada subgrupo informe o que aconteceu na reunião para o resto da equipe | Mitigar | Vítor |
| Baixa utilização do sistema | Menor integração entre os usuários da aplicação, ocasionando menor transferência de conhecimento | Média | Baixo | Maior investimento na divulgação da aplicação | Evitar | Jéssica |
| Alta utilização do sistema | Sobrecarregamento dos servidores da aplicação | Média | Médio | Aumentar a capacidade de armazenamento e processamento dos servidores | Mitigar | Luan |
| Arquitetura não estar sólida para a construção do sistema | Possibilidade de a aplicação não conseguir ser construída e entregue | Baixa | Alto | Implementar as funcionalidades críticas primeiro para validar a arquitetura utilizada | Evitar | Vítor |