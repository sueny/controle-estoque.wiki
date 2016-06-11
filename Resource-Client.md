###Clientes###

####Rotas

```
/customer
	/cadastrar
	/remover
	/listar
	/listarpornome
        parametro: Cliente (preencher o atributo name)
        retorno: lista de clientes que o name começa com o name solicitado
```
####Formato dos dados

```
 {
    "id": Integer,
    "name": String,
    "type": char,
    "phoneNumber": String,
    "cellNumber": String,
    "cpf": String,
    "cnpj": String,
    "rg": String,
    "ie": String,
    "address": String,
    "number": String,
    "neighborhood": String,
    "city": String,
    "state": String,
    "cep": String,
    "email": String,
    "obs": String
}
```


####Exemplo

```
 {
    "id": 1,
    "name": "maria",
    "type": "F",
    "phoneNumber": "1931910001",
    "cellNumber": "19982811991",
    "cpf": "85953621493",
    "cnpj": null,
    "rg": "",
    "ie": null,
    "address": "rua das laranjeiras",
    "number": "12345",
    "neighborhood": "Vila andrade",
    "city": "Campinas",
    "state": "SP",
    "cep": "13003001",
    "email": "email@teste.com",
    "obs": "cliente da fábrica"
}
```
