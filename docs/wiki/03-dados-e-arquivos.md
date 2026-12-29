# Dados e arquivos

[Wiki](Home.md) · Anterior: [Rotas](02-rotas.md) · Próxima: [Segurança](04-seguranca.md)

## Tabela no DynamoDB

Nome: `docsaas-documents-{ambiente}`. A chave é `documentId` mais `tenantId`, então buscar um documento exige saber de quem ele é.

| Campo | O que guarda |
| --- | --- |
| `documentId`, `tenantId` | Identificação |
| `userId` | Quem enviou |
| `filename`, `contentType`, `sizeBytes` | Dados do arquivo |
| `s3Key` | Caminho no S3 |
| `uploadedAt` | Data do registro |
| `storageClass` | `STANDARD` ou `GLACIER` |
| `deleted`, `deletedAt`, `deletedBy` | Se foi apagado, quando e por quem |
| `archivedAt` | Quando foi arquivado |

O índice `TenantIndex` (`tenantId` + `uploadedAt`) serve para listar os documentos de um cliente por data. A tabela cobra por uso e permite voltar a um ponto no tempo.

## Buckets

| Bucket | Configuração |
| --- | --- |
| `docsaas-standard-{ambiente}-{conta}` | Privado, com versões, criptografia KMS e arquivamento em 365 dias |
| `docsaas-glacier-{ambiente}-{conta}` | Privado, com criptografia KMS |

```
tenant_acme/doc_ABC123/contrato.pdf
tenant_xyz/doc_DEF456/proposta.docx
```

A regra de arquivamento muda a **classe** do objeto dentro do primeiro bucket; ela não copia para o segundo, que hoje fica vazio.

Mais detalhes em [data-model.md](../data-model.md).
