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
    "type": "C",
    "dataSaida": "2016-06-11",
    "dataRetorno": "2016-06-30",
    "client": {
        "id": 1,
        "name": "maria",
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