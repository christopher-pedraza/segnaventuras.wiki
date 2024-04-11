**NOTA:** En las próximas instrucciones, los elementos entre ```[]``` son donde introduces los datos que quieras, pero es necesario quitar los ```[]``` y solo dejar el dato.

1. En la carpeta de backend/ crea un archivo ```.env``` y coloca las siguientes líneas (utiliza el usuario que acabas de crear):
```
PORT = 3000
DATABASE_URL=postgresql://[USUARIO]:[CONTRASEÑA]@localhost:[PUERTO_BD]/[NOMBRE_BASE_DATOS]?schema=[NOMBRE_SCHEMA]
TOKEN_SECRET=[secret]
```

2. Abre una terminal/ventana de comandos en la carpeta backend/ y corre el siguiente comando para instalar todas las dependencias necesarias para el API
   - Necesitas tener instalado Node.js para poder correr esto. Si nunca lo has instalado visita: [https://nodejs.org/es/download](https://nodejs.org/es/download) 
```
npm i
```

3. En la misma terminal, corre el siguiente comando para generar las tablas de la base de datos
   - Es necesario haber primero configurado la base de datos, si no lo ha hecho, las instrucciones se encuentran en [Configuración Base de Datos](https://github.com/christopher-pedraza/segnaventuras/wiki/Configuraci%C3%B3n-Base-de-Datos):
```
npx prisma migrate reset
```

4. Corre el API desde la carpeta backend/ corriendo el comando:
```
npm run start
```



***

NOTA POSTERIOR:

Configurando nuevamente la API y BD, antes de correr el paso 3 tuve que instalar prisma:
```
npm i prisma
npm i @prisma/client
```