# Load test

## [Thor](https://github.com/observing/thor)

Command: `thor --amount 5000 --concurrent 50 --messages 10 --generator src/test/node/thor-generator.js --masked ws://fasten-websocket.herokuapp.com/pure wss://fasten-websocket.herokuapp.com/pure`

Result:
```
Thor:                                                  version: 1.0.0

God of Thunder, son of Odin and smasher of WebSockets!

Thou shall:
- Spawn 8 workers.
- Create 50 concurrent/parallel connections.
- Smash 5000 connections with the mighty Mjölnir.

The answers you seek shall be yours, once I claim what is mine.

Connecting to ws://fasten-websocket.herokuapp.com/pure
Connecting to wss://fasten-websocket.herokuapp.com/pure

  Opened 100 connections
  Opened 200 connections
  Opened 300 connections
  Opened 400 connections
  Opened 500 connections
  Opened 600 connections
  Opened 700 connections
  Opened 800 connections
  Opened 900 connections
  Opened 1000 connections
  Opened 1100 connections
  Opened 1200 connections
  Opened 1300 connections
  Opened 1400 connections
  Opened 1500 connections
  Opened 1600 connections
  Opened 1700 connections
  Opened 1800 connections
  Opened 1900 connections
  Opened 2000 connections
  Opened 2100 connections
  Opened 2200 connections
  Opened 2300 connections
  Opened 2400 connections
  Opened 2500 connections
  Opened 2600 connections
  Opened 2700 connections
  Opened 2800 connections
  Opened 2900 connections
  Opened 3000 connections
  Opened 3100 connections
  Opened 3200 connections
  Opened 3300 connections
  Opened 3400 connections
  Opened 3500 connections
  Opened 3600 connections
  Opened 3700 connections
  Opened 3800 connections
  Opened 3900 connections
  Opened 4000 connections
  Opened 4100 connections
  Opened 4200 connections
  Opened 4300 connections
  Opened 4400 connections
  Opened 4500 connections
  Opened 4600 connections
  Opened 4700 connections
  Opened 4800 connections
  Opened 4900 connections
  Opened 5000 connections


Online               62059 milliseconds
Time taken           62059 milliseconds
Connected            5000
Disconnected         0
Failed               50
Total transferred    7.73MB
Total received       7.5MB

Durations (ms):

                     min     mean     stddev  median max
Handshaking          514     593         167     574 3673
Latency              171     196          37     191 1458

Percentile (ms):

                      50%     66%     75%     80%     90%     95%     98%     98%    100%
Handshaking          574     584     605     613     626     643     1001    1114    3673
Latency              191     195     202     204     209     223     275     323     1458

Received errors:

50x                  unexpected server response (400)
```