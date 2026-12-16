# Catálogo musical em DynamoDB

Exercício da DIO com artistas e músicas fictícios em uma única tabela. A chave de partição `PK` reúne o perfil e as músicas de um artista. A chave de ordenação `SK` distingue o perfil (`PERFIL`) das músicas (`MUSICA#id`). [Referência do desafio](https://github.com/cassianobrexbit/dio-live-dynamodb)

O índice secundário global `PorGenero` permite consultar músicas de artistas diferentes pelo gênero. Os itens de perfil ficam fora do índice porque não têm as chaves `GSI1PK` e `GSI1SK`. As duas consultas usam `Query`. [Índices secundários globais na AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)

## Executar

Com a AWS CLI configurada, execute na raiz do repositório:

```bash
aws dynamodb create-table --cli-input-json file://tabela.json
aws dynamodb wait table-exists --table-name CatalogoMusical
aws dynamodb batch-write-item --request-items file://itens.json
```

Confira se `UnprocessedItems` está vazio. Se houver itens pendentes, reenvie apenas esses itens.

### Músicas de um artista

```bash
aws dynamodb query --table-name CatalogoMusical --key-condition-expression 'PK = :pk AND begins_with(SK, :prefixo)' --expression-attribute-values '{":pk":{"S":"ARTISTA#aurora"},":prefixo":{"S":"MUSICA#"}}'
```

Resultado esperado: Horizonte e Maré.

### Músicas de rock pelo índice

```bash
aws dynamodb query --table-name CatalogoMusical --index-name PorGenero --key-condition-expression 'GSI1PK = :genero' --expression-attribute-values '{":genero":{"S":"GENERO#rock"}}'
```

Resultado esperado: Horizonte e Ponto de Partida. O GSI usa consistência eventual, então os itens podem levar alguns instantes para aparecer.

## Validação no DynamoDB Local

Teste executado com DynamoDB Local 3.3.2 em Docker, usando armazenamento em memória e o endpoint `http://127.0.0.1:18400`. A tabela e o índice ficaram em estado `ACTIVE`, e os cinco itens foram inseridos sem pendências.

| Consulta | Resultado observado |
| --- | --- |
| Músicas de Aurora do Sul pela chave da tabela | Horizonte e Maré |
| Músicas de rock pelo índice `PorGenero` | Horizonte e Ponto de Partida |

Todos os recursos do teste foram criados na instância local.
