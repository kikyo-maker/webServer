## 1. Abstract

The main objective of this experiment is to enable the server side to successfully receive requests sent by the client side, correctly parse the three basic methods **GET**, **HEAD**, and **POST**, as well as erroneous requests, and generate appropriate responses. The above functionality focuses on handling a single request. After completing the tasks in the **third and fourth weeks**, the server can support **HTTP parallel requests** and allow **multiple clients to connect concurrently**.

In terms of protocol design and implementation, this project enables students to become familiar with reading **Internet standard RFC documents** and implementing the corresponding protocols. By reproducing the classical **HTTP protocol**, students learn the design and implementation methods of **application-layer protocols**, as well as techniques for **concurrent design and implementation** at the application layer. After completing all four weeks of tasks, the project code is able to implement the basic functions of the **HTTP/1.1 protocol**, correctly parse and respond to multi-line client requests, and handle concurrent requests from multiple clients.

---

## 2. Task Requirement Analysis

Overall, according to the four-week task plan, the project is divided into four parts:

1. Implement the three basic methods **GET, HEAD, and POST**
2. Correctly parse client request packets and generate proper responses
3. Support **HTTP pipelining** (parallel HTTP requests)
4. Support **multiple clients accessing concurrently**

### 2.1 Week 1: Implement a Simple Echo Web Server

After receiving a client message containing multiple request lines, the server should correctly parse it and return a response message. Three situations should be handled:

1. **Echo:**
   If the server receives requests using **GET, HEAD, or POST**, it echoes the request back to the client, meaning the message is re-encapsulated and returned.

2. **Not Implemented:**
   If the client sends methods other than **GET, HEAD, or POST**, which are not implemented on the server, the server should return the response message:

   HTTP/1.1 501 Not Implemented\r\n\r\n

3. **Bad Format:**
   If the received client message has an incorrect format, the server should detect it and return the response message with error code **400**:

   HTTP/1.1 400 Bad request\r\n\r\n

---

### 2.2 Week 2: Implementation of HEAD, GET, and POST Methods

The server functionality is enhanced to correctly respond to **HTTP/1.1 request messages** and implement **persistent connections** for HEAD, GET, and POST according to **RFC 2616**, including:

1. If the server receives requests using **GET, HEAD, or POST**, it processes them according to RFC2616 and returns the corresponding response message.

2. Support four HTTP/1.1 error codes:
   **400, 404, 501, and 505**.
   The server must correctly identify client messages and return the appropriate response.

3. Properly manage the receiving buffer to avoid **buffer overflow** caused by overly long client requests.

4. Implement a **simplified logging module** to record formatted logs.

The response requirements are as follows:

For **GET/HEAD requests**, the response must contain:

HTTP/1.1 200 OK\r\n

Error responses:

RESPONSE_400 = "HTTP/1.1 400 Bad request\r\n\r\n"
RESPONSE_404 = "HTTP/1.1 404 Not Found\r\n\r\n"
RESPONSE_501 = "HTTP/1.1 501 Not Implemented\r\n\r\n"
RESPONSE_505 = "HTTP/1.1 505 HTTP Version not supported\r\n\r\n"

---

### 2.3 Week 3: Implementation of HTTP Concurrent Requests

Task requirements:

1. The server can continuously respond to multiple requests (**GET/HEAD/POST**) sent through the same **TCP connection**, meaning it supports **HTTP pipelining**.

2. The server processes pipelined HTTP requests **in the order specified by RFC2616**.

3. If one request in a pipeline is invalid and rejected, the server must still correctly identify and parse the subsequent requests arriving in the pipeline.

---

### 2.4 Week 4: Concurrent Handling of Multiple Clients

Task requirements:

When the server is waiting for the next request from one client, it should still be able to process requests from other clients simultaneously, enabling the server to handle **multiple concurrent client requests**.

---

## 3. Protocol Design

### 3.1 Overall Design

