/cadastrar
Param: Objeto: consignação 

/listarporcliente
Param: idcliente
//trazer todas as consignações em aberto 



###Consignação ###
####Rotas

```
/consignacao
	/cadastrar
	/listarporcliente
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