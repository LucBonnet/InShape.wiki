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

### Políticas e SLA's

- O sistema deverá estar disponível 99% do tempo.
- Um aluno não pode ter acesso às informações pessoais de outros alunos.
- O sistema deverá consultar um aluno em um tempo menor à 1 segundo.
- O sistema deverá cadastrar um aluno em um tempo menor à 1 segundo.

### Diagrama UML

![Aluno](https://github.com/LucBonnet/InShape/assets/36719698/ecdf0610-43d0-48f6-a0d7-53cc48ee3564)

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

### Políticas e SLA's

- O sistema deverá estar disponível 99% do tempo.
- O sistema deverá consultar uma dita em um tempo menor à 3 segundos.
- O sistema deverá cadastrar uma dieta em um tempo menor à 3 segundos.

### Diagrama UML

![Dieta](https://github.com/LucBonnet/InShape/assets/36719698/6229d911-bec6-4d97-a6b7-b086c87e3e4f)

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

### Políticas e SLA's

- O sistema deverá estar disponível 99% do tempo.
- O sistema deverá consultar um plano de exercícios em um tempo menor à 3 segundos.
- O sistema deverá cadastrar um plano de exercícios em um tempo menor à 3 segundos.

### Diagrama UML

![PlanoDeExercício](https://github.com/LucBonnet/InShape/assets/36719698/d86d0bef-a6eb-4bd3-9670-144419213a78)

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

### Políticas e SLA's

- O sistema deverá estar disponível 99% do tempo.
- Um nutricionista não pode ter acesso às informações pessoas e de consultas de outros nutricionistas.
- O sistema deverá consultar um nutricionista em um tempo menor à 1 segundo.
- O sistema deverá cadastrar um nutricionista em um tempo menor à 1 segundo.
- O sistema deverá consultar as datas disponíveis do nutricionista em um tempo menor à 2 segundos.

### Diagrama UML

![Nutricionista](https://github.com/LucBonnet/InShape/assets/36719698/308cef2e-4e99-44e7-9980-10cd2e5e6db2)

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

### Políticas e SLA's

- O sistema deverá estar disponível 99% do tempo.
- Um personal trainer não pode ter acesso às informações pessoas e de consultas de outros personal trainers.
- O sistema deverá consultar um personal trainer em um tempo menor à 1 segundo.
- O sistema deverá cadastrar um personal trainer em um tempo menor à 1 segundo.
- O sistema deverá consultar as datas disponíveis do personal trainer em um tempo menor à 2 segundos.

### Diagrama UML

![PersonalTrainer](https://github.com/LucBonnet/InShape/assets/36719698/abe7113b-f649-4e4b-a3a7-5fb8de0f4828)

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

### Políticas e SLA's

- O sistema deverá estar disponível 99% do tempo.
- O sistema deverá consultar uma solicitação em um tempo menor à 1 segundo.
- O sistema deverá cadastrar uma solicitação em um tempo menor à 1 segundo.
- O sistema deverá exibir as solicitações pendentes em um tempo menor à 5 segundos.

### Diagrama UML

![Solicitação](https://github.com/LucBonnet/InShape/assets/36719698/b2ad49bf-f949-4217-bcd9-24c9d9668077)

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

### Políticas e SLA's

- O sistema deverá estar disponível 99% do tempo.
- O sistema deverá obter uma consulta em um tempo menor à 1 segundo.
- O sistema deverá cadastrar uma consulta em um tempo menor à 1 segundo.
- O registro da consulta deve estar consistente entre os alunos, nutricionistas e personal trainers de forma transacional para garantir a criação de consultas simultâneas.
- O sistema deverá suportar pelo menos 10 cadastros de consultas simultâneos.

### Diagrama UML

![Consulta](https://github.com/LucBonnet/InShape/assets/36719698/3266d9fc-e985-4bd2-85b5-bcedf19dbae5)

## Serviço Utilitário Validar informações

| << Mensagem >> <br/> DadosValidarInformacoes |
|-|
| - informacao: string |
| - resposta: boolean |

| << Interface Serviço >> <br/> ValidarInformacoes |
|-|
| + Validar as informações <br/> &rarr; Input: informacao: string <br/> &larr; Output: resposta: boolean |

### Políticas e SLA's

- O sistema deverá estar disponível 99% do tempo.
- O sistema deverá validar as informações em um tempo menor de 0.5 segundos.
- O sistema deverá suportar no mínimo 100 requisições por segundo.

### Diagrama UML

![ValidarInformacoes](https://github.com/LucBonnet/InShape/assets/36719698/6efe51e3-e28a-4cb2-8ce6-be412e56aa12)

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

### Políticas e SLA's

- O sistema deverá estar disponível 99% do tempo.
- O sistema deverá selecionar os itens da dieta em um tempo menor de 2 segundos.
- O sistema deverá garantir a integridade da comunicação com sistemas externos.

### Diagrama UML

![GerarCompra](https://github.com/LucBonnet/InShape/assets/36719698/ea24719d-5ecc-41a8-9fd2-f797a7be7461)

