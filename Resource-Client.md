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
    "id": Integer, //not null
    "name": String, //Not null, size (max = 50) 
    "type": char,
    "phoneNumber": String,
    "cellNumber": String,
    "cpf": String, //size (max = 11)
    "cnpj": String, //size (max = 14)
    "rg": String, // size (max = 50)
    "ie": String, // size (max = 20)
    "address": String, // size (max = 50)
    "number": String, // size (max = 50)
    "neighborhood": String, // size (max = 50)
    "city": String, // size (max = 50)
    "state": String, 
    "cep": String, // size (max = 8)
    "email": String, 
    "obs": String // size (max = 255)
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
