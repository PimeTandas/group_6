# Group 6
## Port Wander – Spaceport Management System

A concurrent client-server Space Port management system written in Java. A central server manages and interfaces with the spaceport backend and multiple CLI terminals can connect under different personas at the same time to perform various workflows.

## Running the Application
### 1. Start the Server

- **IntelliJ:** open `Server.java` and click the green run arrow next `top left`.

    This will start the Server on port <u>1234</u>. Type `QUIT` to quit.

### 2. Start one or more Clients
The server *should* be able to handle many clients so you can launch as many as these as you like.
- **IntelliJ:** open `Client.java` and click the green run arrow next `top left`.
    
    Once running you will be prompted for a client name, client type and port to connect to. Type `QUIT` to quit.
