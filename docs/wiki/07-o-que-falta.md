# O que falta

[Wiki](Home.md) · Anterior: [Publicar na AWS](06-publicar-na-aws.md)

Lista feita lendo os templates e o código, sem publicar na AWS. O `cfn-lint` não aponta nada disso, porque a sintaxe está certa.

## Para o fluxo completo funcionar

| # | O que acontece hoje | Onde corrigir |
| --- | --- | --- |
| 1 | As três Lambdas sobem com código provisório | `compute.yaml`: trocar `ZipFile` por um pacote com o código de `lambda/` |
| 2 | Não existe a rota `POST /documents`, então nenhum documento é registrado | `api.yaml`: método `POST` em `/documents`, e no `DependsOn` do deployment |
| 3 | A permissão da `access-verifier` cita os buckets sem o número da conta que faz parte do nome real; as URLs seriam recusadas | `iam.yaml`: `...-${Environment}-${AWS::AccountId}/*` |
| 4 | A `access-verifier` lê a tabela e publica no SNS sem ter permissão | `iam.yaml`: `dynamodb:GetItem`, KMS via DynamoDB e `sns:Publish` |
| 5 | As permissões de log terminam em `-*`, e o grupo criado não tem esse final; os logs seriam recusados | `iam.yaml`: ARN do grupo `/aws/lambda/${ProjectName}-${Environment}` |
| 6 | O bucket não avisa a `archive-trigger` | `storage.yaml`: notificação do evento de transição do ciclo de vida |
| 7 | A `metadata-handler` só reconhece o caminho com `/simulation` | `lambda/metadata-handler/index.js`: não fixar o nome do ambiente |

## Antes de usar com dados reais

| Tema | O que fazer |
| --- | --- |
| Token | Conferir a assinatura com a chave pública do Supabase |
| CORS | Limitar a origem e criar as respostas `OPTIONS` |
| Logs da API | Desligar `DataTraceEnabled` |
| Abuso | Limite de chamadas e WAF |
| Testes | Testar as próprias funções, com a AWS simulada |

## Melhorias

- Remover o bucket Glacier, que não recebe arquivos, ou copiar os objetos para ele.
- Implementar a restauração do Deep Archive.
- Limpar do S3 os envios que nunca foram registrados.
