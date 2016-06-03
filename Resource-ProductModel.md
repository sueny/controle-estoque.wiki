###ProductModel

####Rotas

```
/productmodel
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
    "productSubCategory": ProductSubCategory,
    "season": Season(EnumType.STRING)
}
```

####Exemplo

```
{
    "id": 1,
    "name": "luva unissex para academia",
    "productSubCategory": {
        "id": 5,
        "name": "luvas",
        "description": "",
        "code": "005"
    },
    "description": null,
    "season": "ANY"
}
```