# CMP9133 - Workshop 10


#### <div align="center">    University of Lincoln</br>
School of Engineering and Physical Sciences</br> 

CMP9133 – Programming Principles</br> </div>

## Landing page

Join workshop 10 at the dedicated [LINK](https://classroom.github.com/a/jIUzdRVh) 💻



## Task 1: TCP Network Communication

Design a simple TCP network communication program that consists of a server and a client.
    
  1. Server

     - Create a TCP socket. 
     - Bind the socket to a specific port on the server (e.g., port 12345).
     - Listen for incoming connections.
     - Accept a client connection.
     - Receive a TCP message from the client.
     - Print the received message.
     - Send a response message to the client.
     - Close the socket. 
  
  3. Client
        
      - Create a TCP socket.
      - Connect to the server using an IP address and port.
      - Send a TCP message to the server.
      - Receive a response message from the server.
      - Print the response message.
      - Close the socket. 

**Instructions**:
    
  1. Implement the server code with the following steps:
        
      - Create a TCP socket using the `socket()` function from the `<sys/socket.h>` library.
      - Bind the socket to a specific port using the `bind()` function.
      - Use the `listen()` function to listen for incoming connections.
      - Use the `accept()` function to accept a client connection and obtain a new socket descriptor.
      - Use the `recv()` function to receive the message from the client.
      - Print the received message to the console.
      - Use the `send()` function to send a response message to the client.
      - Close the sockets. 
  
  3. Implement the client code with the following steps:

      - Create a TCP socket using the `socket()` function.
      - Use the `connect()` function to establish a connection to the server using the server's IP address and port.
      - Use the `send()` function to send a message to the server.
      - Use the `recv()` function to receive a response message from the server.
      - Print the response message to the console. 
      - Close the socket. 
