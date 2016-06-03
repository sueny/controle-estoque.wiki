###ProducSuperCategory
####Rotas

```
/productcategory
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
    "listSubCategory": ProductSubCategory[]
}
```

####Exemplo

```
{
    "id": 1,
    "name": "roupa",
    "description": "",
    "code": "001",
    "listSubCategory": [
        {
            "id": 1,
            "name": "calças fitness",
            "description": "calças fitness em geral",
            "code": "001"
        },
        {
            "id": 2,
            "name": "camisetas",
            "description": "camisetas",
            "code": "002"
        },
        {
            "id": 3,
            "name": "regata",
            "description": "regata",
            "code": "003"
        }
    ]
}
```