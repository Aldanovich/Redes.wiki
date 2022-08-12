
# LabRedes
## Marco Teorico
###  
11)	Servidor (en este caso cisco): se trata de un conjunto de computadoras capaces de entender las peticiones de los usuarios o clientes y enviarles información de regreso, enviando esta información ya sea a cualquier dispositivo móvil o cualquier pc o laptop, este se conecta a la red de cables (o nube mediante un cable ethernet) y finalmente la nube se conecta a nuestros hogares mediante un cable coaxial.
2)	Cloud o nube: se trata del conjunto de miles de servidores y cables que generan una superautopista de información, conectándose ya sea mediante fibra o cobre, bajo el mar, bajo las ciudades, etc.
3)	Modem: el modem es el que logra recibir esta información y convierte esta conexión entrante, sea cual sea (incluye línea telefónica, fibra óptica o cable coaxial) en una ethernet, la cual puede ser procesada o entendida directamente por un dispositivo mediante un cable LAN o por un router de esta misma manera.
4)	Router: es el encargado de recibir la conexión ethernet proporcionada por el modem y convertirla en un punto de acceso a la red, tanto por medio de un cable LAN (ya sea fibra o cobre) como de manera remota o inalámbrica generando una zona de cobertura inalámbrica, recibiendo y organizando paquetes de información para que se transporten desde los dispositivos de nuestros hogares al modem (por lo tanto a la nube y después a un servidor) y recibir estos de regreso.
5) Smartphone: Es un teléfono móvil o celular que funciona mediante un sistema operativo móvil (OS) y funciona como un computador pequeño. Además de estas funciones cuentan con reproductores multimedia, cámaras digitales, videocámaras y navegación GPS.
6) Laptop: Es un equipo personal que puede ser transportado fácilmente. Están diseñados para soportar software y archivos igual de robustos que los que utiliza un computador de mesa. Su diseño permite además de ocupar poco espacio mejorar ciertos componentes que vienen por defecto.
7) Computador de mesa: Un computador de mesa es un ordenador fijo diseñado y fabricado para ser instalado en una ubicación estática. Por lo general suelen ser de uso doméstico y sus tareas van relacionadas al entretenimiento y tareas domésticas.

## Metodología
¿Cómo permitir que Jaimito Pérez y sus familiares puedan navegar por la página Web cisco.com, desde su casa, desde sus computadores personales y teléfonos celulares, utilizando una red y comunicación de datos?

1.	Construcción del ambiente
![image](https://user-images.githubusercontent.com/99047935/184281794-1fdba276-3f05-461e-a18c-1293c9559427.png)
En primer lugar, se construyó el siguiente ambiente con los componentes que consideramos requeridos para que Jaimito y sus familiares pudieran navegar en internet. Un server, una nube, un modem y un router.
2.	Configuración del server

2.1.	Configurar el DHCP

![image](https://user-images.githubusercontent.com/99047935/184281834-3e0edb92-c76c-4a8f-8777-ea15dde7fad8.png)

Se configuro y dio unos valores a el Gateway, la Start IP Adress y el DNS.

2.2.	Configurar el DNS

![image](https://user-images.githubusercontent.com/99047935/184281908-0e74621c-1d5d-4a2f-b89a-779f3c3cbf3c.png)

2.3.     IP configuración mediante el desktop

![image](https://user-images.githubusercontent.com/99047935/184282015-caff223c-0859-401d-8326-f9e47177d013.png)

2.4.	Conectar el servidor a la nube mediante un cable de cobre

3.	Configuración de la nube
3.1.	Conectar el modem mediante un cable coaxial
3.2.	En configuración buscar el puerto mediante el cual esta conectado el server y seleccionar la opción cable.

![image](https://user-images.githubusercontent.com/99047935/184282040-3318a2de-5703-4863-b773-a8359d5a4381.png)

3.3.	Seleccionar la opción de cable a la izquierda y conectar el cable coaxial al Ethernet 

![image](https://user-images.githubusercontent.com/99047935/184282059-f00eb7a9-cc87-4cb2-ac64-34441d9d47b6.png)

4.	Configurar Router

4.1.	Conectar el router al modem por medio de un cable de cobre 

4.2.	Definir el DNS de la red 

![image](https://user-images.githubusercontent.com/99047935/184282082-1c41f424-b116-42f7-b022-dca0c77db9c6.png)

4.3.	Definir el nombre de la red

![image](https://user-images.githubusercontent.com/99047935/184282104-87da3ca6-c87c-40cb-b5c2-026aef7b9846.png)

4.4.	Definir el tipo de seguridad y la clave

![image](https://user-images.githubusercontent.com/99047935/184282129-d25b6e0b-fd84-42aa-859f-45dc1bbc13da.png)

5.	Dar acceso a los dispositivos

5.1.	Para los dispositivos alámbricos, conectar con un cable de cobre al Router

5.2.	Para los dispositivos inalámbricos, entrar a la sección de configuración, en el menú wireless0, definir la red e ingresar su contraseña

![image](https://user-images.githubusercontent.com/99047935/184282159-b118cc8b-aa6c-4744-ae05-cf6ccd23be57.png)


## Conclusiones
A manera de conclusión, podemos decir que, con la llegada de nuevas tecnologías, el acceso a internet desde todas partes del mundo se ha vuelto una tarea mucho más fácil y rápida, permitiendo así expandir mas el mundo del internet y sus usos. Una de las principales dificultades que encontramos fue a la hora de armar un bosquejo o el esqueleto del ambiente que íbamos a emplear para que Jaimito Pérez tuviera acceso a la web, ya que debido a lo que mencionábamos con anterioridad, la cantidad de dispositivos modernos ofrecían una gran variedad de formas para construir dicho modelo, finalmente otra de las dificultades presentadas en el desarrollo del laboratorio fue la configuración del server, ya que muchas veces nos presento pantalla de errores debido a una mala configuración en el DNS o en el DHCP.


## Referencias
 . https://blog.orange.es/consejos-y-trucos/tipos-de-cable-ethernet/
 . https://www.cablesyredes.com/articulos-blog/gestion-cables-rack-servidores/
 . https://www.whistleout.com.mx
 . https://www.profesionalreview.com/redes/


