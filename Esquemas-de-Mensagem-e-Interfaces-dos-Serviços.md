# Esquemas de Mensagens dos Serviços

## Serviço Entidade Aluno

| << Mensagem >> <br/> DadosAluno |
|-|
| - nome: string |
| - email: string |
| - altura: float |
| - peso: float |
| - idade: int |

| << Interface Serviço >> <br/> Aluno |
|-|
| + Cadastrar aluno <br/> &rarr; Input: aluno: DadosAluno |
| + Consultar aluno <br/> &rarr; Input: nome: string <br/> &larr; Output: aluno: DadosAluno |

## Serviço Entidade Dieta

| << Mensagem >> <br/> DadosDieta |
|-|
| - aluno: DadosAluno |
| - nome_nutricionista: string |
| - produtos_cafe_manha: array(string) |
| - produtos_almoco: array(string) |
| - produtos_cafe_tarde: array(string) |
| - produtos_jantar: array(string) |
| - instrucoes: string |
| - data_criacao: date |

| << Interface Serviço >> <br/> Dieta |
|-|
| + Inserir dieta <br/> &rarr; Input: dieta: DadosDieta |
| + Consultar dieta <br/> &rarr; Input: nome_aluno: string <br/> &larr; Output: dieta: DadosDieta |

## Serviço Entidade Plano de exercicios

| << Mensagem >> <br/> DadosPlanoDeExercicios |
|-|
| - aluno: DadosAluno |
| - nome_personal_trainer: string |
| - exercicios: array(string) |
| - instrucoes: string |
| - data_criacao: date |

| << Interface Serviço >> <br/> PlanoDeExercicios |
|-|
| + Inserir plano de exercícios <br/> &rarr; Input: plano_exercicios: DadosPlanoDeExercicios |
| + Consultar plano de exercícios <br/> &rarr; Input: nome_aluno: string <br/> &larr; Output: plano_exercicios: DadosPlanoDeExercicios |

## Serviço Entidade Nutricionista

| << Mensagem >> <br/> DadosNutricionista |
|-|
| - nome: string |
| - email: string |
| - telefone: string |
| - consultas: array(DadosConsulta) |
| - data_disponiveis: array(date) |

| << Interface Serviço >> <br/> Nutricionista |
|-|
| + Cadastrar nutricionista <br/> &rarr; Input: nutricionista: DadosNutricionista |
| + Consultar nutricionista  <br/> &rarr; Input: nome: string <br/> &larr; Output: nutricionista: DadosNutricionista |
| + Consultar datas disponíveis <br/> &rarr; Input: nome: string <br/> &larr; Output: data_disponiveis: array(date) |

## Serviço Entidade Personal Trainer

| << Mensagem >> <br/> DadosPersonalTrainer |
|-|
| - nome: string |
| - email: string |
| - telefone: string |
| - consultas: array(DadosConsulta) |
| - data_disponiveis: array(date) |

| << Interface Serviço >> <br/> PersonalTrainer |
|-|
| + Cadastrar personal trainer <br/> &rarr; Input: personal_trainer: DadosPersonalTrainer |
| + Consultar personal trainer <br/> &rarr; Input: nome: string <br/> &larr; Output: personal_trainer: DadosPersonalTrainer |
| + Consultar datas disponíveis <br/> &rarr; Input: nome: string <br/> &larr; Output: data_disponiveis: array(date) |

## Serviço Entidade Solicitação

| << Mensagem >> <br/> DadosSolicitacao |
|-|
| - codigo: string |
| - aluno: DadosAluno |
| - tipo_solicitacao: string |
| - data_envio: date |

| << Interface Serviço >> <br/> Solicitacao |
|-|
| + Cadastrar solicitação <br/> &rarr; Input: solicitacao: DadosSolicitacao <br/> &larr; Output: codigo: string |
| + Consultar solicitação <br/> &rarr; Input: codigo: string <br/> &larr; Output: soliciacao: DadosSolicitacao |
| + Exibir solicitações pendentes <br/> &rarr; Input: tipo_solicitacao: string <br/> &larr; Output: soliciacoes: array(DadosSolicitacao) |

## Serviço Entidade Consulta

| << Mensagem >> <br/> DadosConsulta |
|-|
| - codigo: string |
| - aluno: DadosAluno |
| - data: date |
| - nome_profissional: string |

| << Interface Serviço >> <br/> Consulta |
|-|
| + Cadastrar consulta <br/> &rarr; Input: consulta: DadosConsulta <br/> &larr; Output: codigo: string |
| + Obter consulta <br/> &rarr; Input: nome_profissional: string <br/> &larr; Output: consultas: array(DadosConsulta) |

## Serviço Utilitário Validar informações

| << Mensagem >> <br/> DadosValidarInformacoes |
|-|
| - informacao: string |
| - resposta: boolean |

| << Interface Serviço >> <br/> ValidarInformacoes |
|-|
| + Validar as informações <br/> &rarr; Input: informacao: string <br/> &larr; Output: resposta: boolean |

## Serviço Tarefa Gerar compra de produtos

| << Mensagem >> <br/> DadosComprarProdutos |
|-|
| - produtos: array(string) |
| - nome_supermercado: string |
| - produtos_selecionados: array(string) |

| << Interface Serviço >> <br/> ComprarProdutos |
|-|
| + Redirecionar para o sistema do supermercado <br/> &rarr; Input: <br/> &emsp; produtos: array(string) <br/> &emsp; nome_supermercado: string |
| + Selecionar itens da dieta para compra <br/> &rarr; Input: produtos: array(string) |


