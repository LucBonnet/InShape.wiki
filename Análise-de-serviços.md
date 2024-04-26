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
- Selecionar itens da dieta para a compra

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

![Serviços](https://github.com/LucBonnet/InShape/assets/125418231/3f69d22e-ae29-45d5-a707-d684ec50ca01)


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
+ Cadastrar solicitação <br/>
+ Consultar solicitação <br/>
+ Consultar solicitações pendentes <br/>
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
+ Selecionar itens da dieta para a compra  <br/> 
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
+ Validar as informações <br/> 
</td>
<td>
Implementar
</td>
</tr>

</table>

<br/>
