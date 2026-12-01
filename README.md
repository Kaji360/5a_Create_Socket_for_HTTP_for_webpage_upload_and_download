# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm:

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>
## Program: 

## Server code
```

import socket

s = socket.socket()
s.bind(("localhost", 8081))
s.listen(1)

print("Server running...")

while True:
    c, addr = s.accept()

    request = c.recv(1024).decode()
    print("Request received")

    if "GET" in request:
        f = open("index.html", "r")
        data = f.read()
        f.close()

        response = "HTTP/1.1 200 OK\n\n" + data
        c.send(response.encode())

    elif "POST" in request:
        data = request.split("\n\n")[1]

        f = open("upload.txt", "w")
        f.write(data)
        f.close()

        c.send("HTTP/1.1 200 OK\n\nFile Uploaded".encode())

    c.close()
```

## client code
```
import socket

s = socket.socket()
s.connect(("localhost", 8081))

ch = input("1.Download 2.Upload : ")

if ch == "1":
    req = "GET / HTTP/1.1\nHost: localhost\n\n"
    s.send(req.encode())

    data = s.recv(4096)
    print(data.decode())

else:
    msg = input("Enter data to upload: ")

    req = "POST / HTTP/1.1\nHost: localhost\n\n" + msg
    s.send(req.encode())

    data = s.recv(1024)
    print(data.decode())

s.close()
```
## Output

## Server 

<img width="547" height="90" alt="720856900-81f3fd18-0e68-4545-aa84-f915d463dcb6" src="https://github.com/user-attachments/assets/b3855391-753e-493f-9297-8ccb09ef2b91" />

## Client

<img width="612" height="361" alt="720856559-beb1c325-674e-425f-91cf-f274936f0c71" src="https://github.com/user-attachments/assets/4be922e0-2229-4aed-9209-c998091a38e2" />

## Index.html

<img width="500" height="180" alt="720857382-ff7c884b-a615-4abe-86e8-bfddde1a3d12" src="https://github.com/user-attachments/assets/881f0347-c90b-4014-a2e6-9a315931162b" />

## Upload.txt

<img width="662" height="107" alt="720857977-81656961-94bc-47ec-81f2-027f76d1ac69" src="https://github.com/user-attachments/assets/712064d8-12a1-4a57-af07-2d4bc37a19c6" />

## Result

Thus, the socket for HTTP for web page upload and download created and executed.
