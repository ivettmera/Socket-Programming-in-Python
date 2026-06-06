# Socket Programming in Python

## Requirements

```bash
pip install python-socketio aiohttp
```

## Structure

```text
websockets/
    web_socket_server.py        # aiohttp + socket.io server on :8080
    web_socket_client.py        # emits a 'message' event

dns/
    socket_methods.py           # gethostname, gethostbyname, getaddrinfo, etc.
    socket_reverse_lookup.py    # IP → hostname via gethostbyaddr

socket_client/
    socket_data.py              # raw TCP GET to www.google.com:80

http_server/
    http_server.py              # minimal HTTP server on :8080
    testing_http_server.py      # test client for the HTTP server

reverse_shell/
    reverse_shell.py            # connects to localhost:45679, redirects shell I/O

error_handling/
    manage_socket_errors.py     # socket.error / timeout / gaierror handling

port_scanner/
    check_ports_socket.py       # checks a fixed port list via connect_ex()
    socket_ports_open.py        # quick test on ports 21/22/23/80
    socket_port_scanner.py      # interactive range scanner
    socket_advanced_port_scanner.py  # multithreaded, CLI args (-H host -P ports)

tcp/
    tcp_server.py               # TCP server on localhost:9998
    tcp_client.py               # interactive TCP client

udp/
    udp_server.py               # UDP server on localhost:6789
    udp_client.py               # interactive UDP client
```

## Usage

**websockets** — run server first, then client

**http_server** — run `http_server.py`, test with `testing_http_server.py`

**reverse_shell** — start listener before running the script:

```bash
ncat -l -v -p 45679
python3 reverse_shell/reverse_shell.py
```

**port_scanner (advanced)**:

```bash
python3 port_scanner/socket_advanced_port_scanner.py -H localhost -P 22,80,443
```

**tcp / udp** — run server first, then client. Type `quitar` to disconnect.
