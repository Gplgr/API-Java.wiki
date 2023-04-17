O projeto foi algo desafiador e bastante interessante para quem está aprendendo a construir APIs, indo além de um conteúdo de um curso quando se deve buscar soluções e alternativas para situações que podem ocorrer, desde problemas técnicos ao conhecimento da existência de muitas formas de se implementar a mesma aplicação.



## Dificuldades e pendências

O desafio foi bem mais complexo que o esperado de se implementar, não pela natureza da implementação em si, mas pelas bibliotecas e outros meios já existentes que auxiliam o desenvolvimento como Maven, Docker, etc., que existem para facilitar o desenvolvimento, mas que devem interagir entre si de forma fluida para um bom funcionamento da aplicação.

Inicialmente, o projeto foi implementado sem a existência de banco de dados, salvando em uma lista local e usando uma implementação em Jakarta e Tomcat 10, o que funcionou sem grandes problemas. Ao portar a solução para interagir com um banco, surgiram dificuldades, tanto de versionamento das soluções (Javax ou Jakarta, versões de dependências) assim como técnicas, já que a ideia inicial era utilizar PostreSQL, mas que foi impossibilitada por um erro no serviço do Postgres do Windows. Então o projeto foi adaptado para MySql e foi utilizado o Spring Boot que não era usado anteriormente, e assim o problema de conexão com o banco de dados foi resolvido.

A princípio não seria necessário ter ou instalar MySql, Maven ou Java, já que eu pretendia usar um docker-compose como unificação de solução precisando apenas instalar o Docker. Porém, por mais problemas técnicos na minha máquina (leia-se, Windows 10 Home, que só executa Docker em uma máquina virtual do Virtualbox, e um dispositivo de apenas 4GB de RAM), não pude testar o funcionamento em tempo hábil de enviar o projeto em um conjunto de contêineres.

Também havia a ideia de existirem mais classes que se relacionassem, mais opcões de operações dentro das quatro HTTP, como GETs de grupos com valores até determinado preço, por exemplo, mas por demandar tempo ficariam como potenciais trabalhos futuros.
