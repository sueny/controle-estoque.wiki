###Clientes###

####Rotas

```
/customer
	/cadastrar
	/remover
	/listar
```
####Formato dos dados

- id              : Integer 
- name            : String
- type            : Char (F [Pessoa Física] , J [Pessoa Jurídica]) - mudei o tipo da propriedade, pois em versões anteriores estava como "boolean"
- date 			  : Date
- gender		  : char (F [Feminino] , M [Masculino]) - (não retirei do sistema, mas acho que esta propriedade nao esta em uso.)
- phoneNumber     : String
- cellNumber      : String
- rg              : String
- cpfCnpj         : String
- ie              : String
- address         : String
- number          : String
- neighborhood    : String
- city            : String
- state           : String
- zipCode         : String
- email           : String
- obs             : String
