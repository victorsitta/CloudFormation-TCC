# Arquitetura

[Wiki](Home.md) · Próxima: [Rotas](02-rotas.md)

![Arquitetura](../imagens/arquitetura.webp)

Os fluxos abaixo são os do desenho. O que ainda falta para rodarem na AWS está em [O que falta](07-o-que-falta.md).

## Enviar um documento

```mermaid
sequenceDiagram
  participant A as Aplicação
  participant G as API Gateway
  participant V as access-verifier
  participant S as S3
  participant M as metadata-handler
  A->>G: POST /documents/upload-url
  G->>V: pedido com o token
  V-->>A: URL de 15 minutos e documentId
  A->>S: PUT do arquivo
  A->>M: registra os metadados
  M-->>A: 201, e aviso UPLOADED no SNS
```

## Arquivar

Aos 365 dias, a regra do S3 muda o objeto para Deep Archive. A `archive-trigger` recebe o evento, marca o documento como `GLACIER` na tabela e avisa pelo SNS. Trazer de volta um arquivo do Deep Archive leva horas e não está implementado: o pedido de download responde que é preciso restaurar.

## Os templates

| Template | Cria | Depende de |
| --- | --- | --- |
| `iam.yaml` | Uma permissão por Lambda | nada |
| `monitoring.yaml` | Grupo de logs e tópico SNS | nada |
| `storage.yaml` | Chave KMS e dois buckets | `iam` |
| `database.yaml` | Tabela e índice por tenant | `storage` |
| `compute.yaml` | Três Lambdas | os quatro anteriores |
| `api.yaml` | API REST e o stage | `compute` |

## Parâmetros

| Parâmetro | Padrão | Para que serve |
| --- | --- | --- |
| `Environment` | `simulation` | Sufixo dos nomes. Aceita `staging` e `production` |
| `ProjectName` | `docsaas` | Prefixo dos nomes |
| `RetentionDays` | `30` | Dias de log |
| `ArchiveDays` | `365` | Dias até arquivar |
| `TemplatesBucketName` | `docsaas-cfn-templates` | Bucket onde ficam os seis templates |

As oito decisões do projeto, com os motivos, estão em [architecture.md](../architecture.md).
