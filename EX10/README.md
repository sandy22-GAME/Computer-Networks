🌐 TCP Congestion Control & Performance Analysis — NS-3
Computer Networks Laboratory | TCP Simulation using NS-3.46.1

!Language !Simulator !Platform !TCP !Experiments

📌 About the Project

This project contains the C++ implementation for two TCP networking laboratory questions using the NS-3 network simulator.

Instead of using a real network connection, NS-3 creates a virtual network where we can study how TCP behaves under different network conditions.

The experiments focus on congestion control, packet loss, bandwidth limitations, queue sizes, retransmissions, and network performance.

Two TCP congestion control algorithms are studied:

TCP NewReno
TCP Cubic

The simulation generates CSV files containing actual measurements, which are then used to create graphs for performance comparison.

The project is designed to run on Windows 10/11 using WSL2 and Ubuntu.

Important: This is an NS-3 project. Do not compile tcp-lab.cc using a normal C++ compiler or run it using NS-2. The NS-3 build system is required.
🎯 Objectives
Understand the working of TCP congestion control.
Study how TCP congestion windows change during transmission.
Compare TCP NewReno and TCP Cubic.
Observe the effect of bandwidth limitations.
Understand the impact of queue capacity on network performance.
Study packet loss caused by congestion and random errors.
Calculate throughput, packet delivery ratio, delay, and fairness.
Generate graphs and analyze the simulation results.
📂 Project Structure
text
NS3/
│
├── simulator/
│   └── ns-3.46.1/
│
└── lab-code/
    │
    ├── tcp-lab.cc
    ├── run_lab.py
    ├── plot_lab.py
    │
    ├── results-q1/
    │
    ├── results-q2/
    │
    └── .venv/

File / Folder	Description
tcp-lab.cc	Main C++ simulation program
run_lab.py	Builds and executes multiple simulation cases
plot_lab.py	Generates graphs using CSV results
results-q1/	Results for Question 1
results-q2/	Results for Question 2
ns-3.46.1/	NS-3 simulator installation

The same C++ source file handles both questions.

--question=1 runs the first experiment.
--question=2 runs the second experiment.
🖥️ Windows Setup Guide
Step 1 — Install WSL2

Open Windows PowerShell as Administrator.

Execute:

powershell
wsl --install -d Ubuntu


Restart Windows if requested.

After restarting, open Ubuntu from the Start Menu and create your Linux username and password.

Check the WSL installation:

powershell
wsl --list --verbose


Make sure Ubuntu is using WSL version 2.

If necessary:

powershell
wsl --set-version Ubuntu 2

Step 2 — Install Required Packages

Open the Ubuntu terminal and update the package list:

bash
sudo apt update
sudo apt upgrade -y


Install the required development tools:

bash
sudo apt install -y \
    git \
    g++ \
    python3 \
    python3-dev \
    python3-pip \
    python3-venv \
    cmake \
    ninja-build \
    ccache \
    pkg-config \
    libeigen3-dev \
    gsl-bin \
    libgsl-dev \
    libxml2 \
    libxml2-dev


Check the installed versions:

bash
g++ --version
python3 --version
cmake --version

Step 3 — Create the Project Directory

Inside Ubuntu:

bash
mkdir -p ~/NS3
cd ~/NS3


Clone the required NS-3 version:

bash
git clone --depth 1 \
    --branch ns-3.46.1 \
    https://gitlab.com/nsnam/ns-3-dev.git \
    ns-3.46.1


Enter the simulator directory:

bash
cd ~/NS3/ns-3.46.1

Step 4 — Configure NS-3

Execute:

bash
./ns3 configure \
    --build-profile=debug \
    --disable-python-bindings \
    --enable-modules="core;network;internet;point-to-point;applications;flow-monitor;traffic-control"


Build NS-3:

bash
./ns3 build


<details>
<summary><b>What happens during this step?</b></summary>

NS-3 checks the installed compiler and dependencies.
The required simulator modules are configured.
The build system compiles the simulator.
The required libraries become available for the TCP simulation.

The first build may take several minutes depending on your computer.

If an error occurs, fix it before moving to the next step.

</details>

Step 5 — Prepare Python

Create the laboratory directory:

bash
mkdir -p ~/NS3/lab-code
cd ~/NS3/lab-code


