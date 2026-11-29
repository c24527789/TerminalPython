# TerminalPython
Overview:
This application uses TCP to collect and transfer network information between a server and client using JSON.

Requirements:
ubuntu running in VirtualBox.
Python 3.
iproute2.
Both Python files in the same directory.
Running the Program

Start the server:
python3 remotemon.py -r

Open a second terminal and start the client:
python3 remotemon.py -t -ip 127.0.0.1 -p 7777

Protocol
Transport protocol: TCP.
Default port: 7777.
Default IP address: 127.0.0.1.
Header size: 9 bytes.
Maximum payload size: 1 MiB.
Data format: UTF-8 JSON.

Output:
The client receives, validates and displays network information before saving it to remote_network.json.

Limitations:
The server accepts multiple clients without restarting but processes them one at a time. Communication is not encrypted, and loopback testing is limited to the same virtual machine.

The server accepts multiple clients without restarting but processes them one at a time. Communication is not encrypted, and loopback testing is limited to the same virtual machine.
