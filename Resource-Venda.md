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
            "stock" : Stock,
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
    "type": "V",
    "dataSaida": "2016-06-11"
    "client": {
        "id": 1
        //demais informações de client
    },
    "productList": [
        {
            "quantity": 20,
            "price": 21.99,
            "stock": {
                "id": 1
                //demais informações de estoque e do produto em estoque
            }
        }
    ],
    "obs": "se quiser colocar observação"
}
```


> Nota: Ao cadastrar uma venda é automaticamente decrementada a quantidade de produto em estoque.

