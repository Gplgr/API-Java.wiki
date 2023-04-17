## O projeto
Este projeto teve como objetivo criar uma API responsável por executar um CRUD. Como requisitos obrigatórios, esta API teve que:

* Implementar as quatro operações de CRUD (GET,POST,DELETE e PUT);

* Persistir em um banco de dados qualquer;

* Ser feito em Java;

* Qualquer transferência de dados deveria ter sido feita em JSON.

Para isso, a implementação do CRUD teve o auxílio da biblioteca Spring Boot, dado a limitações do Apache Tomcat que dificultam a implementação em Jakarta EE puro. O MySql foi o sistema de gerenciamento de banco de dados escolhido por ter uma documentação ampla disponível e ser de fácil uso.

O sistema implementado possui apenas uma classe, chamada _Produto_, que possui como parâmetros _produto, valor e quantidade_, que são persistidos no banco.

## Operações

Em cada operação de CRUD, existem as seguintes instruções:

* GET de todos os produtos possíveis

GET /listar

* GET de um único produto através de seu id*

GET /produto/{id}

* POST de um novo produto (pede um novo Produto)**

POST /criar

* PUT para alterar um produto (pede os dados atualizados de um Produto)

PUT /produto/{id}

* DELETE para remover um produto

DELETE /produto/{id}

*Ao colocar o id no path da operação, facilita-se a leitura do programa para não ser necessária a criação de uma outra classe que interprete a entrada.

**O objeto de entrada é o mesmo da classe da entidade Produto, que contém os atributos **produto**(String), **valor**(Double) e **quantidade**(Integer).

![image](https://user-images.githubusercontent.com/81593335/232352781-ff837771-9e28-4654-aeed-372fbb5a384f.png)

Exemplo de caminho: `localhost:8080/listar`

Exemplo de json para entrada no Postman:

![image](https://user-images.githubusercontent.com/81593335/232365563-03b6f785-8721-44d9-a67b-1fdc99b07aaf.png)
