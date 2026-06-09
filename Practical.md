## File System, OS Module, Event Loop, Pure HTTP & Custom Middleware

No external libraries unless stated.
Allowed built-ins: `http`, `https`, `fs`, `fs.promises`, `crypto`, `os`, `url`, `path`, `worker_threads`.

---

## Exercise 1 — Two Servers, One Machine, Watch the Event Loop

Create two HTTP servers in the same Node.js file. Server A runs on port 3000 and Server B runs on port 4000.

Server A has one route: `GET /heavy` — when hit, it runs a loop that counts to 5 billion (pure JS, no async). While it is running, time how long it blocks.

Server B has one route: `GET /ping` — returns `{ status: "alive", time: Date.now() }` immediately.

Do this:

- Hit `GET /heavy` on Server A
- While it is still running, immediately hit `GET /ping` on Server B from a second Postman tab
- What do you observe? Does Server B respond instantly or does it wait?

Then fix Server A so the heavy work does not block Server B. Use `worker_threads`. After the fix, repeat the same test and compare the results.

**End of day written explanation — include this as a comment block at the top of your file:**

Explain in your own words:

- Why did Server B get blocked even though the request went to a completely different server and a completely different port?
- What does this tell you about how Node.js handles multiple servers on the same process?
- After the fix, what changed? Where is the loop running now and why does that unblock the event loop?
- What would happen if you opened a third server on port 5000 in the same file and hit it while `GET /heavy` is still running without the fix?

---

## Exercise 2 — Process Monitor using `os` and `process`

Create an HTTP server with three routes using only Node's built-in `http` and `os` modules — no Express.

**`GET /health`** must return:

- Total system memory and free memory in MB
- Number of CPU cores and the model name of the CPU
- Current Node.js process uptime in seconds
- Current process memory usage (`rss`, `heapUsed`, `heapTotal`) in MB
- The process ID (`pid`)
- The platform and OS type

**`GET /env`** must return all environment variables from `process.env` — mask any key that contains `SECRET`, `KEY`, or `PASSWORD` by replacing its value with `"***"`.

**`GET /kill`** must log a warning, wait 3 seconds using `setTimeout`, then call `process.exit(1)`. Before exiting, use `process.on('exit')` to write a final line to a log file: `server shut down at {timestamp}`.

No Express. Pure `http` module only. Parse the URL manually using the `url` module to route between the three endpoints.

---

## Exercise 3 — The File System Database

Build a REST API using Express that stores users in a `users.json` file on disk — no MongoDB, no SQLite.

The API must support:

- `POST /users` — register a new user `{ name, email, password }`. Read the file, check if email already exists, append the new user with a generated `id` and `createdAt` timestamp, write back.
- `GET /users` — return all users, never return the password field
- `GET /users/:id` — return one user by id, no password field
- `DELETE /users/:id` — remove the user from the file and write back

All file reads and writes must use `fs.promises` — not `fs.readFileSync`.

Then intentionally break it: change one file read to `fs.readFileSync` inside a route handler. Send 50 simultaneous requests to `GET /users` using a loop in Postman.

Inspect the output carefully:

- Record the response times for all 50 requests
- Are they all similar or do they increase progressively? Why?
- Which requests are slowest — the first ones or the last ones?
- If any requests fail or time out, do not move on — analyse what caused it before continuing

Switch back to `fs.promises` and repeat the exact same test. Record the numbers again and write a clear explanation of why the two results differ. The explanation must reference the event loop — not just say "async is faster."

---

## Exercise 4 — Event Queue Visualiser

Write a single Node.js script — no server needed. Do all of the following in this exact order, top to bottom:

```jsx
const fs = require('fs')

setTimeout(() => console.log('setTimeout 1'), 0)
setImmediate(() => console.log('setImmediate 1'))
process.nextTick(() => console.log('nextTick 1'))
Promise.resolve().then(() => console.log('Promise 1'))
fs.readFile('./users.json', () => console.log('fs.readFile done'))
process.nextTick(() => console.log('nextTick 2'))
Promise.resolve().then(() => console.log('Promise 2'))
setTimeout(() => console.log('setTimeout 2'), 0)
setImmediate(() => console.log('setImmediate 2'))
console.log('synchronous — main thread')
```

Before running it, write down the exact output order you expect — every single line, numbered.

Run it. Then inspect the actual output carefully:

- Compare it line by line against your prediction
- For every line that is in a different position than you expected, stop and analyse it — write which queue it belongs to, which phase of the event loop that queue belongs to, and what rule you had wrong in your mental model
- Do not move to the next block until you can explain every line in the output

Then add this block at the end. Predict the full output again before running — including where these new lines will appear relative to the ones already there:

