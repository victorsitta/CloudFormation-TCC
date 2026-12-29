<div align="center">

# DocSaaS · infraestrutura na AWS

**Um SaaS de documentos para várias empresas, com a infraestrutura escrita em código.**

Seis templates CloudFormation e três funções Lambda para guardar,<br>
isolar, arquivar e avisar sobre documentos de cada cliente.

[Wiki](docs/wiki/Home.md) · [Testar sem conta AWS](#testar-sem-conta-aws) · [Publicar na AWS](docs/wiki/06-publicar-na-aws.md) · [Em que pé está](#em-que-pé-está)

![CloudFormation](https://img.shields.io/badge/CloudFormation-232f3e)
![Lambda](https://img.shields.io/badge/Lambda-232f3e)
![API Gateway](https://img.shields.io/badge/API_Gateway-232f3e)
![S3](https://img.shields.io/badge/S3-232f3e)
![DynamoDB](https://img.shields.io/badge/DynamoDB-232f3e)
![KMS](https://img.shields.io/badge/KMS-232f3e)
![Node.js](https://img.shields.io/badge/Node.js_24-232f3e?logo=nodedotjs&logoColor=white)

<img src="docs/imagens/arquitetura.webp" width="900" alt="Arquitetura: aplicação, API Gateway, três Lambdas, S3, DynamoDB, SNS, KMS e CloudWatch">

<sub>Desenho da arquitetura do projeto. Trabalho de conclusão de curso.</sub>

</div>

## O problema

Várias empresas guardam documentos no mesmo sistema, e uma nunca pode ver o que é da outra. Arquivos antigos precisam continuar guardados sem custar como os novos. E tudo tem de poder ser recriado do zero, sem clicar no painel da AWS.

## O que o projeto define

- **Uma pasta por cliente.** O arquivo fica em `tenant/documento/arquivo`, e o tenant sai do token de quem pede.
- **Envio direto ao S3.** A Lambda entrega uma URL que vale 15 minutos; o arquivo não passa por ela.
- **Arquivo morto automático.** Depois de 365 dias, o S3 muda o objeto para o Glacier Deep Archive.
- **Apagar sem perder.** O documento some da lista, mas o registro de quem apagou e o arquivo ficam.
- **Criptografia com chave própria.** S3 e DynamoDB usam uma chave KMS com troca anual.

Este repositório cuida só da infraestrutura. A aplicação (React, Node.js e Supabase) é de outra equipe.

## Os seis templates

```mermaid
flowchart LR
  M[main.yaml] --> I[iam<br>permissões]
  M --> O[monitoring<br>logs e avisos]
  I --> S[storage<br>KMS e S3]
  S --> D[database<br>DynamoDB]
  I --> C[compute<br>Lambdas]
  O --> C
  S --> C
  D --> C
  C --> A[api<br>API Gateway]
```

| Rota | Função | O que faz |
| --- | --- | --- |
| `POST /documents/upload-url` | access-verifier | URL temporária para enviar |
| `GET /documents/download-url/{documentId}` | access-verifier | URL temporária para baixar |
| `GET /documents` | metadata-handler | Lista os documentos do cliente |
| `DELETE /documents/{documentId}` | metadata-handler | Marca como apagado |

## Testar sem conta AWS

```bash
git clone https://github.com/victorsitta/CloudFormation-TCC.git
cd CloudFormation-TCC
pip install cfn-lint
cfn-lint templates/*.yaml main.yaml
node lambda/test-local.js
```

No PowerShell, troque `templates/*.yaml` por `(Get-ChildItem templates\*.yaml).FullName`.

<details>
<summary>Ver a saída do teste local</summary>
<br>
<img src="docs/imagens/teste-local.webp" width="560" alt="Saída do teste local com os quatro cenários">
</details>

O `cfn-lint` passa sem erros nem avisos. O teste local confere a leitura do token, o caminho no S3 e o formato dos eventos; ele não chama as Lambdas nem a AWS.

## Documentação

| Página | O que tem |
| --- | --- |
| [Arquitetura](docs/wiki/01-arquitetura.md) | As peças, os fluxos e a ordem dos templates |
| [Rotas](docs/wiki/02-rotas.md) | O que enviar e o que volta |
| [Dados e arquivos](docs/wiki/03-dados-e-arquivos.md) | Tabela, índice e pastas no S3 |
| [Segurança](docs/wiki/04-seguranca.md) | Isolamento, permissões e criptografia |
| [Lambdas](docs/wiki/05-lambdas.md) | As três funções e suas variáveis |
| [Publicar na AWS](docs/wiki/06-publicar-na-aws.md) | Passo a passo, custo e como remover |
| [O que falta](docs/wiki/07-o-que-falta.md) | As pendências e onde corrigir cada uma |

A documentação original da entrega continua em [`docs/`](docs/), em inglês, com as [decisões de arquitetura](docs/architecture.md).

## Pastas

```
main.yaml        junta os seis templates
templates/       iam, monitoring, storage, database, compute e api
lambda/          código das três funções e o teste local
docs/            wiki, imagens e documentos da entrega
```

## Em que pé está

- **Pronto:** os templates, validados pelo `cfn-lint`, e o código das três funções.
- **A publicação ainda não coloca esse código no ar.** O `compute.yaml` cria as Lambdas com um código provisório, que só confirma que foi chamado. Ligar o código real pede também ajustes de permissão, uma rota e o evento de arquivamento. Tudo está listado em [O que falta](docs/wiki/07-o-que-falta.md).
- **Fora do escopo do TCC:** conferir a assinatura do token, WAF, VPC e mais de uma região.

---

Trabalho de conclusão de curso de João Victor Sitta. Licença [MIT](LICENSE).
