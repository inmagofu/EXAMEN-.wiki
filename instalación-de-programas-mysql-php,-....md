![](http://grabilla.com/0511b-8ededa52-8636-4572-9db4-45c37d4787f2.png)

damos permiso para que pueda ejecutar mysql.
Y salimos quit 


![](http://grabilla.com/0511b-47d5a06b-000e-480f-bc90-7df1700b4551.png)

sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt

Abrimos el archivo 

sudo nano /etc/apache2/mods-enabled/dir.conf
y nos sale esto que quitamos index.php y lo ponemos delante al principio,lo guardamos y salimos

sudo service apache2 restart
si queremos ver si funciona 

sudo nano  var/www//html/info.php

<?php

phpinfo();

?>

![](http://grabilla.com/0511b-a0725719-0e2e-45ee-85fe-6b07b3d05fe1.png)

cuando esta todo bien instalado veremos esto

<H2>INSTALAR WORDPRESS<H2>

Para ello debemos descargarnos una versión de wordpress y subirlo via ftp (filezilla) a una carpeta que crearemos en /home/servidor-9 (en mi caso) con el nombre wordpress. Lo localizaremos en nuestra parte y la arrastraremos hasta la parte del servidor donde hemos creado el directorio wordpress. Se hace esto, por que no podemos copiarla directamente en /var/www/html, así que una vez lo tenemos en nuestra carpeta, debemos copiarlo a su nueva ubicación con la siguiente orden (desde /home/servidor-9) $sudo cp wordpress -r /var/www/html/
Una vez hemos hecho esto, debemos crear en phpmyadmin una base de datos para wordpress y configurar el cotejamiento para españa (utf-8 spanish). Vamos al navegador y ponemos la ipdelservidor/wordpress y es posible que tengamos que modificar el fichero wp-config.php con un texto que podemos copiar a mano o bien copiar el texto (CTRL-C) y con el putty (conexion ssh) lo copiamos. Finalmente, nos pedirá unos datos y podremos acceder a wordpress.

<H2>packet tracer<h2>
