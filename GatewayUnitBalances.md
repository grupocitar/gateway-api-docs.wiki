* [**`GET` /v1/gateway-units/{unit}/balances** - Retorna o balanço de uma unidade de negócio por moeda](#get-v1-gateway-units-unit-balances-retorna-o-balan-o-de-uma-unidade-de-neg-cio-por-moeda)


<a name="get-v1-gateway-units-unit-balances-retorna-o-balan-o-de-uma-unidade-de-neg-cio-por-moeda"></a>
## <strong><code>GET</code> /v1/gateway-units/{unit}/balances</strong> - Retorna o balanço de uma unidade de negócio por moeda

> Required Permission: gateway-unit-balances.list

<a name="get-v1-gateway-units-unit-balances-retorna-o-balan-o-de-uma-unidade-de-neg-cio-por-moeda-par-metros"></a>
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
    "accepted": [],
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

<a name="get-v1-gateway-units-unit-balances-retorna-o-balan-o-de-uma-unidade-de-neg-cio-por-moeda-par-metros-exemplo-de-envio-via-query-string"></a>
#### Exemplo de envio via query string:
```json
{
  "limit": "2",
  "orderBy": "created_at",
  "orderByDirection": "desc",
  "filters": [
    {"field": "currency", "operation": "=", "value": "BTC"}
  ]
}
```
Resultando em uma url como:
```
https://sandbox.hashlee.com/v1/gateway-units/vojvzo/balances?limit=10&orderBy=created_at&orderByDirection=asc&filters[]={"field": "currency", "operation": "=","value":"BTC"}
```
<a name="get-v1-gateway-units-unit-balances-retorna-o-balan-o-de-uma-unidade-de-neg-cio-por-moeda-respostas"></a>
### Respostas

<a name="get-v1-gateway-units-unit-balances-retorna-o-balan-o-de-uma-unidade-de-neg-cio-por-moeda-respostas-http-200-listagem-do-balan-o-por-moeda-para-uma-unidade-do-gateway"></a>
#### <strong>HTTP 200</strong> - Listagem do balanço por moeda para uma unidade do gateway

```json
{
  "data": [
    {
      "gateway_unit_id": "vojvzo",
      "currency": "BRL",
      "amount": "1000.00000000",
      "audited_at": null,
      "created_at": "2018-01-01T00:00:00-02:00",
      "updated_at": "2018-01-01T00:00:00-02:00"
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
        "next": "https://sandbox.hashlee.com/v1/gateway-units/vojvzo/balances?page=2"
      }
    }
  }
}

```

<a name="get-v1-gateway-units-unit-balances-retorna-o-balan-o-de-uma-unidade-de-neg-cio-por-moeda-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-gateway-units-unit-balances-retorna-o-balan-o-de-uma-unidade-de-neg-cio-por-moeda-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```