```jsx
setImmediate(() => {
  process.nextTick(() => console.log('nextTick inside setImmediate'))
  Promise.resolve().then(() => console.log('Promise inside setImmediate'))
})
```

After running, inspect again:

- Did `nextTick inside setImmediate` run where you expected?
- Did it run before or after `Promise inside setImmediate` and why?
- What does this tell you about how the nextTick queue behaves when it is triggered from inside a different phase?

---

## Exercise 4B — Event Loop: Schedule and Control

This is the hands-on coding companion to Exercise 4. Each task gives you a real scenario — write the code that solves it, then inspect and explain the output.

---

### 4B.1 — Emit after the listener is registered

You have this code:

```jsx
const EventEmitter = require('events')

class DataLoader extends EventEmitter {
  load() {
    // emit 'ready' here
    this.emit('ready', { data: 'loaded' })
  }
}

const loader = new DataLoader()
loader.on('ready', (result) => console.log('got:', result))
loader.load()
```

Run it. It works. Now swap the last two lines:

```jsx
loader.load()
loader.on('ready', (result) => console.log('got:', result))
```

Run it again. The event fires but the listener never receives it — it was registered too late.

Fix `load()` using `process.nextTick` so the emit always happens after the current call stack clears, regardless of what order the developer writes their code. Verify the fix works with both orderings.

Inspect and explain: why does `process.nextTick` fix this but `setTimeout(..., 0)` would also work? What is the difference between the two and which is the better choice here and why?

---

### 4B.2 — The starvation trap

Run this code and try to hit `GET /` in Postman:

```jsx
const http = require('http')

function recursive() {
  process.nextTick(recursive)
}
recursive()

http.createServer((req, res) => {
  res.end('hello')
}).listen(3000)
```

Inspect what happens. The server starts but never responds. Explain exactly why — walk through what the event loop is doing at each tick. Which phase never gets reached and why?

Now fix it by replacing `process.nextTick` with `setImmediate`. Verify the server responds. Explain what changed — why does `setImmediate` avoid the starvation that `process.nextTick` caused?

---

### 4B.3 — Always async

You have this caching function:

```jsx
const cache = {}

function getData(key, callback) {
  if (cache[key]) {
    callback(null, cache[key])  // sync path
    return
  }
  require('fs').readFile(key, 'utf8', (err, data) => {
    cache[key] = data
    callback(err, data)         // async path
  })
}
```

The problem: the callback fires synchronously on a cache hit and asynchronously on a file read. Write a test that proves this inconsistency causes a bug — the callback firing order should not depend on whether data is cached or not.

Fix it using `process.nextTick` so the callback always fires asynchronously, even on a cache hit. Verify both paths now behave consistently.

Inspect the output of both versions and explain: what is this pattern called, and why does Node.js core use it everywhere?

---

### 4B.4 — Schedule log writes correctly

You have an HTTP server. After every response you want to write an analytics entry to a file. The response has already been sent — this write is not urgent.

```jsx
const http = require('http')
const fs = require('fs')

http.createServer((req, res) => {
  res.end('ok')

  // schedule the log write here
  // should not delay the next incoming request
  // should not starve the event loop
}).listen(3000)
```

Write three versions of the log scheduling — one using `process.nextTick`, one using `setImmediate`, one using `setTimeout(..., 0)`. Add timestamps to each log entry.

Start your server in one terminal. In a second terminal run:

```bash
node send20.js
```

**`send20.js`**

```jsx
const http = require('http')

function request() {
  return new Promise((resolve) => {
    http.get('http://localhost:3000', (res) => {
      resolve(res.statusCode)
    })
  })
}

Promise.all(Array.from({ length: 20 }, request))
  .then((results) => console.log('all done:', results))
```

Inspect the log file after each version:

- Are all 20 entries there?
- Do the timestamps match the request order?
- Is there any difference in timing between the three scheduling versions?

Explain which version (`process.nextTick`, `setImmediate`, or `setTimeout`) is the correct choice for log writes and why the other two are wrong for this specific use case.

- Are all 20 entries there?
- Do the timestamps match the request order?
- Is there any difference in the timing between the three versions?

Explain which version is the correct choice and why the other two are wrong for this specific use case.

---

### 4B.5 — Control the order without moving the lines

You are given this code. You cannot change the order of the four `console.log` lines. You can only wrap them in scheduling functions.

```jsx
console.log('A')  // must print 3rd
console.log('B')  // must print 1st
console.log('C')  // must print 4th
console.log('D')  // must print 2nd
```

Make the output print in this exact order: `B D A C`

