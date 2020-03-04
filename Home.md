# Wiki de backend
En esta wiki se explicarán las directrices básicas a seguir por el equipo de backend, así como se aclararán aspectos técnicos importantes referentes al proyecto.

# Base de Datos
Para la base de datos se ha elegido MySQL, en concreto MySQL 8. Con respecto a la interacción con esta base de datos se  trabajará con el Query Builder: Knex ([knex info](http://knexjs.org/)), con este query builder se pueden crear las tablas  haciendo uso del Schema Builder y popular gracias Seed.



Para poder realizar los procesos mencionados anteriormente es necesario seguir los siguientes pasos:

## migrations

### create
*knex migrate:make migration_name*
### execute
*knex migrate:rollback --all*

*knex migrate:latest*

# seeds
### create
*knex seed:make seed_name*
### exeucte
*knex seed:run*