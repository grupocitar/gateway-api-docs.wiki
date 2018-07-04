* [**`GET` /v1/assets/{hash}** - Retorna um asset por seu identificador](#get-v1-assets-hash-retorna-um-asset-por-seu-identificador)
* [**`POST` /v1/assets** - Cadastra um novo Asset](#post-v1-assets-cadastra-um-novo-asset)


<a name="get-v1-assets-hash-retorna-um-asset-por-seu-identificador"></a>
## <strong><code>GET</code> /v1/assets/{hash}</strong> - Retorna um asset por seu identificador

> Permission: assets.show

<a name="get-v1-assets-hash-retorna-um-asset-por-seu-identificador-par-metros"></a>
### Parâmetros
```json
[
  {
    "name": "Authorization",
    "in": "header",
    "type": "string",
    "required": false,
    "description": "Token válido",
    "comments": "Esse parâmetro é opcional quando será enviado o parâmetro token via query"
  },
  {
    "name": "hash",
    "in": "path",
    "type": "string",
    "required": true,
    "description": "Identificador do Asset a ser retornado"
  },
  {
    "name": "token",
    "in": "query",
    "type": "string",
    "required": false,
    "description": "Token válido",
    "comments": "Esse parâmetro é opcional quando será enviado o parâmetro Authorization via header"
  },
  {
    "name": "download",
    "in": "query",
    "type": "string",
    "required": false,
    "description": "Caso seja enviado true é forçado o download do asset"
  },
]
```

<a name="get-v1-assets-hash-retorna-um-asset-por-seu-identificador-respostas"></a>
### Respostas

<a name="get-v1-assets-hash-retorna-um-asset-por-seu-identificador-respostas-http-200-asset-retornado-com-sucesso"></a>
#### <strong>HTTP 200</strong> - Asset retornado com sucesso

> No conteúdo da requisição é retornado o conteúdo do Asset 

<a name="get-v1-assets-hash-retorna-um-asset-por-seu-identificador-respostas-http-400-um-identificador-inv-lido-foi-passado"></a>
#### <strong>HTTP 400</strong> - Um Identificador inválido foi passado

```json
{
  "message":"Invalid identifier to requested resource"
}
```

<a name="get-v1-assets-hash-retorna-um-asset-por-seu-identificador-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-assets-hash-retorna-um-asset-por-seu-identificador-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```




<a name="post-v1-assets-cadastra-um-novo-asset"></a>
## <strong><code>POST</code> /v1/assets</strong> - Cadastra um novo Asset

> Permission: assets.store

<a name="post-v1-assets-cadastra-um-novo-asset-par-metros"></a>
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
    "name": "file",
    "in": "formData",
    "type": "file",
    "required": true,
    "description": "Arquivo a ser salvo"
  },
  {
    "name": "prefix",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Prefixo a ser usado no nome do arquivo"
  },
  {
    "name": "description",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Descrição do arquivo a ser enviado"
  },
  {
    "name": "others",
    "in": "formData",
    "type": "array",
    "required": false,
    "description": "Informações adicionais a ser armazenadas junto ao asset"
  }
]
```

<a name="post-v1-assets-cadastra-um-novo-asset-par-metros-exemplo-de-envio"></a>
#### Exemplo de Envio:

```json
{
  "file": "Conteúdo do arquivo a ser enviado",
  "prefix": "document",
  "description": "Alguma descrição",
  "others": [
    {
      "info": "Alguma informação extra"
    }
  ]
}
```

<a name="post-v1-assets-cadastra-um-novo-asset-respostas"></a>
### Respostas

<a name="post-v1-assets-cadastra-um-novo-asset-respostas-http-200-upload-efetuado-com-sucesso"></a>
#### <strong>HTTP 200</strong> - Upload efetuado com sucesso

```json
{
  "data": {
    "hash": "fa06c90d-edd2-439a-95ff-eedeb065f56b",
    "user_id": null,
    "url": "https://pay.hashlee.com/v1/assets/fa06c90d-edd2-439a-95ff-eedeb065f56b?token=YOUR_TOKEN",
    "path": "assets/2018/03/document-fa06c90d-edd2-439a-95ff-eedeb065f56b.jpg",
    "thumb": null,
    "name": "min",
    "extension": "jpg",
    "type": "image/jpeg",
    "size": 19675,
    "active": false,
    "description": "Alguma descrição",
    "others": [
      {
        "info": "Alguma informação extra"
      }
    ],
    "created_at": "2018-03-09T13:14:57-03:00",
    "updated_at": "2018-03-09T13:14:57-03:00"
  }
}
```

<a name="post-v1-assets-cadastra-um-novo-asset-respostas-http-422-erro-ao-validar-os-par-metros-enviados"></a>
#### <strong>HTTP 422</strong> - Erro ao validar os parâmetros enviados

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "file": [
      "The file field is required."
    ]
  }
}
```

<a name="post-v1-assets-cadastra-um-novo-asset-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="post-v1-assets-cadastra-um-novo-asset-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```






