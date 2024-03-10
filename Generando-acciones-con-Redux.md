Para crear acciones que cambien el estado global y poder ver esos cambios en tiempo real se necesita realizar algo de código en la carpeta [`features`](https://github.com/Mettfan/don-mai/tree/main/client/src/features)

Aquí se encuentran los _reducers_ de cada acción. Se debe cambiar el nombre de la función exportada de acuerdo al conjunto de variables que va a modificar 
> Ejemplo de [userSlice](https://github.com/Mettfan/don-mai/blob/main/client/src/features/users/userSlice.js):

![image](https://github.com/Mettfan/don-mai/assets/65836423/38161e8b-18b2-4175-be1e-cdea16ddba63)

Su objetivo es guardar la respuesta de una API dentro del estado global que nos ofrece redux. 

![image](https://github.com/Mettfan/don-mai/assets/65836423/b4b0deef-ca46-4ccf-b0bc-b01b351f95b5)


> Si el reducer no necesita realizar ninguna petición a la API, se colocará en `reducers`:

![image](https://github.com/Mettfan/don-mai/assets/65836423/fc73905f-627a-4641-b378-b4c694dc58d7)

> En caso contrario se colocarán los tres estados esenciales de la petición para manejar la solicitud a la API en `extraReducers`
* Pendiente
* Exitosa 
* Rechazada

![image](https://github.com/Mettfan/don-mai/assets/65836423/2b6bc7da-fb54-4e03-bba8-723300d0a5e1)

Estos reducers nos permitirán configurar el estado global de acuerdo a la respuesta del servidor.

Dicha respuesta es extraída de las acciones. 

Aquí se decide si se pasan los datos por parámetros o por `body` de acuerdo al tipo de solicitud generada por `axios`.

![image](https://github.com/Mettfan/don-mai/assets/65836423/a7e0b92f-6495-4e92-b11c-877b1a07bfaa)

Los valores que se pasan a esta función son los valores que se usarán para la petición a la API y se colocarán en el lugar correcto de dicha función 

Cada una de estas funciones serán exportadas más abajo para ser usada en cualquier componente deseado.

![image](https://github.com/Mettfan/don-mai/assets/65836423/2db5e64b-6730-4c15-9e84-a43e51935fe0)

> [Ver Llamada en un Componente](https://github.com/Mettfan/don-mai/wiki/Llamada-en-un-Componente)