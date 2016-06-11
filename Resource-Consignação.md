/listarporcliente
Param: idcliente




###Consignação ###
####Rotas

```
/consignacao
	/cadastrar

	/listarporcliente
		parametro: idCliente
		retorno: devolver todas as consignações em aberto pertencente ao cliente informado
```
####Formato dos dados

```
{
    "id": Integer,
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
Colocarei o exemplo em breve
```