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
Colocarei o exemplo em breve
```