Create a virtual environment:

bash
python3 -m venv .venv


Activate it:

bash
source .venv/bin/activate


Install Matplotlib:

bash
python -m pip install --upgrade pip
python -m pip install matplotlib


Python is used only for running the experiment scripts and generating graphs. The actual network simulation is implemented in C++.

Step 6 — Add the Project Files

Place the following files inside:

text
~/NS3/lab-code/


Required files:

text
tcp-lab.cc
run_lab.py
plot_lab.py


If your files are currently stored in Windows Downloads, you can access them through Ubuntu using:

bash
cd /mnt/c/Users/YourWindowsUsername/Downloads


Copy them into the project directory:

bash
cp tcp-lab.cc run_lab.py plot_lab.py ~/NS3/lab-code/


Replace YourWindowsUsername with your actual Windows account folder name.

Tip: You can also open the project in Visual Studio Code using the WSL extension:

bash
code ~/NS3/lab-code

🚀 Question 1 — TCP Congestion Window Analysis
Objective

To study the behaviour of TCP congestion control by changing the bottleneck bandwidth and queue capacity.

This experiment uses TCP NewReno and observes how the congestion window and goodput change under different network configurations.

Network Topology

The first experiment contains three nodes:

text
       10 Mbps             Bottleneck
   ┌────────────┐        ┌────────────┐
   │            │        │            │
[Sender] ─────────── [Router] ─────────── [Receiver]
          2 ms             10 ms

Parameter	Value
Number of nodes	3
TCP Algorithm	NewReno
Access Link Bandwidth	10 Mbps
Access Link Delay	2 ms
Default Bottleneck Bandwidth	1 Mbps
Bottleneck Delay	10 ms
TCP Maximum Segment Size	1448 bytes
Sender Start Time	1 second
Sender Stop Time	30 seconds
Simulation End Time	45 seconds
Experiment Configurations

Three different cases are executed.

Case	Bottleneck Bandwidth	Queue Capacity
Baseline	1 Mbps	20 packets
Larger Queue	1 Mbps	100 packets
Faster Link	5 Mbps	20 packets
Run Question 1

Open Ubuntu terminal:

bash
cd ~/NS3/lab-code
source .venv/bin/activate


Execute:

bash
python run_lab.py q1 \
    --ns3 ../ns-3.46.1 \
    --output results-q1


After the simulation completes, generate the graphs:

bash
python plot_lab.py results-q1


The generated files can be found inside:

text
results-q1/
│
├── comparison.png
├── comparison.csv
│
├── q1-baseline/
├── q1-larger-queue/
└── q1-faster-link/


Open the graphs in Windows:

bash
explorer.exe results-q1/comparison.png
explorer.exe results-q1/q1-baseline/cwnd.png
explorer.exe results-q1/q1-baseline/goodput.png

What to Observe
How the congestion window increases during transmission.
Why the congestion window decreases after packet loss.
How queue capacity affects packet queuing and delay.
How increasing bandwidth affects goodput.
How congestion changes the transmission behaviour.

Use events.csv to identify queue drops, link errors, and retransmissions when explaining the graphs.

🌐 Question 2 — TCP NewReno vs TCP Cubic
Objective

To compare the performance of TCP NewReno and TCP Cubic under different bandwidth and packet-loss conditions.

This experiment uses multiple senders communicating with multiple receivers through two routers.

Network Topology

The second experiment contains ten nodes:

Four sender nodes.
Two router nodes.
Four receiver nodes.
text
 S0 ─────┐                         ┌──── D0
         │                         │
 S1 ─────┼──── R0 ──── R1 ─────────┼──── D1
         │     BOTTLENECK          │
 S2 ─────┤                         ├──── D2
         │                         │
 S3 ─────┘                         └──── D3


Each sender communicates with its corresponding receiver.

Simulation Parameters
Parameter	Value
Total Nodes	10
Senders	4
Receivers	4
Routers	2
TCP Algorithms	NewReno and Cubic
Access Bandwidth	100 Mbps
Access Delay	2 ms
Bottleneck Delay	10 ms
Queue Capacity	20 packets
Number of Runs	5
Random Seed	12345
Sender Start	Approximately 1 second
Sender Stop	61 seconds
Simulation End	76 seconds
Experiment Conditions

