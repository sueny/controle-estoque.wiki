
###Product

####Rotas
```
/product
	/cadastrar
	/remover
	/listar
	/listarpornomeskucode
```
####Formato dos dados

```
{
    "id": Integer,
    "skuCode": String,
    "name": String,
    "sizeEnum": SizeEnum(EnumType.STRING),
    "variation": String,
    "productModel": ProductModel,
    "listMaterial": [
        {
            "quantity": Double,
            "material": Material
        }
    ]
}
```

####Exemplo
```
{
    "id": 4,
    "skuCode": "aaa2000",
    "name": "luva unissex S",
    "sizeEnum": "SMALL",
    "variation": "",
    "productModel": {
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
    },
    "listMaterial": [
        {
            "quantity": 2,
            "material": {
                "id": 2,
                "skuCode": "mt1001",
                "name": "tecido malha branco",
                "description": null,
                "measuringUnit": "KG"
            }
        },
        {
            "quantity": 1,
            "material": {
                "id": 3,
                "skuCode": "mv002",
                "name": "velcro",
                "description": null,
                "measuringUnit": "METER"
            }
        }
    ]
}
```
