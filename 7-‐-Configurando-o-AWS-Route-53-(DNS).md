O Amazon Route 53 é um serviço da Web de Sistema de Nomes de Domínio (DNS) altamente disponível e escalável. O Route 53 conecta as requisições do usuário a aplicações da Internet executadas na AWS ou on-premises.

[Mais detalhes sobre o AWS Route 53](https://aws.amazon.com/pt/route53/)

Para acessasr o o Wordpress, estamos utilizando o link gerado pelo Application Load Balancer, mas será necessário adicionar um serviço de DNS e/ou domínio para vincular ao Wordpress.

No meu caso, já possuo um domínio pago no Registro.br, mas pode ser utilizado qualquer outro provedor de domínio.

# Configurando o AWS Route 53

Pesquise por route 53 e clique no resultado exibido.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/690c9212-ddd3-4a13-89bb-b68176cd56cb)

Clique no botão "Create hosted zone".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/6e9e8e97-ac70-49e9-a8d3-2cdcc5d18fa1)

Insira o nome do domínio e clique em "Create hosted Zone" para finalizar

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/ad940e0d-6309-42e4-8d4e-b25b0ca4f908)

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/4e138423-6c63-4cdb-9e3c-fe9fccc151fe)

Na próxima tela será possível visualizar o domínio criado.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/0ace3b0c-44db-4088-a1b5-456bdaef244d)

Clique no nome da zona hospedada para visualizar suas configurações.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/c8f22a78-920b-4319-870e-883e2da9d7d6)

Repare que na coluna "Value/Route traffic to", são exibidos 4 registros e os mesmos devem ser inseridos no seu provedor de domínio, para validar que você é o proprietário.

# Exemplo usando o registro.br

Os 4 registros exibidos no print anterior, foram inseridos como servidor de DNS.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/bd6a2113-1acb-47f9-b05b-10ab59a60166)

Após configurado, a propagação leva em torno de 2 horas.

# Configurando o subdomínio com o Application Load Balancer

Com as configurações de DNS já configuradas, será necessário associar um subdomínio ao Application Load Balancer, para que o link de acesso ao Wordpress, seja customizado.

Clique  no botão "Create record".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/d978cb57-7074-4ac1-b847-f77dba998caf)

Insira um subdomain, habilite a opção do "Alias" e selecione as opções conforme é solicitado e para finalizar clique no botão "Create records".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/3adb08fe-d591-46fe-85ab-b707e9c698e0)

Na próxima tela será possível vizualizar o registro criado.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/b9cc0a93-1982-4ce7-96af-91f2a3eb22fd)

# Acessando o Wordpress com o subdominio criado

Digite o subdomínio criado no navegador para validar o acesso ao Wordpress.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/70666d10-06c2-43dc-839b-0a3c9b136f73)

Caso a tela de login não apareça, verifique se o caminho está como http e insira após o subdomínio "/wp-login.php":
- http://subdominio/wp-login.php

O próximo passo, será criar um certificado na AWS para utilizar o HTTPS.














