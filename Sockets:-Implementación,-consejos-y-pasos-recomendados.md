### Introducción
En este apartado trataremos algunos puntos, los cuales son recomendaciones (basados en mi propia experiencia) de cómo implementar tu primer socket

### Construcción y lectura de tramas a nivel de aplicación 
Para poder comunicarnos, tenemos que saber construir y leer las tramas de aplicación, las cuales vienen descritas en el RFC del protocolo que queremos implementar.

Para construirlas, como estamos en C, lo más fácil es usar un array de char, ya que este tipo de dato ocupa un byte, y los campos de las tramas de aplicación suelen venir definidos en función de N bytes por campo. 



### Procesar peticiones de forma concurrente en UDP

### Ejecutar en un mismo proceso un servidor de TCP y uno de UDP

### Reintentos y timeouts en sockets UDP

### Consejos
Una situación bastante común la primera vez que nos enfrentamos a la programación de un socket, es que no sabemos por dónde empezar. No obstante, cuando yo me encontré en dicha situación, seguí los siguientes pasos, lo que me facilitó mucho el proceso: 
* Implementar las funciones necesarias para fabricar y desensamblar las tramas de aplicación.\
Estaría bien que toda la funcionalidad relacionada con la gestión de las tramas esté en un mismo fichero, pues en el caso de querer localizar errores, se aprecian mejor.\
En el caso de que las tramas de aplicación del protocolo a implementar, tengan varios campos, separados por el carácter '\0', al principio, para facilitar la depuración, se puede sustituir por otro caracter conocido como por ejemplo '|', ya que podremos imprimirlas por pantalla como cadenas de caracteres y ver su contenido.
* Implementar la parte de TCP (en el caso de haberla), ya que al ser un servicio orientado a conexión, los timeouts, reintentos, ... son gestionados internamente por dicho protocolo, por tanto simplifica bastante el trabajo del programador. 
* Implementar la parte de UDP (en el caso de haberla), ya que una vez que TCP está programado y funcionando, conocemos mejor el funcionamiento del protocolo a implementar, y podemos realizar tareas más complicadas.
En este caso, lo mas facil seria implementar el protocolo en UDP fijándonos en el implementado en TCP, tras lo cual podríamos añadir la gestión de timeouts y reintentos, lo cual no es muy complejo, pero puede suponer un quebradero de cabeza hacerlo todo junto.

Por último, quería acabar con un tres consejos que a mi me fueron muy útiles a cuando me enfrente a programar mi primer socket:
* El primero es que al principio, ejecutemos el cliente y el servidor en el mismo ordenador, y hagamos las pruebas con la direccion de loopback (127.0.0.1), ya que como estamos comunicándonos dentro de nuestro propio ordenador, no puede haber fallos de transmisión, y por tanto todos los fallos que ocurran serán causados por nosotros.
* El segundo es que hagamos un script para ejecutar, que realice los siguientes pasos: En el caso de existir procesos vivos de otras ejecuciones, matarlos. Tras ello compilar y ejecutar nuestro cliente y nuestro servidor.
* El tercero y último, es que si has programado tu el cliente y el servidor, busca en internet una implementación de dicho protocolo, que cumpla la RFC que tu estas implementando, y prueba tu cliente con su servidor y viceversa, porque puedes haber cometido fallos en la construcción de las tramas, el protocolo de envío de tramas, ... y este tipo de errores solo se pueden comprobar con el código de otros.