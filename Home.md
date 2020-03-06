# Wiki de backend
En esta wiki se explicarán las directrices básicas a seguir por el equipo de backend, así como se aclararán aspectos técnicos importantes referentes al proyecto.

# Base de Datos
Para la base de datos se ha elegido MySQL, en concreto MySQL 8. Con respecto a la interacción con esta base de datos se  trabajará con el Query Builder: Knex ([knex info](http://knexjs.org/)), con este query builder se pueden crear las tablas  haciendo uso del Schema Builder y poblar con datos gracias a Seed.


## Prerequisitos

### MySQL
Como se ha mencionado, será necesario la base de datos MySQL. Necesitaremos descargar [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) y [MySQL Installer](https://dev.mysql.com/downloads/installer/) (la opción que no es web).

Instalamos en primer lugar MySQL Workbench y tras eso ejecutamos MySQL Installer. Pulsamos sobre "Add ...", vamos desplegando MySQL Servers > MySQL Server > MySQL Server 8.0 y seleccionamos la última subversión. Tras esto presionamos sobre la flecha verde que apunta hacia la derecha para moverlo a dicha sección. Continuamos la instalación manteniendo todas las opciones marcadas por defecto. Cuando pregunte por la contraseña, podemos crear cualquiera pero se aconseja que sea rootroot.

Abrimos MySQL Workbench, presionamos sobre la conexión que nos aparece. Seleccionamos la pestaña "Schemas", situadada en la parte inferior izquierda y hacemos click izquierdo sobre esa sección para crear un nuevo schema. El nombre del schema será isppet_v0.

Finalmente damos permisos de usuario para trabajar en este schema ejecutando la siguiente query (el usuario y contraseña variará según el que hayamos creado): 
```mysql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'rootroot'
```

### Proyecto
Para descargar el proyecto, usando [Git Bash](https://gitforwindows.org/) nos posicionamos en la ruta que deseemos y ejecutamos el comando `git clone https://github.com/ISPP-LinkedPet/backend_isppet.git`

Abrimos el proyecto y en la ruta base creamos un archivo llamado ".env" con el siguiente contenido (el usuario y contraseña variará según el que hayamos creado):

```
DB_HOST=localhost
DB_USER=root
DB_PASS=rootroot
DB_SCHEMA=isppet_v0
JWT_SECRET=mF8QNsmZpO
```

Por último instalamos las dependencias del proyecto ejecutando en la consola del proyecto la orden `npm install` (obviamente es necesario tener instalado [Node.js v12](https://nodejs.org/es/)).

## Lanzar proyecto en local

En el archivo package.json se han definido una serie de scripts para una cómoda ejecución en un único comando. 

### Migrations (poblar la base de datos)

Para poblar la base de datos ejecutamos la orden `npm run db`.

### Correr proyecto

Para correr el proyecto en http://localhost:3000/ ejecutamos la orden `npm run dev`.