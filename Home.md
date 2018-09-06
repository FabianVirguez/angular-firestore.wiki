# Bienvenido a la aplicación angular-firestore wiki!

Es una aplicación desarrollada en AngularJs 5, Bootstrap 4.1 con conexion a firebase base de datos gratuita que nos ofrece google.
La aplicación contiene funcionalidades como:
* Interfaz amigable incluyendo la librería de Bootstrap
* Para el Login solicita un correo electrónico y contraseña, adicional se incluye autenticacion con cuenta de google existente
* Se incluye formulario de registro mediante correo electronico y contraseña datos basicos para el registro
* validación de cuenta de logueo y control de rutas (URL) brindado seguridad
* Funcionalidad CRUD el cual dispone de un formulario donde se solicita de manera sencilla y practica un titulo y descripción de la tarea pendiente por parte del usuario, como tal se listan las tareas almacenadas en Firebase, dando la posibilidad de editar y eliminar la información que no se necesite.

## Herramientas utilizadas
Para esta aplicación se utilizaron las siguientes herramientas:
* Base de datos Firebase de Google : https://console.firebase.google.com
* AngularJS 5
* Node.js : https://nodejs.org/en/
* Gestor de Dependencias nmp : https://www.npmjs.com/
* AngularCli
* Editor de codigo Visual Code para Windows, Sublime Text demas sistemas, o cualquier otro

## Pasos para Instalación Repositorio angular-firestore

Vamos a utilizar Git, para el proceso de clonar el proyecto existente
abrimos una terminal Node.js y nos ubicamos en la carpeta donde vamos a querer el repositorio

Ejemplo de instalacion: https://platzi.com/angular/tutoriales/clonar-repositorio-angular-desde-github/

1. Descargar e instalar Node.js

2. git clone https://github.com/FabianVirguez/angular-firestore.git

Una vez clonado nuestro proyecto nos movemos al interior de la carpeta del mismo, y ejecutamos el comando npm install. Recuerden que si ejecutan este comando dese sistemas unix deberá estar precedido por sudo, para darle permisos, y si lo ejecutan desde windows recuerden inicial la consola con privilegios de administrador.

3. npm install 

nos descargara todas las dependencias necesarias para poder ejecutar nuestro proyecto angular en el servidor local.

4. npm start 

Finalmente usamos el comando npm start para levantar nuestro servidor.

Si todo fue exitoso vamos la url : http://localhost:4200

Aquí se encuentra nuestra aplicación funcional local





