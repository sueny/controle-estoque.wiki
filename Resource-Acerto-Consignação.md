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
            "product" : Product,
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
    "dataSaida": "2016-06-13",
    "dataRetorno": "2016-06-30",
    "consignment": {
        "id": 1
    },
    "client": {
        "id": 1
    },
    "productList": [
        {
            "quantity": 3,
            "quantityAcerto": 1,
            "quantityRetorno": 1,
            "product": {
                "id": 6
            }
        }
    ],
    "obs": "observação opcional"
}
```