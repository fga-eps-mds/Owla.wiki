# Relatório de Casos de Teste

| Data | Versão | Descrição | Autor |
| ---- | :----: | --------- | :---: |
| 03/09/2016 | 0.1 | Editando caso de uso 01 | Matheus Joranhezon |
| 03/09/2016 | 0.2 | Editando caso de uso 02 | Matheus Joranhezon |
| 03/09/2016 | 0.3 | Editando caso de uso 07 | Matheus de Sousa Bernardo |
| 03/09/2016 | 0.4 | Editando caso de uso 08 | Matheus de Sousa Bernardo |
| 03/09/2016 | 0.5 | Editando caso de uso 03 | Matheus Joranhezon |
| 03/09/2016 | 0.6 | Editando caso de uso 04 | Matheus Richard |
| 03/09/2016 | 0.7 | Editando caso de uso 05 | Matheus Richard |
| 03/09/2016 | 0.8 | Editando caso de uso 06 | Matheus Richard |
| 03/09/2016 | 0.9 | Editando caso de uso 09 | Lucas Martins |
| 03/09/2016 | 1.0 | Editando caso de uso 10 | Lucas Martins |
| 03/09/2016 | 1.1 | Editando caso de uso 11 | Lucas Martins |
| 03/09/2016 | 1.2 | Editando caso de uso 15 | Matheus Joranhezon |
| 04/09/2016 | 1.3 | Editando Manter Membro e Manter Sala | Matheus Joranhezon |
| 04/09/2016 | 1.4 | Adicionando caso de uso Banir Membro | Matheus Joranhezon |
| 04/09/2016 | 1.5 | Editando caso de uso 12 | Lucas Martins |
| 04/09/2016 | 1.5 | Editando caso de uso 13 | Lucas Martins |
| 04/09/2016 | 1.6 | Editando caso de uso 10 | Lucas Martins |
| 04/09/2016 | 1.7 | Editando numeração dos casos de teste | Matheus Joranhezon |
| 04/09/2016 | 1.8 | Adicionando links | Matheus Joranhezon |
| 05/09/2016 | 1.9 | Revisão Geral| Matheus de Sousa Bernardo |
| 10/09/2016 | 2.0 | Editando caso de uso 16 | Lucas Martins |
| 21/09/2016 | 2.1 | Adicionando resultados dos testes | Matheus Joranhezon |
| 21/09/2016 | 2.2 | Adicionando resultados dos testes | Matheus Joranhezon |
------------------------------------------------------------------------------------

