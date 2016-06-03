###Como executar o backend no seu computador

O backend está sendo executado em um servidor remoto.
Mas caso queira executar em seu computador, siga as instruções abaixo:

####Pré requisitos
* Maven
* Java
* Servidor de aplicação de sua preferência (ex: glassfish)
* Gerenciador de banco de dados (MySql)

####Passos 
* Criar banco de dados (ex: estoque)
* Configurar JDBC Resource (colocar esse nome: jdbc/estoqueDS) e pool do servidor de aplicação. Se estiver usando o glassfish acesse o tutorial.
[Criar Datasource mysql no glassfish](https://luizgustavoss.wordpress.com/2010/03/17/criando-um-datasource-mysql-no-glassfish/ "Title")


* Build do projeto. Opção 1: Fazer o download do ear neste github no diretório controle-estoque-ear\target\controle-estoque-ear-[version].ear

* Build do projeto. Opção 2: Construir o projeto -  Executar o comando: 
  ```mvn install -DskipTests```

  * Após executar o comando o arquivo para deploy estará no diretório controle-estoque-ear\target\controle-estoque-ear-[version].ear*

* Implantar a aplicação (ear). Se estiver usando o glassfish acesse o tutorial: [Deploying an Application Using the Administration Console](https://docs.oracle.com/cd/E19798-01/821-1757/ghgjn/index.html "Title")
