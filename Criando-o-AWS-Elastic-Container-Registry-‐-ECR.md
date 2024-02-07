Antes de executarmos os comandos necessários no PowerShell, será necessário criar um repositório na AWS para armazenar a imagem do Wordpress.

O serviço utilizado será o AWS Elastic Container Registry - ECR, que é bem semelhante ao Hub da própria Docker.

[Mais detalhes sobre o ECR](https://aws.amazon.com/pt/ecr/)

Com o portal AWS aberto, pesquise por ECR e clique no resultado "AWS Elastic Container Registry":

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/d145889c-274b-4a73-bbf5-e10f7d27c9be)

Na próxima tela, clique em "Create repository"

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/82b32e05-899f-4ca0-8bba-0f65049d4c15)

Inclua somente o nome do repositório e não será necessário alterar as outras opções.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/8ea7ac63-bf2c-4438-9c81-512b8dae15a8)

Ao final da página, clique em "Create repository".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/cc3fc337-f797-49ff-91d9-4467f413189d)

Confira que o repositório foi crido com sucesso.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/a6c63bac-cc02-4ab8-8eea-32e4e9889228)

Agora será necessário executar alguns comandos no PowerShell, para que a imagem do arquivo Dockerfile seja inserida no AWS ECR e posteriormente utilizada para a criação do contâiner.

Selecione o _checkbox_ do repositório e clique em "View push commands" e será exibido uma tela com os comandos necessários

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/f91b1fda-f270-464b-8864-8125a69622b3)

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/6079504a-0808-4753-822f-6947c4b1fc69)

Selecione o sistema operacional utilizado e execute os comandos, seguindo a ordem de 1 ao 4.







