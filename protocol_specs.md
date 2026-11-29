Application Protocol Specification

1. Protocol Overview
The application uses TCP to transfer network monitoring information between a client and server. Information is transferred using a fixed-size binary header followed by a UTF-8 encoded JSON payload.

2. Protocol Settings
Transport protocol: TCP
Default port: 7777
Default server IP: 127.0.0.1
Header size: 9 bytes
Maximum payload size: 1,048,576 bytes
Encoding: UTF-8
Byte order: Big-endian

3. Message Structure
Magic identifier = 4 bytes
Identifies the protocol using NET1.

Message type = 1 byte
Identifies the purpose of the message.


Payload length = 4 bytes
Specifies the JSON payload size in bytes.

JSON payload = Variable
Contains the request, response or error information.

The binary header uses the Python struct format !4sBI.

4. Message Types


1. REQUEST
Requests network information.

2. RESPONSE
Returns network information.

3. ERROR
Returns an error message.

Request Example
{"command": "GET_NETWORK"}

Response Example
{
    "hostname": "example-host",
    "interfaces": [],
    "routes": []
}

Error Example
{"error": "Invalid request"}

5. Communication Process
The server listens on TCP port 7777.
The client establishes a connection.
The client sends a request.
The server validates the request and collects network information.
The server sends the JSON response.
The client receives and validates the response.
The client displays and saves the information to remote_network.json.
The connection clases and the server waits for another client.

6. Message Framing
TCP transfers a continuous stream of bytes rather than individual application messages. The recv_exact() function ensures that the complete header and payload are received. The sendall() function ensures that all intended bytes are sent.

7. Validation and Error Handling
The application validates:
Magic identifier.
Message type.
Payload length.
JSON format and structure.
Network information fields.
Incomplete messages and connection failures.

Invalid messages are rejected to prevent incorrect information from being processed.

8. Limitations
The server supports multiple sequential client connections but does not process clients simultaneously. Communication is not encrypted or authenticated.The server supports multiple sequential client connections but does not process clients simultaneously. Communication is not encrypted or authenticated.
