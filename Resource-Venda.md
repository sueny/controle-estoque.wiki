###Venda ###
####Rotas

```
/venda
	/cadastrar
```
####Formato dos dados

```
{
    "id": Integer,
    "type": char, //V para venda
    "dataSaida": Date,
    "dataRetorno": Date,
    "client": Client,
    "productList": [
        {
            "product" : Product,
            "quantity" : Integer,
            "price" : Double
        }
    ],
    "obs": String
}
```

####Exemplo

```
{
    "id": 1,
    "type": "V",
    "dataSaida": "2016-06-11",
    "dataRetorno": "2016-06-30",
    "client": {
        "id": 1,
        ...//demais atributos de cliente
    },
    "productList": [
        {
            "quantity": 5,
            "price": 24.99,
            "product": {
                "id": 6,
                "skuCode": "PLS001",
                "name": "legging",
                ...//demais atributos de produto
            }
        }
    ],
    "obs": "se quiser colocar observação"
}
```


Vincular ao estoque ao invés do produto.
Consignação e venda decrementar o estoque.

Acerto da consignação incrementar o estoque com a quantidade de retorno.