Write the solution. Then answer: using only `process.nextTick`, `setImmediate`, `setTimeout(..., 0)`, and `Promise.resolve().then()` — is there any ordering that is impossible to achieve? Why?

---

### 5.1 — What this exercise is and what you are setting up

This exercise has one goal: run a working HTTPS server using pure Node.js, with no Express, no libraries, and a real TLS certificate you generated yourself.

HTTPS requires two files before the server can even start:

- A **private key** — generated by your machine, never leaves it, never gets committed to git
- A **certificate** — built from that key, this is what the server sends to the client to prove its identity

In production these files come from a certificate authority like Let's Encrypt. For local development you generate them yourself using `openssl`. The server code is identical either way — the only difference is where the files came from.

**Step 1 — check openssl is available**

```bash
openssl version
```

If it prints a version number you are good. If not:

- Mac → `brew install openssl`
- Ubuntu / WSL → `sudo apt install openssl`
- Windows → install Git for Windows and use Git Bash

**Step 2 — generate the files**

```bash
mkdir certs

openssl req -x509 -newkey rsa:2048 -keyout certs/key.pem -out certs/cert.pem -days 365 -nodes
```

Press Enter through all the questions — country, organisation, etc. None of these matter for local development.

**Step 3 — confirm both files exist**

```bash
ls certs/
# key.pem   cert.pem
```

If either file is missing, do not continue — go back and check the openssl command ran without errors.

**What `-nodes` means:** the private key will not be encrypted with a passphrase. This means your server can start without asking for a password. Required for local dev — in production the key would be protected differently.

**What `-days 365` means:** the certificate expires after 365 days. After that a browser would reject it. For local development this does not matter.

Add `certs/` to your `.gitignore` before anything else:

```
certs/
```

### 5.2 — HTTPS server

Create an HTTPS server using Node's built-in `https` module — no Express. Serve `GET /secure` and return `{ message: "you are on a secure connection" }`.

Load the certificate files like this:

```jsx
const https = require('https')
const fs = require('fs')

const options = {
  key: fs.readFileSync('certs/key.pem'),
  cert: fs.readFileSync('certs/cert.pem')
}

https.createServer(options, (req, res) => {
  // your handler
}).listen(4000)
```

In Postman: **Settings → SSL certificate verification → OFF** — required because this certificate is self-signed, not issued by a trusted authority. In production this setting stays on.

### 5.3 — Custom middleware pipeline in Express

Create a second Express server on a different port. Write these four middlewares from scratch — no libraries:

**Logger** — logs `[timestamp] METHOD /path` to `requests.log` using `fs.promises.appendFile`

**Request timer** — records `Date.now()` on `req.startTime` when the request arrives, logs the total duration when the response finishes using `res.on('finish')`

**Body size guard** — if `Content-Length` header exceeds 1KB, return `413` immediately before reaching the route

**Fake auth** — reads an `x-token` header. If it equals `"secret123"` attach `req.user = { name: "admin" }` and call `next()`. Otherwise return `401`.

Apply all four to a `POST /data` route that echoes back `req.body` and `req.user`. Test every failure case in Postman.

### 5.4 — Bridge question

Your HTTPS server from 5.2 has no middleware system. Your Express server from 5.3 does. Write a paragraph explaining: what is a middleware pipeline architecturally, how does `next()` create a chain, and what would you have to build manually in pure Node.js `https` to replicate what Express gives you for free?

---

## Exercise 6 — Full User System in Pure Node.js

No Express. No MongoDB. No external libraries.
Allowed: `http`, `fs`, `fs.promises`, `crypto`, `url`, `path`.

---

### Setup

```
project/
  server.js
  data/
    users.json      ← start as []
    sessions.json   ← start as []
```

---

### 6.1 — Handle chunked request bodies manually

Write a helper function `getBody(req)` that returns a Promise:

- Listen to `req.on('data')`, push each chunk into an array, log: `chunk received: ${chunk.length} bytes`
- On `req.on('end')`, join all chunks and parse as JSON
- Reject with `413` if total body size exceeds 2KB
- Reject with `400` if JSON is malformed

Every route that receives a body must go through this function. `req.body` does not exist — you built it.

---

### 6.2 — Route the requests manually

Build a router that reads `req.method` and `req.url` and dispatches to the correct handler. Extract `:id` from paths manually — no libraries.

```
POST   /register        → registerUser
POST   /login           → loginUser
POST   /logout          → logoutUser
GET    /users           → getAllUsers
GET    /users/:id       → getUserById
PUT    /users/:id       → updateUser
DELETE /users/:id       → deleteUser
GET    /me              → getMe
*      anything else    → 404
```

---

### 6.3 — Register

`POST /register` receives `{ name, email, password }`.