Based on the task requirements, the project design is divided into three modules:

1. **Request-Response Module**
2. **Logging Module**
3. **Concurrency Processing Module**

These modules are described below.

#### 3.1.1 Request-Response Module

This module first performs **lexical analysis** on the request information to build parsing rules and generate appropriate responses to client requests, including handling both correct and erroneous messages.

#### 3.1.2 Logging Module

This module records every interaction between the client and server, including **access time** and **access results**.

#### 3.1.3 Concurrency Processing Module

This module consists of two parts:

* **Pipelining concurrency**, where the server processes multiple requests from the same TCP connection.
* **Select-based concurrency**, which extends pipelining so that the server can respond to requests from **multiple clients simultaneously**.

---

### 3.2 Data Structure Design

According to **RFC2616**, various data structures are used to simulate HTTP request sending and receiving.

#### 3.2.1 Protocol Header

**Header Field — Request_header Structure**

The header field structure represents the header fields in an HTTP request, containing:

* header_name
* header_value

Both fields are defined as **char[4096]**.

**Protocol Header Information — Request Structure**

This structure stores detailed HTTP message information, including:

* http_version (HTTP protocol version, e.g., HTTP/1.0 or HTTP/1.1)
* http_method (request method such as HEAD, GET, POST)
* http_uri (requested resource address)
* headers (header field structure)
* header_count (number of header fields)

The first three attributes are **string types**, and the last one is an **integer**.

---

#### 3.2.2 Other Main Data Structures

**Server Request Address — addr Structure**

This structure includes:

* sin_family
* sin_addr
* sin_port

These fields represent the **IP address type**, **client address**, and **client port number** connecting to the server.

**Client Address Information Storage — hints Structure**

The client program defines a structure **hints**, including:

* ai_flags
* ai_socktype
* ai_family

This structure stores the client’s address information.

**Buffer for Request and Response Storage**

An array **Buffer** is used to store request messages and server responses such as **200 OK**.

The buffer size is **8192 bytes**, and requests exceeding this capacity will trigger an error.

---

### 3.3 Protocol Rule Design

#### 3.3.1 Request-Response Module

This part includes the implementation of **Week 1 and Week 2 tasks**.

**Lexical Parsing Rules**

The project uses **lex and yacc files (.l and .y)** to define parsing rules.

* **parse.l** converts messages into tokens based on lexical rules.
* **parser.y** defines grammar rules to analyze syntax.

Example grammar rule:

request_line: token t_sp text t_sp text t_crlf

which corresponds to a request line such as:

GET /~prs/15-441-F15/ HTTP/1.1

**Response Handling**

If the server receives valid **GET, HEAD, or POST** requests, it parses them and returns **200 OK**.

If errors occur, corresponding responses are returned:

* **400** – request syntax error
* **404** – file not found
* **501** – method not implemented
* **505** – unsupported HTTP version

---

#### 3.3.2 Logging Module

For every request, whether successful or erroneous, a **log entry** is generated.

Correct request log format:

Address + Time + Success Message

Error log format:

Time + Error Type + PID + Error Message

---

#### 3.3.3 Concurrency Processing Module

**Pipeline Concurrency**

The server processes multiple requests sent via the same TCP connection sequentially according to **RFC2616 pipelining rules**.

If one request fails, the server must still correctly parse subsequent requests.

**Select-based Concurrency**

The server can process requests from multiple clients simultaneously.

Constraints:

1. Maximum supported connections: **1024**
2. If one client pauses or sends incomplete data, other clients will **not be affected**.

---

## 4. Protocol Implementation

### 4.1 Implementation of the Simple Echo Web Server

#### 4.1.1 echo_server

The server first parses the request using the **parse function**, then checks whether the method is **GET, HEAD, or POST**, and determines the response accordingly.

#### 4.1.2 echo_client

