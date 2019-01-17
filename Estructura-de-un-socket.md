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
	memset (&resolutionConfig, 0, sizeof (resolutionConfig));
	memset (&serverData, 0, sizeof(serverData));
		
	//Resolución de la dirección IP del host a conectar
	resolutionConfig.ai_family = AF_INET;
	if(0 != getaddrinfo (hostName, NULL, &resolutionConfig, &resolutionData)){
		exit(EXIT_FAILURE);
	}

	//Creación del socket
	if(-1 == (s = socket (AF_INET, SOCK_STREAM, 0))){
		exit(EXIT_FAILURE);
	}
		
	//rellenar la estructura del servidor
	serverData.sin_family = AF_INET;
	servaddr_in.sin_addr = ((struct sockaddr_in *) resolutionData->ai_addr)->sin_addr;
	servaddr_in.sin_port = htons(PORT);

	//una vez rellena la estructura del servidor, podemos liberar la memoria
	//  utilizada para la resolución de su dirección IP
	 freeaddrinfo(resolutionData);

	//Establecimiento de la conexión con el servidor
	if(-1 == connect(s, (const struct sockaddr *)&serverData, sizeof(serverData))){
		exit(EXIT_FAILURE);
	}
	
	//A partir de aqui vendria la implementacion del protocolo deseado
```


# Socket TCP servidor

# Socket UDP cliente 

# Socket UDP servidor