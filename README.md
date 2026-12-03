Multithreaded webserver implementations

A collection of Java TCP socket server and client implementations demonstrating the progression from a single-threaded server to a multi-threaded server and a thread-pool-based server using `java.net.ServerSocket`, `java.net.Socket`, and `java.util.concurrent.ExecutorService`.

## Project Structure

```text
WEBSERVER/
├── SingleThreaded/
│   ├── Server.java        # Sequential server listening on port 8080
│   └── Client.java        # Single client connecting to localhost:8080
├── MultiThreaded/
│   ├── Server.java        # Spawns a new Thread per client on port 8080
│   └── Client.java        # Spawns 100 concurrent client threads targeting localhost:8080
└── ThreadPool/
    └── Server.java        # Fixed thread pool (size 10) server listening on port 8080
```

## Implementations

### 1. Single-Threaded Server (`SingleThreaded/`)
- **`Server.java`**: Listens on port `8080` with a `10000 ms` accept timeout. Handles one client connection at a time on the main thread, responds with `"hello from the server"`, and closes the connection.
- **`Client.java`**: Connects to `localhost:8080`, sends `"hello from the client"`, and prints the server's response.

### 2. Multi-Threaded Server (`MultiThreaded/`)
- **`Server.java`**: Listens on port `8080` with a `10000 ms` accept timeout. For each accepted connection, it creates and starts a new `Thread` using a `Consumer<Socket>` handler to send `"hello from the server"`.
- **`Client.java`**: Simulates concurrent load by launching `100` threads, each connecting to `localhost:8080`, sending its local socket address, and printing the response.

### 3. Thread-Pool Server (`ThreadPool/`)
- **`Server.java`**: Listens on port `8080` with a `70000 ms` accept timeout and a fixed thread pool (`Executors.newFixedThreadPool(10)`). Incoming connections are submitted to the pool via `threadPool.execute(...)`, avoiding the overhead of creating a new thread per request.

## Prerequisites

- Java Development Kit (JDK) 8 or higher

## How to Run

### Run the Single-Threaded Example
Open two terminals in the `SingleThreaded` directory:

```bash
# Terminal 1 - Compile and start the server
cd SingleThreaded
javac Server.java Client.java
java Server

# Terminal 2 - Run the client
cd SingleThreaded
java Client
```

### Run the Multi-Threaded Example
Open two terminals in the `MultiThreaded` directory:

```bash
# Terminal 1 - Compile and start the server
cd MultiThreaded
javac Server.java Client.java
java Server

# Terminal 2 - Run 100 concurrent client threads
cd MultiThreaded
java Client
```

### Run the Thread-Pool Server
```bash
cd ThreadPool
javac Server.java
java Server
```

> **Note:** `ThreadPool/Server.java` listens on port `8080`, whereas `SingleThreaded/Client.java` and `MultiThreaded/Client.java` connect to port `8080`. To test `ThreadPool/Server.java` with one of the clients, update the client port to `8010` or connect using a socket/TCP client on port `8080`.

