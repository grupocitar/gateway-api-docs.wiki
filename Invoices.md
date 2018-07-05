* [**`GET` /v1/invoices** - Retorna a listagem dos invoices para o usuário](#get-v1-invoices-retorna-a-listagem-dos-invoices-para-o-usu-rio)
* [**`POST` /v1/invoices** - Cadastra uma nova fatura](#post-v1-invoices-cadastra-uma-nova-fatura)
* [**`GET` /v1/invoices/{hash}** - Retorna os detalhes de uma fatura por seu identificador](#get-v1-invoices-hash-retorna-os-detalhes-de-uma-fatura-por-seu-identificador)
* [**`DELETE` /v1/invoices/{hash}** - Remove uma fatura com base em seu identificador](#delete-v1-invoices-hash-remove-uma-fatura-com-base-em-seu-identificador)


<a name="get-v1-invoices-retorna-a-listagem-dos-invoices-para-o-usu-rio"></a>
## <strong><code>GET</code> /v1/invoices</strong> - Retorna a listagem dos invoices para o usuário

> Required Permission: invoices.list

<a name="get-v1-invoices-retorna-a-listagem-dos-invoices-para-o-usu-rio-par-metros"></a>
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
    "name": "gateway_unit_id",
    "in": "query",
    "type": "string",
    "required": true,
    "description": "Identificador da unidade de negócio do gateway",
    "comment": "Para listar todos os invoices que se tem permissão, basta enviar esse parâmetro como 'all'"
  },
  {
    "name": "operation",
    "in": "query",
    "type": "list",
    "accepted": ["PAYMENT", "TRANSFER", "RECHARGE", "BILL"],
    "required": false,
    "description": "Limite de registros por página",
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
    "name": "include",
    "in": "query",
    "type": "list",
    "accepted": ["user", "unit", "referral", "transactions", "recharges", "blacklistPhones", "transfers", "bills"],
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

<a name="get-v1-invoices-retorna-a-listagem-dos-invoices-para-o-usu-rio-respostas"></a>
### Respostas

<a name="get-v1-invoices-retorna-a-listagem-dos-invoices-para-o-usu-rio-respostas-http-200-listagem-das-faturas"></a>
#### <strong>HTTP 200</strong> - Listagem das faturas

```json
{
  "data": [
    {
      "hash": "015b1acf-c258-472e-a496-dfed327e37de",
      "reference": "911059203",
      "user_id": "xkxyxo",
      "gateway_unit_id": "jkrpak",
      "email": "barros.ivana@camacho.net",
      "operation": "BILL",
      "fiat": "BRL",
      "fiat_amount": 12.95,
      "crypto": "BTC",
      "crypto_amount": 11.79894368,
      "crypto_price": 11279.95,
      "status": "OPEN",
      "custody_currency": "CRYPTO",
      "paid_notification": false,
      "platform": "DIRECT",
      "additional_fields": null,
      "comments": "Ullam dolor inventore aut dolores esse culpa et omnis.",
      "expiry_at": "2007-11-28T16:38:15-02:00",
      "created_at": "2018-03-12T18:34:07-03:00",
      "updated_at": "2018-03-12T18:34:07-03:00"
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
        "next": "http://localhost/v1/invoices?page=2"
      }
    }
  }
}

```

<a name="get-v1-invoices-retorna-a-listagem-dos-invoices-para-o-usu-rio-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-invoices-retorna-a-listagem-dos-invoices-para-o-usu-rio-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="post-v1-invoices-cadastra-uma-nova-fatura"></a>
## <strong><code>POST</code> /v1/invoices</strong> - Cadastra uma nova fatura

> Required Permission: invoices.store

<a name="post-v1-invoices-cadastra-uma-nova-fatura-par-metros"></a>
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
    "name": "gateway_unit_id",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Identificador da unidade de negócio do gateway"
  },
  {
    "name": "reference",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Identificador do cliente"
  },
  {
    "name": "email",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "E-mail de referência para a fatura",
    "default": "É definido o e-mail cadastrado para o usuário que está operando"
  },
  {
    "name": "operation",
    "in": "formData",
    "type": "list",
    "accepted": ["PAYMENT", "TRANSFER", "RECHARGE", "BILL"],
    "required": false,
    "description": "E-mail de referência para a fatura",
    "default": "PAYMENT"
  },
  {
    "name": "fiat",
    "in": "formData",
    "type": "list",
    "accepted": ["BRL"],
    "required": false,
    "description": "Moeda de referência",
    "default": "BRL"
  },
  {
    "name": "fiat_amount",
    "in": "formData",
    "type": "number",
    "required": true,
    "description": "Valor na moeda de referência"
  },
  {
    "name": "crypto",
    "in": "formData",
    "type": "list",
    "accepted": ["BTC"],
    "required": false,
    "description": "Criptomoeda para transferência",
    "default": "BTC"
  },  
  {
    "name": "custody_currency",
    "in": "formData",
    "type": "list",
    "accepted": ["FIAT", "CRYPTO"],
    "required": false,
    "description": "Define tipo de moeda a qual se deseja manter em custódia na conta da unidade do gateway",
    "default": "O valor padrão é definido pelo valor cadastrado junto a unidade do gateway"
  }, 
  {
    "name": "paid_notification",
    "in": "formData",
    "type": "boolean",
    "required": false,
    "description": "Define se o usuário deseja ou não receber notificações sobre o andamento da fatura",
    "default": true
  },
  {
    "name": "platform",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Define a plataforma de origem da fatura",
    "default": "DIRECT"
  },
  {
    "name": "additional_fields",
    "in": "formData",
    "type": "array",
    "required": false,
    "description": "Array composto de chave valor com os campos adicionais a serem anexados ao invoice",
    "default": null
  },
  {
    "name": "comments",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Breve comentário ou observação para a fatura",
    "default": ""
  }
]
```

<a name="post-v1-invoices-cadastra-uma-nova-fatura-par-metros-exemplo-de-envio-com-os-campos-obrigat-rios"></a>
#### Exemplo de Envio com os campos obrigatórios:
```json
{
  "fiat_amount": 1000
}
```

<a name="post-v1-invoices-cadastra-uma-nova-fatura-par-metros-exemplo-de-envio-com-todos-os-campos"></a>
#### Exemplo de Envio com todos os campos:
```json
{
  "gateway_unit_id": "jkrpak",
  "reference": "legacy-id",
  "email": "ronaldo@fireguard.com.br",
  "operation": "PAYMENT",
  "fiat": "BRL",
  "fiat_amount": 1000,
  "crypto": "BTC",
  "custody_currency": "FIAT",
  "paid_notification": true,
  "platform": "MAGENTO",
  "additional_fields": {
    "category": "electronics"
  },
  "comments": "Reprehenderit fugiat quae non voluptatem in commodi enim."
}
```

<a name="post-v1-invoices-cadastra-uma-nova-fatura-respostas"></a>
### Respostas

<a name="post-v1-invoices-cadastra-uma-nova-fatura-respostas-http-200-detalhes-de-uma-fatura-com-o-pera-o-payment"></a>
#### <strong>HTTP 200</strong> - Detalhes de uma fatura com o peração &quot;PAYMENT&quot;

```json
{
  "data": {
    "hash": "015b1acf-c258-472e-a496-dfed327e37de",
    "reference": "911059203",
    "user_id": "xkxyxo",
    "gateway_unit_id": "jkrpak",
    "email": "barros.ivana@camacho.net",
    "operation": "BILL",
    "fiat": "BRL",
    "fiat_amount": 12.95,
    "crypto": "BTC",
    "crypto_amount": 11.79894368,
    "crypto_price": 11279.95,
    "status": "OPEN",
    "custody_currency": "CRYPTO",
    "paid_notification": true,
    "platform": "MAGENTO",
    "additional_fields": {
      "category": "electronics"
    },
    "comments": "Ullam dolor inventore aut dolores esse culpa et omnis.",
    "expiry_at": "2007-11-28T16:38:15-02:00",
    "created_at": "2018-03-12T18:34:07-03:00",
    "updated_at": "2018-03-12T18:34:07-03:00",
    "transactions": {
      "data": [
        {
          "hash": "0a30f4ea-77af-464a-8003-fa9ecacdafe4",
          "invoice_id": "32fbec95-3bc4-43a4-a330-7f7cfa50f499",
          "withdrawal_id": null,
          "crypto": "BTC",
          "crypto_address": "2N6sXEP74LUgcA3jm5Ft7BWRKEDTXz5StFa",
          "crypto_txid": null,
          "crypto_amount": 0,
          "confirmed": false,
          "created_at": "2018-03-19T11:33:40-03:00",
          "updated_at": "2018-03-19T11:33:40-03:00"
         }
      ]
    }
  }
}
```

<a name="post-v1-invoices-cadastra-uma-nova-fatura-respostas-http-422-erro-ao-validar-os-par-metros"></a>
#### <strong>HTTP 422</strong> - Erro ao validar os parâmetros

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "operation": [
      "The name field is required."
    ],
    "fiat_amount": [
      "The fiat_amount field is required."
    ]
  }
}
```

<a name="post-v1-invoices-cadastra-uma-nova-fatura-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="post-v1-invoices-cadastra-uma-nova-fatura-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="get-v1-invoices-hash-retorna-os-detalhes-de-uma-fatura-por-seu-identificador"></a>
## <strong><code>GET</code> /v1/invoices/{hash}</strong> - Retorna os detalhes de uma fatura por seu identificador

> Required Permission: invoices.show

<a name="get-v1-invoices-hash-retorna-os-detalhes-de-uma-fatura-por-seu-identificador-par-metros"></a>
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
    "description": "Identificador da fatura"
  },
  {
    "name": "include",
    "in": "query",
    "type": "list",
    "accepted": ["user", "unit", "referral", "transactions", "recharges", "blacklistPhones", "transfers", "bills"],
    "required": false,
    "description": "Inclui relacionamentos separados por virgula"
  }
]
```

<a name="get-v1-invoices-hash-retorna-os-detalhes-de-uma-fatura-por-seu-identificador-respostas"></a>
### Respostas

<a name="get-v1-invoices-hash-retorna-os-detalhes-de-uma-fatura-por-seu-identificador-respostas-http-200-detalhes-de-uma-fatura"></a>
#### <strong>HTTP 200</strong> - Detalhes de uma fatura

```json
{
  "data": {
    "hash": "015b1acf-c258-472e-a496-dfed327e37de",
    "reference": "911059203",
    "user_id": "xkxyxo",
    "gateway_unit_id": "jkrpak",
    "referral_id": "rvojzo",
    "email": "barros.ivana@camacho.net",
    "ip_register": "86.249.114.85",
    "operation": "BILL",
    "fiat": "BRL",
    "fiat_amount": 12.95,
    "crypto": "BTC",
    "crypto_amount": 11.79894368,
    "crypto_price": 11279.95,
    "spread": 0.96602883,
    "status": "OPEN",
    "custody_currency": "CRYPTO",
    "paid_notification": true,
    "platform": "MAGENTO",
    "additional_fields": {
      "category": "electronics"
    },
    "comments": "Ullam dolor inventore aut dolores esse culpa et omnis.",
    "expiry_at": "2007-11-28T16:38:15-02:00",
    "created_at": "2018-03-12T18:34:07-03:00",
    "updated_at": "2018-03-12T18:34:07-03:00"
  }
}
```

<a name="get-v1-invoices-hash-retorna-os-detalhes-de-uma-fatura-por-seu-identificador-respostas-http-400-um-identificador-inv-lido-foi-passado"></a>
#### <strong>HTTP 400</strong> - Um Identificador inválido foi passado

```json
{
  "message":"Invalid identifier to requested resource"
}
```

<a name="get-v1-invoices-hash-retorna-os-detalhes-de-uma-fatura-por-seu-identificador-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-invoices-hash-retorna-os-detalhes-de-uma-fatura-por-seu-identificador-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="delete-v1-invoices-hash-remove-uma-fatura-com-base-em-seu-identificador"></a>
## <strong><code>DELETE</code> /v1/invoices/{hash}</strong> - Remove uma fatura com base em seu identificador

> Required Permission: invoices.destroy

<a name="delete-v1-invoices-hash-remove-uma-fatura-com-base-em-seu-identificador-par-metros"></a>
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
    "description": "Identificador da fatura"
  }
]
```

<a name="delete-v1-invoices-hash-remove-uma-fatura-com-base-em-seu-identificador-respostas"></a>
### Respostas

<a name="delete-v1-invoices-hash-remove-uma-fatura-com-base-em-seu-identificador-respostas-http-204-fatura-removida-com-sucesso"></a>
#### <strong>HTTP 204</strong> - Fatura removida com sucesso

```json
{}
```

<a name="delete-v1-invoices-hash-remove-uma-fatura-com-base-em-seu-identificador-respostas-http-400-um-identificador-inv-lido-foi-passado"></a>
#### <strong>HTTP 400</strong> - Um Identificador inválido foi passado

```json
{
  "message":"Invalid identifier to requested resource"
}
```

<a name="delete-v1-invoices-hash-remove-uma-fatura-com-base-em-seu-identificador-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="delete-v1-invoices-hash-remove-uma-fatura-com-base-em-seu-identificador-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```



