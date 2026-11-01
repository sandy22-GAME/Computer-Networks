🚀 EX7 — Concurrent TCP Programming in C
Building Concurrent Client–Server Applications with TCP, POSIX Threads and File Handling

!C Language !Protocol !Threads !Testing

🌟 About This Project

Welcome to EX7 – Network Programming in C!

This project focuses on developing network applications that can communicate with multiple clients at the same time.

Starting from basic socket communication, the exercises gradually introduce advanced concepts such as multithreading, synchronization, file sharing, user authentication, reservation management, and data persistence.

All applications are developed using C and POSIX networking functions without depending on external application frameworks or database servers.

The main aim is to understand how real-world network services work and how they handle multiple users, shared resources, and unexpected connection failures.

🎯 What You Will Learn

By completing these exercises, you will gain practical experience in:

Creating TCP client-server applications.
Handling multiple connections simultaneously.
Using POSIX threads for concurrent execution.
Protecting shared resources using mutex locks.
Sending and receiving data reliably over TCP.
Transferring files, including binary files.
Implementing login and session management.
Maintaining records using file storage.
Handling invalid requests and unexpected disconnections.
Testing concurrent applications with multiple clients.
📌 Applications Developed

The repository contains seven independent networking applications.

No.	Application	Main Concept
01	ARP Lookup	Address resolution and hashing
02	Basic Chat	Client-server messaging
03	Basic File Transfer	File transmission
04	Online Examination	Authentication and multithreading
05	Hotel Reservation	Concurrent booking and persistence
06	File Sharing	Simultaneous file access
07	Chat Notification	Group messaging and live presence
Application Highlights

<details>
<summary><b>01 — ARP Lookup System</b></summary>

Simulates an Address Resolution Protocol service using a hash table.

Maintains IP-to-MAC address mappings.
Uses hashing with linear probing.
Demonstrates address lookup.
Displays available system ARP information.

</details>

<details>
<summary><b>02 — Basic Chat Application</b></summary>

Provides interactive communication between clients and a server.

Sends and receives messages.
Supports multiple client processes.
Handles client disconnections.
Demonstrates basic TCP communication.

</details>

<details>
<summary><b>03 — Basic File Transfer</b></summary>

Demonstrates transferring files between a client and server.

Sends filename information.
Transfers original file contents.
Uses separate processes for client connections.
Introduces file handling over TCP.

</details>

<details>
<summary><b>04 — Online Examination System</b></summary>

Allows students to log in, answer questions, submit responses, and view their results.

User authentication.
Individual answer sheets.
Question management.
Automatic score calculation.
Duplicate-login prevention.
Thread synchronization.

</details>

<details>
<summary><b>05 — Hotel Reservation System</b></summary>

Provides a concurrent room-booking service.

Checks room availability.
Books and cancels reservations.
Generates unique reservation tokens.
Prevents duplicate room bookings.
Stores transactions in a persistent journal.
Restores booking information after restart.

</details>

<details>
<summary><b>06 — Concurrent File Sharing</b></summary>

Allows multiple users to browse and download files from a shared directory.

Lists available files.
Supports simultaneous downloads.
Handles binary and empty files.
Prevents unsafe file access.
Handles interrupted downloads.
Avoids overwriting existing client files.

</details>

<details>
<summary><b>07 — Chat Notification System</b></summary>

Implements a group messaging application with live user notifications.

Multiple users can join.
Messages are broadcast to connected users.
Displays online user information.
Notifies users when someone joins or leaves.
Uses mutex locks to protect shared client information.

</details>

🏗️ How the System Works

All advanced applications follow a multithreaded client-server architecture.

Instead of waiting for one client to finish before accepting another, the server creates a separate worker thread for each accepted connection.

<pre>
MULTIPLE CLIENTS
┌────────┬────────┬────────┐
│Client 1│Client 2│Client N│
└───┬────┴───┬────┴───┬────┘
│ │ │
└────────┼────────┘
│
TCP CONNECTION
│
┌──────▼──────┐
│ TCP SERVER │
│ LISTENER │
└──────┬──────┘
│
┌─────────┼─────────┐
│ │ │
Thread 1 Thread 2 Thread N
│ │ │
└─────────┼─────────┘
│
┌────────▼────────┐
│ APPLICATION │
│ LOGIC │
└────────┬────────┘
│
┌────────▼────────┐
│ SHARED DATA │
│ + FILE STORAGE │
└─────────────────┘
</pre>

