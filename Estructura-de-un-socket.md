En los sockets, la estructura difiere según el rol que juegue nuestro programa (cliente o servidor) y el protocolo de transporte (TCP o UDP) sobre el que nos apoyemos.
# Socket TCP cliente
`//aqui creamos el socket`\
	`if(-1 == (s = socket (AF_INET, SOCK_STREAM, 0))){`\
		`exit(EXIT_FAILURE);`\
	`}`\
		`/* clear out address structures */`
		`memset (&myaddr_in, 0, sizeof(struct sockaddr_in));`
		`memset (&servaddr_in, 0, sizeof(struct sockaddr_in));`
		`/* Set up the peer address to which we will connect. */`
		`servaddr_in.sin_family = AF_INET;`
		`/* Get the host information for the hostname that the`
		 `* user passed in. */`
		`memset (&hints, 0, sizeof (hints));`
		`hints.ai_family = AF_INET;`
	 	 `/* esta función es la recomendada para la compatibilidad con IPv6 gethostbyname queda obsoleta*/`
		`if(0 != getaddrinfo (hostName, NULL, &hints, &res)){`
			`fprintf(stderr,"\nNot possible to solve IP");`
			`exit(EXIT_FAILURE);`
		`}`
		`/* Copy address of host */`
		`servaddr_in.sin_addr = ((struct sockaddr_in *) res->ai_addr)->sin_addr;`
	 	`freeaddrinfo(res);`
		`servaddr_in.sin_port = htons(PORT);`
		`if(-1 == connect(s, (const struct sockaddr *)&servaddr_in, sizeof(struct sockaddr_in))){`
			`fprintf(stderr,"\nUnable to connect to remote");`
			`exit(EXIT_FAILURE);`
		`}`
		`//returns the information of our socket`
		`if(-1 == getsockname(s, (struct sockaddr *)&myaddr_in, &addrlen)){`
			`fprintf(stderr,"\nUnable to read socket address");`
			`exit(EXIT_FAILURE);`
		`}`

		`port = ntohs(myaddr_in.sin_port);`

# Socket TCP servidor

# Socket UDP cliente 

# Socket UDP servidor