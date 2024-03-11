Todos los modelos de tablas se encuentran en la carpeta [models](https://github.com/Mettfan/don-mai/tree/main/api/src/models). Ahi se especifícan los atributos que se les asignará a los objetos, y el formato de ingreso de datos.

## Agregando atributos

Se requiere especificar el nombre de la celda que se almacenará y el tipo de dato que se espera guardar

![image](https://github.com/Mettfan/don-mai/assets/65836423/3109a162-d8c5-45b2-bccc-b3bdbc7a264e)

## Agregando y Relacionando Tablas

El modelo que se quiere agregar se debe importar dentro del archivo [`db.js`](https://github.com/Mettfan/don-mai/blob/main/api/src/db.js)

![image](https://github.com/Mettfan/don-mai/assets/65836423/c98f7ff0-5675-49f9-98ea-1bd2b57af8b4)

## Configuración de Rutas

Para asignar lógica a una tabla, se usan las rutas. 

Esto nos ayuda a acceder y modificar información almacenada. 

Al crear y tener listo un conjunto de funciones que interactuarán con la Base de Datos, se debe crear un nuevo archivo con el nombre de la tabla en minúsculas dentro de la carpeta [routes](https://github.com/Mettfan/don-mai/tree/main/api/src/routes)

Aquí será importado el Controller correspondiente con el tipo de solicitud al que se le quiere asignar

> Ver ejemplo de [products.js](https://github.com/Mettfan/don-mai/blob/main/api/src/routes/product.js)

El archivo que contiene estas rutas será exportado hacia el archivo [app.js](https://github.com/Mettfan/don-mai/blob/main/api/src/app.js) y se colocará con el resto de rutas para facilitar la lectura del código.