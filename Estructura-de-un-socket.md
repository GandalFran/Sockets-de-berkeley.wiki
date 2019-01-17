En los sockets, la estructura difiere según el rol que juegue nuestro programa (cliente o servidor) y el protocolo de transporte (TCP o UDP) sobre el que nos apoyemos.
# Socket TCP cliente
La estructura recomendada para el cliente TCP sería la siguiente:

INSERTAR IMAGEN CON ESTRUCTURA

cuya implementación podría ser esta:

```C
//Los valores de port y hostName, serían los del servidor con el que queremos conectar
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
servaddr_in.sin_port = htons(PORT);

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
```

```
# Socket TCP servidor
```

```
# Socket UDP servidor
```

```