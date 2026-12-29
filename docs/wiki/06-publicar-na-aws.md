# Publicar na AWS

[Wiki](Home.md) · Anterior: [Lambdas](05-lambdas.md) · Próxima: [O que falta](07-o-que-falta.md)

Isto cria os recursos na sua conta, com as Lambdas em código provisório. Leia [O que falta](07-o-que-falta.md) antes.

## Antes

- AWS CLI instalado e configurado (`aws configure`).
- O API Gateway da conta precisa de uma role para gravar no CloudWatch (console do API Gateway, em **Settings**). Sem ela, a criação do stage falha, porque o template liga os logs.

## Subir

Troque `SEU-NOME`: nomes de bucket são únicos no mundo todo.

```bash
aws s3 mb s3://docsaas-cfn-templates-SEU-NOME
aws s3 cp templates/ s3://docsaas-cfn-templates-SEU-NOME/templates/ --recursive

aws cloudformation create-stack --stack-name docsaas-simulation --template-body file://main.yaml --capabilities CAPABILITY_NAMED_IAM --parameters ParameterKey=TemplatesBucketName,ParameterValue=docsaas-cfn-templates-SEU-NOME

aws cloudformation wait stack-create-complete --stack-name docsaas-simulation
aws cloudformation describe-stacks --stack-name docsaas-simulation --query "Stacks[0].Outputs"
```

O último comando mostra o endereço da API, o tópico SNS, os buckets, a tabela e a chave.

## Custo

A chave KMS custa cerca de US$ 1 por mês. Os outros serviços cobram por uso, e uma demonstração gasta pouco ou nada. Confira os preços atuais da AWS.

## Remover

```bash
aws cloudformation delete-stack --stack-name docsaas-simulation
aws s3 rb s3://docsaas-cfn-templates-SEU-NOME --force
```

O CloudFormation não apaga bucket com arquivos. Se você enviou documentos, esvazie os buckets antes, incluindo as versões. A chave KMS passa por um período de espera antes de sumir.
