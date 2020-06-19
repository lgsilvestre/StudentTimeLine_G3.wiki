# Pasos instalación de manera local

**1.** Dentro de la carpeta de la aplicación abrir linea de comandos y escribir "Composer install"

**2.** Se debe generar un archivo .env el cual se puede generar realizando una copia del archivo .env.example, luego de tener el archivo creado, se debe completar con las variables del entorno que correrá la aplicación, las cuales son las variables de la Base de datos. 

**3.** Guiándose por el nombre de la base de datos que ingreso en el archivo .env debe crear una base de datos vacia con el nombre correspondiente.

**4.** Al tener la base de datos creada, se debe ingresar el comando "Composer dump-autload" para poder cargar los archivos de las migraciones, ademas en la linea de comandos dentro de la carpeta del proyecto se debe escribir el comando "php artisan migrate:fresh --seed" , el cual realizara la migración correspondiente de la base de datos junto con los datos semillas de esta.

**5.** Finalmente, con el comando "php artisan serve" en la linea de comandos de la carpeta del proyecto podra correr el proyecto de manera local.
