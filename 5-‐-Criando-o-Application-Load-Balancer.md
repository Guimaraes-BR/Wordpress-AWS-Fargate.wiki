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

# Criando o Security Group

Será necessário criar um Security group para ser utilizado com o Load balancer.

Na mesma página, o menu lateral procure por "Security Groups" e o selecione.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/b617749e-8253-4e9b-8e99-c7ac4d90f351)

Clique em "Create Security Group".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/1570125b-4383-4ea9-a17c-34cbe4ce4c7d)

Insira um nome e selecione a VPC criada.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/a31506dd-0ed3-432f-98cf-2366803a109d)

Em "Inbound rules", clique em Add rule e insira as informações a baixo.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/94209c97-ccd7-4b27-b64c-98dfdd8e4268)

Para Finalizar, clique em "Create security group".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/17f268c6-4fa4-4c13-b25b-54af8ffc3967)

Será exibida a mensagem:

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/b31337e9-f710-449b-8e21-51831512cfae)

# Criando o Application Load Balancer

Na mesma página, o menu lateral procure por "Load Balancers" e o selecione.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/e306f69a-e1d9-43d7-87c6-f75a6ea80a98)

Clique em "Create load Balancer".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/397f19ff-6e9c-4462-96d4-f3379f00f109)

Em Load balancer types, em Application Load Balancer, clique em Create.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/e7b531e4-b5c6-45f9-ad19-5f82502c4d8c)

Insira um nome.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/37404471-805f-476d-b30d-dd6fefadc2c0)

Selecione a VPC criada e selecione as subnets públicas.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/91972782-d7ca-4a38-82ff-20708151abaf)

Selecione o Security Group criado.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/fe05d3e6-0610-4643-b868-daef09fdd078)

Em "Listeners and routing", configure os listeners e associe ao Target Group criado, conforme imagem a baixo:

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/f6a8a0a3-b037-4401-91c4-b428123501b8)

Para finalizar, clique em "Create load Balancer".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/ead7e6d4-b26e-4ef0-9c38-1e3c3e772d1a)

Será exibida a mensagem:

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/87847577-a6c9-4b96-b43c-732b65820a87)

O próximo passo, será criar o contêiner utilizando o AWS Elastic Container Service - ECS.





