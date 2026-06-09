## Node.js — WebSockets, Servers, Connections & the Event Loop

---

**1.** We always say "create a server, then request, then response" — but what is a server *actually* doing at the OS level before any request ever arrives? What is a socket, what is a port, and what does it mean to *listen*?

**2.** Explain the full journey of a TCP connection being established between a browser and a Node.js server. What is the TCP three-way handshake? What does Node.js do differently compared to a traditional Java thread-per-connection server once that connection is open?

**3.** You have a Node.js HTTP server and a Java HTTP server, both receiving 8,000 simultaneous requests. The Java server crashes. Node.js handles it fine. Explain exactly why — covering:

- What libuv is and what it does
- What `epoll` / `kqueue` does at the OS level
- Why threads are expensive and Node.js avoids them for I/O
- Where Node.js is NOT better than Java

**4.** Draw or describe the Node.js event loop phases in order. For each phase, give one example of what kind of callback runs there. Then answer: if you call `process.nextTick()` inside a `process.nextTick()` callback, what happens? Is this dangerous?

**5.** Put these four in the correct execution order and explain *why* each one falls where it does:

- `process.nextTick(() => console.log('A'))`
- `Promise.resolve().then(() => console.log('B'))`
- `setTimeout(() => console.log('C'), 0)`
- An incoming WebSocket `message` event callback `→ console.log('D')`

**6.** A student says: *"Node.js is non-blocking, so even heavy computation runs without blocking other users."* Prove them wrong with a concrete WebSocket example. What is the correct solution when you genuinely need CPU-heavy work inside a Node.js server?

**7.** What problem do WebSockets solve that HTTP cannot solve cleanly? List at least three real-world use cases where WebSockets are the right choice, and explain *why* HTTP polling or HTTP long-polling would be worse for each.

**8.** A student says: *"WebSockets are just HTTP connections that stay open permanently."* What is fundamentally wrong with this? Describe what actually happens during the WebSocket upgrade — which HTTP header triggers it, what status code the server responds with, and what the connection becomes after that moment.

**9.** Explain the difference between:

- Short polling
- Long polling (HTTP)
- WebSockets

For each, describe what happens at the connection level, the bottlenecks it creates, and when you would still choose it over the others.

**10.** Your WebSocket server works perfectly on `localhost` but in production every connection dies after exactly 60 seconds. No code changed. What is killing the connections, and how do you fix it? What built-in WebSocket mechanism exists precisely for this problem?

**11.** List and explain at least four distinct bottlenecks that can appear in a Node.js WebSocket server under high load. For each bottleneck, state which layer it lives in (OS, Node runtime, application code, network, database) and how you would detect and fix it.

**12.** You scale your WebSocket server to 4 Node.js processes using the `cluster` module. User A connects to process 1. Then a message needs to be delivered to User A, but it arrives at process 3. What breaks? Draw or describe the architecture fix using Redis.

**13.** A WebSocket endpoint at `wss://bank.com/ws` is vulnerable to Cross-Site WebSocket Hijacking (CSWSH). Why does HTTPS not protect against this? Why does the Same-Origin Policy not block it? What two things must your server do to defend against it?

**14.** Inside a WebSocket `message` handler you call `JSON.parse()` on a 10MB payload. Meanwhile, 300 other clients are trying to send messages. What happens to those 300 clients and why? What are two correct solutions?

**15.** A teammate says: *"Just increase `UV_THREADPOOL_SIZE` to 1000 — that will let Node.js handle heavy bcrypt hashing inside WebSocket callbacks without blocking."* What is wrong with this? What does libuv's thread pool actually do, and what is the real solution?

**16.** You are building a real-time collaborative text editor. Two users edit the same line at the same millisecond. Their changes arrive at the WebSocket server in different order on different connections. WebSockets delivered both messages correctly. So what layer above the WebSocket protocol is responsible for resolving this conflict, what is it called, and name the two main approaches used in production today?