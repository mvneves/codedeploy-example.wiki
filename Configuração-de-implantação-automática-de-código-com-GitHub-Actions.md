
## Passo 1: Preparar previamente um ambiente de implantação no serviço AWS CodeDeploy

Esse roteiro considera que já existe um ambiente de implantação previamente configurado no serviço AWS CodeDeploy. Caso ainda não tenha feito, seguir os passos do [roteiro sobre CodeDeploy](https://github.com/mvneves/codedeploy-example/wiki/Configura%C3%A7%C3%A3o-de-implanta%C3%A7%C3%A3o-autom%C3%A1tica-de-c%C3%B3digo-com-CodeDeploy).

### Criar um IAM profile para permitir que a VM possa acessar o S3

1. Acessar a console do serviço IAM em https://console.aws.amazon.com/iam
2. Criar uma nova política de acesso:
3. Acessar a opção **Polices / Políticas** no menu e depois criar no botão **Create policy / Criar política**
4. Clicar na aba JSON e colar o seguinte conteúdo:

<pre>