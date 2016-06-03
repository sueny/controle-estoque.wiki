###ProducSubCategory

####Rotas

```
/productsubcategory
	/cadastrar
	/remover
	/listar
```
####Formato dos dados

```
{
    "id": Integer,
    "name": String,
    "description": String,
    "code": String,
    "superCategory": ProductSuperCategory
}
```

####Exemplo

```
{
    "id": 1,
    "name": "calças fitness",
    "description": "calças fitness em geral",
    "code": "001",
    "superCategory": {
        "id": 1,
        "name": "roupa",
        "description": "",
        "code": "001"
    }
}
```