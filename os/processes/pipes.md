---
tags:
  - concurrency
  - data-flow
source: "OS Class (Jan 2026)"
description: "Ordinary and named pipes: local communication between processes"
---
# Pipes

A conduit allowing for two processes to communicate

## Questions to ask about any pipe
- Unidirectional or Bidirectional?
- If 2-way communication, half or full duplex?
		Half -> one directional data travel @ a.g.t.
		Full -> both directional at same time
- Relation (parent-child) between communication processes?
- Can be used over network?

## Ordinary Pipes
Allows communications in standard "producer-consumer" style
Producer -> writes to one end (write-end)
Consumer -> reads from the other end (read-end)
Because of this ^ they are unidirectional
Parent-child relationship = REQUIRED

NO access from outside process that created it
- Parent process creates a pipe -> Uses it to communicate with a child process that created it

## Named Pipes
Access without parent-child relationship
- Bidirectional
- NO parent-child relationship is necessary between communication
- Exists after communicating processes have finished

## Connections
- [[ipc-models]]: pipes compared with the other ways processes communicate
- [[sockets]]: for processes on different machines
