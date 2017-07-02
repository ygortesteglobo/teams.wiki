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


## Consultando um clube
url: 
```
GET http://{{host}}/api/users/{id}
```
headers:
```
  content-type: application/json
```
#### Response
body:
```
{
  "id": "12345",
  "name": "Clube de Regatas Flamengo",
  "shortName": "Flamengo",
  "image": "http://flamengo.com.br/image.jpg"
}
```

Status Code:
- 200: Retornar o registro ou um objeto nulo
