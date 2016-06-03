####Cadastro de Material####
####Rotas

```
/material
	/cadastrar
	/remover
	/listar
```
####Formato dos dados

```
{
    "id": Integer,
    "skuCode": String,
    "name": String,
    "description": String,
    "measuringUnit": MeasuringUnit(EnumType.STRING)
}
```

####Exemplo

```
{
    "id": 1,
    "skuCode": "abc001",
    "name": "botão",
    "description": "botão plástico transparente",
    "measuringUnit": "PIECES"
}
```