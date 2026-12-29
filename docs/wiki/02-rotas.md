# Rotas

[Wiki](Home.md) · Anterior: [Arquitetura](01-arquitetura.md) · Próxima: [Dados e arquivos](03-dados-e-arquivos.md)

Toda rota pede `Authorization: Bearer <token>`. O token precisa trazer `sub` (a pessoa) e `tenantId` (a empresa). As respostas abaixo são as do código em `lambda/`.

## `POST /documents/upload-url`

```json
{ "filename": "contrato.pdf", "contentType": "application/pdf", "sizeBytes": 1048576 }
```

Devolve `uploadUrl`, `documentId`, `s3Key` e `expiresIn` (900 segundos). `filename` e `contentType` são obrigatórios.

## `GET /documents/download-url/{documentId}`

Devolve `downloadUrl`, `storageClass` e `expiresIn`. Se o documento foi arquivado, `downloadUrl` vem nulo e `restoreStatus` vem como `REQUIRED`.

## `GET /documents`

Lista do mais novo para o mais antigo, sem os apagados.

| Parâmetro | Uso |
| --- | --- |
| `limit` | Itens por página: 20 por padrão, 100 no máximo |
| `nextToken` | O valor que veio na página anterior |

Uma página pode vir com menos itens que o `limit`, porque os apagados são filtrados depois da leitura. Continue enquanto houver `nextToken`.

## `DELETE /documents/{documentId}`

Marca como apagado e guarda a data e quem apagou. O arquivo continua no S3.

## `POST /documents`

Registra o documento depois do envio: `documentId`, `filename`, `contentType` e `s3Key` obrigatórios. A função existe na `metadata-handler`, mas **a rota ainda não está no `api.yaml`**.

## Erros

| Código | Quando |
| --- | --- |
| 400 | Falta campo, ou o API Gateway não recebeu o cabeçalho `Authorization` |
| 401 | O cabeçalho não começa com `Bearer` |
| 403 | Token ilegível, ou sem `tenantId` ou `sub` |
| 404 | Documento inexistente, apagado ou de outro cliente |
| 500 | Falha interna, com aviso `ERROR` no SNS |

## Avisos no SNS

| Evento | Quando |
| --- | --- |
| `UPLOADED` | Metadados criados |
| `ARCHIVED` | Documento marcado como arquivado |
| `ERROR` | Falha em uma função chamada pela API |
