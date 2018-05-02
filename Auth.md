* [**`POST` /v1/auth/login** - Processa login do usuário](#post-v1-auth-login-processa-login-do-usu-rio)
* [**`POST` /v1/auth/2fa** - Autentica usuário usando 2fa](#post-v1-auth-2fa-autentica-usu-rio-usando-2fa)
* [**`GET` /v1/auth/logout** - Invalida um token gerado previamente](#get-v1-auth-logout-invalida-um-token-gerado-previamente)
* [**`GET` /v1/auth/refresh** - Atualiza um token gerado previamente](#get-v1-auth-refresh-atualiza-um-token-gerado-previamente)
* [**`GET` /v1/auth/2fa/enable** - Solicita a ativação do 2fa para o usuário](#get-v1-auth-2fa-enable-solicita-a-ativa-o-do-2fa-para-o-usu-rio)
* [**`POST` /v1/auth/2fa/enable** - Confirma a ativação do 2fa para o usuário](#post-v1-auth-2fa-enable-confirma-a-ativa-o-do-2fa-para-o-usu-rio)
* [**`GET` /v1/auth/2fa/disable** - Desabilita o 2fa para o usuário](#get-v1-auth-2fa-disable-desabilita-o-2fa-para-o-usu-rio)
* [**`POST` /v1/auth/password/forgot** - Solicita a redefinição da senha](#post-v1-auth-password-forgot-solicita-a-redefini-o-da-senha)
* [**`POST` /v1/auth/password/reset** - Redefine a senha do usuário](#post-v1-auth-password-reset-redefine-a-senha-do-usu-rio)


<a name="post-v1-auth-login-processa-login-do-usu-rio"></a>
## <strong><code>POST</code> /v1/auth/login</strong> - Processa login do usuário

O endpoint para autenticação atende a duas demandas diferentes. É possível o usar para autenticar 
um usuário por seu email e senha, ou usando uma chave de api gerada dentro da aplicação. O que define 
qual será usado são os parâmetros enviados na requisição, sendo que a autenticação via chave de API
tem precedência sobre o acesso via email e password.

<a name="post-v1-auth-login-processa-login-do-usu-rio-par-metros"></a>
### Parâmetros
```json
[
  {
    "name": "email",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "E-mail do usuário",
    "comments": "Obrigatório para se autenticar com um usuário via email e senha"
  },
  {
    "name": "password",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Senha de acesso",
    "comments": "Obrigatório para se autenticar com um usuário via email e senha"
  },
  {
    "name": "key",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Chave de acesso do usuário",
    "comments": "Obrigatório para se autenticar com um usuário via API key"
  },
  {
    "name": "secret",
    "in": "formData",
    "type": "string",
    "required": false,
    "description": "Chave secreta gerada pelo sistema",
    "comments": "Obrigatório para se autenticar com um usuário via API key"
  }
]
```

<a name="post-v1-auth-login-processa-login-do-usu-rio-par-metros-exemplo-de-envio"></a>
#### Exemplo de envio

> Exemplo de envio para autenticar um usuário via email e senha

```json
{
  "email": "user@email.com",
  "password": "user-password"
}
```

> Exemplo de envio para autenticar um usuário via Api Key

```json
{
  "key": "cc2a7f59-286a-3491-ae49-40309ed4df6f",
  "secret": "rg2a7f59-286a-3491-ae49-40309e788"
}
```

<a name="post-v1-auth-login-processa-login-do-usu-rio-respostas"></a>
### Respostas

<a name="post-v1-auth-login-processa-login-do-usu-rio-respostas-http-200-retorna-um-token-v-lido"></a>
#### <strong>HTTP 200</strong> - Retorna um token válido

```json
{
  "data": {
    "token": "eyJ0eXAiOiJKV1Qi1NiJ9.eyJpc3MiOiJodHRwOi8vbG9jiOjE1MjE1NTMwNjAsImV4cCI6MTTUzMDYwLCJqdGkiOdHJjczVQIiwickNWM4OTQ5ZjYwMGFkYjM5ZTcwMWM0MDA4NzJkYjdhNTk3NmY3In0.VEZZPXY_jiCxKKaxsMugqFNf05n204sF5A7mOoV4kwo",
    "type": "bearer",
    "expires_in": 36000000
  }
}
```

<a name="post-v1-auth-login-processa-login-do-usu-rio-respostas-http-203-login-efetuado-com-sucesso-mas-necess-rio-o-c-digo-2fa"></a>
#### <strong>HTTP 203</strong> - Login efetuado com sucesso mas é necessário o código 2fa

```json
{
  "message": "It is necessary to inform 2fa code",
  "data": {
    "reference": "b7082e1a-d201-4dab-ac42-1ea788f11da3"
  }
}
```

<a name="post-v1-auth-login-processa-login-do-usu-rio-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="post-v1-auth-login-processa-login-do-usu-rio-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```





<a name="post-v1-auth-2fa-autentica-usu-rio-usando-2fa"></a>
## <strong><code>POST</code> /v1/auth/2fa</strong> - Autentica usuário usando 2fa

<a name="post-v1-auth-2fa-autentica-usu-rio-usando-2fa-par-metros"></a>
### Parâmetros
```json
[
  {
    "name": "reference",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Referência retornada após o login inicial"
  },
  {
    "name": "code",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Código gerado pelo sistema de 2fa"
  }
]
```

<a name="post-v1-auth-2fa-autentica-usu-rio-usando-2fa-par-metros-exemplo-de-envio"></a>
#### Exemplo de envio

```json
{
  "reference": "a66ec339-d51b-4985-aa4a-c6b82ec5cd2d",
  "code": "126666"
}
```
<a name="post-v1-auth-2fa-autentica-usu-rio-usando-2fa-respostas"></a>
### Respostas

<a name="post-v1-auth-2fa-autentica-usu-rio-usando-2fa-respostas-http-200-retorna-um-token-v-lido"></a>
#### <strong>HTTP 200</strong> - Retorna um token válido

```json
{
  "data": {
    "token": "eyJ0eXAiOiJKV1Qi1NiJ9.eyJpc3MiOiJodHRwOi8vbG9jiOjE1MjE1NTMwNjAsImV4cCI6MTTUzMDYwLCJqdGkiOdHJjczVQIiwickNWM4OTQ5ZjYwMGFkYjM5ZTcwMWM0MDA4NzJkYjdhNTk3NmY3In0.VEZZPXY_jiCxKKaxsMugqFNf05n204sF5A7mOoV4kwo",
    "type": "bearer",
    "expires_in": 36000000
  }
}
```

<a name="post-v1-auth-2fa-autentica-usu-rio-usando-2fa-respostas-http-422-erro-ao-validar-os-par-metros-enviados"></a>
#### <strong>HTTP 422</strong> - Erro ao validar os parâmetros enviados

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "reference": [
      "The reference field is required."
    ],
    "code": [
      "The code field is required."
    ]
  }
}
```

<a name="post-v1-auth-2fa-autentica-usu-rio-usando-2fa-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="post-v1-auth-2fa-autentica-usu-rio-usando-2fa-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```




<a name="get-v1-auth-logout-invalida-um-token-gerado-previamente"></a>
## <strong><code>GET</code> /v1/auth/logout</strong> - Invalida um token gerado previamente

<a name="get-v1-auth-logout-invalida-um-token-gerado-previamente-par-metros"></a>
### Parâmetros

```json
[
  {
    "name": "Authorization",
    "in": "header",
    "type": "string",
    "required": true,
    "description": "Token válido",
    "example": "Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOi8vbG9jYWxob3N0L3YxL2F1dGgvMmZhIiwiaWF0IjoxNTIyMTY4NTM0LCJleHAiOjE1NTgxNjg1MzQsIm5iZiI6MTUyMjE2ODUzNCwianRpIjoiY0ZSaHRGV2VXN0hZTGVyTiIsI"
  }
]
```



<a name="get-v1-auth-logout-invalida-um-token-gerado-previamente-respostas"></a>
### Respostas

<a name="get-v1-auth-logout-invalida-um-token-gerado-previamente-respostas-http-200-token-invalidado-com-sucesso"></a>
#### <strong>HTTP 200</strong> - Token invalidado com sucesso

```json
{
  "message": "Successfully logged out"
}
```

<a name="get-v1-auth-logout-invalida-um-token-gerado-previamente-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-auth-logout-invalida-um-token-gerado-previamente-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```




<a name="get-v1-auth-refresh-atualiza-um-token-gerado-previamente"></a>
## <strong><code>GET</code> /v1/auth/refresh</strong> - Atualiza um token gerado previamente

<a name="get-v1-auth-refresh-atualiza-um-token-gerado-previamente-par-metros"></a>
### Parâmetros
```json
[
  {
    "name": "Authorization",
    "in": "header",
    "type": "string",
    "required": true,
    "description": "Token válido"
  }
]
```

<a name="get-v1-auth-refresh-atualiza-um-token-gerado-previamente-respostas"></a>
### Respostas

<a name="get-v1-auth-refresh-atualiza-um-token-gerado-previamente-respostas-http-200-upload-efetuado-com-sucesso"></a>
#### <strong>HTTP 200</strong> - Upload efetuado com sucesso

```json
{
  "data": {
    "token": "eyJ0eXAiOiJKV1Qi1NiJ9.eyJpc3MiOiJodHRwOi8vbG9jiOjE1MjE1NTMwNjAsImV4cCI6MTTUzMDYwLCJqdGkiOdHJjczVQIiwickNWM4OTQ5ZjYwMGFkYjM5ZTcwMWM0MDA4NzJkYjdhNTk3NmY3In0.VEZZPXY_jiCxKKaxsMugqFNf05n204sF5A7mOoV4kwo",
    "type": "bearer",
    "expires_in": 36000000
  }
}
```

<a name="get-v1-auth-refresh-atualiza-um-token-gerado-previamente-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-auth-refresh-atualiza-um-token-gerado-previamente-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```




<a name="get-v1-auth-2fa-enable-solicita-a-ativa-o-do-2fa-para-o-usu-rio"></a>
## <strong><code>GET</code> /v1/auth/2fa/enable</strong> - Solicita a ativação do 2fa para o usuário

<a name="get-v1-auth-2fa-enable-solicita-a-ativa-o-do-2fa-para-o-usu-rio-par-metros"></a>
### Parâmetros

```json
[
  {
    "name": "Authorization",
    "in": "header",
    "type": "string",
    "required": true,
    "description": "Token válido",
    "example": "Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOi8vbG9jYWxob3N0L3YxL2F1dGgvMmZhIiwiaWF0IjoxNTIyMTY4NTM0LCJleHAiOjE1NTgxNjg1MzQsIm5iZiI6MTUyMjE2ODUzNCwianRpIjoiY0ZSaHRGV2VXN0hZTGVyTiIsI"
  }
]
```


<a name="get-v1-auth-2fa-enable-solicita-a-ativa-o-do-2fa-para-o-usu-rio-respostas"></a>
### Respostas

<a name="get-v1-auth-2fa-enable-solicita-a-ativa-o-do-2fa-para-o-usu-rio-respostas-http-200-requisi-o-efetuada-com-sucesso"></a>
#### <strong>HTTP 200</strong> - Requisição efetuada com sucesso

```json
{
  "data": {
    "secret": "XYMAHMDY26BVZTK2JHSLCHRWKB5NWZZ6ATSFRYFC7IDRE7Z63HYQ====",
    "url": "https://chart.googleapis.com/chart?chs=200x200&chld=M|0&cht=qr&chl=otpauth%3A%2F%2Ftotp%2FPague%2520Com%2520Bitcoin%2520Local%253AAdministrator%3Fsecret%3DXYMAHMDY26BVZTK2JHSLCHRWKB5NWZZ6ATSFRYFC7IDRE7Z63HYQ%3D%3D%3D%3D%26issuer%3DPague%2520Com%2520Bitcoin%2520Local"
  }
}
```

<a name="get-v1-auth-2fa-enable-solicita-a-ativa-o-do-2fa-para-o-usu-rio-respostas-http-401-o-usu-rio-atual-j-tem-o-2fa-ativado"></a>
#### <strong>HTTP 401</strong> - O usuário atual já tem o 2fa ativado

```json
{
  "message": "User already has 2fa enabled"
}
```

<a name="get-v1-auth-2fa-enable-solicita-a-ativa-o-do-2fa-para-o-usu-rio-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-auth-2fa-enable-solicita-a-ativa-o-do-2fa-para-o-usu-rio-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```




<a name="post-v1-auth-2fa-enable-confirma-a-ativa-o-do-2fa-para-o-usu-rio"></a>
## <strong><code>POST</code> /v1/auth/2fa/enable</strong> - Confirma a ativação do 2fa para o usuário

<a name="post-v1-auth-2fa-enable-confirma-a-ativa-o-do-2fa-para-o-usu-rio-par-metros"></a>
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
    "name": "secret",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Secret gerado pelo sistema na etapa anterior"
  },
  {
    "name": "code",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Código gerado pelo sistema de 2fa"
  }
]
```

<a name="post-v1-auth-2fa-enable-confirma-a-ativa-o-do-2fa-para-o-usu-rio-respostas"></a>
### Respostas

<a name="post-v1-auth-2fa-enable-confirma-a-ativa-o-do-2fa-para-o-usu-rio-respostas-http-200-requisi-o-efetuada-com-sucesso"></a>
#### <strong>HTTP 200</strong> - Requisição efetuada com sucesso

```json
{
  "message": "Enabled 2fa"
}
```

<a name="post-v1-auth-2fa-enable-confirma-a-ativa-o-do-2fa-para-o-usu-rio-respostas-http-401-c-digo-de-2fa-informado-inv-lido"></a>
#### <strong>HTTP 401</strong> - Código de 2fa informado é inválido

```json
{
  "message": "Invalid Code 2fa"
}
```

<a name="post-v1-auth-2fa-enable-confirma-a-ativa-o-do-2fa-para-o-usu-rio-respostas-http-422-erro-ao-validar-os-par-metros-enviados"></a>
#### <strong>HTTP 422</strong> - Erro ao validar os parâmetros enviados

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "secret": [
      "The secret field is required."
    ]
  }
}
```

<a name="post-v1-auth-2fa-enable-confirma-a-ativa-o-do-2fa-para-o-usu-rio-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="post-v1-auth-2fa-enable-confirma-a-ativa-o-do-2fa-para-o-usu-rio-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```




<a name="get-v1-auth-2fa-disable-desabilita-o-2fa-para-o-usu-rio"></a>
## <strong><code>GET</code> /v1/auth/2fa/disable</strong> - Desabilita o 2fa para o usuário

<a name="get-v1-auth-2fa-disable-desabilita-o-2fa-para-o-usu-rio-par-metros"></a>
### Parâmetros

```json
[
  {
    "name": "Authorization",
    "in": "header",
    "type": "string",
    "required": true,
    "description": "Token válido",
    "example": "Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOi8vbG9jYWxob3N0L3YxL2F1dGgvMmZhIiwiaWF0IjoxNTIyMTY4NTM0LCJleHAiOjE1NTgxNjg1MzQsIm5iZiI6MTUyMjE2ODUzNCwianRpIjoiY0ZSaHRGV2VXN0hZTGVyTiIsI"
  }
]
```


<a name="get-v1-auth-2fa-disable-desabilita-o-2fa-para-o-usu-rio-respostas"></a>
### Respostas

<a name="get-v1-auth-2fa-disable-desabilita-o-2fa-para-o-usu-rio-respostas-http-200-requisi-o-efetuada-com-sucesso"></a>
#### <strong>HTTP 200</strong> - Requisição efetuada com sucesso

```json
{
  "message": "Disabled 2fa"
}
```

<a name="get-v1-auth-2fa-disable-desabilita-o-2fa-para-o-usu-rio-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="get-v1-auth-2fa-disable-desabilita-o-2fa-para-o-usu-rio-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```




<a name="post-v1-auth-password-forgot-solicita-a-redefini-o-da-senha"></a>
## <strong><code>POST</code> /v1/auth/password/forgot</strong> - Solicita a redefinição da senha

<a name="post-v1-auth-password-forgot-solicita-a-redefini-o-da-senha-par-metros"></a>
### Parâmetros

```json
[
  {
    "name": "email",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "E-mail do usuário"
  },
  {
    "name": "redirect",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Url que ira ser incluída junto ao token no e-mail",
    "comments": "Para 'https://grupocitar.com.br' será gerado o link 'https://grupocitar.com.br?token=TOKEN_GERADO'"
  }
]
```

<a name="post-v1-auth-password-forgot-solicita-a-redefini-o-da-senha-respostas"></a>
### Respostas

<a name="post-v1-auth-password-forgot-solicita-a-redefini-o-da-senha-respostas-http-204-e-mail-de-reset-enviado-com-sucesso"></a>
#### <strong>HTTP 204</strong> - E-mail de reset enviado com sucesso

```json
{}
```

<a name="post-v1-auth-password-forgot-solicita-a-redefini-o-da-senha-respostas-http-422-erro-ao-validar-os-par-metros-enviados"></a>
#### <strong>HTTP 422</strong> - Erro ao validar os parâmetros enviados

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "email": [
      "The email field is required."
    ],
    "redirect": [
      "The redirect field is required."
    ]
  }
}
```

<a name="post-v1-auth-password-forgot-solicita-a-redefini-o-da-senha-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="post-v1-auth-password-forgot-solicita-a-redefini-o-da-senha-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```




<a name="post-v1-auth-password-reset-redefine-a-senha-do-usu-rio"></a>
## <strong><code>POST</code> /v1/auth/password/reset</strong> - Redefine a senha do usuário

<a name="post-v1-auth-password-reset-redefine-a-senha-do-usu-rio-par-metros"></a>
### Parâmetros

```json
[
  {
    "name": "token",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Token enviado ao usuário pelo e-mail"
  },
  {
    "name": "email",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "E-mail do usuário"
  },
  {
    "name": "password",
    "in": "formData",
    "type": "string",
    "required": true,
    "description": "Novo password do usuário"
  }
]
```

<a name="post-v1-auth-password-reset-redefine-a-senha-do-usu-rio-respostas"></a>
### Respostas

<a name="post-v1-auth-password-reset-redefine-a-senha-do-usu-rio-respostas-http-204-reset-efetuado-com-sucesso"></a>
#### <strong>HTTP 204</strong> - Reset efetuado com sucesso

```json
{}
```


<a name="post-v1-auth-password-reset-redefine-a-senha-do-usu-rio-respostas-http-422-erro-ao-validar-os-par-metros-enviados"></a>
#### <strong>HTTP 422</strong> - Erro ao validar os parâmetros enviados

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "email": [
      "The email field is required."
    ],
    "password": [
      "The password field is required."
    ]
  }
}
```

<a name="post-v1-auth-password-reset-redefine-a-senha-do-usu-rio-respostas-http-401-acesso-n-o-autorizado"></a>
#### <strong>HTTP 401</strong> - Acesso não autorizado

```json
{
  "message":"Unauthorized"
}
```


<a name="post-v1-auth-password-reset-redefine-a-senha-do-usu-rio-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Exceeded the limit of attempts. Wait for 5 minutes for another try."
}
```


