**# >  Descripción del proyecto:**

Este proyecto tiene como fin crear un **Cliente y un Servidor TFTP**, en el lenguaje de programación java, y gestor de base: Mysql con el fin de simular la transferencia de, en este caso Imágenes, mediante sockets, usando el modelo cliente-Servidor.

![](https://user-images.githubusercontent.com/37597397/120258421-3dcd4600-c24f-11eb-9244-355c5de16c3d.PNG)

1. Programar un servidor y un cliente TFTP, que se pueden ejecutar.
2. El proceso del servidor se ejecuta de forma continua y cada vez que un cliente establece
una petición de transferencia de archivo se crea un socket que se lanza en un thread
independiente.
3. Tanto el servidor como el cliente TFTP deben tener una interfaz sencilla para la
configuración de parámetros y la carga de archivos (investigar sobre herramientas en
el mercado).
4. El servidor debe administrar n usuarios. La información de los usuarios se guarda en
una base de datos (de su preferencia). Sin embargo, los archivos de cada usuario se
almacenan en una carpeta individual con el nombre del usuario.
5. El cliente puede enviar y descargar imágenes desde el servidor.
6. Los usuarios se crean en el servidor usando una interfaz gráfica (puede ser web) desde
el cliente, y en el cliente es necesario autenticarse para poder hacer uso del sistema.
7. El servidor no cuenta con interfaz gráfica ni consola, solo es un proceso que se ejecuta
e indica que se ha iniciado para que los usuarios se puedan conectar.
8. La carpeta de cada usuario está asociada a este y se puede acceder haciendo uso de la
interfaz del cliente TFTP. 
9. Adicionalmente, el cliente TFTP debe tener la capacidad de enviar al servidor y recibir
archivos del servidor.
10. El servidor y el cliente permiten la transferencia de archivos .png, jpg y bmp de gran
tamaño.
11. Los archivos se dividen en n partes de forma aleatoria y cada parte se transmite de
forma individual tanto desde el cliente como el servidor.
12. Tanto el cliente como el servidor reensamblan el archivo original en el orden
apropiado y permite que se pueda abrirlo para verlo en forma completa.
