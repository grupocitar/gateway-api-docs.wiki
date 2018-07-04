* [**`GET` /v1/banks** - Retorna a listagem dos bancos ativos na plataforma](#get-v1-banks-retorna-a-listagem-dos-bancos-ativos-na-plataforma)


<a name="get-v1-banks-retorna-a-listagem-dos-bancos-ativos-na-plataforma"></a>
## <strong><code>GET</code> /v1/banks</strong> - Retorna a listagem dos bancos ativos na plataforma

> Required Permission: banks.list

<a name="get-v1-banks-retorna-a-listagem-dos-bancos-ativos-na-plataforma-par-metros"></a>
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
    "default": "created_at"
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

<a name="get-v1-banks-retorna-a-listagem-dos-bancos-ativos-na-plataforma-respostas"></a>
### Respostas

<a name="get-v1-banks-retorna-a-listagem-dos-bancos-ativos-na-plataforma-respostas-http-200-listagem-dos-bancos"></a>
#### <strong>HTTP 200</strong> - Listagem dos bancos

```json
{
  "data": [
    {
      "hash": "BR:001",
      "country": "BR",
      "code": "001",
      "name": "Banco do Brasil S.A.",
      "short_name": "BB"
    }
  ],
  "meta": {
    "pagination": {
      "total": 100,
      "count": 10,
      "per_page": 10,
      "current_page": 1,
      "total_pages": 10,
      "links": {
        "next": "https://sandbox.hashlee.com/v1/banks?page=2"
      }
    }
  }
}

```

<a name="get-v1-banks-retorna-a-listagem-dos-bancos-ativos-na-plataforma-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-banks-retorna-a-listagem-dos-bancos-ativos-na-plataforma-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```




