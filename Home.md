Welcome to the Wordpress-AWS-Fargate wiki!

Neste projeto, o objetivo principal será de criar e configurar o Wordpress na AWS como contêiner.

As configurações que envolvem o Wordpress, não serão aprofundadas.

## **Serviços utilizados:**

* Docker;
* AWS VPC;
* AWS RDS;
* AWS ECR;
* AWS ECS/Fargate;
* AWS Application Load Balancer;
* AWS Route 53;
* AWS Certificate Manager.


## **Premissas**

Para criar a imagem do Wordpress, será necessário que o "Docker" já esteja instalado em seu computador.

[Página Docker](https://docs.docker.com/engine/install/)

Será necessária uma conta na AWS.

[Site AWS](https://aws.amazon.com/pt/)

Para esse projeto, pode-se utilizar o usuário root, mas é recomendado que se crie outro usuário por questões de segurança.

Após criar a conta, será necessário instalar o Command Line Interface (_CLI_) da AWS e posteriormente criar um usuário de acesso na AWS

[Instalar o CLI](https://docs.aws.amazon.com/pt_br/cli/latest/userguide/cli-chap-welcome.html)

Criar usuário para acesso via CLI (veja até o final da página).

[Criar usuário](https://docs.aws.amazon.com/pt_br/cli/latest/userguide/cli-authentication-user.html)

_**### A execução deste projeto irá gerar custos nas execuções dos serviços, sendo assim, destrua o ambiente caso não seja mais utilizado.**_

# Diagrama

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/106b9f0e-a5bd-451c-beb8-c42a5e40190f)



