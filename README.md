# SDN Host Discovery Service using Mininet and Ryu

## Problem Statement

Implement a Host Discovery Service that automatically detects and maintains a list of hosts in an SDN network.

## Objectives

* Detect host join events
* Maintain host database
* Display host details
* Update dynamically

## Technologies Used

* Mininet
* Ryu Controller
* Python
* Ubuntu

## Project Structure

```
SDN-Host-Discovery/
│── host_discovery.py
│── README.md
│── screenshots/
```

## How to Run

### Step 1: Start Controller

```
ryu-manager host_discovery.py
```

### Step 2: Start Mininet

```
sudo mn --topo single,3 --controller remote
```

### Step 3: Test

```
pingall
iperf h1 h2
```

## Output

* Hosts are detected dynamically
* MAC, IP, Switch ID, and Port are displayed
* Network communication is enabled using flow rules

## Test Cases

### Test Case 1: Normal Discovery

All hosts detected after ping.

### Test Case 2: Dynamic Update

New hosts are detected when topology changes.

## Performance Analysis

* Latency measured using ping
* Throughput measured using iperf

## Conclusion

The project successfully demonstrates dynamic host discovery using SDN principles and OpenFlow controller logic.
