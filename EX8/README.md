🌐 EX8 — Reliable Data Transmission Using C
Understanding Error Control, Acknowledgements and Sliding Window Protocols

!Language !Protocol !Topic !Protocols

📖 Introduction

Communication between two systems does not always happen perfectly. Data frames may get lost, acknowledgements may not arrive, and some frames may reach the destination in the wrong order.

This experiment explores how reliable data transmission can be achieved using different flow-control and error-control techniques.

The project implements three important protocols using C:

Stop-and-Wait ARQ
Go-Back-N ARQ
Selective Repeat ARQ

Each protocol uses a different approach to handle transmission failures and ensure that data reaches the receiver correctly.

The programs help us understand how acknowledgements, sequence numbers, timeouts, and retransmissions work in computer networks.

🎯 Objectives

The main objectives of this experiment are:

To understand reliable data transmission.
To study the working of Automatic Repeat reQuest (ARQ).
To implement acknowledgement mechanisms.
To understand sequence numbers and duplicate detection.
To simulate frame loss and corruption.
To study retransmission after timeout.
To compare different sliding-window protocols.
To calculate transmission efficiency.
📦 Protocols Implemented
No.	Protocol	Implementation	Main Feature
01	Stop-and-Wait ARQ	UDP client and server	One frame at a time
02	Go-Back-N ARQ	C simulation	Retransmits outstanding frames
03	Selective Repeat ARQ	C simulation	Retransmits only missing frames
Quick Overview

<details>
<summary><b>01. Stop-and-Wait ARQ</b></summary>

The sender transmits one frame and waits for an acknowledgement before sending the next one.

If an acknowledgement is not received within the specified time, the sender retransmits the same frame.

Important concepts:

Alternating sequence numbers (0 and 1).
Acknowledgement handling.
Timeout mechanism.
Duplicate frame detection.

</details>

<details>
<summary><b>02. Go-Back-N ARQ</b></summary>

The sender can transmit multiple frames depending on the configured window size.

If a frame is lost, the receiver rejects subsequent out-of-order frames. After a timeout, the sender retransmits all outstanding frames.

Important concepts:

Sliding window.
Cumulative acknowledgements.
Out-of-order frame rejection.
Retransmission of pending frames.

</details>

<details>
<summary><b>03. Selective Repeat ARQ</b></summary>

Unlike Go-Back-N, this protocol allows the receiver to store correctly received out-of-order frames.

When a frame is missing, only that particular frame needs to be transmitted again.

Important concepts:

Individual acknowledgements.
Receiver-side buffering.
Independent frame tracking.
Selective retransmission.

</details>

📁 Project Structure
text
EX8/
│
├── README.md
│
├── Stop-and-Wait/
│   ├── sender.c
│   └── reciever.c
│
├── Go-Back-N/
│   └── go_back_n.c
│
└── Selective-Repeat/
    └── selective_repeat.c


Note: The receiver source file is currently named reciever.c in the repository. The compilation instructions use the same spelling.

⚙️ Requirements

Before executing the programs, ensure that the following are installed:

Requirement	Details
Operating System	Linux / macOS / WSL
Programming Language	C
Compiler	GCC or Clang
Standard	C11
Networking	POSIX UDP sockets
Terminals	Two for Stop-and-Wait
Additional Libraries	Not required
🔧 Compilation and Execution

Move into the EX8 directory before executing the commands.

1. Stop-and-Wait ARQ

Step 1 – Compile the receiver

bash
cc -std=c11 -Wall -Wextra -Wpedantic \
Stop-and-Wait/reciever.c \
-o Stop-and-Wait/receiver


Step 2 – Compile the sender

bash
cc -std=c11 -Wall -Wextra -Wpedantic \
Stop-and-Wait/sender.c \
-o
