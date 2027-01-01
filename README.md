# ChatRelay

A Java client-server chat application using TCP sockets. The server and client exchange text messages line by line over a socket connection.

## Features

- Client-server text chat over TCP (`ServerSocket` / `Socket`)
- Real-time back-and-forth messaging from the console
- Client ends the session by typing `end`

## Files

| File | Purpose |
|---|---|
| `ChatServer.java` | Starts a server on port 5100, waits for a client, then exchanges messages |
| `ChatClient.java` | Connects to the server on `localhost:5100` and exchanges messages |

## Requirements

JDK 8+. No external dependencies.

## Run

Compile both files:

```bash
javac ChatServer.java ChatClient.java
```

Start the server first, then the client (in a separate terminal):

```bash
java ChatServer
java ChatClient
```

Messages typed in one terminal are sent to and shown in the other. Type `end` in the client to close the connection.

## Known Limitations

- Host and port (`localhost:5100`) are hardcoded
- No chat logging to a file  ̑ conversation is only printed to the console, not saved
- Supports a single client connection at a time, no multi-client/group chat

## Credits

Author : Sankalp Baban Devkar