- Read `users.json`, check if email exists → `409` if so
- Hash password: `crypto.createHash('sha256').update(password).digest('hex')`
- Generate id: `crypto.randomUUID()`
- Add `createdAt` as ISO string, write back to `users.json`
- Return new user — no password field

---

### 6.4 — Login and sessions

`POST /login` receives `{ email, password }`.

- Find user, hash and compare password → `401` if wrong
- Generate token: `crypto.randomUUID()`
- Write `{ token, userId, createdAt }` to `sessions.json`
- Return `{ token }`

The client (Postman) stores the token and sends it on every subsequent request as: `x-session-token: <token>`.

Write a helper `authenticate(req)` that:

- Reads the `x-session-token` header
- Finds the matching session in `sessions.json`
- Finds the matching user in `users.json`
- Returns the user object or `null` if not found

---

### 6.5 — Logout

`POST /logout` — protected.

- Call `authenticate(req)`, remove the matching session from `sessions.json`
- Return `{ message: "logged out" }`
- If token is missing or invalid → `401`

After logging out, hit `GET /me` with the same token. What happens and why?

---

### 6.6 — Get all users

`GET /users` — protected.

- Return all users, never include password field
- Support `?name=john` — case-insensitive filter on name

---

### 6.7 — Get, update, delete by ID

All three are protected routes.

**`GET /users/:id`** — find by id, no password. `404` if not found.

**`PUT /users/:id`** — a user can only update their own record. If `authenticate(req).id !== params.id` → `403`. Allow updating `name` only. Write back.

**`DELETE /users/:id`** — same `403` check. Remove from `users.json`. Remove all sessions for that user from `sessions.json`.

---

### 6.8 — GET /me

Protected. Call `authenticate(req)`. Return the current user without password field. Three lines maximum.

---

### 6.9 — Stress test

Start your server in one terminal. In a second terminal run:

```bash
node flood.js
```

**`flood.js`**

```jsx
const http = require('http')

function sendRequest(id) {
  return new Promise((resolve, reject) => {
    const body = JSON.stringify({
      name: 'User',
      email: 'same@example.com',
      password: '123456'
    })

    const options = {
      hostname: 'localhost',
      port: 3000,
      path: '/register',
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Content-Length': Buffer.byteLength(body)
      }
    }

    const req = http.request(options, (res) => {
      let data = ''
      res.on('data', (chunk) => data += chunk)
      res.on('end', () => {
        resolve({
          requestId: id,
          status: res.statusCode,
          body: JSON.parse(data)
        })
      })
    })

    req.on('error', reject)
    req.write(body)
    req.end()
  })
}

Promise.all(
  Array.from({ length: 20 }, (_, i) => sendRequest(i + 1))
)
.then((results) => {
  results.forEach((r) => {
    console.log(`request ${r.requestId} → ${r.status}`)
  })

  const created   = results.filter(r => r.status === 201).length
  const duplicate = results.filter(r => r.status === 409).length

  console.log(`\n201 created:   ${created}`)
  console.log(`409 duplicate: ${duplicate}`)
})
```

Inspect the output:

- How many `201` responses did you get? How many `409`?
- If you got more than one `201`, open `users.json` — what do you see inside it?
- If the JSON is broken or has duplicate entries, you have a race condition

If the race condition appeared, explain why it happened before fixing it:

- Two requests both passed the email check — how is that possible if the check reads the file?
- Write out the sequence of events step by step — what did request 1 do, what did request 2 do, and at what point did their paths overlap?

Fix it with a simple write lock — a boolean flag `isWriting` that queues incoming writes until the current one finishes. Run `flood.js` again. The result must be exactly one `201` and 19 `409` every single time.

---

### 6.10 — Reflection questions

Think through these as you go — not a required submission, just things worth sitting with once the code is working.

- You built `getBody(req)` manually. What is `express.json()` actually doing under the hood — is it fundamentally different from what you wrote?
- Restart the server. What happened to every logged-in user? Why? What does a real database solve that your file-based approach cannot?
- Every `fs.promises` call in 6.3 — when the file read is triggered, what happens to the main thread? The read operation gets handed off — where does it go? When the read finishes, a callback is ready to run — which queue does it get pushed into, and when does the event loop dequeue it and execute it?
- Walk through the race condition in 6.9 step by step at the event loop level. Why do two concurrent requests both get past the email check? At what point does the second request get dequeued and read the file — and why has the first request not written back yet at that moment?
- `crypto.createHash('sha256')` hashes the password. Why is this not safe enough for production? What is a salt and what is a work factor?
- You parsed the method, the path, and extracted `:id` manually in 6.2. What edge cases did you have to handle? What does Express's router give you on top of that?

---