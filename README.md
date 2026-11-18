
# TCP Protocol Implementation

### Reliable Data Transmission & Congestion Control Using Python

A Python-based implementation of TCP-style reliable transport over UDP, featuring connection establishment, sliding-window transmission, acknowledgment handling, and TCP Reno congestion control.

This project explores how reliable, connection-oriented communication can be implemented on top of UDP, with an emphasis on transport-layer protocols, network reliability, and congestion management.

## Overview

TCP provides reliable data delivery through mechanisms such as acknowledgments, retransmissions, flow control, and congestion control.

This project implements selected TCP mechanisms over UDP sockets to explore their underlying behaviour without relying on the operating system's built-in TCP implementation for reliability.

**Key objectives:**
- Implement reliable data transmission over an unreliable transport.
- Establish logical connections using a three-way handshake.
- Manage data transmission using a sliding window.
- Handle acknowledgments and retransmissions.
- Implement TCP Reno congestion-control mechanisms.
- Explore protocol behaviour under simulated packet loss.

## Key Features

### 1. Connection Establishment

Implements a TCP-style three-way handshake to establish a logical connection between the sender and receiver.

The connection establishment process consists of:

1. Client initiates communication.
2. Server acknowledges the connection request.
3. Client confirms the connection.

### 2. Reliable Data Transmission

Implements reliable transport mechanisms over UDP, including:

- Sliding-window data transmission
- Packet acknowledgment handling
- Retransmission mechanisms
- Recovery from packet loss

These mechanisms support reliable application-level communication despite UDP's lack of built-in delivery guarantees.

### 3. TCP Reno Congestion Control

Implements TCP Reno-inspired congestion-control behaviour, including:

- **Slow Start:** Increases the congestion window during initial transmission.
- **Fast Retransmit:** Responds to indications of packet loss.
- **Timeout Recovery:** Adjusts transmission behaviour following retransmission timeouts.

The implementation explores how congestion-control mechanisms influence reliable data transfer under changing network conditions.

### 4. Network Simulation

Uses Mininet and Linux-based networking environments to explore protocol behaviour under simulated network conditions.

Testing focuses on connection establishment, data transmission, acknowledgments, packet loss, and recovery.

## Technologies

| Technology | Purpose |
|---|---|
| Python | Protocol implementation |
| UDP Sockets | Client-server communication |
| Linux | Development and testing environment |
| Mininet | Network simulation |
| TCP Reno | Congestion-control mechanisms |

## Architecture

The system uses a client-server design with custom reliable-transport logic operating over UDP.

```text
              CLIENT
                 |
       Connection Initiation
                 |
                 v
        Three-Way Handshake
                 |
                 v
        Sliding-Window Sender
                 |
                 v
           UDP Transport
                 |
                 v
        Sliding-Window Receiver
                 |
                 v
              SERVER

   Acknowledgments and retransmissions
   support reliable data transfer.
```

### Protocol Workflow

1. Initialize the sender and receiver.
2. Establish a logical connection through a three-way handshake.
3. Begin transmitting data using a sliding window.
4. Process acknowledgments and track outstanding data.
5. Retransmit data when packet loss is detected.
6. Adjust transmission behaviour according to TCP Reno congestion-control rules.
7. Complete the data transfer.

## Testing & Validation

The implementation is designed to be evaluated under different simulated network conditions.

Key validation areas include:

- Successful connection establishment
- Reliable transmission and acknowledgment handling
- Sliding-window operation
- Recovery from dropped packets
- Congestion-control behaviour
- Timeout and retransmission handling

Specific test commands and measured results can be added alongside the project source files.

## Engineering Concepts Demonstrated

- Computer networking and transport-layer protocols
- Reliable communication over UDP
- Client-server architecture
- Socket programming
- Connection establishment
- Sliding-window algorithms
- Congestion control
- Packet-loss recovery
- Network simulation and debugging

## Future Improvements

Potential extensions include:

- Congestion-window visualization
- Performance benchmarking under different packet-loss rates
- Throughput and latency analysis
- Comparison with operating-system TCP implementations
- Expanded automated regression testing

## Author

**Maheen Shoaib**  
Electrical Engineering, University of Waterloo

[GitHub](https://github.com/maheen055) |
[LinkedIn](https://linkedin.com/in/maheenshoaib)

---

*An exploration of transport-layer reliability, network protocols, and congestion-control algorithms.*
