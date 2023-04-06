# Webserv config file

The configuration file for Webserv is a simple text file that specifies the virtual hosts, their document roots, and other settings. The configuration file uses a syntax similar to that of nginx.

## Features

- Supports multiple virtual hosts
- Can serve static files and dynamic content
- Supports CGI scripts
- Easy to configure using a simple configuration file

### Directives

All directives are written in the following form: directive name followed by whitespaces or tabs and then the directive value.

#### Server Block Directives

The directives that reside inside the `server` block are as follows:

- `host` (Hostname or IP address)
- `port` (Port number)
- `server_name` (Can hold multiple server names separated by spaces)
- `error_pages` (This is a block level directive that holds error codes and the respective error page path)

- Example
```
error_pages {
	404 /path/to/404/error_file
	500 /path/to/500/error_file
}
```

- `limit_client_body_size`: Request body max size
- Example:
```
limit_client_body_size 10;
limit_client_body_size 10k;
limit_client_body_size 10m;
```

- `location` block directive
- Example:
```
location /path {

}
```

#### Location Block Directives

The following directives reside in the `location` block:

- `allowed_methods` (methods are separated by spaces)
- `redirect` (followed by status code and the url to the redirected resource)
- `root`
- `autoindex`
- `index` (can have multiple files)
- `cgi` block directive
- Example:
```
cgi {
	file_extension /path/to/cgi/binary
	py /usr/bin/python3
}
```

- `upload` (off or path)

By default, Webserv listens on port 8080. To change the port number, use the `port` directive in the configuration file.