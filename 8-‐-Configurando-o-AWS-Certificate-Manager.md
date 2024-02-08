Para provisionar e gerenciar certificados SSL/TLS com serviços da AWS e recursos conectados, será utilizado o AWS Certificate Manager.

[Mais detalhes sobre AWS Certificate Manager](https://aws.amazon.com/pt/certificate-manager/)

Pesquise por Certificate Manager e clique no resultado exibido.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/80a93128-75e3-40dc-94c7-fef70b19529b)

Clique em "Request".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/27bf8c9f-f6d9-4608-9f9e-dbe68c2fc58a)

Clique em "Next".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/0ce9fb94-58e9-45d4-b157-b2f568443a8f)

Insira um nome com o "*", assim o certificado será atribuído a todos os subdomínios criados e ao final clique em "Request".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/a3ee9fed-d842-48cf-a179-a74cb7f101b6)

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/f2ed965f-bc42-4f01-9d31-05c753cea1ba)

Na próxima página será possível visualizar o certificado criado com o status "Pending validation".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/8bd7570f-abe3-4e7f-af48-e351cf61039e)

Para tirar essa pendência será necessário mais uma ação. 

Clique no certificado e depois em "Create records in Route 53".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/44d390fb-3b7d-46b8-9a6b-4a78a912a013)

Após essa ação, será incluído um registro do tipo "CNAME" automaticamente no AWS Route 53.

Para finalizar clique em "Create records".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/b77d5fe5-e07f-412b-8db4-316cdca0310a)

Aguarde alguns minutos até que o status mude para "Issued"

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/0dcb01f9-62c3-4e9d-a699-966e702706ef)

# Conferindo o registro criado no AWS Route 53

Na página dos registros do AWS Route 53, será possível visualizar o registro "CNAME"

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/09e6063d-a218-404f-b9e2-23780a7ecd89)

# Configurar a porta HTTP no Application Load Balancer

Para que o certificado criado aponte para a porta HTTPS, será necessário executar duas alterações no Application Load Balancer

Clique no nome do Load Balancer, na aba "Listeners and rules" e depois em "Add listener".

Em protocolo selecione HTTPS.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/869c29a5-1337-444c-9f8e-eba22413d9ca)

Selecione o Target Group criado.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/af8c9f62-0f66-4c37-81d8-dd036b380c24)

Selecione o Certificado criado

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/85995807-1cbf-412a-b1e6-8e3a2782424b)

E para finalizar, clique em "Add".

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/d6c43863-2968-4fa4-b373-fd7abcaebe25)

Verifique se o Listener foi criado.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/67661e03-357e-4640-b3db-48442916e287)

Será necessário alterar o listener "HTTP:80", para redirecionar o acesso na porta HTTPS:443, forçando a conexão segura.

Selecione o _checkbox_ do protocolo HTTP:80 e em "Manage Listener", clique em Edit Listener.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/87ff5cac-4ccf-4bc2-abc8-2634af2f62cd)

Em Listener configuration, altere para Redirect to URL e selecione a Porta HTTPS:443

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/f48b9e18-7c33-45ed-b39b-be5a6dd028c4)

Para finalizar clique em "Save changes".

Após essa alteração, o acesso com o Certificado seguro foi finalizado.

Após essas configurações, toda requisição para o Wordpress, será direcionado para HTTPS.

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/c1f016cf-7c8f-400b-bac8-77d79fb29b25)

![image](https://github.com/Guimaraes-BR/Wordpress-AWS-Fargate/assets/54118947/0764fa63-ef8c-4589-a529-60812bd08cfe)

