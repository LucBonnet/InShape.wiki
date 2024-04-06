![Diagrama de casos de uso](https://github.com/LucBonnet/InShape/assets/36719698/8db98e40-8eaa-4962-bc3a-4ea37af626ac)

## Especificação dos casos de uso

### UC01 - Consultar dieta

<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC01 - Consultar dieta</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Consultar dieta cadastrada pelo Nutricionista</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Aluno</td>
  </tr>
  <tr>
    <th align="left">Prioridade</th>
    <td>Média</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td>O Aluno deve possuir uma dieta</td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td></td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O Aluno seleciona a opção consultar dieta.<br/>
      2. O sistema exibe a dieta.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo: <br/>Aluno não possui uma dieta</th>
    <td>Após a etapa 1 do fluxo o principal:<br/>
      2. O sistema exibe uma mensagem avisando que o aluno não possui uma dieta.
      </td>
  </tr>
</table>

<br/>

### UC02 - Selecionar produtos da dieta

<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC02 - Selecionar produtos da dieta</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Este caso de uso descreve como o Aluno escolhe os itens da sua dieta para criar um carrinho de compras no supermercado</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Aluno, Supermercado</td>
  </tr>
  <tr>
    <th align="left">Prioridade</th>
    <td>Baixa</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td>O Aluno deve possuir uma dieta</td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td></td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O Aluno seleciona a opção comprar itens da dieta.<br/>
      2. O sistema exibe uma lista com os itens da dieta do Aluno.<br/>
      3. O Aluno seleciona os itens que deseja comprar.<br/>
      4. O sistema envia os dados para o sistema do supermercado, montando um carrinho de compras com os itens selecionados.<br/>
    </td>
  </tr>
</table>

<br/>

### UC03 - Solicitar dieta

<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC03 - Solicitar dieta</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Este caso de uso descreve as etapas para solicitar uma dieta</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Aluno</td>
  </tr>
  <tr>
    <th align="left">Prioridade</th>
    <td>Alta</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td></td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td>Solicitação de dieta cadastrada</td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O Aluno seleciona a opção solicitar dieta.<br/>
      2. O sistema exibe um formulário para a coleta de preferências do Aluno.<br/>
      3. O Aluno preenche o formulário.<br/>
      4. O sistema cadastra a solicitação da dieta.<br/>
    </td>
  </tr>
</table>

<br/>

### UC04 - Consultar plano de exercícios

<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC04 - Consultar plano de exercícios</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Consultar plano de exercício do Aluno</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Aluno</td>
  </tr>
  <tr>
    <th align="left">Prioridade</th>
    <td>Média</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td>O Aluno deve possuir um plano de exercícios</td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td></td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O Aluno seleciona a opção consultar plano de exercícios.<br/>
      2. O sistema exibe o plano de exercícios.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo: <br/>Aluno não possui um plano de exercícios</th>
    <td>Após a etapa 1 do fluxo o principal:<br/>
      2. O sistema exibe uma mensagem avisando que o aluno não possui um plano de exercícios.
      </td>
  </tr>
</table>

<br/>

### UC05 - Solicitar plano de exercícios

<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC05 - Solicitar plano de exercícios</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Este caso de uso descreve as etapas para solicitar um plano de exercícios</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Aluno</td>
  </tr>
  <tr>
    <th align="left">Prioridade</th>
    <td>Alta</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td></td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td>Solicitação de plano de exercício cadastrada</td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O Aluno seleciona a opção solicitar plano de exercícios.<br/>
      2. O sistema exibe um formulário para a coleta de preferências do Aluno.<br/>
      3. O Aluno preenche o formulário.<br/>
      4. O sistema cadastra a solicitação do plano de exercícios.<br/>
    </td>
  </tr>
</table>

<br/>

### UC06 - Agendar consulta

<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC06 - Agendar consulta</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Responsável por agendar uma consulta</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Aluno</td>
  </tr>
  <tr>
    <th align="left">Prioridade</th>
    <td>Alta</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td></td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td>A consulta vai ser agendada</td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O Aluno escolhe a opção marcar consulta.<br/>
      2. O sistema exibe um formulário com o nome dos Nutricionistas disponíveis.<br/>
      3. O Aluno escolhe o Nutricionista desejado.<br/>
      4. O sistema exibe as datas disponíveis para consulta.<br/>
      5. O Aluno escolhe a data desejada.<br/>
      6. O sistema cadastra a consulta.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo: <br/>O Aluno escolhe marcar consulta com o Personal Trainer</th>
    <td>Após a etapa 2 do fluxo o principal:<br/>
      3. O Aluno escolhe o Personal Trainer desejado.<br/>
      4. O sistema exibe as datas disponíveis para consulta.<br/>
      5. O Aluno escolhe a data desejada.<br/>
      6. O sistema cadastra a consulta.<br/>
      </td>
  </tr>
</table>

<br/>

### UC07 - Consultar agenda

<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC07 - Consultar agenda</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Responsável pela consulta da agenda do profissional</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Nutricionista, Personal Trainer</td>
  </tr>
  <tr>
    <th align="left">Prioridade</th>
    <td>Média</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td></td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td></td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O Nutricionista escolhe a opção consultar agenda.<br/>
      2. O sistema valida as informações do Nutricionista.<br/>
      3. O sistema exibe a agenda do profissional.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo</th>
    <td>
      1. O Personal Trainer escolhe a opção consultar agenda.<br/>
      2. O sistema valida as informações do Personal Trainer.<br/>
      3. O sistema exibe a agenda do profissional.<br/>
    </td>
  </tr>
</table>

<br/>

### UC08 - Criar plano de exercícios

<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC08 - Criar plano de exercícios</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Cadastrar plano de exercícios solicitado pelo aluno</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Personal Trainer</td>
  </tr>
  <tr>
    <th align="left">Prioridade</th>
    <td>Alta</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td>O Aluno deve ter feito uma solicitação de plano de exercícios</td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td>Plano de exercícios criado</td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O Personal Trainer seleciona a opção ver solicitações de planos de exercícios.<br/>
      2. O sistema exibe as solicitações pendentes.<br/>
      3. O Personal Trainer seleciona uma solicitação.<br/>
      4. O sistema exibe as informações da solicitação.<br/>
      5. O Personal Trainer seleciona a opção criar treino.<br/>
      6. O sistema exibe um formulário em branco.<br/>
      7. O Personal Trainer insere as informações do plano de exercícios.<br/>
      8. O sistema cadastra o plano de exercícios.<br/>
    </td>
  </tr>
</table>

<br/>

### UC09 - Criar dieta

<table>
  <tr>
    <th align="left">Identificação</th>
    <td>UC09 - Criar dieta</td>
  </tr>
  <tr>
    <th align="left">Função</th>
    <td>Cadastrar dieta solicitada pelo aluno</td>
  </tr>
  <tr>
    <th align="left">Atores</th>
    <td>Nutricionista</td>
  </tr>
  <tr>
    <th align="left">Prioridade</th>
    <td>Alta</td>
  </tr>
  <tr>
    <th align="left">Pré-condição</th>
    <td>O Aluno deve ter feito uma solicitação de uma dieta</td>
  </tr>
  <tr>
    <th align="left">Pós-condição</th>
    <td>Dieta criada</td>
  </tr>
  <tr>
    <th align="left">Fluxo principal</th>
    <td>
      1. O Nutricionista seleciona a opção ver solicitações de dietas.<br/>
      2. O sistema exibe as solicitações pendentes.<br/>
      3. O Nutricionista seleciona uma solicitação.<br/>
      4. O sistema exibe as informações da solicitação.<br/>
      5. O Nutricionista seleciona a opção criar dieta.<br/>
      6. O sistema exibe um formulário em branco.<br/>
      7. O Nutricionista insere as informações da dieta.<br/>
      8. O sistema cadastra a dieta.<br/>
    </td>
  </tr>
</table>

<br/>