Para realizar la lógica de una ruta, se debe crear un Controller. Dicha herramienta será la función que se ejecutará cada vez que se realice una llamada a la URL deseada. 
 * Ejemplo:
 Se hace una llamada GET a la URL: ´http://localhost:3001/Tickets´ usando Insomnia o Postman 

Esta llamada ejecuta nuestro Controller.

> Ver [getTicket Controller](https://github.com/Mettfan/don-mai/blob/main/api/src/Controllers/TicketControllers/getTicket.js)

  Y devuelve como respuesta uno o varios datos

![image](https://github.com/Mettfan/don-mai/assets/65836423/c2ec9cba-ac8e-480a-9965-dc262cb5e315)




Para lograr implementarlo, el Controller debe ir en la carpeta asignada a su función dentro de [Controllers](https://github.com/Mettfan/don-mai/tree/main/api/src/Controllers). 

En este caso, [getTicket](https://github.com/Mettfan/don-mai/blob/main/api/src/Controllers/TicketControllers/getTicket.js) irá a la carpeta [TicketControllers](https://github.com/Mettfan/don-mai/tree/main/api/src/Controllers/TicketControllers).

De esta manera, podemos exportar esta lógica a la carpeta [routes](https://github.com/Mettfan/don-mai/tree/main/api/src/routes), dentro del archivo correspondiente a la tabla que afecta. 

En este caso, se exporta a [ticket.js](https://github.com/Mettfan/don-mai/blob/main/api/src/routes/ticket.js)


Si se desea crear una Tabla y por consiguiente, crear rutas nuevas: 
* [Ver Creando Tabla](https://github.com/Mettfan/don-mai/wiki/Creando-Tabla) 
* [Ver Configuración de Rutas](https://github.com/Mettfan/don-mai/wiki/Creando-Tabla#configuraci%C3%B3n-de-rutas)
