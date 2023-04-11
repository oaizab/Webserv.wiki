# Webserv Configuration File

The configuration file for Webserv is a simple text file that specifies the virtual hosts, their document roots, and other settings. The configuration file uses a syntax similar to that of nginx.

## Directives

All directives are written in the following form: directive name followed by whitespaces or tabs and then the directive value.
Webserv configuration file consists mainly of server block directives.
    - Example
```
server {
    ...
}
server {
    ...
}
...
```
### Server Block Directives
The `server` block can have the following directives
- listen: The host and port to listen from (Syntax: [host][:][port])
- server_name: The server name (Can have multiple values separated by spaces)
- client_max_body_size: The maximum size of a client request's body
  - Example
```
client_max_body_size 10
client_max_body_size 10k
client_max_body_size 10m
```
- error_pages: This is a block level directive that holds error codes and the respective error page path
  - Example:
```
error_pages {
    404 /path/to/404/file
    500 /path/to/500/file
}
```
- location: A route in the server
  - Example
```
location /info {
    ...
}
```

The following directives can exist only once in each `server` block:

- client_max_body_size
- error_pages

The `location` block directive can exist multiple times in each `server` block.

#### Location Block Directives
The following directives reside in the location block:

- `allowed_methods`: List of HTTP methods a client can use to interact with a server on a certain location
- `redirect`: Redirection to a certain location with a specific HTTP redirection code
- `root`: Directory from which to server files requested on a specific location
- `autoindex`: Boolean value indicating if directory listing is allowed of not (Possible values are: on or off)
- `index`: List of file to server if the requested resource is a directory and `autoindex` is off
- `cgi`: This is a block level directive that holds cgi file extensions and the corresponding binary
  - Example:
```
cgi {
    file_extension /path/to/cgi/binary
    py /usr/bin/python3
}
```

The following directives can exist only once in each `location` block:

- `allowed_methods` (methods are separated by spaces)
- `root`
- `autoindex`
- `cgi` block directive

### Minimum Configuration

The configuration file must have at least one `server` block.

## Example
Here's an example of a configuration file:
```
server {
    host 127.0.0.1
    port 8080
    location / {
        root /var/www/html
        autoindex on
    }
}
```