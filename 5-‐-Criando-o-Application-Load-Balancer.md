O Elastic Load Balancing distribui automaticamente seu tráfego de entrada entre vários destinos, como instâncias do EC2, contêineres e endereços IP, em uma ou mais zonas de disponibilidade. 

[Mais detalhes sobre ALB](https://docs.aws.amazon.com/pt_br/elasticloadbalancing/latest/application/introduction.html)

Após entrar no portal da AWS, pesquise por EC2 e clique no resultado exibido.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/3eedd8da-0fb7-4162-82d0-9d16b9c47bef)

# Criando o Target Group

No menu lateral, procure por "Target Groups" e o selecione.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/46890819-a54b-4613-b632-5248755bfd85)

Clique em "Create target Group".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/6a93d91e-d6b6-40a3-8965-209e06c1565f)

Selecione a opção "IP address".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/683b5a37-6cf6-42e4-b071-c2b30029543b)

Insira um nome para o Target Group e selecione a VPC criada.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/ab97ebb1-d752-46ca-999d-0afda54d8429)

Em "Health checks", expanda a opção "Advanced health check settings".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/cbe70dc5-8c37-4b5b-9b13-91e8e789e13d)

No campo "Success codes", insira o código 302 (necessário para o wordpress).

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/736137d6-56ee-4b14-bdf9-666cea1a9e66)

Clique em "Next".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/6dc6d52b-59e3-4c7e-805e-9c13ae4ac322)

Finalize clicando em "Create target group".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/617b547a-910f-4a77-bdf9-5d7bb7cbe20e)

Será exibida a mensagem:

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/1ccc413f-147a-4b03-b422-a870d7c6d6cf)

# Criando o Application Load Balancer



