# GUIA DE USO Y CREACIÓN DM
El proyecto se compone únicamente de dos módulos que encierra la lógica de ambas partes del servicio:

[`/api`](https://github.com/Mettfan/don-mai/wiki/BACKEND-GENERAL#bienvenido-a-la-wiki-dm-backend)
Aquí se encapsulan todas las directrices que mantienen la base de datos nutrida CORRECTAMENTE


[`/client`](https://github.com/Mettfan/don-mai/wiki/FRONTEND-GENERAL)
Acá se crean los servicios visuales para que el cliente pueda analizar y modificar los datos A SU GUSTO


## Guía de Instalación

Clonar el repositorio o hacer Fork. 

### API
1. Moverse en la terminal dentro de la carpeta

`cd .\api\`

2. Instalar las dependencias de la API.

`npm i`

3. Configurar variables de entorno.
>/api/.env
>
>DB_USER = postgres
>
>DB_PASSWORD = dbpassword
>
>DB_HOST = localhost
>
>PORT = 3001

4. Iniciar el servidor de la API.

`npm start`

### Aplicación Cliente
1. Instalar [Node.js](https://nodejs.org/es) y npm.
2. Moverse en la terminal dentro de la carpeta

`cd .\client\`

3. Instalar las dependencias de la aplicación cliente.

`npm i`

4. Configurar la URL de la API en el cliente.
>\client\src\features
>
>Reemplaza todas las coincidencias de _http://localhost:3001_ con la URL deseada en el puerto deseado donde corre la API

5. Iniciar la aplicación cliente.

`npm start`

## Guía de Uso

### API
- [Descripción de las rutas (endpoints) disponibles](https://github.com/Mettfan/don-mai/wiki/BACKEND-GENERAL#el-proyecto-se-divide-en-distintas-rutas).
- Ejemplos de solicitudes y respuestas.

### Aplicación Cliente
- [Descripción de las características de la aplicación cliente](https://github.com/Mettfan/don-mai/wiki/FRONTEND-GENERAL#el-proyecto-se-divide-en-distintas-p%C3%A1ginas).
- Vistas

## Preguntas Frecuentes (FAQ)

1. ¿Cómo solucionar problemas al iniciar la API o la aplicación cliente?
2. ¿Cómo agregar nuevas rutas a la aplicación cliente?
3. Cómo agregar nuevas rutas a la API?

## Contribución y Colaboración

- Cómo contribuir con mejoras en la API y la aplicación cliente:
> - Contacta al creador de la App para ser agregado como Colaborador dentro de la plataforma
- Pautas para presentar problemas y solicitudes de extracción:
> - Cualquiera puede crear un [Issue](https://github.com/Mettfan/don-mai/issues) para poder conocer propuestas
> - Ser Colaborador de la App para poder realizar PR


## Contacto
- [LinkedIn](linkedin.com/in/cesar-yannick-fullstack-developer/) del Creador