Important Components
Component	Purpose
Server socket	Accepts incoming connections
Worker thread	Handles one client session
Mutex	Prevents simultaneous unsafe data access
TCP framing	Identifies complete application requests
File storage	Maintains persistent records
Activity log	Records server operations
Shared Networking Module

The advanced applications use common networking functions stored in Self-Questions/common/.

tcp_serve() – Starts the server and manages client connections.
recv_line() – Reads and validates complete request lines.
send_all() – Ensures that complete responses are transmitted.
log_event() – Writes timestamped activity records safely.
terminal.c – Provides an interactive terminal client.

The server supports up to 64 simultaneous connected clients. Worker threads are detached, and connection resources are released when sessions end.

📂 Project Directory
text
EX7/
│
├── ARP/
│   ├── client.c
│   └── server.c
│
├── Chat/
│   ├── client.c
│   └── server.c
│
├── File/
│   ├── client.c
│   └── server.c
│
├── Self-Questions/
│   │
│   ├── Examination/
│   │   └── server.c
│   │
│   ├── Hotel/
│   │   └── server.c
│   │
│   ├── FileSharing/
│   │   ├── server.c
│   │   └── client.c
│   │
│   ├── ChatNotification/
│   │   └── server.c
│   │
│   ├── common/
│   │   ├── net.c
│   │   ├── net.h
│   │   └── terminal.c
│   │
│   ├── tests/
│   │   └── check_systems.py
│   │
│   ├── Makefile
│   └── README.md
│
└── README.md

⚙️ Requirements and Setup

Before running the programs, make sure the following tools are available:

Requirement	Description
Operating System	Linux or macOS
Programming Language	C
Compiler	GCC / Clang
C Standard	C11
Networking	POSIX TCP sockets
Concurrency	POSIX pthreads
Build Tool	Make
Testing	Python 3
🔨 Build the Applications

Open a terminal in the EX7 repository directory.

Compile all four advanced systems using:

bash
make -C Self-Questions


The compiled programs are stored outside the repository by default:

text
/tmp/ex7-systems-bin/


The generated executables are:

text
examination_server
examination_client

hotel_server
hotel_client

files_server
files_client

chat_server
chat_client


To select a different build location:

bash
make -C Self-Questions BUILD_DIR=/tmp/my-ex7-build

Run the Integration Tests
bash
make -C Self-Questions check


To run the tests with memory and undefined-behavior checks:

bash
SANITIZE=1 make -C Self-Questions check


For runtime files, create a separate working directory:

bash
mkdir -p /tmp/ex7-runtime/shared
cd /tmp/ex7-runtime

💻 Practical Demonstrations
1. Online Examination Management

<text> <b>Port:</b> 9001 </text>

How to start:

Terminal 1:

bash
/tmp/ex7-systems-bin/examination_server 9001


Terminal 2:

bash
/tmp/ex7-systems-bin/examination_client 127.0.0.1 9001


Demo Login Details

Username	Password
student1	exam1
student2	exam2
student3	exam3
student4	exam4

Example commands:

text
LOGIN student1 exam1
QUESTIONS
ANSWER 1 B
ANSWER 2 C
ANSWER 3 A
FINISH
SCORE
QUIT


Working:

Each student gets a separate answer sheet. After submitting the examination, the server calculates the score and stores the result for that session.

A student cannot submit the examination repeatedly or modify answers after submission.

The account registry and question data are protected using separate mutex locks.

2. Hotel Room Reservation

<text> <b>Port:</b> 9002 </text>

Start the server:

bash
/tmp/ex7-systems-bin/hotel_server 9002 reservations.journal


Connect the client:

bash
/tmp/ex7-systems-bin/hotel_client 127.0.0.1 9002


Example commands:

text
AVAILABLE
BOOK 1 Alice
DETAILS <reservation-token>
CANCEL <reservation-token>
QUIT


Working:

The hotel contains ten rooms. Customers can check availability and reserve or cancel rooms.

The system uses a transaction mutex to ensure that two clients cannot successfully reserve the same room.

Each successful booking generates a unique 128-bit reservation token.

Booking and cancellation information is stored in a journal file. When the server restarts, previous transactions are loaded again.

3. Concurrent File Sharing

<text> <b>Port:</b> 9003 </text>

Start the server:

bash
/tmp/ex7-systems-bin/files_server 9003 shared


Display available files:
