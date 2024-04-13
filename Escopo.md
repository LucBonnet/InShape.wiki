# Histórias do usuário

- **H01**: Como aluno, eu posso me cadastrar para poder acessar o sistema.
- **H02**: Como aluno, eu posso consultar a minha dieta para ver as recomendações do nutricionista.
- **H03**: Como aluno, eu posso selecionar os produtos da dieta para comprá-los no mercado.
- **H04**: Como aluno, eu posso solicitar uma dieta para descobrir a melhor dieta para mim.
- **H05**: Como aluno, eu posso consultar meu plano de exercícios para ver as recomendações do personal trainer.
- **H06**: Como aluno, eu posso solicitar um plano de exercícios para descobrir o melhor roteiro de exercícios para mim.
- **H07**: Como aluno, eu posso agendar uma consulta com um profissional da academia para ter um contato direto com o profissional.
- **H08**: Como nutricionista, eu posso consultar a minha agenda para verificar meus compromissos.
- **H09**: Como nutricionista, eu posso me cadastrar para poder acessar o sistema.
- **H10**: Como personal trainer, eu posso consultar a minha agenda para verificar meus compromissos.
- **H11**: Como personal trainer, eu posso criar um plano de exercícios para auxiliar o aluno.
- **H12**: Como personal trainer, eu posso me cadastrar para poder acessar o sistema.
- **H13**: Como nutricionista, eu posso criar uma dieta para auxiliar o aluno.

## Critérios de aceite

### H01:
* O aluno não pode se cadastrar se ele já estiver cadastrado.

### H02:
* O aluno não pode consultar a dieta se não tiver solicitado uma.
* O sistema encontrando a dieta do aluno deve exibi-la para ele.
* O sistema não encontrando a dieta, deve indicar que o aluno ainda não contem uma dieta.

### H03:
* O aluno não pode selecionar os produtos da dieta se não tiver uma dieta.
* O sistema deve redirecionar o aluno para o sistema do mercado com os produtos selecionados.

### H04: 
* O aluno não pode solicitar uma dieta se não enviar suas informações e preferências.

### H05:
* O aluno não pode consultar o plano de exercícios se não tiver solicitado um.
* O sistema encontrando o plano de exercícios do aluno deve exibi-lo para ele.
* O sistema não encontrando o plano de exercícios, deve indicar que o aluno ainda não contem um plano de exercícios.

### H06: 
* O aluno não pode solicitar um plano de exercícios se não enviar suas informações e preferências.

### H07:
* O aluno não pode agendar uma consulta se não selecionar o profissional desejado.
* O sistema encontrando o profissional deve disponibilizar os dias e horários disponíveis para a consulta.

### H08:
* O sistema encontrando o nutricionista deve disponibilizar sua agenda.

### H09:
* O nutricionista não pode se cadastrar se ele já estiver cadastrado.

### H10:
* O sistema encontrando o personal trainer deve disponibilizar sua agenda.

### H11:
* O personal trainer não pode criar um plano de exercícios caso não seja solicitado pelo aluno.
* O sistema recebendo o plano de exercícios do personal trainer deve disponibiliza-lo para o aluno.

### H12:
* O personal trainer não pode se cadastrar se ele já estiver cadastrado.

### H13:
* O nutricionista não pode criar uma dieta caso não seja solicitada pelo aluno.
* O sistema recebendo a dieta do nutricionista deve disponibiliza-la para o aluno.

## Backlog inicial do projeto

| ID | Funcionalidades | Prioridade |
| - | - | - |
| H01 | Cadastrar aluno | Baixa |
| H02 | Consultar dieta | Média |
| H03 | Selecionar produtos da dieta | Baixa |
| H04 | Solicitar dieta | Alta |
| H05 | Consultar plano de exercícios | Média |
| H06 | Solicitar plano de exercícios | Alta |
| H07 | Agendar consulta | Alta |
| H08 | Consultar agenda | Média |
| H09 | Cadastrar nutricionista | Baixa |
| H10 | Consultar agenda | Média |
| H11 | Criar plano de exercícios | Alta |
| H12 | Cadastrar personal trainer | Baixa |
| H13 | Criar dieta | Alta |