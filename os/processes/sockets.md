---
tags:
  - data-flow
source: "OS Class (Jan 2026)"
description: "Endpoints for communication between processes, including across machines"
---
# Sockets

- an endpoint for communication
- a concatenation of IP address and port

Socket = [161.25.19.8:1625]
Port = [1625]
Host = [161.25.19.8]

Three types of sockets
1. Connection-oriented (TCP) -> Reliable
2. Connectionless (UDP) -> Unreliable
3. MulticastSocket class -> Can be sent to multiple recipients

## Connections
- [[ipc-models]]: where sockets fit among IPC mechanisms
- [[pipes]]: for processes on the same machine
