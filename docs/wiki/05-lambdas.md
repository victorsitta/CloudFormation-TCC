# Lambdas

[Wiki](Home.md) · Anterior: [Segurança](04-seguranca.md) · Próxima: [Publicar na AWS](06-publicar-na-aws.md)

| Função | Quem chama | Tempo máximo | Memória |
| --- | --- | --- | --- |
| [access-verifier](../../lambda/access-verifier/) | API Gateway | 30 s | 256 MB |
| [metadata-handler](../../lambda/metadata-handler/) | API Gateway | 30 s | 256 MB |
| [archive-trigger](../../lambda/archive-trigger/) | Evento do S3 | 60 s | 128 MB |

Todas usam Node.js 24 e o SDK v3 da AWS.

## Variáveis

O `compute.yaml` preenche todas. As que o código lê:

| Variável | access-verifier | metadata-handler | archive-trigger |
| --- | :---: | :---: | :---: |
| `DYNAMODB_TABLE` | ✓ | ✓ | ✓ |
| `SNS_TOPIC_ARN` | ✓ | ✓ | ✓ |
| `S3_STANDARD_BUCKET` | ✓ | | |
| `PRESIGNED_URL_EXPIRY` | ✓ | | |
| `DYNAMODB_GSI_NAME` | | ✓ | |

## Comportamentos que vale conhecer

- `metadata-handler` não sobrescreve: registrar o mesmo documento duas vezes falha.
- `archive-trigger` trata vários eventos por chamada; se um falha, os outros seguem.
- Falha ao publicar no SNS não derruba a operação principal.

## Teste local

```bash
node lambda/test-local.js
```

Confere a leitura do token, o caminho no S3, a separação de cliente e documento e o caso sem `Bearer`. O script repete essa lógica, sem importar as funções, então não substitui um teste das próprias Lambdas.

<img src="../imagens/teste-local.webp" width="560" alt="Saída do teste local">