Four network conditions are tested:

Condition	Bottleneck Bandwidth	Packet Error Probability
Wide Bandwidth	10 Mbps	0
Narrow Bandwidth	2 Mbps	0
Low Random Error	2 Mbps	0.001
High Random Error	2 Mbps	0.01

Both TCP algorithms are tested under every condition.

This gives:

4
×
2
×
5
=
40

<badge color="success">40 total simulations</badge>

Run Question 2

First, execute one run for each condition:

bash
python run_lab.py q2 \
    --ns3 ../ns-3.46.1 \
    --output results-q2-demo \
    --runs 1


Generate the graphs:

bash
python plot_lab.py results-q2-demo


Open the comparison graph:

bash
explorer.exe results-q2-demo/comparison.png

Run the Complete Experiment

To perform all 40 simulations:

bash
python run_lab.py q2 \
    --ns3 ../ns-3.46.1 \
    --output results-q2 \
    --runs 5


After execution:

bash
python plot_lab.py results-q2


Open the generated comparison:

bash
explorer.exe results-q2/comparison.png


The graphs help compare the performance of NewReno and Cubic under different network conditions.

📊 Understanding the Generated Results

The simulation produces CSV files and PNG graphs.

Output File	Description
cwnd.csv	Congestion window measurements
cwnd.png	Congestion window graph
goodput.csv	Application goodput measurements
goodput.png	Goodput graph
events.csv	Packet drops and retransmission events
summary.csv	Individual TCP flow statistics
run.csv	Simulation parameters and aggregate results
flow-monitor.xml	Detailed FlowMonitor information
comparison.csv	Combined experiment results
comparison.png	Performance comparison graphs
1. Congestion Window (CWND)

The congestion window determines how much unacknowledged data TCP can have in flight.

A rising congestion window indicates that TCP is increasing its sending capacity.

A sudden reduction can indicate congestion-related loss recovery or another TCP congestion-control response.

<details>
<summary><b>What should I explain in the lab record?</b></summary>

Initial congestion window behaviour.
Increase in congestion window.
Changes after packet loss.
Differences between NewReno and Cubic.
Effect of bottleneck bandwidth.

</details>

2. Goodput

Goodput represents the useful application data successfully received over a period of time.

𝐺
𝑜
𝑜
𝑑
𝑝
𝑢
𝑡
=
𝑅
𝑒
𝑐
𝑒
𝑖
𝑣
𝑒
𝑑
 
𝐴
𝑝
𝑝
𝑙
𝑖
𝑐
𝑎
𝑡
𝑖
𝑜
𝑛
 
𝐵
𝑦
𝑡
𝑒
𝑠
×
8
𝑇
𝑖
𝑚
𝑒
×
10
6

The result is expressed in Mbps.

It excludes retransmitted duplicate data that does not become newly delivered application data.

3. Packet Delivery Ratio (PDR)
𝑃
𝐷
𝑅
=
𝑅
𝑒
𝑐
𝑒
𝑖
𝑣
𝑒
𝑑
 
𝑃
𝑎
𝑐
𝑘
𝑒
𝑡
𝑠
𝑇
𝑟
𝑎
𝑛
𝑠
𝑚
𝑖
𝑡
𝑡
𝑒
𝑑
 
𝑃
𝑎
𝑐
𝑘
𝑒
𝑡
𝑠
×
100

It indicates the percentage of transmitted forward IP packets that were received.

4. Average Delay
𝐴
𝑣
𝑒
𝑟
𝑎
𝑔
𝑒
 
𝐷
𝑒
𝑙
𝑎
𝑦
=
𝑇
𝑜
𝑡
𝑎
𝑙
 
𝑃
𝑎
𝑐
𝑘
𝑒
𝑡
 
𝐷
𝑒
𝑙
𝑎
𝑦
𝑁
𝑢
𝑚
𝑏
𝑒
𝑟
 
𝑜
𝑓
 
𝑅
𝑒
𝑐
𝑒
𝑖
𝑣
𝑒
𝑑
 
𝑃
𝑎
𝑐
𝑘
𝑒
𝑡
𝑠

The value is measured in milliseconds.

5. Jain's Fairness Index

