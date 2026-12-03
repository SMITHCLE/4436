# Code walkthrough: which lines do which course concept

Use this in VS Code while presenting. Every line number below was checked against the current
`server.py` and `routes.py`. If you edit those files, the numbers shift, so re-check them first.

**The split to say out loud:** `server.py` is the **transport side** (sockets, TCP, threads, bytes off the wire).
`routes.py` is the **application side** (HTTP meaning: routing, status codes, headers, cookies, tokens).
That is the layered model from class, in two files.

---

## A. The 2-minute path (what you can actually show in the time)

Open `server.py` and click through these four places. Say the quoted lines.

| # | Go to | Say |
|---|---|---|
| 1 | `server.py` lines 155-164 (`main`) | "This is the whole socket lifecycle from class: `socket`, `bind`, `listen`, `accept`. `SOCK_STREAM` means TCP. `accept` returns a *new* socket per client, and I hand it to a new thread so the loop goes straight back to `accept`." |
| 2 | `server.py` lines 63-69 and 89-93 (`read_request`) | "TCP is a byte stream with no message boundaries, so one `recv` can return half a request. I loop until I see the blank line `\r\n\r\n`, then read exactly `Content-Length` more bytes for a POST body." |
| 3 | `routes.py` lines 63-79 (`build_response`) | "HTTP is just text. Status line, headers, blank line, body, built by hand as bytes. `Content-Length` tells the browser where the body ends." |
| 4 | `routes.py` lines 144-149 and 263-264 (`tier_for`, token) | "A new token per visit, logged to a file. The visit count decides the tier. That is how a stateless protocol gets memory." |

---

## B. Concept -> file -> lines (the full map)

### Transport layer and sockets (all `server.py`)

| Course concept | Lines | What the code does |
|---|---|---|
| Client-server model | 155-164 | The server waits on a known port; clients (browsers, curl) initiate. |
| Socket API | 155 `socket.socket(AF_INET, SOCK_STREAM)` | Creates the endpoint. `AF_INET` = IPv4 (network layer address family). `SOCK_STREAM` = TCP, reliable and ordered. |
| IP address | 42 `HOST = "0.0.0.0"` | "Listen on every network interface." `localhost` would only accept this machine. |
| Port number | 43, 154, 157 `bind((HOST, port))` | Port 8080 identifies this application on the machine (multiplexing). |
| TCP connection setup (3-way handshake) | 158 `listen(50)` | The OS does SYN, SYN-ACK, ACK for us and queues finished connections. 50 is the backlog. |
| One socket per client | 162 `accept()` | Returns a **new** connection socket; the listening socket stays open. |
| Socket option / TIME_WAIT | 156 `SO_REUSEADDR` | Lets us restart immediately instead of waiting for the old port to leave TIME_WAIT. |
| Byte stream, no message boundaries | 63-69 | Loop on `recv(4096)` until `\r\n\r\n`. Empty bytes from `recv` means the peer closed. |
| Message framing with `Content-Length` | 75-94 | Find the header, convert to `int`, read exactly that many body bytes. |
| Connection teardown | 147 `conn.close()` | Sends FIN. One request per connection (non-persistent HTTP). |
| Concurrency | 164 `Thread(...).start()` | One thread per connection, so one slow client cannot block the rest. |
| Timeouts | 46, 121 `settimeout(10)` | A client that stalls is dropped after 10 s so it cannot hold a thread forever. |
| Shared-state safety | `routes.py` 57, 106-108 | A `Lock` around log writes so two threads cannot interleave a line. |

### Application layer: HTTP (mostly `routes.py`)

| Course concept | Lines | What the code does |
|---|---|---|
| Request format (request line, headers, blank line, body) | `server.py` 97-113 | Splits on `\r\n`, takes `METHOD TARGET VERSION`, builds a header dict. |
| Header names are case-insensitive | `server.py` 112 `.lower()` | Normalises names so `Content-Length` and `content-length` match. |
| URL = path + query string | `server.py` 105-106 | `urlsplit` separates `/deals` from `?token=...`; `unquote` decodes `%20`. |
| Methods GET, POST, HEAD | `routes.py` 308-325 | Dispatcher. HEAD = run GET, then drop the body (309-312). |
| 405 Method Not Allowed + `Allow` header | `routes.py` 318, 321 | Wrong method on a known path. |
| Status codes | `routes.py` 23-32 (`REASONS`) | Table used by the status line at 77. See the status code table below. |
| Response format | `routes.py` 63-79 | `HTTP/1.1 200 OK` + headers + blank line + body. |
| `Content-Type` / MIME | `routes.py` 35-46 and 184 | Extension picks the type. This is why PNG and JPG images display instead of showing as text. |
| `Content-Length`, `Connection: close`, `Date`, `Server` headers | `routes.py` 68-74 | Standard response headers, added to every response. |
| HTML form POST | `routes.py` 236-239 (`parse_form`), 254-270 | Body is `name=Ann&email=ann%40x.com`; `parse_qs` decodes it. |
| Pretty URLs | `routes.py` 156-159 | `/` -> `index.html`, `/deals` -> `deals.html`. |

### Status codes: where each one comes from

| Code | Meaning | Lines | Demo trigger |
|---|---|---|---|
| 200 OK | Success | `routes.py` 184, 233, 267, 295 | Normal page |
| 304 Not Modified | Cached copy still good, no body | `routes.py` 178 | `curl -i -H "If-Modified-Since: ..."` |
| 400 Bad Request | Malformed request or form | `server.py` 129; `routes.py` 260 | Subscribe with no email |
| 403 Forbidden | Understood but not allowed | `routes.py` 229 (deals), 280 (unknown email login) | `/deals` with no token |
| 404 Not Found | No such file | `routes.py` 164, 168 | `/nope` |
| 405 Method Not Allowed | Wrong method for path | `routes.py` 318, 321 | `curl -X DELETE` |
| 413 Payload Too Large | Over size limit | `server.py` 71, 87, 132 | Oversized body |
| 500 Internal Server Error | Bug in a handler | `server.py` 137-139 | Not triggered on purpose |

