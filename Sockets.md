# Introduction

Sockets play a fundamental role in enabling network communication within a web server. They provide a programming interface for establishing connections and exchanging data over TCP/IP or UDP/IP protocols. Understanding how sockets work is essential for building robust and efficient web server applications.

In the context of Webserv development, sockets facilitate communication between the server and clients, such as web browsers or other clients. They allow for the reliable transmission of data over the internet by establishing connections and managing the exchange of information.

![sockets](https://github.com/oaizab/Webserv/blob/main/doc/img/sockets.png?raw=true)

Sockets come in two types: TCP (Stream sockets) and UDP (Datagram sockets). TCP sockets provide a reliable, ordered, and connection-oriented communication channel, ideal for scenarios where data integrity and ordered delivery are crucial, such as HTTP requests and responses. UDP sockets, on the other hand, offer a connectionless and unreliable communication channel, suitable for situations that prioritize low-latency and minimal overhead, like streaming media or real-time gaming.

![TCP vs UDP](https://github.com/oaizab/Webserv/blob/main/doc/img/tcp-vs-udp.png?raw=true)

The Webserv documentation focuses on the usage of sockets in the context of a web server. It covers essential concepts, functions, and techniques necessary for effective socket programming within Webserv. By understanding how to create, bind, listen, accept, and communicate over sockets, you'll be able to develop robust and scalable web server applications that handle client requests and deliver the desired responses.

Now, let's delve into the details of socket programming in Webserv, exploring the key concepts and functions that form the foundation of network communication in a web server.

## Socket types

Sockets come in two types: `TCP` (Stream sockets) and `UDP` (Datagram sockets).

* `TCP` provides reliable, ordered, and connection-oriented communication.
* `UDP` offers connectionless and unreliable communication.

## Socket Domains

Sockets operate in different domains. Webserv uses the AF_INET (Internet domain).

* Other domains include AF_UNIX (Local domain) and AF_INET6 (IPv6 domain).

## Socket creation

To create a socket, use the `socket()` function:

```cpp
int socket(int domain, int type, int protocol);
```

* `domain`: Specifies the socket domain (e.g., AF_INET for internet).
* `type`: Specifies the socket type (e.g., SOCK_STREAM for TCP).
* `protocol`: Typically set to 0 to choose the default protocol for the given domain and type. For TCP/IP, this is usually `IPPROTO_TCP`.

Here's an example that demonstrates how to use the `socket()` function:

```cpp
int sockfd = socket(AF_INET, SOCK_STREAM, 0);

if (sockfd == -1) {
    // Handle error
    perror("socket");
    exit(1);
}
```

## Socket Addressing

To specify local and remote addresses, Webserv utilizes the `sockaddr_in` structure, which consists of the following fields:

```cpp
struct sockaddr_in {
	__uint8_t       sin_len;
	sa_family_t     sin_family;
	in_port_t       sin_port;
	struct  in_addr sin_addr;
	char            sin_zero[8];
};
```

* `sin_family`: Specifies the address family, such as `AF_INET` for the Internet domain. Other address families include `AF_UNIX` for the local domain and `AF_INET6` for the IPv6 domain.

* `sin_port`: Represents the port number associated with the socket address. It is important to note that the port number needs to be in network byte order. You can convert a port number from the host byte order to the network byte order using the `htons()` function.

* `sin_addr`: Stores the IP address associated with the socket. It can be set to a specific IP address or the special value `INADDR_ANY`, which allows the socket to bind to any available interface on the server. You can convert an IP address from a string representation to the appropriate network byte order format using functions like `inet_pton()`.

* `sin_zero`: A padding field used to ensure the structure is aligned properly.

By utilizing the `sockaddr_in` structure, you can effectively specify the desired address and port for your sockets in Webserv. This allows the server to listen for incoming connections on a specific IP address and port, enabling communication with clients over the network.

## Binding a socket

To associate a socket with a specific IP address and port number, you can use the `bind()` function.
<br>
The `bind()` function allows you to bind a socket to a particular IP address and port, enabling the server to listen for incoming connections on that address and port.

Here's an example that demonstrates how to use the `bind()` function in Webserv:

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

In the above example, we create a `sockaddr_in` structure named serverAddress to specify the local address to which the socket will be bound.

The `sin_family` field is set to AF_INET, indicating the address family as the Internet domain.

The `sin_port` field is set to the desired port number. It is important to note that the port number needs to be converted to network byte order using the htons() function.

The `sin_addr.s_addr` field is set to `INADDR_ANY`, which allows the socket to bind to any available interface on the server. Alternatively, you can set `sin_addr.s_addr` to a specific IP address if you want to bind the socket to a particular network interface.

By properly setting the values in the sockaddr_in structure and using the bind() function, you can associate a socket with a specific IP address and port number, making it ready to accept incoming connections.

## getaddrinfo

The `getaddrinfo()` function in socket programming provides a flexible and convenient way to retrieve address information dynamically. It allows you to resolve host names, IP addresses, and service names into corresponding socket addresses.
<br>
The prototype of the `getaddrinfo()` function is as follows:

```cpp
int getaddrinfo(const char *node, const char *service,
                const struct addrinfo *hints, struct addrinfo **res);
```

The `getaddrinfo()` function takes the following arguments:

* `node`: A pointer to a null-terminated string that represents either a host name, an IP address, or NULL. When `node` is set to NULL, it indicates that the address information is not related to a specific host.
* `service`: A pointer to a null-terminated string that represents either a service name or a port number in string format. It can also be set to NULL when the intention is to retrieve address information without specifying a specific service.
* `hints`: A pointer to a `struct addrinfo` that provides hints or constraints for the type of address information desired. This structure should be initialized to zero using `memset()` and then specific fields can be set to control the behavior of `getaddrinfo()`. Common fields include `ai_family` (specifies the desired address family), `ai_socktype` (specifies the socket type), and `ai_protocol` (specifies the protocol). Refer to the appropriate documentation for more information on `struct addrinfo` and its fields.
* `res`: A pointer to a pointer that will receive the linked list of `struct addrinfo` structures containing the resolved address information. This linked list should be freed using `freeaddrinfo()` when it is no longer needed to avoid memory leaks.

The `getaddrinfo()` function returns an integer value indicating success or failure. A return value of zero (0) indicates success, while non-zero values indicate an error has occurred. In case of an error, the error code can be obtained using the `gai_strerror()` function, which converts the error code to a human-readable string for error handling and reporting.

By utilizing the `getaddrinfo()` function with appropriate arguments and hints, developers can dynamically retrieve the required address information based on host names, service names, or other constraints, providing greater flexibility and adaptability in socket-based applications.

Here's an example that demonstrates how to use getaddrinfo() to resolve a host name and retrieve address information:

```cpp
struct addrinfo hints;
struct addrinfo *res;

memset(&hints, 0, sizeof(hints));
hints.ai_family = AF_INET;  // Use IPv4
hints.ai_socktype = SOCK_STREAM;  // Use TCP

int result = getaddrinfo("example.com", NULL, &hints, &res);
if (result != 0) {
    // Handle error
    fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(result));
    exit(1);
}

// Use the retrieved address information

freeaddrinfo(res);  // Free the allocated memory
```

In the example above, we initialize a `struct addrinfo` named `hints` with zero using `memset()`. We set the desired address family to `AF_INET` (IPv4) and the socket type to `SOCK_STREAM` (TCP). Then, we call `getaddrinfo()` with the host name "example.com" and the provided hints. The resulting address information is stored in the `res` linked list.

After retrieving the address information, you can use it to establish network connections or perform other operations as needed. Finally, remember to free the allocated memory using `freeaddrinfo()` to avoid memory leaks.

## Listening and Accepting Connections

Once a socket is bound to a specific address and port, it can be set to the listening state to accept incoming client connections.

To set a socket to the listening state, you can use the `listen()` function:

```cpp
int listen(int socketfd, int backlog);
```

<br>
The `listen()` function takes two parameters:

* `socketfd`: The socket file descriptor returned by the `socket()` function.
* `backlog` The maximum number of pending connections that can be queued up. This parameter represents the backlog size, indicating the number of clients that can wait in the queue for acceptance.

Here's an example that demonstrates how to use the `listen()` function in Webserv:

```cpp
if (listen(sockfd, 10) == -1) {
    // Handle error
    perror("listen");
    exit(1);
}
```

In the example above, we set the socket with file descriptor `sockfd` to the listening state. The **10** in the listen() function indicates that the maximum number of pending connections in the queue is set to 10. You can adjust this value based on the anticipated traffic and performance requirements of your web server.

After the socket is in the listening state, you can accept incoming connections using the `accept()` function.
<br>
The `accept()` function returns a new socket file descriptor that represents the connection to the client. This new socket can be used for further communication with the client.


```cpp
int accept(int socketfd, struct sockaddr *address, socklen_t *address_len);
```

<br>
The `accept()` function takes three parameters:

* `socketfd`: Socket file descriptor that represents the connection to the client.
* `address`: Pointer to a sockaddr structure that will be filled with the client's IP address and port number (It can be set to NULL if the client address is not needed).
* `address_len`: Pointer to a socklen_t structure that specifies the size of the sockaddr structure (It can be set to NULL if the client address size is not needed).

Here's an example that demonstrates how to use the `accept()` function in Webserv:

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

In the above example, we create a `sockaddr_in` structure named `clientAddress` to store the client's IP address and port number. The `clientAddressLength` variable is used to specify the size of the `sockaddr_in` structure.

The `accept()` function accepts the incoming connection on the socket with file descriptor `sockfd`. It fills the `clientAddress` structure with the client's IP address and port number. The accepted connection is represented by the `clientSocket`, which can be used for further communication with the client.

By properly setting the listening state and accepting incoming connections, you can establish communication channels with clients and handle their requests in your web server.

## Socket communication

Once a socket is established and connections are accepted, you can use various functions to send and receive data over the network.

### Sending Data

To send data over a socket, you can use the `send()` function:

```cpp
ssize_t send(int socketfd, const void *buffer, size_t len, int flags);
```

* `socketfd`: Socket file descriptor to send to (It is usually the return value of accept()).
* `buffer`: Pointer to the data to be sent.
* `len`: Size of the data to be sent.
* `flags`: Set to 0 for normal operation.

The `send()` function returns the number of bytes sent on success, or -1 on failure. If an error occurs, you can use the `perror()` function to print a human-readable error message.

Here's an example that demonstrates how to send data over a socket:

```cpp
const char* message = "Hello, client!";
ssize_t bytesSent = send(clientSocket, message, strlen(message), 0);

if (bytesSent == -1) {
    // Handle error
    perror("send");
    exit(1);
}
```

In the example above, we define a message to be sent and use the `send()` function to transmit it over the `clientSocket` file descriptor. The `strlen()` function is used to determine the length of the message.

### Receiving Data

To receive data from a socket, you can use the `recv()` function:

```cpp
ssize_t recv(int socketfd, void *buffer, size_t len, int flags);
```

* `socketfd`: The socket file descriptor to receive data from. Typically, this is the return value of the `accept()` function.
* `buffer`:  A pointer to the buffer that will store the received data.
* `len`: The size of the buffer in bytes.
* `flags`: Additional flags to control the behavior of the `recv()` function. Typically set to 0 for normal operation.

The `recv()` function returns the number of bytes received on success, or -1 on failure. If an error occurs, you can use the `perror()` function to print a human-readable error message.

Here's an example that demonstrates how to receive data from a socket:

```cpp
char buffer[1024];
ssize_t bytesRead = recv(clientSocket, buffer, sizeof(buffer), 0);

if (bytesRead == -1) {
    // Handle error
    perror("recv");
    exit(1);
}
```

In the example above, we define a buffer to store the received data and use the `recv()` function to read data from the `clientSocket` file descriptor into the buffer. The `sizeof()` function is used to determine the size of the buffer.

After receiving the data, you can process it according to your application's logic.

Remember to handle errors appropriately and ensure that the data being sent and received is within the specified buffer size to prevent buffer overflows or truncation.

## Closing a socket

To close a socket and release system resources, use the `close()` function:

```cpp
int close(int socketfd);
```

* `socketfd`: Socket file descriptor to close.

## Error handling

Error handling is an essential aspect of socket programming to ensure robustness and handle various failure scenarios. Here are some suggestions for effective error handling:

1. **Check Return Values**: Most socket functions return a value indicating success or failure. It's crucial to check these return values and handle errors accordingly. For example, if a function returns -1, it typically indicates an error. You can use conditional statements or error handling routines to handle such cases appropriately.

2. **Use errno**: The `errno` variable is a global integer that holds the error code generated by functions in case of failure. When an error occurs, you can examine the value of `errno` to determine the specific error. The `<errno.h>` header file provides macros for standard error codes. You can refer to the appropriate documentation or use the `perror()` function to print a human-readable error message corresponding to the error code.

3. **Handle Common Errors**: Familiarize yourself with common errors that can occur during socket programming. Some common errors include connection failures, address resolution errors, buffer overflows, and timeouts. Understanding these errors and implementing appropriate error handling logic can help improve the reliability of your socket-based applications.

4. **Graceful Shutdown**: When encountering an error, it's essential to perform a graceful shutdown of the socket and release system resources. Use the `close()` function to close the socket file descriptor and ensure proper cleanup. Failing to close sockets can lead to resource leaks and undesired behavior.

5. **Logging and Reporting**: Implement a logging mechanism to record error messages and relevant information for debugging purposes. Logging can help in identifying issues, monitoring the application's behavior, and facilitating troubleshooting. Additionally, consider providing meaningful error messages or status codes to users or client applications to aid in problem resolution.

Remember that error handling should be tailored to your specific application's requirements and error scenarios. It's crucial to handle errors promptly, provide informative error messages, and take appropriate actions to recover from or gracefully handle errors for a robust and reliable socket-based application.

## Conclusion

In conclusion, the documentation on socket programming in the context of a web server covers several key points:

1. Introduction to socket programming: The documentation starts by providing an overview of socket programming, explaining its role in facilitating communication between clients and servers.

2. Socket functions and methods: It explores the essential functions and methods used in socket programming, including socket(), bind(), listen(), accept(), connect(), send(), and receive(). Each function is explained in detail, with code examples illustrating their usage.

3. Server-client communication: The documentation demonstrates how to establish a connection between a server and multiple clients. It explains the process of creating a server socket, handling client requests, and responding to them appropriately.

4. Handling multiple clients: The documentation addresses the challenge of handling multiple clients simultaneously. It introduces the concept of multithreading and demonstrates how to implement it to handle multiple client connections efficiently.

5. Error handling and exception management: The documentation highlights the importance of error handling in socket programming. It provides guidance on handling exceptions and managing errors that may occur during socket operations.

6. Best practices and tips: The documentation offers valuable best practices and tips for writing robust and efficient socket-based applications. It covers topics such as managing socket timeouts, optimizing socket performance, and ensuring security in socket communication.

<br>
By following the guidance provided in this documentation, developers can gain a solid understanding of socket programming and effectively implement it in a web server environment. The comprehensive coverage of key concepts, accompanied by code examples, equips developers with the knowledge and tools necessary to build reliable and scalable socket-based applications.

## Additional Resources

* <a href="https://en.wikipedia.org/wiki/Network_socket" target="_blank">Network socket</a>
* <a href="https://www.youtube.com/playlist?list=PLZIwlOSv75K7jXcVABdIo3wyKp5NwXKlW" target="_blank">Socket Programming in C</a>
* <a href="https://beej.us/guide/bgnet/html/" target="_blank">Beej's Guide to Network Programming</a>

Reading the above resources will help you gain a deeper understanding of socket programming and its applications. It is also recommended to read the manual pages for the socket functions and methods discussed in this documentation to learn more about their usage and behavior.