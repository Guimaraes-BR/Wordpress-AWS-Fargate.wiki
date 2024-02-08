Após o Docker instalado e a conta na AWS criada, o primeiro passo será criar uma imagem Docker do Wordpress, utilizando o "VsCode" ou outro editor de sua preferência.

Lembrando que a imagem criada para este laboratório, não abarca todo o conceito de segurança e melhores práticas e sim os serviços utilizados.

Crie uma pasta e dentro dela o arquivo Dockerfile com o texto a baixo.

################################

`FROM wordpress:latest`

`EXPOSE 80`

`#Set environment variables for WordPress`

`ENV WORDPRESS_DB_HOST=<insira o endpoint do RDS>`

`ENV WORDPRESS_DB_USER=<insira o usuário do banco de dados>`

`ENV WORDPRESS_DB_PASSWORD=<insira a senha>`

`ENV WORDPRESS_DB_NAME=<insira o nome do banco de dados>`

################################

Após a criação do arquivo, será necessário a execução de alguns comandos via terminal e neste caso, para fins didáticos, utilizarei o PowerShell do Windows.

Mas antes da execução dos comandos, será necessário a configuração do AWS Elastic Container Registry - ECR.
