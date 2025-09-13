LISTENING_ADDR = '127.0.0.1'
LISTENING_PORT = 8888
BUFFER_SIZE = 4096

def handle_client(client_socket):
    try:
        request = client_socket.recv(BUFFER_SIZE)
        request_line = request.split(b'\n')[0]
        url = request_line.split()[1]

        # Parse the host and port
        http_pos = url.find(b"://")
        if http_pos != -1:
            url = url[(http_pos+3):]

        port_pos = url.find(b":")
        path_pos = url.find(b"/")
        if path_pos == -1:
            path_pos = len(url)

        server_host = ""
        server_port = 80  # default HTTP port

        if port_pos == -1 or path_pos < port_pos:
            server_host = url[:path_pos]
        else:
            server_host = url[:port_pos]
            server_port = int(url[port_pos+1:path_pos])

        server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        server_socket.connect((server_host.decode(), server_port))
        server_socket.send(request)

        while True:
            data = server_socket.recv(BUFFER_SIZE)
            if len(data) > 0:
                client_socket.send(data)
            else:
                break

        server_socket.close()
        client_socket.close()

    except Exception as e:
        print(f"Error: {e}")
        client_socket.close()

def start_proxy():
    proxy_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    proxy_socket.bind((LISTENING_ADDR, LISTENING_PORT))
    proxy_socket.listen(100)
    print(f"[*] Proxy listening on {LISTENING_ADDR}:{LISTENING_PORT}")

    while True:
        client_socket, addr = proxy_socket.accept()
        print(f"[+] Received connection from {addr}")
        handler = threading.Thread(target=handle_client, args=(client_socket,))
        handler.start()

if __name__ == "__main__":
    start_proxy()
