## Serviço Tarefa Gerar compra de produtos

### Métrica 1:
Disponibilidade do serviço para receber uma requisição: o serviço deve estar disponível para receber uma requisição a qualquer momento.

#### Alertas: enviar uma mensagem para a equipe de suporte caso o tempo de indisponibilidade ultrapasse 2 minutos.

#### Incidentes: o serviço ficará indisponível para uso.

#### Ação corretiva: considerando que existem duas instâncias do serviço, após a indisponibilidade, as requisições serão redirecionadas para a instância de backup.

### Métrica 2:
Tempo médio para seleção de itens da dieta: tempo que a operação utiliza para selecionar os itens da dieta do aluno.

#### Alertas: enviar uma mensagem para a equipe de suporte caso o tempo de resposta da operação de seleção dos itens da dieta ultrapasse 2 segundos em pelo menos duas ocasiões em menos de 1 minuto.

#### Incidentes: a comunicação com o serviço ficará sobrecarregada, podendo gerar indisponibilidade.

#### Ação corretiva: criar um nova instância do serviço para garantir a carga necessária.

### Métrica 3:
Integridade de comunicação com sistemas externos: o serviço deve garantir a integridade na comunicação com os sistemas externos utilizados.

#### Alertas: enviar uma mensagem para a equipe de suporte caso existam 5 erros na comunicação com os serviços externos em um intervalo de 3 minutos.

#### Incidentes: não será possível a comunicação com os serviços externos, gerando indisponibilidade em parte do serviço, não garantindo a sua completude.

#### Ação corretiva: investigar o processo de comunicação com os serviços externos para identificar se o problema está no sistema externo ou interno.

## Métricas de negócio

- MN01: Facilitar o acesso do aluno a sua dieta.
- MN02: Diminuição de recursos humanos por disponibilizar as opções de forma online
- MN03: Aumento na aderência de alunos à academia por conta do sistema
- MN04: Facilitar a comunicação do aluno com o profissional da academia