### State on a stateless protocol

| Course concept | Lines | What the code does |
|---|---|---|
| HTTP is stateless | whole design | Each request is independent, so we add our own memory. |
| Token (query string) | `routes.py` 263 `secrets.token_urlsafe(16)`; 266 link; 225-226 reads `?token=` | Random, unguessable. Issued at subscribe and **again at every login** (289). |
| Cookie (Set-Cookie / Cookie) | `routes.py` 216-218 set, 207-213 read, 270 and 298 sent, 226 fallback | Browser sends the session back automatically. `HttpOnly` and `SameSite=Lax` flags. |
| Token validation | `routes.py` 129-136 | `compare_digest` is constant-time, so timing cannot leak the token. |
| Persistent record | `routes.py` 97-108 `log_visit` | One JSON line per visit in `subscribers.log`: time, event, name, email, token. |
| Reward tiers | `routes.py` 52-54, 139-149, 188-204, 291 | Visit count -> new (1), returning (2-3), frequent (4+). |

### Web caching (`routes.py` 170-185)

The server sends `Last-Modified` on every static file (172-173). When the browser asks again with
`If-Modified-Since` (174), we compare times (177) and, if unchanged, reply **304 with no body** (178).
This saves bandwidth, which is the point of HTTP caching.

### Security (concept: never trust the client)

| Risk | Lines | Defence |
|---|---|---|
| Path traversal (`GET /../server.py`) | `routes.py` 161-168 | `realpath` + `commonpath`: the resolved file must stay inside `public/`. |
| Null-byte filename trick | `routes.py` 163 | Rejected with 404. |
| Script injection (XSS) | `routes.py` 191, 268-269, 296 | `html.escape` on every name/email echoed back. |
| Resource exhaustion | `server.py` 44-46, 70-71, 86-87 | Header, body, and time limits. |
| Token leakage in logs | `server.py` 141-142 | Logs the path only, not the query string. |
| Bypass via `/deals.html` | `routes.py` 50 | Both spellings are protected. |
| Handler crash | `server.py` 128-139, 144-147 | Errors become 400/413/500 responses; `finally` always closes the socket. |

---

## C. Demo step -> the code that runs

Say one line per step while the audience watches the terminal.

1. **Load the home page.** "One page, several connections: HTML, CSS, logo. Each is its own TCP connection and its own `accept` (162) and thread (164)." Point at the terminal lines.
2. **`/deals` with no token -> 403.** `serve_deals`, `routes.py` 225-229: no token, `find_by_token` returns `None`, we send the 403 page.
3. **`/nope` -> 404.** `serve_static`, `routes.py` 164-168: the file does not exist inside `public/`.
4. **Subscribe (POST).** `read_request` reads the body by `Content-Length` (89-93); `handle_subscribe` (254-270) validates, makes the token (263), logs it (264), sets the cookie (270).
5. **Click the token link -> deals with images.** `serve_deals` finds the token, builds the tier banner (232-233). Each image is another GET answered by `serve_static` with `Content-Type: image/png` (184).
6. **Log in again, repeatedly.** `handle_login` (273-298) adds a log line and a **new token** each time; the count (291) moves new -> returning -> frequent (`tier_for`, 144-149).
7. **Open `subscribers.log`.** "This is the visit record. It is also the token database: `find_by_token` (129-136) scans it."
8. **Optional: 304 with curl.** `serve_static` 170-180.

---

## D. Likely questions, with the line to point at

| Question | Answer and where |
|---|---|
| Why does `accept` return a new socket? | The listening socket must stay free for new clients; each connection needs its own socket pair. `server.py` 162. |
| Why loop on `recv`? | TCP is a stream: one `recv` may return part of a request or several. `server.py` 63-69. |
| Why `Content-Length`? | It frames the body, because TCP gives no message boundary. `server.py` 75-94 and `routes.py` 70. |
| TCP or UDP, and why? | TCP (`SOCK_STREAM`, line 155). HTTP needs reliable, ordered delivery. UDP would be `SOCK_DGRAM`. |
| What does `listen(50)` do? | Backlog: up to 50 completed handshakes can wait for `accept`. Line 158. |
| 403 vs 404? | 403: the server understood and refuses. 404: nothing there. `routes.py` 229 vs 168. |
| Why a new token each login? | Each visit is a separate session and gets its own log line. `routes.py` 289. |
| Token in the URL is risky, why use it? | The assignment asked for a query token. I also set a cookie (216-218) and call out the leak risk as a known limit. |
| Why threads and not async? | Simplest model that shows concurrency. It will not scale to thousands of clients; that is a stated limit. |
| Why not HTTPS? | TLS is a layer between TCP and HTTP. Out of scope; a production version would add it. |
| What if two threads write the log at once? | The lock at `routes.py` 57 and 106 prevents interleaved lines. |
| Persistent connections? | Not used. `Connection: close` (`routes.py` 71, `server.py` 147). HTTP/1.1 allows keep-alive; skipped for simplicity. |

---

## E. Concepts from class that this project does not use (say it before they ask)

- **UDP / DNS / real routing:** HTTP uses TCP. DNS is not needed because we use `localhost`. The OS and network handle IP routing.
- **HTTPS / TLS:** a separate layer, not built.
- **Persistent connections, pipelining, HTTP/2:** skipped on purpose to keep the parser readable.
- **Database:** a log file is used so the data is easy to show live.
