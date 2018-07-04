* [**`GET` /v1/gateway-units/{unit}/accounts** - Retorna a listagem das contas de uma unidade de negócio](#get-v1-gateway-units-unit-accounts-retorna-a-listagem-das-contas-de-uma-unidade-de-neg-cio)
* [**`GET` /v1/gateway-units/{unit}/accounts/{hash}** - Retorna os detalhes de uma conta para a unidade de negócio por seu identificador](#get-v1-gateway-units-unit-accounts-hash-retorna-os-detalhes-de-uma-conta-para-a-unidade-de-neg-cio-por-seu-identificador)
* [**`POST` /v1/gateway-units/{unit}/accounts** - Cadastra uma nova conta para uma unidade no gateway](#post-v1-gateway-units-unit-accounts-cadastra-uma-nova-conta-para-uma-unidade-no-gateway)
* [**`PUT` /v1/gateway-units/{unit}/accounts/{hash}** - Atualiza uma conta para a unidade no gateway](#put-v1-gateway-units-unit-accounts-hash-atualiza-uma-conta-para-a-unidade-no-gateway)
* [**`DELETE` /v1/gateway-units/{unit}/accounts/{hash}** - Remove uma conta para a unidade do gateway com base em seu identificador](#delete-v1-gateway-units-unit-accounts-hash-remove-uma-conta-para-a-unidade-do-gateway-com-base-em-seu-identificador)


<a name="get-v1-gateway-units-unit-accounts-retorna-a-listagem-das-contas-de-uma-unidade-de-neg-cio"></a>
## <strong><code>GET</code> /v1/gateway-units/{unit}/accounts</strong> - Retorna a listagem das contas de uma unidade de negócio

> Required Permission: gateway-unit-accounts.list

<a name="get-v1-gateway-units-unit-accounts-retorna-a-listagem-das-contas-de-uma-unidade-de-neg-cio-par-metros"></a>
### Parâmetros
```json
[
  {
    "name": "Authorization",
    "in": "header",
    "type": "string",
    "required": true,
    "description": "Token válido"
  },
  {
    "name": "unit",
    "in": "path",
    "type": "string",
    "required": true,
    "description": "Identificador da unidade de negócio"
  },
  {
    "name": "onlyActive",
    "in": "query",
    "type": "bool",
    "required": false,
    "description": "Filtra os resultados para listar apenas contas ativas",
    "default": false
  },
  {
    "name": "limit",
    "in": "query",
    "type": "number",
    "required": false,
    "description": "Limite de registros por página",
    "default": 10
  },
  {
    "name": "orderBy",
    "in": "query",
    "type": "string",
    "required": false,
    "description": "Campo referência para a ordenação",
    "default": "id"
  },
  {
    "name": "orderByDirection",
    "in": "query",
    "type": "list",
    "accepted": ["asc", "desc"],
    "required": false,
    "description": "Direção da ordenação",
    "default": "desc"
  },
  {
    "name": "include",
    "in": "query",
    "type": "string",
    "accepted": ["unit", "bank", "owner"],
    "required": false,
    "description": "Inclui relacionamentos separados por virgula"
  },
  {
    "name": "filters",
    "in": "query",
    "type": "array[json]",
    "required": false,
    "description": "Inclui um array com os filtros avançados para limitar a listagem",
    "definition": [
      {
        "name": "field",
        "type": "string",
        "required": true,
        "description": "Nome do campo a ser usado no filtro",
        "example": "status"
      },
      {
        "name": "operation",
        "type": "list",
        "required": true,
        "accepted": ["=", ">", ">=", "<", "<=", "<>", "in", "nin"],
        "description": "Operação a ser utilizada na comparação do filtro",
        "example": "="
      },
      {
        "name": "value",
        "type": "string|array",
        "required": true,
        "description": "Valor para o filtro",
        "example": "name"
      }
    ]
  }
]
```

<a name="get-v1-gateway-units-unit-accounts-retorna-a-listagem-das-contas-de-uma-unidade-de-neg-cio-par-metros-exemplo-de-envio-via-query-string"></a>
#### Exemplo de Envio via query string:
```json
{
  "limit": "2",
  "orderBy": "created_at",
  "orderByDirection": "desc",
  "include": "unit,bank",
  "filters": [
    {"field": "type", "operation": "=", "value": "WALLET"}
  ]
}
```
Resultando em uma url como:
```
https://sandbox.hashlee.com/v1/gateway-units/vojvzo/accounts?limit=10&orderBy=id&orderByDirection=asc&filters[]={"field": "type", "operation": "=","value":"WALLET"}&include=unit,bank
```
<a name="get-v1-gateway-units-unit-accounts-retorna-a-listagem-das-contas-de-uma-unidade-de-neg-cio-respostas"></a>
### Respostas

<a name="get-v1-gateway-units-unit-accounts-retorna-a-listagem-das-contas-de-uma-unidade-de-neg-cio-respostas-http-200-listagem-das-contas-de-uma-unidade-do-gateway"></a>
#### <strong>HTTP 200</strong> - Listagem das contas de uma unidade do gateway

```json
{
  "data": [
    {
      "name": "Padilha",
      "gateway_unit_id": "zkbmmo",
      "bank_id": null,
      "type": "PREPAID_CARD",
      "currency": "BTC",
      "document": "51247290000103",
      "agency": null,
      "account": null,
      "account_type": "PREPAID_CARD",
      "operation": null,
      "wallet_address": null,
      "status": "BLOCKED",
      "others": null,
      "description": "Rem qui et.",
      "verified_at": "2017-09-30T18:58:37-03:00",
      "created_at": "2018-06-08T17:36:27-03:00",
      "updated_at": "2018-06-08T17:36:27-03:00",
    }
  ],
  "meta": {
    "pagination": {
      "total": 301,
      "count": 10,
      "per_page": 10,
      "current_page": 1,
      "total_pages": 31,
      "links": {
        "next": "https://sandbox.hashlee.com/v1/gateway-units/vojvzo/accounts?page=2"
      }
    }
  }
}

```

<a name="get-v1-gateway-units-unit-accounts-retorna-a-listagem-das-contas-de-uma-unidade-de-neg-cio-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-gateway-units-unit-accounts-retorna-a-listagem-das-contas-de-uma-unidade-de-neg-cio-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="get-v1-gateway-units-unit-accounts-hash-retorna-os-detalhes-de-uma-conta-para-a-unidade-de-neg-cio-por-seu-identificador"></a>
## <strong><code>GET</code> /v1/gateway-units/{unit}/accounts/{hash}</strong> - Retorna os detalhes de uma conta para a unidade de negócio por seu identificador

> Required Permission: gateway-unit-accounts.show

<a name="get-v1-gateway-units-unit-accounts-hash-retorna-os-detalhes-de-uma-conta-para-a-unidade-de-neg-cio-por-seu-identificador-par-metros"></a>
### Parâmetros
```json
[
  {
    "name": "Authorization",
    "in": "header",
    "type": "string",
    "required": true,
    "description": "Token válido"
  },
  {
    "name": "unit",
    "in": "path",
    "type": "string",
    "required": true,
    "description": "Identificador da unidade de negócio"
  },
  {
    "name": "hash",
    "in": "path",
    "type": "string",
    "required": true,
    "description": "Identificador da conta"
  },
  {
    "name": "include",
    "in": "query",
    "type": "list",
    "accepted": ["bank", "unit", "owner"],
    "required": false,
    "description": "Inclui relacionamentos separados por virgula"
  }
]
```

<a name="get-v1-gateway-units-unit-accounts-hash-retorna-os-detalhes-de-uma-conta-para-a-unidade-de-neg-cio-por-seu-identificador-respostas"></a>
### Respostas

<a name="get-v1-gateway-units-unit-accounts-hash-retorna-os-detalhes-de-uma-conta-para-a-unidade-de-neg-cio-por-seu-identificador-respostas-http-200-detalhes-da-conta-para-a-unidade-de-neg-cio"></a>
#### <strong>HTTP 200</strong> - Detalhes da conta para a unidade de negócio

```json
{
  "data": {
    "hash": "mboenk",
    "name": "Gonçalves",
    "gateway_unit_id": "vojvzo",
    "bank_id": "BR:100",
    "type": "WALLET",
    "currency": "BTC",
    "document": "20945878000107",
    "agency": null,
    "account": null,
    "account_type": "WALLET",
    "operation": null,
    "wallet_address": "87c08cab-9801-4010-a5bc-10eef99668a0",
    "status": "NEW",
    "others": null,
    "description": "Nulla non officiis earum sit.",
    "verified_at": "2017-11-04T21:06:37-02:00",
    "created_at": "2018-06-08T17:36:27-03:00",
    "updated_at": "2018-06-08T17:36:27-03:00"
  }
}
```

<a name="get-v1-gateway-units-unit-accounts-hash-retorna-os-detalhes-de-uma-conta-para-a-unidade-de-neg-cio-por-seu-identificador-respostas-http-400-um-identificador-inv-lido-foi-passado"></a>
#### <strong>HTTP 400</strong> - Um Identificador inválido foi passado

```json
{
  "message": "Invalid identifier to requested resource"
}
```

<a name="get-v1-gateway-units-unit-accounts-hash-retorna-os-detalhes-de-uma-conta-para-a-unidade-de-neg-cio-por-seu-identificador-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-gateway-units-unit-accounts-hash-retorna-os-detalhes-de-uma-conta-para-a-unidade-de-neg-cio-por-seu-identificador-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="post-v1-gateway-units-unit-accounts-cadastra-uma-nova-conta-para-uma-unidade-no-gateway"></a>
## <strong><code>POST</code> /v1/gateway-units/{unit}/accounts</strong> - Cadastra uma nova conta para uma unidade no gateway

> Required Permission: gateway-unit-accounts.store

<a name="post-v1-gateway-units-unit-accounts-cadastra-uma-nova-conta-para-uma-unidade-no-gateway-par-metros"></a>
### Parâmetros
```json
[
  {
    "name": "Authorization",
    "in": "header",
    "type": "string",
    "required": true,
    "description": "Token válido"
  },
  {
    "name": "unit",
    "in": "path",
    "type": "string",
    "required": true,
    "description": "Identificador da unitdade do gateway"
  },
  {
    "name": "name",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Nome que identifica a conta"
  },
  {
    "name": "status",
    "in": "formData",
    "type": "list",
    "accepted": ["NEW", "UPDATED", "OK", "BLOCKED", "DISABLED", "WAITING_CONFIRMATION"],
    "required": true,
    "description": "Status da conta",
    "comment": "Parâmetro disponível apenas para usuários internos, é ignorado para outros usuários"
  },
  {
    "name": "type",
    "in": "formData",
    "type": "list",
    "accepted": ["BANK", "WALLET", "PREPAID_CARD"],
    "required": true,
    "description": "Tipo da conta"
  },
  {
    "name": "bank_id",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Identificador do banco"
  },
  {
    "name": "currency",
    "in": "formData",
    "type": "list",
    "accepted": ["BRL", "BTC"],
    "required": true,
    "description": "Identificador moeda para a conta"
  },
  {
    "name": "document",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Número de identificação da unidade do gateway (CNPJ ou CPF)",
    "comment": "O documento deve ser igual ao da unidade ou do usuário principal da unidade"
  },
  {
    "name": "agency",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Número da agência",
    "comment": "Obrigatório para o tipo de 'BANK'"
  },
  {
    "name": "account",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Número da conta",
    "comment": "Obrigatório para o tipo de 'BANK'"
  },
  {
    "name": "account_type",
    "in": "formData",
    "type": "list",
    "accepted": ["CA", "SA"],
    "required": false,
    "description": "Tipo de conta",
    "comment": "Obrigatório para o tipo de 'BANK'"
  },
  {
    "name": "operation",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Código da operação",
    "comment": "Parâmetro obrigatório quando banco for a Caixa Econômica"
  },
  {
    "name": "wallet_address",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Número de Carteira",
    "comment": "Obrigatório para o tipo de 'WALLET'"
  },
  {
    "name": "others",
    "in": "formData",
    "type": "array",
    "required": false,
    "description": "Informações adicionais a serem anexadas ao cadastro da conta"
  },
  {
    "name": "description",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Descrição a ser vinculado a conta"
  }
]
```

<a name="post-v1-gateway-units-unit-accounts-cadastra-uma-nova-conta-para-uma-unidade-no-gateway-par-metros-exemplo-de-envio-para-o-cadastro-de-uma-conta-banc-ria"></a>
#### Exemplo de Envio para o cadastro de uma conta bancária:

```json
{
  "name": "Account Name",
  "type": "BANK",
  "currency": "BRL",
  "document": "29478612000176",
  "bank_id": "BR:100",
  "agency": "00562",
  "account": "122222",
  "account_type": "CA",
  "operation": "013",
  "wallet_address": "",
  "others": "",
  "description": "Description"
}
```

<a name="post-v1-gateway-units-unit-accounts-cadastra-uma-nova-conta-para-uma-unidade-no-gateway-par-metros-exemplo-de-envio-para-o-cadastro-de-uma-wallet"></a>
#### Exemplo de Envio para o cadastro de uma wallet:
```json
{
  "name": "Account Name",
  "type": "WALLET",
  "currency": "BTC",
  "document": "29478612000176",
  "wallet_address": "2NDKYWxSDtJyKR2LgWDS5uuSzC45PgUzQad",
  "description": "Description"
}
```

<a name="post-v1-gateway-units-unit-accounts-cadastra-uma-nova-conta-para-uma-unidade-no-gateway-respostas"></a>
### Respostas

<a name="post-v1-gateway-units-unit-accounts-cadastra-uma-nova-conta-para-uma-unidade-no-gateway-respostas-http-200-cadastro-efetuado-com-sucesso"></a>
#### <strong>HTTP 200</strong> - Cadastro efetuado com sucesso

```json
{
  "data": {
    "hash": "rvojzo",
    "name": "Account Name",
    "gateway_unit_id": "vojvzo",
    "bank_id": "BR:100",
    "type": "BANK",
    "currency": "BRL",
    "document": "29478612000176",
    "agency": "00562",
    "account": "122222",
    "account_type": "CA",
    "operation": null,
    "wallet_address": null,
    "status": "NEW",
    "others": null,
    "description": "Description",
    "verified_at": null,
    "created_at": "2018-06-13T20:09:47-03:00",
    "updated_at": "2018-06-13T20:09:47-03:00"
  }
}
```

<a name="post-v1-gateway-units-unit-accounts-cadastra-uma-nova-conta-para-uma-unidade-no-gateway-respostas-http-422-erro-ao-validar-os-par-metros"></a>
#### <strong>HTTP 422</strong> - Erro ao validar os parâmetros

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "name": [
      "The name field is required."
    ],
    "type": [
      "The type field is required."
    ]
  }
}
```

<a name="post-v1-gateway-units-unit-accounts-cadastra-uma-nova-conta-para-uma-unidade-no-gateway-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="post-v1-gateway-units-unit-accounts-cadastra-uma-nova-conta-para-uma-unidade-no-gateway-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="put-v1-gateway-units-unit-accounts-hash-atualiza-uma-conta-para-a-unidade-no-gateway"></a>
## <strong><code>PUT</code> /v1/gateway-units/{unit}/accounts/{hash}</strong> - Atualiza uma conta para a unidade no gateway

> Required Permission: gateway-unit-accounts.update

<a name="put-v1-gateway-units-unit-accounts-hash-atualiza-uma-conta-para-a-unidade-no-gateway-par-metros"></a>
### Parâmetros
```json
[
  {
    "name": "Authorization",
    "in": "header",
    "type": "string",
    "required": true,
    "description": "Token válido"
  },
  {
    "name": "unit",
    "in": "path",
    "type": "string",
    "required": true,
    "description": "Identificador da unitdade do gateway"
  },
  {
    "name": "hash",
    "in": "path",
    "type": "string",
    "required": true,
    "description": "Identificador da conta"
  },
  {
    "name": "name",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Nome que identifica a conta"
  },
  {
    "name": "status",
    "in": "formData",
    "type": "list",
    "accepted": ["NEW", "UPDATED", "OK", "BLOCKED", "DISABLED", "WAITING_CONFIRMATION"],
    "required": true,
    "description": "Status da conta",
    "comment": "Parâmetro disponível apenas para usuários internos, é ignorado para outros usuários"
  },
  {
    "name": "type",
    "in": "formData",
    "type": "list",
    "accepted": ["BANK", "WALLET", "PREPAID_CARD"],
    "required": true,
    "description": "Tipo da conta"
  },
  {
    "name": "bank_id",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Identificador do banco"
  },
  {
    "name": "currency",
    "in": "formData",
    "type": "list",
    "accepted": ["BRL", "BTC"],
    "required": true,
    "description": "Identificador moeda para a conta"
  },
  {
    "name": "document",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Número de identificação da unidade do gateway (CNPJ ou CPF)",
    "comment": "O documento deve ser igual ao da unidade ou do usuário principal da unidade"
  },
  {
    "name": "agency",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Número da agência",
    "comment": "Obrigatório para o tipo de 'BANK'"
  },
  {
    "name": "account",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Número da conta",
    "comment": "Obrigatório para o tipo de 'BANK'"
  },
  {
    "name": "account_type",
    "in": "formData",
    "type": "list",
    "accepted": ["CA", "SA"],
    "required": false,
    "description": "Tipo de conta",
    "comment": "Obrigatório para o tipo de 'BANK'"
  },
  {
    "name": "operation",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Código da operação",
    "comment": "Parâmetro obrigatório quando banco for a Caixa Econômica"
  },
  {
    "name": "wallet_address",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Número de Carteira",
    "comment": "Obrigatório para o tipo de 'WALLET'"
  },
  {
    "name": "others",
    "in": "formData",
    "type": "array",
    "required": false,
    "description": "Informações adicionais a serem anexadas ao cadastro da conta"
  },
  {
    "name": "description",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Descrição a ser vinculado a conta"
  }
]
```

<a name="put-v1-gateway-units-unit-accounts-hash-atualiza-uma-conta-para-a-unidade-no-gateway-par-metros-exemplo-de-envio-para-a-atualiza-o-de-uma-conta-banc-ria"></a>
#### Exemplo de envio para a atualização de uma conta bancária:

```json
{
  "name": "Account Name",
  "type": "BANK",
  "currency": "BRL",
  "document": "29478612000176",
  "bank_id": "BR:100",
  "agency": "00562",
  "account": "122222",
  "account_type": "CA",
  "wallet_address": "",
  "description": "Description"
}
```

<a name="put-v1-gateway-units-unit-accounts-hash-atualiza-uma-conta-para-a-unidade-no-gateway-par-metros-exemplo-de-envio-para-a-atualiza-o-de-uma-wallet"></a>
#### Exemplo de envio para a atualização de uma wallet:
```json
{
  "name": "Account Name",
  "type": "WALLET",
  "currency": "BTC",
  "document": "29478612000176",
  "wallet_address": "2NDKYWxSDtJyKR2LgWDS5uuSzC45PgUzQad",
  "description": "Description"
}
```

<a name="put-v1-gateway-units-unit-accounts-hash-atualiza-uma-conta-para-a-unidade-no-gateway-respostas"></a>
### Respostas

<a name="put-v1-gateway-units-unit-accounts-hash-atualiza-uma-conta-para-a-unidade-no-gateway-respostas-http-200-atualiza-o-efetuada-com-sucesso"></a>
#### <strong>HTTP 200</strong> - Atualização efetuada com sucesso

```json
{
  "data": {
    "hash": "rvojzo",
    "name": "Account Name",
    "gateway_unit_id": "vojvzo",
    "bank_id": "BR:100",
    "type": "BANK",
    "currency": "BRL",
    "document": "29478612000176",
    "agency": "00562",
    "account": "122222",
    "account_type": "CA",
    "wallet_address": null,
    "status": "UPDATED",
    "description": "Description",
    "verified_at": null,
    "created_at": "2018-06-13T20:09:47-03:00",
    "updated_at": "2018-06-13T20:09:47-03:00"
  }
}
```

<a name="put-v1-gateway-units-unit-accounts-hash-atualiza-uma-conta-para-a-unidade-no-gateway-respostas-http-422-erro-ao-validar-os-par-metros"></a>
#### <strong>HTTP 422</strong> - Erro ao validar os parâmetros

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "name": [
      "The name field is required."
    ],
    "type": [
      "The type field is required."
    ]
  }
}
```

<a name="put-v1-gateway-units-unit-accounts-hash-atualiza-uma-conta-para-a-unidade-no-gateway-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="put-v1-gateway-units-unit-accounts-hash-atualiza-uma-conta-para-a-unidade-no-gateway-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="delete-v1-gateway-units-unit-accounts-hash-remove-uma-conta-para-a-unidade-do-gateway-com-base-em-seu-identificador"></a>
## <strong><code>DELETE</code> /v1/gateway-units/{unit}/accounts/{hash}</strong> - Remove uma conta para a unidade do gateway com base em seu identificador

> Required Permission: gateway-unit-accounts.destroy

<a name="delete-v1-gateway-units-unit-accounts-hash-remove-uma-conta-para-a-unidade-do-gateway-com-base-em-seu-identificador-par-metros"></a>
### Parâmetros
```json
[
  {
    "name": "Authorization",
    "in": "header",
    "type": "string",
    "required": true,
    "description": "Token válido"
  },
  {
    "name": "unit",
    "in": "path",
    "type": "string",
    "required": true,
    "description": "Identificador da unidade do gateway"
  }
  {
    "name": "hash",
    "in": "path",
    "type": "string",
    "required": true,
    "description": "Identificador da conta"
  }
]
```

<a name="delete-v1-gateway-units-unit-accounts-hash-remove-uma-conta-para-a-unidade-do-gateway-com-base-em-seu-identificador-respostas"></a>
### Respostas

<a name="delete-v1-gateway-units-unit-accounts-hash-remove-uma-conta-para-a-unidade-do-gateway-com-base-em-seu-identificador-respostas-http-204-conta-removida-com-sucesso"></a>
#### <strong>HTTP 204</strong> - Conta removida com sucesso&quot;

```json
{}
```

<a name="delete-v1-gateway-units-unit-accounts-hash-remove-uma-conta-para-a-unidade-do-gateway-com-base-em-seu-identificador-respostas-http-400-um-identificador-inv-lido-foi-passado"></a>
#### <strong>HTTP 400</strong> - Um Identificador inválido foi passado

```json
{
  "message":"Invalid identifier to requested resource"
}
```

<a name="delete-v1-gateway-units-unit-accounts-hash-remove-uma-conta-para-a-unidade-do-gateway-com-base-em-seu-identificador-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="delete-v1-gateway-units-unit-accounts-hash-remove-uma-conta-para-a-unidade-do-gateway-com-base-em-seu-identificador-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```




