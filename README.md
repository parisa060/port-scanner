##### **Python Port Scanner**



###### **Overview**



This is a simple Python port scanner that checks ports 1–100 on a target host and reports which ports are open.



The program uses Python's built-in socket module to attempt TCP connections to each port.



###### **Features**



Scan ports 1 to 100

Detect open TCP ports

Accept an IP address or localhost as input

Simple and beginner-friendly implementation



###### **Requirements**



Python 3.x



###### **Usage**



Run the script:



python port\_scanner.py



Enter the target host when prompted:



Enter IP Address or localhost: localhost



Example output:



Port 80 is open

Port 22 is open

Scan Complete.



###### **How It Works**



Accepts a target IP address or hostname.

Loops through ports 1–100.

Attempts a TCP connection to each port.

Reports ports that accept connections.

Displays a completion message when the scan finishes.



###### **Disclaimer**



This project is intended for educational purposes and for scanning systems that you own or have permission to test.

