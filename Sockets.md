# Introduction

Sockets provide a programming interface for network communication over TCP/IP or UDP/IP. This documentation explains the usage of sockets in Webserv, covering key concepts and functions.

## Socket types

Sockets come in two types: TCP (Stream sockets) and UDP (Datagram sockets).

* TCP provides reliable, ordered, and connection-oriented communication.
* UDP offers connectionless and unreliable communication.

## Socket Domains

Sockets operate in different domains. Webserv uses the AF_INET (Internet domain).

* Other domains include AF_UNIX (Local domain) and AF_INET6 (IPv6 domain).

## Socket creation

To create a socket, use the **socket()** function:

```cpp
int socket(int domain, int type, int protocol);
```

* **domain**: Specifies the socket domain (e.g., AF_INET for internet).
* **type**: Specifies the socket type (e.g., SOCK_STREAM for TCP).
* **protocol**: Typically set to 0 to choose the default protocol for the given domain and type. For TCP/IP, this is usually **IPPROTO_TCP**.

### Example

```cpp
int sockfd = socket(AF_INET, SOCK_STREAM, 0);

if (sockfd == -1) {
    // Handle error
    perror("socket");
    exit(1);
}
```

## Socket Addressing

The sockaddr_in structure is used to specify the local and remote addresses.

```cpp
struct sockaddr_in {
	__uint8_t       sin_len;
	sa_family_t     sin_family;
	in_port_t       sin_port;
	struct  in_addr sin_addr;
	char            sin_zero[8];
};
```

In Webserv, we use the following fields:

* **sin_family**: Address family (e.g., AF_INET).
* **sin_port**: Port number.
* **sin_addr**: IP address.

## Binding a socket

To associate a socket with a specific IP address and port number, use the **bind()** function:

```cpp
int bind(int socketfd, const struct sockaddr *address, socklen_t address_len);
```

* **sockfd**: Socket file descriptor returned by socket().
* **addr**: Pointer to a sockaddr structure with the IP address and port number.
* **addrlen**: Size of the sockaddr structure.

*Note*: The **getaddrinfo()** function can be used to retrieve the appropriate address information dynamically.

### Example

```cpp
struct sockaddr_in serverAddress;

serverAddress.sin_family = AF_INET;
serverAddress.sin_port = htons(8080); // Port number
serverAddress.sin_addr.s_addr = INADDR_ANY; // Bind to any available interface

if (bind(sockfd, (struct sockaddr*)&serverAddress, sizeof(serverAddress)) == -1) {
    // Handle error
    perror("bind");
    exit(1);
}
```

## getaddrinfo

The **getaddrinfo()** function in socket programming provides a flexible and convenient way to retrieve address information dynamically. Its prototype is as follows:

```cpp
int getaddrinfo(const char *node, const char *service,
                const struct addrinfo *hints, struct addrinfo **res);
```

The getaddrinfo() function takes the following arguments:

* **node**: A pointer to a null-terminated string that represents either a host name, an IP address, or NULL. When **node** is set to NULL, it indicates that the address information is not related to a specific host.
* **service**: A pointer to a null-terminated string that represents either a service name or a port number in string format. It can also be set to NULL when the intention is to retrieve address information without specifying a specific service.
* **hints**: A pointer to a **struct addrinfo** that provides hints or constraints for the type of address information desired. This structure should be initialized to zero using **memset()** and then specific fields can be set to control the behavior of **getaddrinfo()**. Common fields include **ai_family** (specifies the desired address family), **ai_socktype** (specifies the socket type), and **ai_protocol** (specifies the protocol). Refer to the appropriate documentation for more information on **struct addrinfo** and its fields.
* **res**: A pointer to a pointer that will receive the linked list of **struct addrinfo** structures containing the resolved address information. This linked list should be freed using **freeaddrinfo()** when it is no longer needed to avoid memory leaks.

The **getaddrinfo()** function returns an integer value indicating success or failure. A return value of zero (0) indicates success, while non-zero values indicate an error has occurred. In case of an error, the error code can be obtained using the **gai_strerror()** function, which converts the error code to a human-readable string for error handling and reporting.

By utilizing the **getaddrinfo()** function with appropriate arguments and hints, developers can dynamically retrieve the required address information based on host names, service names, or other constraints, providing greater flexibility and adaptability in socket-based applications.

## Listening and Accepting Connections

To set a socket to the listening state and accept incoming client connections:

```cpp
int listen(int socketfd, int backlog);
```

* **socketfd**: Socket file descriptor returned by socket().
* **backlog**: Maximum number of pending connections that can be queued up (Pending connections).

### Example

```cpp
if (listen(sockfd, 10) == -1) {
    // Handle error
    perror("listen");
    exit(1);
}
```

To accept connections:

```cpp
int accept(int socketfd, struct sockaddr *address, socklen_t *address_len);
```

* **socketfd**: Socket file descriptor that represents the connection to the client.
* **address**: Pointer to a sockaddr structure that will be filled with the client's IP address and port number (It can be set to NULL if the client address is not needed).
* **address_len**: Pointer to a socklen_t structure that specifies the size of the sockaddr structure (It can be set to NULL if the client address size is not needed).

### Example

```cpp
struct sockaddr_in clientAddress;
socklen_t clientAddressLength = sizeof(clientAddress);

int clientSocket = accept(sockfd, (struct sockaddr*)&clientAddress, &clientAddressLength);
if (clientSocket == -1) {
    // Handle error
    perror("accept");
    exit(1);
}
```

## Socket communication

Data can be sent and received over sockets using functions like **send()** and **recv()**.

```cpp
ssize_t send(int socketfd, const void *buffer, size_t len, int flags);
```

* **socketfd**: Socket file descriptor to send to (It is usually the return value of accept()).
* **buffer**: Pointer to the data to be sent.
* **len**: Size of the data to be sent.
* **flags**: Set to 0 for normal operation.

### Example

```cpp
const char* message = "Hello, client!";
ssize_t bytesSent = send(clientSocket, message, strlen(message), 0);

if (bytesSent == -1) {
    // Handle error
    perror("send");
    exit(1);
}
```


```cpp
ssize_t recv(int socketfd, void *buffer, size_t len, int flags);
```

* **socketfd**: Socket file descriptor to receive from (It is usually the return value of accept()).
* **buffer**: Pointer to the buffer that will store the received data.
* **len**: Size of the buffer.
* **flags**: Set to 0 for normal operation.

### Example

```cpp
char buffer[1024];
ssize_t bytesRead = recv(clientSocket, buffer, sizeof(buffer), 0);

if (bytesRead == -1) {
    // Handle error
    perror("recv");
    exit(1);
}
```

// Process received data

## Closing a socket

To close a socket and release system resources, use the **close()** function:

```cpp
int close(int socketfd);
```

* **socketfd**: Socket file descriptor to close.

## Error handling

Common error codes and handling techniques:

* **errno**: Holds the error code
* Check return values of functions for errors
* Refer to the appropriate documentation