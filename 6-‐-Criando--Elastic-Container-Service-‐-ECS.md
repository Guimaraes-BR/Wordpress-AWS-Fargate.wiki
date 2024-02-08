O Amazon Elastic Container Service (Amazon ECS) é um serviço totalmente gerenciado de orquestração de contêineres ajuda a implantar, gerenciar e dimensionar facilmente aplicações conteinerizadas.

[Mais detalhes sobre o AWS ECS](https://docs.aws.amazon.com/pt_br/AmazonECS/latest/developerguide/Welcome.html) 

Agora que já criamos todos os serviços necessários, através do AWS ECS, será criado o Cluster, serviços e tarefas para sua execução.

# Criando o Cluster, Serviços e tasks (Fargate)

Pesquise por ECS e clique no resultado exibido.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/f9e4251c-19b3-48ad-85c1-cb928755ff44)

Na próxima tela clique em "Create cluster".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/193c0c06-16db-426c-8041-cfe240e415b1)

Insira um nome para o Cluster mantenha o checkbox do AWS Fargate selecionado.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/a00354c8-31c9-451e-a766-c2f9c13ff097)

Clique no botão "Create" para finalizar.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/11386fd6-a9ae-414d-a032-815e3b9a810f)

Após alguns minutos o cluster será criado e exibido.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/6dd28111-f50f-47d0-90d4-72ead66ad084)

# Criando a Task definitions

No menu lateral, clique em "Task definitions" e depois em "Create new task definition" e selecione "Create nem task definition".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/f6e902a4-29a7-4bd8-a823-f4e908a9fa50)

Insira um nome e confira se o _checkbox _ "AWS Fargate" esteja marcado.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/36f23a4e-3959-4257-b0b5-3c89dd044dd2)

Configure o tamanho e selecione a role "ecsTaskExecution".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/95a1c2ad-461d-45be-b073-7843073fbc30)

Preencha as informações referente ao contêiner e insira a URI que foi gerada no AWS ECR.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/23e8f117-1127-43cf-aee5-054a07f6e83f)

Desmarque a opção de "Use log Collection".

Clique em "Create" para finalizar.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/d3780400-8351-44b5-bb51-890f58386d1f)

# Configurando a Role ecsTaskExecution

Antes de prosseguir, será necessário acrescentar uma policy nessa Role, que permitirá ao AWS ECS criar os recursos necessários.

Pesquise por IAM e clique no resultado exibido.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/03281a87-42b2-4286-8380-a98e54c66f16)

No menu lateral, clique em Roles e pesquise por "ecsTaskExecution".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/f121d0a0-f3ad-48f9-99a1-5a78c9bcae7b)

Clique no nome da Role e na aba "Permissions", clique em "add permissions" e "Atach policies"

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/30bc2444-c5bf-457a-821a-1711a8ba86c1)

Pesquise por "AmazonECS_FullAccess", clque no _checkbox_ e depois no botão "Add permissions".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/274747aa-3fa5-4054-a81d-038391f10e05)

Confira se a policy foi incluída corretamente para finalizar a ação.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/2c8d971a-8694-461a-9751-92aec97169fa)

## O acesso Full não é recomendado, está sendo utilizado somente para a prática.






