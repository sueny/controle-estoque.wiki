###Acerto Consignação ###
####Rotas

```
/acertoconsignacao
	/cadastrar
```
####Formato dos dados

```
{
    "id": Integer,
    "dataSaida": Date,
    "dataRetorno": Date,
    "client": Client,
    "consignment": Consignment (Consignação),
    "productList": [
        {
            "stock" : Stock,
            "quantity" : Integer,
            "quantityAcerto" : Integer,
            "quantityRetorno" : Integer
        }
    ],
    "obs": String
}
```

####Exemplo

```
{
    "id": 1,
    "dataSaida": "2016-06-14",
    "client": {
        "id": 1
        //demais informações de client
    },
    "consignment": {
        "id": 1
        //demais informações da consignação
    },
    "productList": [
        {
            "quantity": 5,
            "quantityAcerto": 4,
            "quantityRetorno": 1,
            "stock": {
                "id": 1
                //demais informações de estoque e produto em estoque
            }
        }
    ]
}
```

> Nota: Ao cadastar um acerto de consignação, a quantidade de retorno é automaticamente incrementada de volta no estoque;