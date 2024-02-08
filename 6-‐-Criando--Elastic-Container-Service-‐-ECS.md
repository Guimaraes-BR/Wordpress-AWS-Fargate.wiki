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

**O acesso Full não é recomendado, está sendo utilizado somente para a prática.**

# Configurando o serviço para o Wordpress

Após criar a Task definitions, será exibido a mensagem a baixo:

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/b7df6c2f-5c5d-4af8-bb91-e2c79988a8d6)

Para criar o serviço, clique em Deploy e "Create service".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/69563b57-d136-415b-a19e-8aa8b00cdd9c)

Preencha os campos conforme os prints a baixo:

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/70facf50-80af-437c-aa86-c0018a356c09)

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/691a0025-642f-4b1b-b6b2-cbbafe87a04b)

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/05f51db2-9c77-4178-99d9-7c98d0e93124)

Em Networking, selecione a VPC criada, mantendo somente as subnets públicas.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/13846a0d-46c3-417a-9292-c16a93dd8c7f)

Em Load balancing, será utilizado o Application Load balancer e Target Groupjá criados.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/de2a5479-27d9-4d44-8273-7c3cc36bbd1b)

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/faf9bb3e-b752-4d30-af18-fc1034f191d0)

Para finalizar clique em "Create".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/fa2ca3db-4511-4b7a-bcd3-dde7fa306f43)

A criação do serviço levará alguns minutos para finalizar.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/9c7773dd-c4b8-495e-8de2-f8f30fdf76d8)

Ao finalizar a mensagem a baixo será exibida:

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/da051d3e-e0be-41db-b0f9-861bea9c9113)

# Conferindo o acesso ao Wordpress pelo ALB

Ainda na mesma página, selecione a aba "Configuration and Networking", e clique em DNS names.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/c44b790c-9b2b-4014-8e84-43787c524bf8)

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/9b9472fe-ae0a-40e2-88cf-faa6eb1fdb4c)

A tela a baixo será exibida:

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/3b2763ce-8dfd-4a05-b8c7-049eb90a4bab)

Essa tela é exibida porque não houve uma configuração anterior e repare que o link está apontando para o Application Load Balancer.

# Configurando o acesso ao Wordpress

Selecione a linguagem "Português do Brasil e clique em continuar".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/335516fb-ddac-4b19-943e-db8ed45907e2)

Insira um título para o site, nome de usuário, senha, um e-mail válido e clique em "Instalar WordPress".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/5423b20a-a972-4778-87bc-8d9bf696da51)

Neste projeto, como as credenciais do banco de dados foram inseridas diretamente no Dockefile, elas não foram solicitadas.

Na próxima tela, clique em Acessar.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/77043a30-ac37-46e0-9ef5-15bdc118368e)

Insira o usuário e senhas criados e clique no botão "Acessar".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/ce11469c-127b-4b9c-a0dd-2483da6b6d18)

A próxima tela exibida, será a página inicial do Wordpress.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/eca4ef2a-a6d1-45f4-8ec7-2f19b22d750c)

O próximo passo, será associar um domínio DNS.



