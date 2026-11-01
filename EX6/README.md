EX6 – Computer Networks Laboratory
Socket Programming Using C

This repository contains seven socket programming experiments developed as part of the Computer Networks Laboratory. The programs are written in C using POSIX socket functions.

The main objective of these experiments is to understand how communication takes place between clients and servers using TCP and UDP protocols.

The exercises include basic message communication, DNS name resolution, IP address allocation, railway ticket reservation, hospital appointment booking, movie ticket reservation, and library management.

The programs also demonstrate how servers handle client requests, validate user input, maintain records, and store data for future use.

List of Experiments
No.	Experiment	Protocol	Port
1	Chat Application	UDP	6001
2	DNS Lookup	UDP	6001
3	DHCP Address Allocation	UDP	5000
4	Railway Reservation System	TCP	7001
5	Hospital Appointment System	TCP	7002
6	Movie Ticket Booking System	TCP	7003
7	College Library Management System	TCP	7004

Note: The Chat and DNS applications use the same UDP port (6001). Therefore, they should be executed separately.

Folder Structure
text
EX6/
│
├── Chat/
│   ├── client.c
│   └── server.c
│
├── DNS/
│   ├── client.c
│   └── server.c
│
├── DHCP/
│   ├── client.c
│   └── server.c
│
├── Self-Questions/
│   ├── railway_server.c
│   ├── hospital_server.c
│   ├── movie_server.c
│   └── library_server.c
│
├── README.md
└── TCP_SERVERS_README.md


Each experiment has its own source code. The TCP server programs are independent and can be compiled and executed individually.

Software Requirements
Linux or macOS operating system.
GCC or Clang compiler.
POSIX socket library support.
Two or more terminal windows.
Netcat (nc) for testing TCP applications.
Internet connection for resolving external domain names.
Compilation Instructions

First, move into the project directory:

bash
cd EX6


Create a separate directory for executable files:

bash
export EX6_BUILD_DIR="$(mktemp -d /tmp/ex6-build.XXXXXX)"

Compile UDP Programs
bash
for app in Chat DNS DHCP; do
    cc -Wall -Wextra -Werror "$app/server.c" \
        -o "$EX6_BUILD_DIR/${app}_server"

    cc -Wall -Wextra -Werror "$app/client.c" \
        -o "$EX6_BUILD_DIR/${app}_client"
done

Compile TCP Programs
bash
for app in railway hospital movie library; do
    cc -std=c11 -Wall -Wextra -Werror \
        "Self-Questions/${app}_server.c" \
        -o "$EX6_BUILD_DIR/${app}_server"
done


To check the executable directory:

bash
echo "$EX6_BUILD_DIR"

Experiment Execution
1. UDP Chat Application

Objective: To establish communication between two systems using UDP sockets.

The chat application allows a client and server to exchange messages. The client sends the first message, and the server responds. Communication continues alternately until either side enters exit.

Execution:

Server terminal:

bash
"$EX6_BUILD_DIR/Chat_server"


Client terminal:

bash
"$EX6_BUILD_DIR/Chat_client"


Concepts covered:

UDP socket creation.
Sending and receiving datagrams.
Client-server communication.
Terminating a communication session.
2. DNS Lookup Application

Objective: To understand domain name resolution using UDP communication.

The client sends a domain name to the server. The server checks whether the domain is already available in its local cache. If it is not available, the system resolver is used to obtain its IPv4 address.

The resolved address is stored in the cache for subsequent requests.

Execution:

bash
"$EX6_BUILD_DIR/DNS_server"


In another terminal:

bash
"$EX6_BUILD_DIR/DNS_client"


**Sample
