Para armazenar os dados relacionados ao Wordpress, será utilizado o AWS Relational Database Service - RDS.

[Mais detalhes sobre AWS RDS](https://aws.amazon.com/pt/rds/)

Após entrar no portal da AWS, pesquise por RDS clique no resultado exibido.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/49cf6817-bdb2-4d45-bdf7-c4b994bc72f5)

Na próxima tela clique em "Create database".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/dfe79727-b1b2-4b09-a19a-6c2a86f8d5ff)

Siga os passos a baixo para o preenchimento das informações necessárias:

Engine options:
- selecione Aurora (MySQL Compatible).

Templates:
- selecione "Dev/Test".

Settings:
- DB cluster identifier (insira o nome wordpress).
- insira uma senha em Master password.

Instance configuration:
- selecione Serverless v2.
- em Capacity range altere para configurações mínimas

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/01f19825-ea4a-4b90-902f-09f5573b6142)

Connectivity:
- altere a VPC para a que foi criada.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/14615eae-dae0-470e-806c-f2dfb31be8d7)

- habilite o acesso público (não é recomendável, mas será utilizado somente para a prática do projeto)

- será necessário criar um Security Group (habilitar o acesso para a porta 3306).

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/43779bfa-7172-4042-8882-80ef2a6e971c)

Additional configuration:
- em Database options, insira o nome "word_db"

Para finalizar, clique em "Create database".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/f88c4b3a-f579-4e0c-bb10-da8085959025)

A criação do RDS, demora de 15 a 30 minutos.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/e4ed0765-1d50-425f-8c90-082d035d0935)

Assim que o status mudar, precisaremos copiar o endpoint para ser utilizado no arquivo Dockerfile.

Clique em "View connection details" e guarde as informações exibidas.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/a28db39a-8c63-485b-9b92-a77025986ab9)

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/986afb81-fd1b-4cf5-8eb0-8f2a87b7d366)

Após aguardar alguns minutos, verifique se o banco de dados está ativo.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/2fe3f922-cedb-4fc2-8229-2e62c6d4085b)

## _**Lembre-se de parar o banco de dados sempre que não for utilizado.**_

O próximo passo, será criar o arquivo Dockerfile.



