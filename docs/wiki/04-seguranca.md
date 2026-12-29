# Segurança

[Wiki](Home.md) · Anterior: [Dados e arquivos](03-dados-e-arquivos.md) · Próxima: [Lambdas](05-lambdas.md)

## Isolamento entre clientes

1. O `tenantId` vem do token, nunca do corpo do pedido.
2. O caminho no S3 é montado pela função, sempre com esse `tenantId`.
3. A busca na tabela usa `documentId` e `tenantId` juntos. Pedir o documento de outro cliente devolve 404, sem revelar que ele existe.

O isolamento é feito no código das funções. As permissões IAM limitam cada função aos recursos do projeto, não a um cliente.

**O token ainda não tem a assinatura conferida.** As funções só leem o conteúdo, o que basta para simular, mas permitiria forjar um `tenantId`. Não use com dados reais antes de corrigir isso.

## Permissões

| Função | Pode |
| --- | --- |
| access-verifier | Ler e gravar objetos no S3 |
| metadata-handler | Ler, criar, atualizar e consultar a tabela; publicar no SNS |
| archive-trigger | Atualizar a tabela; publicar no SNS |

O uso da chave KMS só é aceito quando passa pelo S3 ou pelo DynamoDB, conforme a função. Há permissões a corrigir: veja [O que falta](07-o-que-falta.md).

## Outras proteções

- Buckets com todo acesso público bloqueado.
- Chave KMS própria, com troca anual automática.
- URLs temporárias de 15 minutos.
- Exclusão lógica, com data e autor.
- Logs em JSON com cliente, pessoa, operação e resultado.
- O stage da API registra o corpo dos pedidos (`DataTraceEnabled`). É útil para o TCC e deve ser desligado em produção.

O modelo completo da entrega está em [security.md](../security.md).