This metric measures how evenly network resources are shared between the TCP flows.

𝐽
=
(
∑
𝑥
𝑖
)
2
𝑁
∑
𝑥
𝑖
2

Where:

𝑥
𝑖
 = Goodput of each flow.
𝑁
 = Number of active flows.

A value closer to 1 indicates more equal distribution of throughput.

📈 Expected Learning Outcomes

After completing both experiments, students should be able to:

Topic	Learning Outcome
TCP Congestion Control	Understand congestion-window management
TCP NewReno	Understand TCP loss recovery
TCP Cubic	Understand a different congestion-window growth strategy
Queue Management	Understand how queue capacity affects delay and drops
Packet Loss	Identify congestion losses and random transmission errors
Goodput	Measure useful application throughput
Fairness	Compare resource distribution between flows
NS-3	Build and execute network simulations
Data Analysis	Interpret CSV files and performance graphs
🧪 Validation and Testing

The project uses the fixed NS-3.46.1 release.

The experiment scripts generate real simulation measurements rather than manually creating expected results.

The following areas are covered:

Three-node TCP topology for Question 1.
Ten-node TCP topology for Question 2.
NewReno and Cubic comparisons.
Multiple bandwidth configurations.
Different queue capacities.
Random packet-error conditions.
Congestion-window measurements.
Goodput and fairness calculations.
Packet-drop and retransmission measurements.
Repeated simulation runs.

For repeated experiments, use a new output directory. The scripts reject existing output directories to avoid mixing results.

⚙️ Run a Custom Simulation

You can also execute individual simulation cases directly using the NS-3 command.

Enter the simulator directory:

bash
cd ~/NS3/ns-3.46.1

Question 1 — Custom Configuration
bash
./ns3 run 'tcp-lab --question=1 --tcp=NewReno --bottleneckMbps=1 --queuePackets=20 --output=my-q1'

Question 2 — Custom Configuration
bash
./ns3 run 'tcp-lab --question=2 --flows=4 --tcp=Cubic --bottleneckMbps=2 --errorRate=0.001 --duration=61 --warmup=10 --output=my-q2'


To view the available simulation parameters:

bash
./ns3 run 'tcp-lab --PrintHelp'


These commands run individual cases. Their relative output paths are created inside the NS-3 directory.

📝 Suggested Lab Record Format

For the practical record or lab submission, include the following sections:

Aim of the experiment.
Software and hardware requirements.
Theory of TCP congestion control.
Network topology.
Simulation parameters.
C++ source code.
Compilation and execution commands.
Output screenshots.
Congestion-window graphs.
Goodput and comparison graphs.
Observations and result analysis.
Conclusion.

For Question 2, include a comparison of NewReno and Cubic under the four network conditions.

Use the actual simulation graphs and CSV measurements to support your observations. Do not assume that one algorithm always performs better.

⚠️ Important Notes
Use NS-3.46.1 for this implementation.
Run the project through Ubuntu on WSL2.
Do not use NS-2 or the standalone g++ compiler for tcp-lab.cc.
Activate the Python virtual environment before running the experiment scripts.
Install Matplotlib before generating graphs.
Use separate output directories for different experiments.
Keep the sender stop time greater than the warm-up period.
Allow enough simulation time for queued packets to drain.
Goodput and FlowMonitor throughput use different measurement intervals.
Random-error simulations may produce different results between runs.
Error-free simulations are deterministic under the same configuration.
🔗 Useful References
NS-3 Official Website
NS-3.46.1 Source Code
TCP Model Documentation
FlowMonitor Documentation
Microsoft WSL Installation Guide
🏁 Conclusion

This project demonstrates how TCP congestion control affects communication performance under different network conditions using the NS-3 simulator.

Question 1 focuses on the effect of bandwidth and queue capacity on TCP NewReno, while Question 2 compares NewReno and Cubic using multiple senders, receivers, and packet-loss conditions.

By studying the generated graphs and measurements, we gain a better understanding of congestion windows, packet retransmissions, goodput, delay, and fairness.

The main takeaway is that TCP performance depends not only on the congestion-control algorithm but also on the network conditions in which it operates.

<p align="center">

COMPUTER NETWORKS LABORATORY

Simulate. Measure. Compare. Understand.

</p>
