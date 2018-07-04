* [**`GET` /v1/gateway-units/{unit}/withdrawal-profiles** - Retorna a listagem de perfis de saque de uma unidade de negócio](#get-v1-gateway-units-unit-withdrawal-profiles-retorna-a-listagem-de-perfis-de-saque-de-uma-unidade-de-neg-cio)
* [**`GET` /v1/gateway-units/{unit}/withdrawal-profiles/{hash}** - Retorna os detalhes de um perfil de saque para uma unidade de negócio por seu identificador](#get-v1-gateway-units-unit-withdrawal-profiles-hash-retorna-os-detalhes-de-um-perfil-de-saque-para-uma-unidade-de-neg-cio-por-seu-identificador)
* [**`POST` /v1/gateway-units/{unit}/withdrawal-profiles** - Cadastra um novo perfil de saque para uma unidade no gateway](#post-v1-gateway-units-unit-withdrawal-profiles-cadastra-um-novo-perfil-de-saque-para-uma-unidade-no-gateway)
* [**`PUT` /v1/gateway-units/{unit}/withdrawal-profiles/{hash}** - Atualiza um perfil de saque para uma unidade no gateway por seu identificador](#put-v1-gateway-units-unit-withdrawal-profiles-hash-atualiza-um-perfil-de-saque-para-uma-unidade-no-gateway-por-seu-identificador)
* [**`DELETE` /v1/gateway-units/{unit}/withdrawal-profiles/{hash}** - Remove um perfil de saque com base em seu identificador](#delete-v1-gateway-units-unit-withdrawal-profiles-hash-remove-um-perfil-de-saque-com-base-em-seu-identificador)


<a name="get-v1-gateway-units-unit-withdrawal-profiles-retorna-a-listagem-de-perfis-de-saque-de-uma-unidade-de-neg-cio"></a>
## <strong><code>GET</code> /v1/gateway-units/{unit}/withdrawal-profiles</strong> - Retorna a listagem de perfis de saque de uma unidade de negócio

> Required Permission: withdrawal-profiles.list

<a name="get-v1-gateway-units-unit-withdrawal-profiles-retorna-a-listagem-de-perfis-de-saque-de-uma-unidade-de-neg-cio-par-metros"></a>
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
    "accepted": ["unit", "user"],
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

<a name="get-v1-gateway-units-unit-withdrawal-profiles-retorna-a-listagem-de-perfis-de-saque-de-uma-unidade-de-neg-cio-par-metros-exemplo-de-envio-via-query-string"></a>
#### Exemplo de Envio via query string:
```json
{
  "limit": "2",
  "orderBy": "created_at",
  "orderByDirection": "desc",
  "include": "unit,user",
  "filters": [
    {"field": "currency", "operation": "=", "value": "BTC"}
  ]
}
```
Resultando em uma url como:
```
https://sandbox.hashlee.com/v1/gateway-units/vojvzo/withdrawal-profiles?limit=10&orderBy=id&orderByDirection=asc&filters[]={"field": "currency", "operation": "=","value":"BTC"}&include=unit,user
```
<a name="get-v1-gateway-units-unit-withdrawal-profiles-retorna-a-listagem-de-perfis-de-saque-de-uma-unidade-de-neg-cio-respostas"></a>
### Respostas

<a name="get-v1-gateway-units-unit-withdrawal-profiles-retorna-a-listagem-de-perfis-de-saque-de-uma-unidade-de-neg-cio-respostas-http-200-listagem-dos-perfis-de-saque-de-uma-unidade-do-gateway"></a>
#### <strong>HTTP 200</strong> - Listagem dos perfis de saque de uma unidade do gateway

```json
{
  "data": [
    {
      "hash": "mboenk",
      "user_id": "kxzeek",
      "gateway_unit_id": "vojvzo",
      "name": "Olívia Torres Galvão Filho",
      "currency": "BRL",
      "type": "FIAT",
      "active": false,
      "main": false,
      "min_withdrawal": "295513865.76019186",
      "description": "Eaque a harum minus ut quia.",
      "created_at": "2018-06-15T17:16:56-03:00",
      "updated_at": "2018-06-15T17:16:56-03:00",
      "apportionments": {
        "data": [
          {
            "gateway_unit_account_id": "xolnpo",
            "percent": "50.00"
          },
          {
            "gateway_unit_account_id": "ekvxqk",
            "percent": "50.00"
          }
        ]
      }
    }
  ],
  "meta": {
    "pagination": {
      "total": 61,
      "count": 2,
      "per_page": 2,
      "current_page": 1,
      "total_pages": 31,
      "links": {
        "next": "https://sandbox.hashlee.com/v1/gateway-units/vojvzo/withdrawal-profiles?page=2"
      }
    }
  }
}

```

<a name="get-v1-gateway-units-unit-withdrawal-profiles-retorna-a-listagem-de-perfis-de-saque-de-uma-unidade-de-neg-cio-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-gateway-units-unit-withdrawal-profiles-retorna-a-listagem-de-perfis-de-saque-de-uma-unidade-de-neg-cio-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="get-v1-gateway-units-unit-withdrawal-profiles-hash-retorna-os-detalhes-de-um-perfil-de-saque-para-uma-unidade-de-neg-cio-por-seu-identificador"></a>
## <strong><code>GET</code> /v1/gateway-units/{unit}/withdrawal-profiles/{hash}</strong> - Retorna os detalhes de um perfil de saque para uma unidade de negócio por seu identificador

> Required Permission: withdrawal-profiles.show

<a name="get-v1-gateway-units-unit-withdrawal-profiles-hash-retorna-os-detalhes-de-um-perfil-de-saque-para-uma-unidade-de-neg-cio-por-seu-identificador-par-metros"></a>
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
    "description": "Identificador da perfil de saque"
  },
  {
    "name": "include",
    "in": "query",
    "type": "list",
    "accepted": ["user", "unit"],
    "required": false,
    "description": "Inclui relacionamentos separados por virgula"
  }
]
```

<a name="get-v1-gateway-units-unit-withdrawal-profiles-hash-retorna-os-detalhes-de-um-perfil-de-saque-para-uma-unidade-de-neg-cio-por-seu-identificador-respostas"></a>
### Respostas

<a name="get-v1-gateway-units-unit-withdrawal-profiles-hash-retorna-os-detalhes-de-um-perfil-de-saque-para-uma-unidade-de-neg-cio-por-seu-identificador-respostas-http-200-detalhes-de-um-perfil-de-saque-para-a-unidade-de-neg-cio"></a>
#### <strong>HTTP 200</strong> - Detalhes de um perfil de saque para a unidade de negócio

```json
{
  "data": {
    "hash": "mboenk",
    "user_id": "kxzeek",
    "gateway_unit_id": "vojvzo",
    "name": "Olívia Torres Galvão Filho",
    "currency": "BRL",
    "type": "FIAT",
    "active": false,
    "main": false,
    "min_withdrawal": "295513865.76019186",
    "description": "Eaque a harum minus ut quia.",
    "created_at": "2018-06-15T17:16:56-03:00",
    "updated_at": "2018-06-15T17:16:56-03:00",
    "apportionments": {
      "data": [
        {
          "gateway_unit_account_id": "xolnpo",
          "percent": "50.00"
        },
        {
          "gateway_unit_account_id": "ekvxqk",
          "percent": "50.00"
        }
      ]
    }
  }
}
```

<a name="get-v1-gateway-units-unit-withdrawal-profiles-hash-retorna-os-detalhes-de-um-perfil-de-saque-para-uma-unidade-de-neg-cio-por-seu-identificador-respostas-http-400-um-identificador-inv-lido-foi-passado"></a>
#### <strong>HTTP 400</strong> - Um Identificador inválido foi passado

```json
{
  "message": "Invalid identifier to requested resource"
}
```

<a name="get-v1-gateway-units-unit-withdrawal-profiles-hash-retorna-os-detalhes-de-um-perfil-de-saque-para-uma-unidade-de-neg-cio-por-seu-identificador-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-gateway-units-unit-withdrawal-profiles-hash-retorna-os-detalhes-de-um-perfil-de-saque-para-uma-unidade-de-neg-cio-por-seu-identificador-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="post-v1-gateway-units-unit-withdrawal-profiles-cadastra-um-novo-perfil-de-saque-para-uma-unidade-no-gateway"></a>
## <strong><code>POST</code> /v1/gateway-units/{unit}/withdrawal-profiles</strong> - Cadastra um novo perfil de saque para uma unidade no gateway

> Required Permission: withdrawal-profiles.store

<a name="post-v1-gateway-units-unit-withdrawal-profiles-cadastra-um-novo-perfil-de-saque-para-uma-unidade-no-gateway-par-metros"></a>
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
    "description": "Nome que identifica o perfil"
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
    "name": "active",
    "in": "formData",
    "type": "boolean",
    "required": false,
    "description": "Identifica se o perfil está ativo",
    "default": false
  },
  {
    "name": "main",
    "in": "formData",
    "type": "boolean",
    "required": false,
    "description": "Identifica se o perfil é o principal para a moeda",
    "default": false
  },
  {
    "name": "force",
    "in": "formData",
    "type": "boolean",
    "required": false,
    "description": "Força a definir esse perfil como principal, caso exista outro já marcado como principal",
    "default": false
  },
  {
    "name": "min_withdrawal",
    "in": "formData",
    "type": "number",
    "required": true,
    "description": "Valor mínimo para executar o saque automático"
  },
  {
    "name": "apportionment",
    "in": "formData",
    "type": "json",
    "required": true,
    "description": "Rateio percentual para o saque",
    "definition": [
      {
        "name": "gateway_unit_account_id",
        "in": "formData",
        "type": "string",
        "required": true,
        "description": "Identificador da conta a ser atribuida",
        "comments": "A conta deve estar relacionada a mesma moeda do perfil"
      },
      {
        "name": "percent",
        "in": "formData",
        "type": "number",
        "required": true,
        "description": "Percentual do rapeio para a conta",
        "comments": "O somatório dos percentuais deve ser exatamente 100"
      }
    ]
  }  
]
```

<a name="post-v1-gateway-units-unit-withdrawal-profiles-cadastra-um-novo-perfil-de-saque-para-uma-unidade-no-gateway-par-metros-exemplo-de-envio"></a>
#### Exemplo de Envio

```json
{
  "name": "Profile Name",
  "currency": "BRL",
  "main": true,
  "force": true,
  "min_withdrawal": 0,
  "description": "",
  "apportionment": [
    { 
      "gateway_unit_account_id": "bkeqnk", 
      "percent": 60.001
    },
	{
	  "gateway_unit_account_id": "jqozmk", 
	  "percent": 39.999
	}
  ]
}
```

<a name="post-v1-gateway-units-unit-withdrawal-profiles-cadastra-um-novo-perfil-de-saque-para-uma-unidade-no-gateway-respostas"></a>
### Respostas

<a name="post-v1-gateway-units-unit-withdrawal-profiles-cadastra-um-novo-perfil-de-saque-para-uma-unidade-no-gateway-respostas-http-200-cadastro-efetuado-com-sucesso"></a>
#### <strong>HTTP 200</strong> - Cadastro efetuado com sucesso

```json
{
  "data": {
    "hash": "jkrwao",
    "user_id": "jqozmk",
    "gateway_unit_id": "vojvzo",
    "name": "Profile Name",
    "currency": "BRL",
    "type": "FIAT",
    "active": false,
    "main": true,
    "min_withdrawal": 0,
    "description": null,
    "created_at": "2018-06-19T15:41:20-03:00",
    "updated_at": "2018-06-19T15:41:20-03:00",
    "apportionment": {
      "data": [
        {
          "gateway_unit_account_id": "bkeqnk",
          "percent": 60.001
        },
        {
          "gateway_unit_account_id": "jqozmk",
          "percent": 39.999
        }
      ]
    }
  }
}
```

<a name="post-v1-gateway-units-unit-withdrawal-profiles-cadastra-um-novo-perfil-de-saque-para-uma-unidade-no-gateway-respostas-http-422-erro-ao-validar-os-par-metros"></a>
#### <strong>HTTP 422</strong> - Erro ao validar os parâmetros

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "name": [
      "The name field is required."
    ],
    "apportionment": [
      "The apportionment field is required."
    ]
  }
}
```

<a name="post-v1-gateway-units-unit-withdrawal-profiles-cadastra-um-novo-perfil-de-saque-para-uma-unidade-no-gateway-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="post-v1-gateway-units-unit-withdrawal-profiles-cadastra-um-novo-perfil-de-saque-para-uma-unidade-no-gateway-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="put-v1-gateway-units-unit-withdrawal-profiles-hash-atualiza-um-perfil-de-saque-para-uma-unidade-no-gateway-por-seu-identificador"></a>
## <strong><code>PUT</code> /v1/gateway-units/{unit}/withdrawal-profiles/{hash}</strong> - Atualiza um perfil de saque para uma unidade no gateway por seu identificador

> Required Permission: withdrawal-profiles.update

<a name="put-v1-gateway-units-unit-withdrawal-profiles-hash-atualiza-um-perfil-de-saque-para-uma-unidade-no-gateway-por-seu-identificador-par-metros"></a>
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
    "description": "Identificador da perfil de saque"
  },
  {
    "name": "name",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Nome que identifica o perfil"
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
    "name": "active",
    "in": "formData",
    "type": "boolean",
    "required": false,
    "description": "Identifica se o perfil está ativo",
    "default": false
  },
  {
    "name": "main",
    "in": "formData",
    "type": "boolean",
    "required": false,
    "description": "Identifica se o perfil é o principal para a moeda",
    "default": false
  },
  {
    "name": "force",
    "in": "formData",
    "type": "boolean",
    "required": false,
    "description": "Força a definir esse perfil como principal, caso exista outro já marcado como principal",
    "default": false
  },
  {
    "name": "min_withdrawal",
    "in": "formData",
    "type": "number",
    "required": true,
    "description": "Valor mínimo para executar o saque automático"
  },
  {
    "name": "apportionment",
    "in": "formData",
    "type": "json",
    "required": true,
    "description": "Rateio percentual para o saque",
    "definition": [
      {
        "name": "gateway_unit_account_id",
        "in": "formData",
        "type": "string",
        "required": true,
        "description": "Identificador da conta a ser atribuida",
        "comments": "A conta deve estar relacionada a mesma moeda do perfil"
      },
      {
        "name": "percent",
        "in": "formData",
        "type": "number",
        "required": true,
        "description": "Percentual do rapeio para a conta",
        "comments": "O somatório dos percentuais deve ser exatamente 100"
      }
    ]
  }  
]
```

<a name="put-v1-gateway-units-unit-withdrawal-profiles-hash-atualiza-um-perfil-de-saque-para-uma-unidade-no-gateway-por-seu-identificador-par-metros-exemplo-de-envio"></a>
#### Exemplo de Envio

```json
{
  "name": "Profile Name",
  "currency": "BRL",
  "main": true,
  "force": true,
  "min_withdrawal": 0,
  "description": "",
  "apportionment": [
    { 
      "gateway_unit_account_id": "bkeqnk", 
      "percent": 60.001
    },
	{
	  "gateway_unit_account_id": "jqozmk", 
	  "percent": 39.999
	}
  ]
}
```

<a name="put-v1-gateway-units-unit-withdrawal-profiles-hash-atualiza-um-perfil-de-saque-para-uma-unidade-no-gateway-por-seu-identificador-respostas"></a>
### Respostas

<a name="put-v1-gateway-units-unit-withdrawal-profiles-hash-atualiza-um-perfil-de-saque-para-uma-unidade-no-gateway-por-seu-identificador-respostas-http-200-atualiza-o-efetuada-com-sucesso"></a>
#### <strong>HTTP 200</strong> - Atualização efetuada com sucesso

```json
{
  "data": {
    "hash": "jkrwao",
    "user_id": "jqozmk",
    "gateway_unit_id": "vojvzo",
    "name": "Profile Name",
    "currency": "BRL",
    "type": "FIAT",
    "active": false,
    "main": true,
    "min_withdrawal": 0,
    "description": null,
    "created_at": "2018-06-19T15:41:20-03:00",
    "updated_at": "2018-06-19T15:41:20-03:00",
    "apportionment": {
      "data": [
        {
          "gateway_unit_account_id": "bkeqnk",
          "percent": 60.001
        },
        {
          "gateway_unit_account_id": "jqozmk",
          "percent": 39.999
        }
      ]
    }
  }
}
```

<a name="put-v1-gateway-units-unit-withdrawal-profiles-hash-atualiza-um-perfil-de-saque-para-uma-unidade-no-gateway-por-seu-identificador-respostas-http-422-erro-ao-validar-os-par-metros"></a>
#### <strong>HTTP 422</strong> - Erro ao validar os parâmetros

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "name": [
      "The name field is required."
    ],
    "apportionment": [
      "The apportionment field is required."
    ]
  }
}
```

<a name="put-v1-gateway-units-unit-withdrawal-profiles-hash-atualiza-um-perfil-de-saque-para-uma-unidade-no-gateway-por-seu-identificador-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="put-v1-gateway-units-unit-withdrawal-profiles-hash-atualiza-um-perfil-de-saque-para-uma-unidade-no-gateway-por-seu-identificador-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="delete-v1-gateway-units-unit-withdrawal-profiles-hash-remove-um-perfil-de-saque-com-base-em-seu-identificador"></a>
## <strong><code>DELETE</code> /v1/gateway-units/{unit}/withdrawal-profiles/{hash}</strong> - Remove um perfil de saque com base em seu identificador

> Required Permission: withdrawal-profiles.destroy

<a name="delete-v1-gateway-units-unit-withdrawal-profiles-hash-remove-um-perfil-de-saque-com-base-em-seu-identificador-par-metros"></a>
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
    "description": "Identificador do perfil de saque"
  }
]
```

<a name="delete-v1-gateway-units-unit-withdrawal-profiles-hash-remove-um-perfil-de-saque-com-base-em-seu-identificador-respostas"></a>
### Respostas

<a name="delete-v1-gateway-units-unit-withdrawal-profiles-hash-remove-um-perfil-de-saque-com-base-em-seu-identificador-respostas-http-204-perfil-de-saque-removido-com-sucesso"></a>
#### <strong>HTTP 204</strong> - Perfil de saque removido com sucesso&quot;

```json
{}
```

<a name="delete-v1-gateway-units-unit-withdrawal-profiles-hash-remove-um-perfil-de-saque-com-base-em-seu-identificador-respostas-http-400-um-identificador-inv-lido-foi-passado"></a>
#### <strong>HTTP 400</strong> - Um Identificador inválido foi passado

```json
{
  "message":"Invalid identifier to requested resource"
}
```

<a name="delete-v1-gateway-units-unit-withdrawal-profiles-hash-remove-um-perfil-de-saque-com-base-em-seu-identificador-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="delete-v1-gateway-units-unit-withdrawal-profiles-hash-remove-um-perfil-de-saque-com-base-em-seu-identificador-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





