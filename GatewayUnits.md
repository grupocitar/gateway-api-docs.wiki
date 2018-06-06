* [**`GET` /v1/gateway-units** - Retorna a listagem das unidades de negócio para o usuário](#get-v1-gateway-units-retorna-a-listagem-das-unidades-de-neg-cio-para-o-usu-rio)
* [**`GET` /v1/gateway-units/{hash}** - Retorna os detalhes de uma unidade de negócio por seu identificador](#get-v1-gateway-units-hash-retorna-os-detalhes-de-uma-unidade-de-neg-cio-por-seu-identificador)
* [**`POST` /v1/gateway-units** - Cadastra uma nova unidade no gateway](#post-v1-gateway-units-cadastra-uma-nova-unidade-no-gateway)
* [**`PUT` /v1/gateway-units** - Atualiza uma unidade de negócio do gateway](#put-v1-gateway-units-atualiza-uma-unidade-de-neg-cio-do-gateway)
* [**`DELETE` /v1/gateway-units/{hash}** - Remove uma unidade do gateway com base em seu identificador](#delete-v1-gateway-units-hash-remove-uma-unidade-do-gateway-com-base-em-seu-identificador)


<a name="get-v1-gateway-units-retorna-a-listagem-das-unidades-de-neg-cio-para-o-usu-rio"></a>
## <strong><code>GET</code> /v1/gateway-units</strong> - Retorna a listagem das unidades de negócio para o usuário

> Required Permission: gateway-units.list

<a name="get-v1-gateway-units-retorna-a-listagem-das-unidades-de-neg-cio-para-o-usu-rio-par-metros"></a>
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
    "name": "gateway",
    "in": "query",
    "type": "string",
    "required": false,
    "description": "Filtra unidades para um gateway",
    "comment": "Se nenhum valor for passado todas as unidades que o usuário tem acesso serão listadas"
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
    "accepted": ["assets", "unrelatedAssets", "owner", "users", "gateway", "invoices", "operations", "review", "reviews"],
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

<a name="get-v1-gateway-units-retorna-a-listagem-das-unidades-de-neg-cio-para-o-usu-rio-par-metros-exemplo-de-envio-via-query-string"></a>
#### Exemplo de Envio via query string:
```json
{
  "gateway": "gboqbk",
  "limit": "2",
  "orderBy": "id",
  "orderByDirection": "desc",
  "include": "owner,users,gateway,invoices,operations",
  "filters": [
    {"field": "status",  "operation": "nin",  "value":  ["NEW", "REVISE"]}
  ]
}
```
Resultando em uma url como:
```
https://sandbox.hashlee.com/v1/gateway-units?gateway=gboqbk&include=owner,users,gateway,invoices,operations&filters[]={"field":"status","operation":"nin","value":["NEW", "REVISE"]}&limit=2&orderBy=id&orderByDirection=desc
```
<a name="get-v1-gateway-units-retorna-a-listagem-das-unidades-de-neg-cio-para-o-usu-rio-respostas"></a>
### Respostas

<a name="get-v1-gateway-units-retorna-a-listagem-das-unidades-de-neg-cio-para-o-usu-rio-respostas-http-200-listagem-das-unidades-do-gateway"></a>
#### <strong>HTTP 200</strong> - Listagem das unidades do gateway

```json
{
  "data": [
    {
      "hash": "rogjyk",
      "user_id": "lzkbmo",
      "gateway_id": "gboqbk",
      "name": "Cervantes S.A.",
      "nickname": "Saraiva",
      "email": "felipe.rico@gmail.com",
      "document": "51152448000161",
      "document_secondary": "77974662",
      "website": "http://abreu.net/commodi-architecto-facilis-voluptatem-soluta-hic-amet-voluptatibus.html",
      "custody_currency": "CRYPTO",
      "status": "NEW",
      "fee": "1.50",
      "addresses": [
        {
          "city": "Aranda do Leste",
          "number": "7",
          "address": "Avenida Júlia Pedrosa",
          "country": "Malauí",
          "district": "São Melissa",
          "zip_code": "56447-357",
          "complement": "Apto 263"
        }
      ],
      "verified_at": "2002-05-11T15:42:42-03:00",
      "created_at": "2018-05-09T11:22:58-03:00",
      "updated_at": "2018-05-09T11:22:58-03:00"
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
        "next": "https://sandbox.hashlee.com/v1/gateway-units?page=2"
      }
    }
  }
}

```

<a name="get-v1-gateway-units-retorna-a-listagem-das-unidades-de-neg-cio-para-o-usu-rio-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-gateway-units-retorna-a-listagem-das-unidades-de-neg-cio-para-o-usu-rio-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="get-v1-gateway-units-hash-retorna-os-detalhes-de-uma-unidade-de-neg-cio-por-seu-identificador"></a>
## <strong><code>GET</code> /v1/gateway-units/{hash}</strong> - Retorna os detalhes de uma unidade de negócio por seu identificador

> Required Permission: gateway-units.show

<a name="get-v1-gateway-units-hash-retorna-os-detalhes-de-uma-unidade-de-neg-cio-por-seu-identificador-par-metros"></a>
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
    "name": "hash",
    "in": "path",
    "type": "string",
    "required": true,
    "description": "Identificador da unidade"
  },
  {
    "name": "include",
    "in": "query",
    "type": "list",
    "accepted": ["assets", "unrelatedAssets", "owner", "users", "gateway", "invoices", "operations", "review", "reviews"],
    "required": false,
    "description": "Inclui relacionamentos separados por virgula"
  }
]
```

<a name="get-v1-gateway-units-hash-retorna-os-detalhes-de-uma-unidade-de-neg-cio-por-seu-identificador-respostas"></a>
### Respostas

<a name="get-v1-gateway-units-hash-retorna-os-detalhes-de-uma-unidade-de-neg-cio-por-seu-identificador-respostas-http-200-detalhes-de-uma-unidade"></a>
#### <strong>HTTP 200</strong> - Detalhes de uma unidade

```json
{
  "data": {
    "hash": "lkplxk",
      "user_id": "bjorak",
      "gateway_id": "qozamk",
      "name": "Barros Comercial Ltda.",
      "nickname": "Bittencourt",
      "email": "simon.feliciano@lozano.org",
      "document": "39554763000110",
      "document_secondary": "1954052",
      "website": "https://www.matias.com/sit-recusandae-libero-autem-est-dolores",
      "custody_currency": "CRYPTO",
      "status": "REVISED",
      "fee": "1.50",
      "addresses": [
        {
          "city": "Aranda do Leste",
          "number": "7",
          "address": "Avenida Júlia Pedrosa",
          "country": "Malauí",
          "district": "São Melissa",
          "zip_code": "56447-357",
          "complement": "Apto 263"
        }
      ],
      "verified_at": "1970-05-01T17:01:40-03:00",
      "created_at": "2018-05-09T11:22:57-03:00",
      "updated_at": "2018-05-09T11:22:57-03:00"
  }
}
```

<a name="get-v1-gateway-units-hash-retorna-os-detalhes-de-uma-unidade-de-neg-cio-por-seu-identificador-respostas-http-400-um-identificador-inv-lido-foi-passado"></a>
#### <strong>HTTP 400</strong> - Um Identificador inválido foi passado

```json
{
  "message":"Invalid identifier to requested resource"
}
```

<a name="get-v1-gateway-units-hash-retorna-os-detalhes-de-uma-unidade-de-neg-cio-por-seu-identificador-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-gateway-units-hash-retorna-os-detalhes-de-uma-unidade-de-neg-cio-por-seu-identificador-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="post-v1-gateway-units-cadastra-uma-nova-unidade-no-gateway"></a>
## <strong><code>POST</code> /v1/gateway-units</strong> - Cadastra uma nova unidade no gateway

> Required Permission: gateway-units.store

<a name="post-v1-gateway-units-cadastra-uma-nova-unidade-no-gateway-par-metros"></a>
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
    "name": "gateway_id",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Identificador do gateway",
    "comment": "Parâmetro disponível apenas para usuários internos do gateway"
  },
  {
    "name": "name",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Nome da unidade do gateway"
  },
  {
    "name": "nickname",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Apelido da unidade do gateway",
    "comment": "Se não enviada será salvo com o mesmo valor do parâmetro name"
  },
  {
    "name": "email",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "E-mail da unidade do gateway"
  },
  {
    "name": "document",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Número de identificação da unidade do gateway (CNPJ ou CPF)"
  },
  {
    "name": "document_secondary",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Número de identificação secundária do gateway (IE ou RG)"
  },
  {
    "name": "website",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Site"
  },
  {
    "name": "fee",
    "in": "formData",
    "type": "number",
    "required": false,
    "description": "Valor percentual da taxa a ser aplicada para a unidade de negócio",
    "comment": "Esse parâmetro só é lido quando a operação é feita por um usuário administrador"
  },
  {
    "name": "addresses",
    "in": "formData",
    "type": "json",
    "required": false,
    "description": "Endereços da unidade",
    "definition": [
      {
        "name": "zip_code",
        "type": "string",
        "required": true,
        "description": "Código Postal",
        "example": "36700-000"
      },
      {
        "name": "address",
        "type": "string",
        "required": true,
        "description": "Endereço",
        "example": "Avenida Amazonas"
      },
      {
        "name": "number",
        "type": "string",
        "required": true,
        "example": "10"
      },
      {
        "name": "district",
        "type": "string",
        "required": true,
        "example": "Centro"
      },
      {
        "name": "complement",
        "type": "string",
        "required": false,
        "example": "Apt 10"
      },
      {
        "name": "city",
        "type": "string",
        "required": true,
        "example": "São Paulo"
      },
      {
        "name": "country",
        "type": "string",
        "required": true,
        "example": "Brasil"
      }
    ]
  }
]
```

<a name="post-v1-gateway-units-cadastra-uma-nova-unidade-no-gateway-par-metros-exemplo-de-envio-com-os-campos-obrigat-rios"></a>
#### Exemplo de Envio com os campos obrigatórios:
```json
{
  "name": "Nome da Unidade do Gateway1",
  "email": "gateway@email.com.br",
  "document": "66750023339",
}
```

<a name="post-v1-gateway-units-cadastra-uma-nova-unidade-no-gateway-par-metros-exemplo-de-envio-com-todos-os-campos"></a>
#### Exemplo de Envio com todos os campos:
```json
{
  "gateway_id": "dowydo",
  "name": "Nome da Unidade do Gateway1",
  "nickname": "Apelido para a Unidade do Gateway",
  "email": "gateway@email.com.br",
  "document": "66750023339",
  "document_secondary": "123344445",
  "website": "http://meusite.com",
  "fee": 1.51,
  "addresses": [
    {
      "zip_code": "36772-123",
      "address": "Nome da Rua",
      "number": "123",
      "district": "Nome do Bairro",
      "complement": "Apt 10",
      "city": "São Paulo",
      "country": "Brasil"
    }
  ]
}
```

<a name="post-v1-gateway-units-cadastra-uma-nova-unidade-no-gateway-respostas"></a>
### Respostas

<a name="post-v1-gateway-units-cadastra-uma-nova-unidade-no-gateway-respostas-http-200-cadastro-efetuado-com-sucesso"></a>
#### <strong>HTTP 200</strong> - Cadastro efetuado com sucesso

```json
{
  "data": {
    "hash": "boqwao",
    "user_id": "eovpqo",
    "gateway_id": "dowydo",
    "name": "Nome da Unidade do Gateway1",
    "nickname": "Apelido para a Unidade do Gateway",
    "email": "gateway@email.com.br",
    "document": "66750023339",
    "document_secondary": "123344445",
    "website": "http://meusite.com",
    "custody_currency": "CRYPTO",
    "status": "NEW",
    "fee": "1.50",
    "addresses": [
      {
        "city": "Aranda do Leste",
        "number": "7",
        "address": "Avenida Júlia Pedrosa",
        "country": "Malauí",
        "district": "São Melissa",
        "zip_code": "56447-357",
        "complement": "Apto 263"
      }
    ],
    "verified_at": null,
    "expires_in": null,
    "created_at": "2018-05-16T16:15:52-03:00",
    "updated_at": "2018-05-16T16:15:52-03:00"
  }
}
```

<a name="post-v1-gateway-units-cadastra-uma-nova-unidade-no-gateway-respostas-http-422-erro-ao-validar-os-par-metros"></a>
#### <strong>HTTP 422</strong> - Erro ao validar os parâmetros

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "name": [
      "The name field is required."
    ],
    "email": [
      "The email field is required."
    ]
  }
}
```

<a name="post-v1-gateway-units-cadastra-uma-nova-unidade-no-gateway-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="post-v1-gateway-units-cadastra-uma-nova-unidade-no-gateway-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="put-v1-gateway-units-atualiza-uma-unidade-de-neg-cio-do-gateway"></a>
## <strong><code>PUT</code> /v1/gateway-units</strong> - Atualiza uma unidade de negócio do gateway

> Required Permission: gateway-units.update

<a name="put-v1-gateway-units-atualiza-uma-unidade-de-neg-cio-do-gateway-par-metros"></a>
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
    "name": "name",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Nome da unidade do gateway"
  },
  {
    "name": "nickname",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Apelido da unidade do gateway",
    "comment": "Se não enviada será salvo com o mesmo valor do parâmetro name"
  },
  {
    "name": "email",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "E-mail da unidade do gateway"
  },
  {
    "name": "document",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Número de identificação da unidade do gateway (CNPJ ou CPF)"
  },
  {
    "name": "document_secondary",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Número de identificação secundária do gateway (IE ou RG)"
  },
  {
    "name": "website",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Site"
  },
  {
    "name": "fee",
    "in": "formData",
    "type": "number",
    "required": false,
    "description": "Valor da taxa a ser aplicada para a unidade de negócio",
    "comment": "Esse parâmetro só é lido quando a operação é feita por um usuário administrador"
  },
  {
    "name": "addresses",
    "in": "formData",
    "type": "json",
    "required": false,
    "description": "Endereços da unidade",
    "definition": [
      {
        "name": "zip_code",
        "type": "string",
        "required": true,
        "description": "Código Postal",
        "example": "36700-000"
      },
      {
        "name": "address",
        "type": "string",
        "required": true,
        "description": "Endereço",
        "example": "Avenida Amazonas"
      },
      {
        "name": "number",
        "type": "string",
        "required": true,
        "example": "10"
      },
      {
        "name": "district",
        "type": "string",
        "required": true,
        "example": "Centro"
      },
      {
        "name": "complement",
        "type": "string",
        "required": false,
        "example": "Apt 10"
      },
      {
        "name": "city",
        "type": "string",
        "required": true,
        "example": "São Paulo"
      },
      {
        "name": "country",
        "type": "string",
        "required": true,
        "example": "Brasil"
      }
    ]
  }
]
```

<a name="put-v1-gateway-units-atualiza-uma-unidade-de-neg-cio-do-gateway-par-metros-exemplo-de-envio-com-os-campos-obrigat-rios"></a>
#### Exemplo de Envio com os campos obrigatórios:
```json
{
  "name": "Nome da Unidade do Gateway1",
  "email": "gateway@email.com.br",
  "document": "66750023339",
}
```
> Campos não enviados serão salvos como nulos substituindo o valor anterior

<a name="put-v1-gateway-units-atualiza-uma-unidade-de-neg-cio-do-gateway-par-metros-exemplo-de-envio-com-todos-os-campos"></a>
#### Exemplo de Envio com todos os campos:
```json
{
  "name": "Nome da Unidade do Gateway1",
  "nickname": "Apelido para a Unidade do Gateway",
  "email": "gateway@email.com.br",
  "document": "66750023339",
  "document_secondary": "123344445",
  "website": "http://meusite.com",
  "fee": 1.51,
  "addresses": [
    {
      "zip_code": "36772-123",
      "address": "Nome da Rua",
      "number": "123",
      "district": "Nome do Bairro",
      "complement": "Apt 10",
      "city": "São Paulo",
      "country": "Brasil"
    }
  ]
}
```

<a name="put-v1-gateway-units-atualiza-uma-unidade-de-neg-cio-do-gateway-respostas"></a>
### Respostas

<a name="put-v1-gateway-units-atualiza-uma-unidade-de-neg-cio-do-gateway-respostas-http-200-atualiza-o-efetuada-com-sucesso"></a>
#### <strong>HTTP 200</strong> - Atualização efetuada com sucesso

```json
{
  "data": {
    "hash": "boqwao",
    "user_id": "eovpqo",
    "gateway_id": "dowydo",
    "name": "Nome da Unidade do Gateway1",
    "nickname": "Apelido para a Unidade do Gateway",
    "email": "gateway@email.com.br",
    "document": "66750023339",
    "document_secondary": "123344445",
    "website": "http://meusite.com",
    "custody_currency": "CRYPTO",
    "status": "NEW",
    "fee": "1.50",
    "addresses": [
      {
        "city": "Aranda do Leste",
        "number": "7",
        "address": "Avenida Júlia Pedrosa",
        "country": "Malauí",
        "district": "São Melissa",
        "zip_code": "56447-357",
        "complement": "Apto 263"
      }
    ],
    "verified_at": null,
    "expires_in": null,
    "created_at": "2018-05-16T16:15:52-03:00",
    "updated_at": "2018-05-16T16:15:52-03:00"
  }
}
```

<a name="put-v1-gateway-units-atualiza-uma-unidade-de-neg-cio-do-gateway-respostas-http-422-erro-ao-validar-os-par-metros"></a>
#### <strong>HTTP 422</strong> - Erro ao validar os parâmetros

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "name": [
      "The name field is required."
    ],
    "email": [
      "The email field is required."
    ]
  }
}
```

<a name="put-v1-gateway-units-atualiza-uma-unidade-de-neg-cio-do-gateway-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="put-v1-gateway-units-atualiza-uma-unidade-de-neg-cio-do-gateway-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="delete-v1-gateway-units-hash-remove-uma-unidade-do-gateway-com-base-em-seu-identificador"></a>
## <strong><code>DELETE</code> /v1/gateway-units/{hash}</strong> - Remove uma unidade do gateway com base em seu identificador

> Required Permission: gateway-units.destroy

<a name="delete-v1-gateway-units-hash-remove-uma-unidade-do-gateway-com-base-em-seu-identificador-par-metros"></a>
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
    "name": "hash",
    "in": "path",
    "type": "string",
    "required": true,
    "description": "Identificador da unidade do gateway"
  }
]
```

<a name="delete-v1-gateway-units-hash-remove-uma-unidade-do-gateway-com-base-em-seu-identificador-respostas"></a>
### Respostas

<a name="delete-v1-gateway-units-hash-remove-uma-unidade-do-gateway-com-base-em-seu-identificador-respostas-http-204-unidade-do-gateway-removida-com-sucesso"></a>
#### <strong>HTTP 204</strong> - Unidade do Gateway removida com sucesso&quot;

```json
{}
```

<a name="delete-v1-gateway-units-hash-remove-uma-unidade-do-gateway-com-base-em-seu-identificador-respostas-http-400-um-identificador-inv-lido-foi-passado"></a>
#### <strong>HTTP 400</strong> - Um Identificador inválido foi passado

```json
{
  "message":"Invalid identifier to requested resource"
}
```

<a name="delete-v1-gateway-units-hash-remove-uma-unidade-do-gateway-com-base-em-seu-identificador-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="delete-v1-gateway-units-hash-remove-uma-unidade-do-gateway-com-base-em-seu-identificador-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```



