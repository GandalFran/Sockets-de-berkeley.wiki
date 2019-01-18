En los sockets, la estructura difiere según el rol que juegue nuestro programa (cliente o servidor) y el protocolo de transporte (TCP o UDP) sobre el que nos apoyemos.
Hay dos imágenes muy descriptivas, que nos indican las llamadas que hay que hacer para implementar cada uno:

**Comunicación TCP**:
<p align="center">
  <img src="https://www.bogotobogo.com/cplusplus/images/socket/TCP_IP_socket_diagram.png">
</p>

**Comunicación UDP**:
<p align="center">
  <img src="https://www.bogotobogo.com/cplusplus/images/socket/UDP_socket_diagram.png">
</p>


No obstante, dichas imágenes son poco descriptivas, pues no nos indican qué parámetros usar para invocar cada una de estas funciones. Es debido a eso, que abajo se presentan la estructura que debe seguir tu codigo para poder inicializar un socket y comenzar a trabajar con él tanto en un cliente como en un servidor en TCP y UDP:
# Socket TCP cliente
```C
//Los valores de port y hostName, serían los del servidor con el que queremos conectar
int s;
int puerto = 80;
char hostName[] = "ejemplo.es";
struct addrinfo resolutionConfig, *resolutionData= NULL;
struct sockaddr_in serverData;	

//Limpiar las estructuras que vamos a usar durante el programa
// NOTA: esto lo hacemos para evitar problemas por los campos que no rellenamos y dejamos por defecto
memset (&resolutionConfig, 0, sizeof (resolutionConfig));
memset (&serverData, 0, sizeof(serverData));
		
//Resolución de la dirección IP del host a conectar
// NOTA: para realizar la conexion necesitamos la IP, no el nombre de dominio, por eso necesitamos 
//  realizar una resolucion, para obtener dicha direccion a partir del nombre del servidor.
resolutionConfig.ai_family = AF_INET;
if(0 != getaddrinfo (hostName, NULL, &resolutionConfig, &resolutionData)){
	exit(EXIT_FAILURE);
}

//Creación del socket
//  Con esta operación no estamos conectando, sino diciéndole al sistema operativo que nos asigne un socket
//   en este caso de TCP (SOCK_STREAM), y para trabajar con IPV4 (AF_INET), el cual usaremos para realizar 
//   conexiones más tarde
if(-1 == (s = socket (AF_INET, SOCK_STREAM, 0))){
	exit(EXIT_FAILURE);
}
		
//Rellenar la estructura del servidor
//  NOTA: en familia establecemos que trabajaremos con IPv4 (AF_INET), en la dirección la IP del servidor 
//    con el que queremos conectar (está en la estructura con la que hicimos la resolución)
serverData.sin_family = AF_INET;
servaddr_in.sin_addr = ((struct sockaddr_in *) resolutionData->ai_addr)->sin_addr;
servaddr_in.sin_port = htons(port);

//Una vez rellena la estructura del servidor, podemos liberar la memoria
//  utilizada para la resolución de su dirección IP
freeaddrinfo(resolutionData);
resolutionData = NULL;

//Establecimiento de la conexión con el servidor
//  NOTA: aquí estamos estableciendo la conexion en si de TCP 
//     (Cliente: SYN -> Servidor: SYN,ACK -> Cliente: ACK), tras lo cual, se podrá comenzar
//     a intercambiar mensajes.
if(-1 == connect(s, (const struct sockaddr *)&serverData, sizeof(serverData))){
	exit(EXIT_FAILURE);
}
	
//A partir de aqui vendria la implementación del protocolo deseado
```

# Socket UDP cliente 
Este es muy parecido a la creación del socket de cliente en TCP, por lo que omitiré muchos de los comentarios de porque se hacen algunas cosas, ya que estos están presentes en el código de crear un socket de TCP:
```C
int s;
int puerto = 80;
char hostName[] = "ejemplo.es";
struct addrinfo resolutionConfig, *resolutionData= NULL;
struct sockaddr_in serverData, clientData;	

//Limpiar las estructuras que vamos a usar durante el programa
memset (&resolutionConfig, 0, sizeof (resolutionConfig));
memset (&serverData, 0, sizeof(serverData));
memset (&clientData, 0, sizeof(clientData));
		
//Resolución de la dirección IP del host a conectar
resolutionConfig.ai_family = AF_INET;
if(0 != getaddrinfo (hostName, NULL, &resolutionConfig, &resolutionData)){
	exit(EXIT_FAILURE);
}

//Creación del socket
if(-1 == (s = socket (AF_INET, SOCK_DGRAM, 0))){
	exit(EXIT_FAILURE);
}
		
//Rellenar la estructura del servidor para poder mandar mensajes despues
serverData.sin_family = AF_INET;
servaddr_in.sin_addr = ((struct sockaddr_in *) resolutionData->ai_addr)->sin_addr;
servaddr_in.sin_port = htons(port);

//Una vez rellena la estructura del servidor, podemos liberar la memoria
freeaddrinfo(resolutionData);
resolutionData = NULL;

//Rellenar la estructura del cliente para poder hacer bind
// NOTA: en dirección ponemos la constante INADDR_ANY, para que al ejecutarlo en cualquier dispositivo,
//    este campo se rellene con la IP en binario del propio dispositivo.
// NOTA2: en el puerto ponemos 0, para que el sistema operativo nos asigne un puerto libre, para realizar
//    las comunicaciones (puerto efímero).
clientData.sin_family = AF_INET;
clientData.sin_addr = INADDR_ANY;
clientData.sin_port = 0;

//Bindear el socket a nuestra dirección
// NOTA: esto es para unir el socket a los datos de nuestra IP, y el puerto efimero que 
//   nos ha asignado el sistema operativo.
if (bind(s, (const struct sockaddr *) &clientData, sizeof(clientData)) == -1) {
	exit(EXIT_FAILURE);
}

//A partir de aquí vendría la implementación del protocolo deseado
```
# Socket TCP servidor
``` C

int sListen, s;
int port = 80;
int sockaddrSize;
struct sockaddr_in serverData, clientData;

/* clear out address structures */
memset (&clientData, 0, sizeof(clientData));
memset (&serverData, 0, sizeof(serverData));

if(-1 == (sListen= socket (AF_INET, SOCK_STREAM, 0))){
	exit(EXIT_FAILURE);
}

serverData.sin_family = AF_INET;
	/* The server should listen on the wildcard address,
	* rather than its own internet address.  This is
	* generally good practice for servers, because on
	* systems which are connected to more than one
	* network at once will be able to have one server
	* listening on all networks at once.  Even when the
	* host is connected to only one network, this is good
	* practice, because it makes the server program more
	* portable. */
serverData.sin_addr.s_addr = INADDR_ANY;
serverData.sin_port = htons(port);

/* Bind the listen address to the socket. */
if (-1 == bind(sListen, (const struct sockaddr *) &serverData, sizeof(serverData))) {
	exit(EXIT_FAILURE);
}
	/* Initiate the listen on the socket so remote users
	* can connect.  The listen backlog is set to 5, which
	* is the largest currently supported. */
if (-1 == listen(sListen, 5)) {
	exit(EXIT_FAILURE);
}

if(-1 == (s= accept(sListen, (struct sockaddr *) &clientData, &sockaddrSize))){
	exit(EXIT_FAILURE);
}
```
# Socket UDP servidor
```

```