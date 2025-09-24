# 3c.CREATION FOR FILE TRANSFER USING TCP SOCKETS
### Name:Swetha D
### Reg no:212223040222

## AIM
To write a python program for creating File Transfer using TCP Sockets Links
## ALGORITHM:
1. Import the necessary python modules.
2. Create a socket connection using socket module.
3. Send the message to write into the file to the client file.
4. Open the file and then send it to the client in byte format.
5. In the client side receive the file from server and then write the content into it.
## PROGRAM

## SERVER

```
import socket
import os

HOST = '192.168.31.54'
PORT = 64856

def send_file(filename, conn):
    if os.path.isfile(filename):
        file_size = os.path.getsize(filename)
        conn.sendall(f"EXISTS {file_size}".encode('utf-8'))

        client_response = conn.recv(1024).decode('utf-8')
        if client_response == 'READY':
            with open(filename, 'rb') as f:
                chunk = f.read(1024)
                while chunk:
                    conn.sendall(chunk)
                    chunk = f.read(1024)
            print(f"File '{filename}' sent successfully.")
    else:
        conn.sendall(b'NOT_EXISTS')

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as server_socket:
    server_socket.bind((HOST, PORT))
    server_socket.listen()
    print(f"File server is listening on {HOST}:{PORT}")

    while True:
        conn, addr = server_socket.accept()
        with conn:
            print(f"Connected by {addr}")
            filename = conn.recv(1024).decode('utf-8')
            print(f"Client requested file: {filename}")
            send_file(filename, conn)

```

## CLIENT

```
import socket
import os

HOST = '192.168.31.54' 
PORT = 64856

filename = input("Enter the filename you want to download: ")

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.connect((HOST, PORT))
    s.sendall(filename.encode('utf-8'))

    response = s.recv(1024).decode('utf-8')
    if response.startswith("EXISTS"):
        _, size = response.split()
        file_size = int(size)
        print(f"File '{filename}' exists on server, size: {file_size} bytes.")

        s.sendall(b'READY')
        received_size = 0
        with open('received_' + filename, 'wb') as f:
            while received_size < file_size:
                data = s.recv(1024)
                if not data:
                    break
                f.write(data)
                received_size += len(data)
                print(f"Received {received_size} of {file_size} bytes")

        print(f"File '{filename}' received and saved as 'received_{filename}'")
    else:
        print("File does not exist on server.")

```
## OUPUT

## SERVER
<img width="833" height="332" alt="493162228-7fed21c5-493b-4b47-8599-79718139a651" src="https://github.com/user-attachments/assets/d1f767a8-e6c0-4291-9123-e12650d2d2bb" />

## CLIENT
<img width="746" height="295" alt="493162449-45f54935-d46c-4271-8e0b-897f73ea27a6" src="https://github.com/user-attachments/assets/80ac8de2-e03e-483f-88b1-8a0a9b377e98" />

## RESULT
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
