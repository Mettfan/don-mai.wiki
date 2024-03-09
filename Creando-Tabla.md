Todos los modelos de tablas se encuentran en la carpeta [models](https://github.com/Mettfan/don-mai/tree/main/api/src/models). Ahi se especifícan los atributos que se les asignará a los objetos, y el formato de ingreso de datos.

## Configuración de Rutas

Para asignar lógica a una tabla, se usan las rutas. 

Esto nos ayuda a acceder y modificar información almacenada. 

Al crear y tener listo un conjunto de funciones que interactuarán con la Base de Datos, se debe crear un nuevo archivo con el nombre de la tabla en minúsculas dentro de la carpeta [routes](https://github.com/Mettfan/don-mai/tree/main/api/src/routes)

Aquí será importado el Controller correspondiente con el tipo de solicitud al que se le quiere asignar

> Ver ejemplo de [products.js](https://github.com/Mettfan/don-mai/blob/main/api/src/routes/product.js)

El archivo que contiene estas rutas será exportado hacia el archivo [app.js](https://github.com/Mettfan/don-mai/blob/main/api/src/app.js) y se colocará con el resto de rutas para facilitar la lectura del código.