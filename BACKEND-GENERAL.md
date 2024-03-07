# BIENVENIDO A LA WIKI DM BACKEND!
Aquí encontrarás la información necesaria para hacer peticiones a la API, agregar rutas, y/o modificar cualquier parte de las rutas ya existentes de ser necesario.

El objetivo de este conjunto de rutas es realizar distintas descripciones de la información contenida en las Tablas, regresando la información necesaria para la representación y muestreo de datos de acuerdo a la información necesitada por el Usuario
## El proyecto se divide en distintas rutas: 
***
### `/users`

#### get
>`/users`

Al realizar una solicitud Get a la ruta `/users`, sin parámetros, se devolverán todos los usuarios registrados en la DB. Si se quisiera obtener un usuario en específico, se necesitará pasar 3 parámetros: 
* `filter`
* `value`
* `password`
> Ejemplo: GET `http://localhost:3001/users/?filter=email&value=panfilo@donmay.com&password=alcachofa123`

Esto nos devolverá la información del usuario en caso de existir, o nos devolverá la leyenda correspondiente si no existe el usuario o la contraseña es incorrecta


#### post
>`/users`
Al realizar una solicitud Post a la ruta `/users` se debe pasar por body la información necesaria del usuario que se va a registrar. De manera obligatoria se tiene que pasar los siguientes datos:
* name
* email
* password
* privileges

Esta información debe ser encapsulada en un objeto `{user}` al pasarse por body
> Ejemplo: POST `http://localhost:3001/users/`

> BODY: `{"user": {
"name": "panfilo",
"email": "panfiliti@okayama.com",
"password": "123",
"privileges": "user"
}}`

[Aquí](https://github.com/Mettfan/don-mai/blob/main/api/src/models/User.js) puedes consultar qué otros atributos de usuario pueden especificarse
#### put
>`/users`

Las solicitudes Put para modificar los datos de un usuario se realizan de la siguiente manera:
> Se debe pasar por Body los tres atributos:
* findBy _(El atributo que se va a modificar)_
* infoUpdated _(La información que reemplazará el dato anterior)_
* id _(El id del usuario que será modificado)_

> Ejemplo: PUT `http://localhost:3001/users/` 

> BODY:  `{
"findBy": "name",
"infoUpdated": "Melina",
"id": 2
}`

***

### `/product`

#### get
>`/products`
>
>`/product/invest`
>
>`/product/get/user`
>
#### post
>`/delete/product/stock`
>
> `/product/sell`
>
>`/products/upload`
>
>`/products/delete`
>
>`/product/add/user`
>
#### put
>`/add/product/stock`
>
> `/products/update`
>
>`/products/upload`
>
>`/products/delete`
>
>`/product/add/user`

***
### `/ticket`

#### get
>`/Tickets`
>
>`/Tickets/search`
>
#### post
>`/Tickets`
>
>`/Ticket/delete`
>
> `/Tickets/Total`
>

***
### `/sucursal`

#### get
>`/sucursales`
>
>`/sucursales/get/user`
>
>`/sucursales/get/product`
>
#### post
>`/sucursales`
>
> `/sucursales/add/user`
>
>`/sucursales/add/product`
>
#### put
>`/sucursales`

***
### `/analytic: `


#### get
`/analytic/mostSold `

`/analytic/mostBought`

`/analytic/income`

`/analytic/outcome`




