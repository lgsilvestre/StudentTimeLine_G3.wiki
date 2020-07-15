# Pasos instalación de manera local

### Lo primero que se debe tener en cuenta es que se debe tener instalado Laravel 7.0 en su equipo, para ello siga la documentación oficial de Laravel https://laravel.com/docs/7.x. Luego, lo que debe realizar es clonar el proyecto en el equipo en cuestión y descomprimirlo, posteriormente se deben seguir los siguientes pasos para poder correr el proyecto:

**1.** Dentro de la carpeta de la aplicación abrir linea de comandos y escribir "Composer install"

**2.** Debe tener instalado en su equipo MYSQL(si no lo tiene lo mas sencillo es instalar xampp en su equipo, el cual trae php, apache,mysql,phpmyadmin, etc), y crear una base de datos que se llame "StudentTimeLine" y dejarla vaciá, debe tener este nombre ya que es el que esta incluido en las variables de entorno del proyecto.

**3.** Se debe generar un archivo .env el cual se debe generar realizando una copia del archivo .env.example, luego de tener el archivo creado, se debe completar con las variables del entorno que correrá la aplicación, las cuales son las variables de la Base de datos:

* DB_USERNAME=nombre de usuario para acceder a la base de datos que se creara próximamente en MYSQL.
* DB_PASSWORD=Contraseña del usuario para acceder a la base de datos en MYSQL

Opcionalmente, si desea utilizar el recuperar contraseña por correo electrónico debe ingresar las variables de entorno de un email, lo mas sencillo es hacerlo con un correo gmail, para ello debe tener un gmail que tenga activado la opción de que aplicaciones externas puedan acceder al correo, esta configuración debe realizarla desde su gmail en el apartado de seguridad de su cuenta. Luego de hacerlo debe ingresar las siguientes datos en el .env
reemplazando "correoelectronico@gmail.com" y "contrasena" por sus datos reales de su correo electrónico.
* MAIL_MAILER=smtp
* MAIL_HOST=smtp.googlemail.com
* MAIL_PORT=465
* MAIL_USERNAME=correoelectronico@gmail.com
* MAIL_PASSWORD=contrasena
* MAIL_ENCRYPTION=ssl
* MAIL_FROM_ADDRESS=correoelectronico@gmail.com
* MAIL_FROM_NAME="${APP_NAME}"
                
**4.** Luego de tener las variables de entorno ingresadas debe dirigirse a su linea de comandos dentro del directorio del proyecto e ingresar el comando "php artisan key:generate"

**5.** Posteriormente, se debe ingresar en la linea de comandos dentro de la carpeta del proyecto el comando "Composer dump-autload" para poder cargar los archivos de las migraciones, luego de esto asegúrese de tener corriendo mysql en su dispositivo, y en la linea de comandos dentro de la carpeta del proyecto debe escribir el comando "php artisan migrate:fresh --seed" , el cual realizara la migración correspondiente de la base de datos junto con los datos semillas de esta.

**6.** Finalmente, con el comando "php artisan serve" en la linea de comandos de la carpeta del proyecto podrá correr el proyecto de manera local. Para poder acceder a la cuenta de administrador debe utilizar los siguientes datos:
* usuario: reivaj_31@hotmail.com
* contraseña: 12345678

Estos son datos que se crean por default en la aplicación.