The client opens a test command file using **fopen()**, reads its contents with **fseek()**, **rewind()**, and **fgets()**, and concatenates them into a message buffer.
The message is then sent to the server.

#### 4.1.3 Lexical Parsing

To support multi-line text parsing, the **request_header module** in parser.y is extended to recursively parse HTTP headers.

The new rule added is:

token ows t_colon ows text ows t_crlf request_header

The Makefile was also updated so that the **parse function** works correctly.

---

### 4.2 Implementation of HEAD, GET, and POST Methods

#### 4.2.1 Implementation of the Three Methods

**GET Method**

The server locates the requested file, reads its size and content, determines the file type, and constructs response fields such as **Content-Length** and **Content-Type**, returning **200 OK**.

If the requested resource does not exist, it returns **404 Not Found**.

**HEAD Method**

Similar to GET but returns only the **header information** without the message body.

**POST Method**

The server re-encapsulates the message and sends it back to the client using **send()**.

---

#### 4.2.2 Handling of Four Error Types

400 — request syntax error
404 — requested file not found
501 — unsupported method
505 — unsupported HTTP version

---

#### 4.2.3 Buffer Management and Disk Error Handling

The **yyerror module** clears excessively long request messages using **yylex_destroy()** to prevent buffer overflow.

Disk errors such as permission issues or missing files result in **404 responses**.

---

#### 4.2.4 Logging

A simplified logging module records access and error logs.

Logs include:

* timestamp
* process ID
* request information

Logs are appended to a file using **fopen() with "a+" mode**.

---

### 4.3 Implementation of HTTP Concurrent Requests

Pipeline processing is implemented using a **while loop** that processes multiple requests sequentially from the same TCP connection.

Each request is parsed, processed, and cleared from the buffer before the next request is handled.

---

### 4.4 Concurrent Handling of Multiple Clients

#### 4.4.1 Preparation

Two **fd_set** variables are initialized:

preSock
strSock

The server socket descriptor is added to **preSock**, and the maximum descriptor value is recorded.

---

#### 4.4.2 Loop Monitoring

The server continuously calls **select()** to detect readable sockets.

If the readable descriptor is the server socket, a new client connection is accepted.

Otherwise, the server reads data from the client socket and processes the request.

---

## 5. Experimental Results and Analysis

### 5.1 Echo Web Server Results

The server successfully parses client messages with multiple request lines and identifies **GET, HEAD, and POST** requests.

It can also correctly detect unsupported methods and return **501 responses**, as well as detect malformed requests and return **400 responses**.

---

### 5.2 Implementation of HEAD, GET, and POST

The server successfully implements:

* correct responses
* persistent connections
* request methods
* error handling
* buffer management
* logging

GET returns the requested resource,
HEAD returns only headers,
POST echoes the request.

---

### 5.3 HTTP Pipelining Results

The server successfully processes **20 pipelined requests** sent over the same TCP connection while maintaining correct order and handling errors appropriately.

---

### 5.4 Multi-Client Concurrency Results

The server successfully handles concurrent requests from multiple clients.

Performance tests were conducted with **1000 requests** and varying concurrency levels (10, 100, 1000).

#### Throughput (requests per second)

| Concurrency | Throughput |
| --- | --- |
| 10 | 2119.68 |
| 100 | 1681.80 |
| 1000 | 1845.65 |

The throughput initially decreases and then increases slightly as concurrency grows.

#### Average Time per Request

|Concurrency | Time per request |
|---|---|
|10 | 0.472|
|100 | 0.595|
|1000 | 0.542|

Average processing time generally increases with higher concurrency.

#### Transfer Rate

|Concurrency | Transfer Rate|
|---|---|
|10 | 2043.09|
|100 | 1621.03|
|1000 | 1778.96|

The transfer rate first decreases and then slightly increases.

Performance comparison shows that the **fourth-week server supporting concurrent clients performs significantly faster than the third-week version**, which does not support multi-client concurrency.
