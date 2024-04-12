# Operações candidatas retiradas do:

## Diagrama To be:

### Solicitação da Dieta:
- Cadastrar solicitação de dieta
- Obter solicitações de dieta
- Inserir dieta
- Obter dieta
- Criar carrinho de compras

### Agendamento com profissionais da academia:
- Obter datas disponíveis do profissional
- Cadastrar consulta
- Obter agenda

### Solicitação do Plano de Exercícios:
- Cadastrar solicitações de plano de exercícios 
- Obter solicitações de plano de exercícios
- Inserir plano de exercícios
- Obter plano de exercícios

## Diagrama de Casos de uso:

### UC01:
- Consultar dieta

### UC02:
- Exibir lista da dieta
- Redirecionar para o sistema do supermercado

### UC03:
- Cadastrar a solicitação da dieta

### UC04:
- Consultar plano de exercícios

### UC05:
- Cadastrar a solicitação do plano de exercícios

### UC06:
- Cadastrar consulta.

### UC07:
- Validar as informações
- Consultar agenda

### UC08:
- Exibir as solicitações pendentes
- Exibir as informações da solicitação
- Cadastrar o plano de exercícios

### UC09:
- Cadastrar a dieta

# Lista de operações candidatas:

- Inserir dieta
- Consultar dieta

- Redirecionar para o sistema do supermercado
- Criar carrinho de compras

- Obter datas disponíveis do profissional
- Cadastrar consulta
- Consultar agenda

- Inserir plano de exercícios
- Consultar plano de exercícios

- Cadastrar solicitação
- Consultar solicitações
- Exibir as solicitações pendentes

# Serviços

## Entidades:

| Solicitação |
|-|
| Cadastrar solicitação de dieta |
| Consultar solicitações de dieta |
| Cadastrar solicitações de plano de exercícios |
| Consultar solicitações de plano de exercícios |
| Exibir as informações da solicitação |
| Exibir as solicitações pendentes | 

| Dieta |
|-|
| Inserir dieta |
| Exibir lista de produtos da dieta |
| Consultar dieta |

| Plano de Exercícios |
|-|
| Inserir plano de exercícios |
| Consultar plano de exercícios |

| Consulta |
|-|
| Cadastrar consulta | 
| Obter consulta |

| Aluno |
|-|
| Cadastrar aluno |
| Consultar aluno |

| Nutricionista |
|-|
| Cadastrar nutricionista | 
| Consultar nutricionista |
| Consultar datas disponíveis |

| Personal Trainer |
|-|
| Cadastrar personal trainer | 
| Consultar personal trainer | 
| Consultar datas disponíveis | 

## Tarefas:

| Gerar compra de produtos |
|-|
| Redirecionar para o sistema do supermercado |

## Utilitários:

| Validar informações |
|-|
| Validar as informações do nutricionista |
| Validar as informações do personal trainer |
| Validar as informações do aluno |

# Análise de gaps

<table>
<tr>
<th>Serviço</th>
<th>Tipo</th>
<th>Operação</th>
<th>Cenário de reuso</th>
</tr>

<tr>
<td>Solicitação</td>
<td>Entidade</td>
<td>
+ Cadastrar solicitação de dieta <br/>
+ Consultar solicitações de dieta <br/>
+ Cadastrar solicitações de plano de exercícios <br/>
+ Consultar solicitações de plano de exercícios <br/>
+ Exibir as informações da solicitação <br/>
+ Exibir as solicitações pendentes <br/>
</td>
<td>
Implementar
</td>
</tr>

<tr>
<td>Dieta</td>
<td>Entidade</td>
<td>
+ Inserir dieta <br/>
+ Exibir lista de produtos da dieta <br/>
+ Consultar dieta <br/>
</td>
<td>
Implementar
</td>
</tr>

<tr>
<td>Plano de Exercícios</td>
<td>Entidade</td>
<td>
+ Inserir plano de exercícios <br/>
+ Consultar plano de exercícios <br/>
</td>
<td>
Implementar
</td>
</tr>

<tr>
<td>Consulta</td>
<td>Entidade</td>
<td>
+ Cadastrar consulta <br/>
+ Obter consulta <br/>
</td>
<td>
Implementar
</td>
</tr>

<tr>
<td>Aluno</td>
<td>Entidade</td>
<td>
+ Cadastrar aluno <br/>
+ Consultar aluno <br/>
</td>
<td>
Implementar
</td>
</tr>

<tr>
<td>Nutricionista</td>
<td>Entidade</td>
<td>
+ Cadastrar nutricionista <br/> 
+ Consultar nutricionista <br/>
+ Consultar datas disponíveis <br/>
</td>
<td>
Implementar
</td>
</tr>

<tr>
<td>Personal Trainer</td>
<td>Entidade</td>
<td>
+ Cadastrar personal trainer <br/> 
+ Consultar personal trainer <br/>
+ Consultar datas disponíveis <br/>
</td>
<td>
Implementar
</td>
</tr>

<tr>
<td>Gerar compra de produtos</td>
<td>Tarefa</td>
<td>
+ Redirecionar para o sistema do supermercado <br/> 
</td>
<td>
Reusar
</td>
</tr>

<tr>
<td>Validar informações</td>
<td>Utilitário</td>
<td>
+ Validar as informações do nutricionista <br/> 
+ Validar as informações do personal trainer <br/> 
+ Validar as informações do aluno <br/> 
</td>
<td>
Implementar
</td>
</tr>

</table>

<br/>