* [UC01 - Realizar Login](#1-uc01---realizar-login)
* [UC02 - Manter Membro](#2-uc02---manter-membro)
* [UC03 - Manter Sala](#3-uc03---manter-sala)
* [UC04 - Manter Pergunta](#4-uc04---manter-pergunta)
* [UC05 - Manter Arquivo](#5-uc05---manter-arquivo)
* [UC06 - Realizar Busca](#6-uc06---realizar-busca)
* [UC07 - Perguntar em Anonimato](#7-uc07---perguntar-em-an%C3%B4nimoo)
* [UC08 - Banir Membro](#8-uc08---banir-membro)
* [UC09 - Denunciar Pergunta](#9-uc09---denunciar-pergunta)
* [UC10 - Favoritar Pergunta](#10-uc10---curtir-pergunta)
* [UC11 - Manter Tags](#11-uc11---manter-tag)
* [UC12 - Manter Resposta](#12-uc12---manter-resposta)
* [UC13 - Manter Resposta](#13-uc13---denunciar-resposta)
* [UC14 - Cadastrar em Sala](#14-uc14---cadastrar-em-sala)
* [UC15 - Visualizar Autores](#15-uc15---visualizar-autores)
* [UC16 - Manter Tópico](#16-uc16---manter-t%C3%B3pico)

------------------------------------------------------------------------------------


##1. UC01 - Realizar Login
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC01 - Membro Válido | Login realizado com campos válidos | Login realizado com sucesso | Login realizado com sucesso | OK |
| TC02 - Membro Inválido | Login realizado utilizando campos inválidos | Falha no Login | Falha no Login | OK |

##2. UC02 - Manter Membro
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC03 - Membro Cadastrado com Sucesso | Os campos para cadastro foram preenchidos de maneira válida | Membro cadastrado com sucesso | Membro cadastrado com sucesso | OK |
| TC04 - Erro no cadastro | Os campos para cadastro foram preenchidos de maneira inválida | Membro não foi cadastrado | ------ | ------ |
| TC05 - Erro na Edição de Cadastro | Os campos para edição de um cadastro foram preenchidos de maneira inválida | Membro não foi editado com sucesso | Membro não foi editado com sucesso | OK |
| TC06 - Edição de Cadastro feito com Sucesso | Os campos para edição de um cadastro foram preenchidos de maneira válida | Membro foi editado com sucesso | Os campos para edição de um cadastro foram preenchidos de maneira válida | Membro foi editado com sucesso | OK |

##3. UC03 - Manter Sala
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC07 - Sala Válida | Os campos da sala foram preenchidos de maneira válida | A sala foi criada com sucesso | A sala foi criada com sucesso | OK |
| TC08 - Sala Inválida | Os campos da sala foram preenchidas de maneira inválida | A sala não foi criada | A sala não foi criada | OK |
| TC09 - Edição de Sala Inválida | Os campos de edição da sala foram preenchidos de maneira inválida | A sala não foi editada | A sala não foi editada | OK |
| TC10 - Edição de Sala feita com Sucesso | Os campos de edição da sala foram preenchidos de maneira válida | A sala foi editada com sucesso| A sala foi editada com sucesso | OK |
| TC11 - Exclusão de Sala feita com Sucesso | O moderador excluiu a sala e todo o conteúdo presente nela | A sala foi excluída com sucesso | A sala foi excluída com sucesso | OK |



##4. UC04 - Manter Pergunta
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC12 - Pergunta criada com sucesso | Cadastro válido de pergunta | Cadastro bem-sucedido | Cadastro bem-sucedido | OK |
| TC13 - Falha na criação de Pergunta |Cadastro inválido de pergunta | Falha no cadastro | Falha no cadastro | OK |
| TC14 - Edição Feita com Sucesso | Edição válida de pergunta | Edição bem-sucedida | Edição bem-sucedida | OK |
| TC15 - Falha na Edição | Edição inválida de pergunta | Falha na edição | Falha na edição | OK |
| TC16 - Exclusão Feita com Sucesso | Exclusão válida de pergunta | Exclusão válida | Exclusão válida | OK |
| TC17 - Falha na Exclusão | Exclusão inválida de pergunta | Falha na exclusão | ----- | ----- |

##5. UC05 - Manter Arquivo
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC18 - Anexo de arquivo feito com sucesso | Anexo válido de arquivo | Anexo bem-sucedido | ----- | ----- |
| TC19 - Exclusão de arquivo feito com sucesso | Exclusão válida de arquivo | Exclusão bem-sucedida | ----- | ----- |
| TC20 - Alteração de arquivo | Alteração válida de arquivo | Alteração bem-sucedida | ----- | ----- |
| TC21 - Falha no anexo de um arquivo | Anexo inválido de arquivo | Falha no anexo | ----- | ----- |
| TC22 - Falha na edição de um arquivo | Edição inválida de anexo | Falha na edição | ----- | ----- |

##6. UC06 - Realizar Busca
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC23 - Busca realizada com sucesso | Tópico pesquisado está no banco | Sistema retorna tópico pesquisado | ----- | ----- |
|TC24 - Falha na busca| Tópico pesquisado não está no banco | Sistema retorna mensagem explicando que não existe o tópico | ------ | ------ |

##7. UC07 - Perguntar em Anônimo
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC25 - Pergunta em anônimo feita com sucesso| Membro faz pergunta em modo anônimo  | Mensagem é postada no feed de maneira anônima | ----- | ----- |
|TC26 - Falha na pergunta em anônimo| Membro não faz pergunta em modo anônimo | Sistema retorna mensagem de erro | ------ | ------ |

##8. UC08 - Banir Membro
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC27 - Membro Banido com Sucesso | O moderador de sala excluiu o membro da sala. | O membro foi excluído da sala | ----- | ------ |


##9. UC09 - Denunciar Pergunta
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC28 - Denúncia feita com sucesso | Tentativa de efetuar denúncia | Denúncia realizada com sucesso | ----- | ----- |
| TC29 - Falha na Denuncia | Tentativa de denúncia por usuário não logado, ou não cadastrado em sala, ou com campos inválidos | Denúncia não realizada | ----- | ----- |

##10. UC10 - Curtir Pergunta
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC30 - Pergunta curtida com Sucesso | Tentativa de curtir pergunta | Pergunta curtida com sucesso | ----- | ----- |
| TC31 - Falha ao curtir pergunta | Tentativa de curtir pergunta por usuário não logado ou não cadastrado em sala| Pergunta não curtida | ----- | ----- |

##11. UC11 - Manter _Tag_
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC32 - _Tag_ adicionada com sucesso | Tentativa de inclusão de _tag_ em uma pergunta | Tag adicionada com sucesso | ----- | ----- |
| TC33 - Falha na adição de _Tag_ | Tentativa de adição de _tag_ por usuário não logado, ou não cadastrado em sala, ou com campos inválidos | _Tag_ não adicionada | ----- | ----- |
| TC34 - Edição de _Tag_ feita com sucesso | Campos de edição de uma _tag_ preenchidos corretamente | _Tag_ editada com sucesso | ----- | ----- |
| TC35 - Falha na Edição de _Tag_ | Campos de edição de uma _tag_ preenchidos incorretamente | Edição de _Tag_ não realizada | ----- | ----- |
| TC36 - Exclusão de _Tag_ feita com sucesso | Solicitação de exclusão de _tag_ do Banco de Dados | _Tag_ excluída com sucesso | ----- | ----- |
| TC37 - Falha na Exclusão de _Tag_ | Tentativa de exclusão de _tag_ por usuário não logado ou não cadastrado em sala | _Tag_ não excluída | ----- | ----- |

##12. UC12 - Manter Resposta
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC38 - Resposta efetuada com sucesso | Cadastro válido de resposta | Resposta bem-sucedida | Resposta bem-sucedida | OK |
| TC39 - Falha ao efetuar resposta |Cadastro inválido de resposta | Falha ao efetuar resposta | Falha ao efetuar resposta | OK |
| TC40 - Edição Feita com Sucesso | Edição válida de resposta | Edição bem-sucedida | Edição bem-sucedida | OK |
| TC41 - Falha na Edição | Edição inválida de resposta | Falha na edição | Falha na edição | OK |
| TC42 - Exclusão Feita com Sucesso | Exclusão válida de resposta | Exclusão bem-sucedida | Exclusão bem-sucedida | OK |
| TC43 - Falha na Exclusão | Exclusão inválida de resposta | Falha na exclusão | ----- | ----- |

##12. UC13 - Denunciar Resposta
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC44 - Denúncia efetuada com sucesso | Tentativa de efetuar denúncia | Denúncia realizada com sucesso | ----- | ----- |
| TC45 - Falha na denúncia | Tentativa de denúncia por usuário não logado, ou não cadastrado em sala, ou com campos inválidos | Denúncia não realizada | ----- | ----- |

##14. UC14 - Cadastrar em Sala
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC46 - Cadastrado com sucesso | Cadastro de sala com informações válidas | Cadastro bem-sucedido | ----- | ----- |
| TC47 - Falha no cadastro | Cadastro de sala com informações inválidas | Falha no cadastro | ----- | ----- |

##15. UC15 - Visualizar Autores
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC48- Autores visualizados com sucesso | Opção de visualizar autores aparece e funciona com sucesso. | Autores visualizados com sucesso | ------ | ------ |
| TC49 - Incapaz de visualizar autores | Opção de visualizar autores não aparece para membros de sala. | Membros de sala não conseguem ver os autores de mensagens anônimas | ------ | ------ |

##16. UC16 - Manter Tópico
| Caso de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| ------------- | :-----: | ------------------ | :--------------: | ------ |
| TC50 - Tópico criado com sucesso | Cadastro válido de tópico | Criação de tópico bem-sucedida | Criação de tópico bem-sucedida | OK |
| TC51 - Falha ao criar tópico | Cadastro inválido de tópico | Falha ao criar tópico | Falha ao criar tópico | OK |
| TC52 - Edição Feita com Sucesso | Edição válida de tópico | Edição bem-sucedida | Edição bem-sucedida | OK |
| TC53 - Falha na Edição | Edição inválida de tópico | Falha na edição | Falha na edição | OK |
| TC54 - Exclusão Feita com Sucesso | Exclusão válida de tópico | Exclusão bem-sucedida | Exclusão bem-sucedida | OK |
| TC55 - Falha na Exclusão | Exclusão inválida de tópico | Falha na exclusão | ----- | ----- |