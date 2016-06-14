###Estoque ###
####Rotas

```
/estoque
	/cadastrar
	/listar

	/listarproduto
		parametro: Produto (preencher o name ou skucode)
		retorno: devolver lista de produto em estoque
```
####Formato dos dados

```
{
    "id": Integer,
    "data": Date,
    "product": Product,
    "quantity": Integer,
    "price": Double,
    "obs": String
}
```

####Exemplo

```
{
    "id": 1,
    "data": "2016-04-23",
    "product": {
        "id": 6,
        ... //demais atributos de produto
    },
    "quantity": 100,
    "price": 9.99,
    "obs": null
}
```