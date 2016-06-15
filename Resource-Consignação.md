###Consignação ###
####Rotas

```
/consignacao
	/cadastrar

	/listarporcliente
		parametro: Cliente (preencher o id)
		retorno: devolver todas as consignações em aberto pertencente ao cliente informado
```
####Formato dos dados

```
{
    "id": Integer,
    "type": char,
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
    "id": 1,
    "type": "C",
    "dataSaida": "2016-06-10",
    "dataRetorno": "2016-06-29",
    "client": {
        "id": 1
        //demais informações de client
    },
    "productList": [
        {
            "quantity": 5,
            "price": 24.99,
            "stock": {
                "id": 1,
                "data": "2016-04-23",
                "quantity": 95,
                "price": 9.99,
                "obs": null,
                "product": {
                    "id": 6
                    //demais informações de product
                }
            }
        }
    ],
    "open": true,
    "obs": "se quiser colocar observação"
}
```