**NOTA:** En las próximas instrucciones, los elementos entre ```[]``` son donde introduces los datos que quieras, pero es necesario quitar los ```[]``` y solo dejar el dato.

1. Instala PostgreSQL de: [https://www.postgresql.org/download/](https://www.postgresql.org/download/)

2. Crea un usuario para que se conecte a la base de datos:
```
CREATE ROLE [NOMBRE_USUARIO] PASSWORD '[CONTRASEÑA]' NOSUPERUSER CREATEDB INHERIT LOGIN;
```
Este usuario no tendrá permisos de superuser, podrá crear bases de datos, heredará permisos básicos y podrá hacer login.

3. Crea una Base de Datos con el rol recien creado como dueño. Lo puedes hacer desde pgAdmin4 con el QueryTool o con una terminal/linea de comandos:
    - Terminal/linea de comandos:
        ```
        CREATE DATABASE segnaventura OWNER [ROL];
        ```
    - QueryTool en pgAdmin4:
      ![Instrucciones para crear base de datos en pgAdmin4](https://github.com/christopher-pedraza/segnaventuras/assets/62347713/99eaaf08-3bdc-47b9-b7f5-7d1896403c36)



***
NOTA POSTERIOR:
El schema default cuando creas una base de datos es `public`