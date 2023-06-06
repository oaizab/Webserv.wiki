## Introduction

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

## Listening and Accepting Connections

To set a socket to the listening state and accept incoming client connections:

```cpp
int listen(int socketfd, int backlog);
```

* **socketfd**: Socket file descriptor returned by socket().
* **backlog**: Maximum number of pending connections that can be queued up (Pending connections).

To accept connections:

```cpp
int accept(int socketfd, struct sockaddr *address, socklen_t *address_len);
```

* **socketfd**: Socket file descriptor that represents the connection to the client.
* **address**: Pointer to a sockaddr structure that will be filled with the client's IP address and port number (It can be set to NULL if the client address is not needed).
* **address_len**: Pointer to a socklen_t structure that specifies the size of the sockaddr structure (It can be set to NULL if the client address size is not needed).

## Socket communication

Data can be sent and received over sockets using functions like **send()** and **recv()**.

```cpp
ssize_t send(int socketfd, const void *buffer, size_t len, int flags);
```

* **socketfd**: Socket file descriptor to send to (It is usually the return value of accept()).
* **buffer**: Pointer to the data to be sent.
* **len**: Size of the data to be sent.
* **flags**: Set to 0 for normal operation.

```cpp
ssize_t recv(int socketfd, void *buffer, size_t len, int flags);
```

* **socketfd**: Socket file descriptor to receive from (It is usually the return value of accept()).
* **buffer**: Pointer to the buffer that will store the received data.
* **len**: Size of the buffer.
* **flags**: Set to 0 for normal operation.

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