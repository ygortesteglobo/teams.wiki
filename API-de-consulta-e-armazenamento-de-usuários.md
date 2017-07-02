Para utilizar a API utilize o host: http://globo-env-01.us-east-1.elasticbeanstalk.com

## Cadastro de um usuário

#### Request
url: 
```
PATCH http://{{host}}/api/users
```
headers:
```
  content-type: application/json
```
body:
```
{
	"email": "globo@teste.com",
	"password": "teste123"
}
```
#### Response

Status Code:
- 200: Registro criado/atualizado com sucesso


## Consultando um usuário
url: 
```
GET http://{{host}}/api/users/{email}
```
headers:
```
  content-type: application/json
```
#### Response
body:
```
{
    "email": "user@mail.com",
    "password": "tz+B/XeMbFvDPJ2vR+RrUg==:7CZe21EEAg2wXRmo3gxwoslu9xUyoMGcMMQ/8lCG8nI="
}
```

Status Code:
- 200: Retornar o registro ou um objeto nulo

## Consultando todos os usuários
url: 
```
GET http://{{host}}/api/users
```
headers:
```
  content-type: application/json
```
#### Response
body:
```
[
    {
        "email": "user@mail.com",
        "password": "tz+B/XeMbFvDPJ2vR+RrUg==:7CZe21EEAg2wXRmo3gxwoslu9xUyoMGcMMQ/8lCG8nI=",
        "tokenId": null
    }
]
```

Status Code:
- 200: Retornar o registro ou um objeto nulo

## Criação de token para um usuário

#### Request
url: 
```
POST http://{{host}}/api/users/authenticate?email=user@mail.com&password=my-password
```
headers:
```
  content-type: application/json
```

#### Response

body:
```
{{token-value}}
```

Status Code:
- 200: Registro criado/atualizado com sucesso