# FIX_Messaging

You receive messages from multiple sessions. Each message has SessionId, SequenceNumber (monotonic per session), and Payload. Messages can arrive out of order and can be duplicated; gaps can occur. 

Build a component that: 
1) Processes messages strictly in order per session.
2) 2) Never processes the same (SessionId, SequenceNumber) twice (idempotency).
3) Detects gaps and exposes missing ranges.
4) Buffers out-of-order messages but keeps memory bounded (max buffered per session). 
5) Emits minimal telemetry counters (processed, dupes, gaps, evictions).
