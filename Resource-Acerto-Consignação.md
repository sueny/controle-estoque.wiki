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
em breve
```