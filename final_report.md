# Design and Implementation of a Web Server

> - Course: Computer Networking
> - April, 2022
> - CoIC, TJU

## 1. Abstract

The main objective of this experiment is to enable the server side to successfully receive requests sent by the client side, correctly parse the three basic methods **GET**, **HEAD**, and **POST**, as well as erroneous requests, and generate appropriate responses. The above functionality focuses on handling a single request. After completing the tasks in the **third and fourth weeks**, the server can support **HTTP parallel requests** and allow **multiple clients to connect concurrently**.

In terms of protocol design and implementation, this project enables students to become familiar with reading **Internet standard RFC documents** and implementing the corresponding protocols. By reproducing the classical **HTTP protocol**, students learn the design and implementation methods of **application-layer protocols**, as well as techniques for **concurrent design and implementation** at the application layer. After completing all four weeks of tasks, the project code is able to implement the basic functions of the **HTTP/1.1 protocol**, correctly parse and respond to multi-line client requests, and handle concurrent requests from multiple clients.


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
   ```
   HTTP/1.1 501 Not Implemented\r\n\r\n
   ```
3. **Bad Format:**
   If the received client message has an incorrect format, the server should detect it and return the response message with error code **400**:
   ```
   HTTP/1.1 400 Bad request\r\n\r\n
   ```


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
```
HTTP/1.1 200 OK\r\n
```
Error responses:
```
RESPONSE_400 = "HTTP/1.1 400 Bad request\r\n\r\n"
RESPONSE_404 = "HTTP/1.1 404 Not Found\r\n\r\n"
RESPONSE_501 = "HTTP/1.1 501 Not Implemented\r\n\r\n"
RESPONSE_505 = "HTTP/1.1 505 HTTP Version not supported\r\n\r\n"
```


### 2.3 Week 3: Implementation of HTTP Concurrent Requests

Task requirements:

1. The server can continuously respond to multiple requests (**GET/HEAD/POST**) sent through the same **TCP connection**, meaning it supports **HTTP pipelining**.

2. The server processes pipelined HTTP requests **in the order specified by RFC2616**.

3. If one request in a pipeline is invalid and rejected, the server must still correctly identify and parse the subsequent requests arriving in the pipeline.



### 2.4 Week 4: Concurrent Handling of Multiple Clients

Task requirements:

When the server is waiting for the next request from one client, it should still be able to process requests from other clients simultaneously, enabling the server to handle **multiple concurrent client requests**.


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


### 3.2 Data Structure Design

According to **RFC2616**, various data structures are used to simulate HTTP request sending and receiving.

#### 3.2.1 Protocol Header

**Header Field — Request_header Structure**

The header field structure represents the header fields in an HTTP request, containing:

* header_name
* header_value

Both fields are defined as `char[4096]`.

**Protocol Header Information — Request Structure**

This structure stores detailed HTTP message information, including:

* http_version (HTTP protocol version, e.g., HTTP/1.0 or HTTP/1.1)
* http_method (request method such as HEAD, GET, POST)
* http_uri (requested resource address)
* headers (header field structure)
* header_count (number of header fields)

The first three attributes are **string types**, and the last one is an **integer**.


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


### 3.3 Protocol Rule Design

#### 3.3.1 Request-Response Module

This part includes the implementation of **Week 1 and Week 2 tasks**.

**Lexical Parsing Rules**

The project uses **lex and yacc files (.l and .y)** to define parsing rules.

* **parse.l** converts messages into tokens based on lexical rules.
* **parser.y** defines grammar rules to analyze syntax.

<img width="1121" height="462" alt="image" src="https://github.com/user-attachments/assets/8381b065-3f78-4f85-bbe5-f86d889159a9" />

Example grammar rule:
```
request_line: token t_sp text t_sp text t_crlf
```
which corresponds to a request line such as:
```
GET /~prs/15-441-F15/ HTTP/1.1
```
**Response Handling**

If the server receives valid **GET, HEAD, or POST** requests, it parses them and returns **200 OK**.

If errors occur, corresponding responses are returned:

* **400** – request syntax error
* **404** – file not found
* **501** – method not implemented
* **505** – unsupported HTTP version


#### 3.3.2 Logging Module

For every request, whether successful or erroneous, a **log entry** is generated.

Correct request log format:

```
Address + Time + Success Message
```

Error log format:

```
Time + Error Type + PID + Error Message
```


#### 3.3.3 Concurrency Processing Module

**Pipeline Concurrency**

The server processes multiple requests sent via the same TCP connection sequentially according to **RFC2616 pipelining rules**.

If one request fails, the server must still correctly parse subsequent requests.

**Select-based Concurrency**

The server can process requests from multiple clients simultaneously.

Constraints:

1. Maximum supported connections: **1024**
2. If one client pauses or sends incomplete data, other clients will **not be affected**.


## 4. Protocol Implementation

### 4.1 Implementation of the Simple Echo Web Server

#### 4.1.1 echo_server

The server first parses the request using the **parse function**, then checks whether the method is **GET, HEAD, or POST**, and determines the response accordingly.

<img width="894" height="728" alt="image" src="https://github.com/user-attachments/assets/f3ac1d2a-220d-446a-9f2e-80990d2798cd" />

#### 4.1.2 echo_client

The client opens a test command file using **fopen()**, reads its contents with **fseek()**, **rewind()**, and **fgets()**, and concatenates them into a message buffer. The message is then sent to the server.

<img width="805" height="768" alt="image" src="https://github.com/user-attachments/assets/ed66b3c0-4c54-4848-851f-49f2a93f0c65" />

#### 4.1.3 Lexical Parsing

To support multi-line text parsing, the **request_header module** in parser.y is extended to recursively parse HTTP headers.

The new rule added is:

```
token ows t_colon ows text ows t_crlf request_header
```

The Makefile was also updated so that the **parse function** works correctly.

### 4.2 Implementation of HEAD, GET, and POST Methods

<img width="764" height="852" alt="image" src="https://github.com/user-attachments/assets/7528e5af-2fae-436a-a5f9-86b49cc42961" />

#### 4.2.1 Implementation of the Three Methods

**GET Method**

The server locates the requested file, reads its size and content, determines the file type, and constructs response fields such as **Content-Length** and **Content-Type**, returning **200 OK**.

If the requested resource does not exist, it returns **404 Not Found**.

**HEAD Method**

Similar to GET but returns only the **header information** without the message body.

**POST Method**

The server re-encapsulates the message and sends it back to the client using **send()**.



#### 4.2.2 Handling of Four Error Types

- 400 — request syntax error
- 404 — requested file not found
- 501 — unsupported method
- 505 — unsupported HTTP version


#### 4.2.3 Buffer Management and Disk Error Handling

The **yyerror module** clears excessively long request messages using **yylex_destroy()** to prevent buffer overflow. Disk errors such as permission issues or missing files result in **404 responses**.

#### 4.2.4 Logging

A simplified logging module records access and error logs.

Logs include:

* timestamp
* process ID
* request information

Logs are appended to a file using **fopen() with "a+" mode**.

### 4.3 Implementation of HTTP Concurrent Requests

Pipeline processing is implemented using a **while loop** that processes multiple requests sequentially from the same TCP connection.

Each request is parsed, processed, and cleared from the buffer before the next request is handled.

<img width="616" height="828" alt="image" src="https://github.com/user-attachments/assets/ecd0d7f4-b748-48d7-af57-f4778d87bfd7" />


### 4.4 Concurrent Handling of Multiple Clients

#### 4.4.1 Preparation

Two **fd_set** variables are initialized:

- preSock
- strSock

The server socket descriptor is added to **preSock**, and the maximum descriptor value is recorded.

#### 4.4.2 Loop Monitoring

The server continuously calls **select()** to detect readable sockets.

If the readable descriptor is the server socket, a new client connection is accepted.

Otherwise, the server reads data from the client socket and processes the request.

<img width="571" height="968" alt="image" src="https://github.com/user-attachments/assets/35bf3d8e-b58f-4bcb-9194-653fb4a13850" />

## 5. Experimental Results and Analysis

### 5.1 Echo Web Server Results

Task 1: Correctly parse client messages (containing multiple request lines), identify GET, HEAD, POST, and return (echo) to the client.

<img width="864" height="324" alt="image" src="https://github.com/user-attachments/assets/79f270b9-ee0c-49e2-a7d1-80efb0decfa3" />

<img width="865" height="283" alt="image" src="https://github.com/user-attachments/assets/d2ad487c-a615-4ddb-9a52-eda92bdf15a0" />

<img width="865" height="280" alt="image" src="https://github.com/user-attachments/assets/88d57a7d-1b9d-4722-ba9e-4305f23f35ac" />

The above shows the results of successful parsing. From top to bottom, they are GET, host, and POST. Taking the first GET line as an example:
```
request_line: token t_sp text t_sp text t_crlf
```
This is the syntax for parsing the first line. The second line and subsequent lines follow the pattern: request_header: token ows t_colon ows text ows t_crlf. This structure consists of token, space, colon, space, text, space, and carriage return/line feed.

The sending end transmitted a multi-line text and received a successful response.

Task 2: Correctly parse client messages, identify methods other than GET, HEAD, or POST, and return a 501 response code.

<img width="865" height="206" alt="image" src="https://github.com/user-attachments/assets/513d6323-763e-4d85-b308-d01e7ffedbc4" />

Task 3: Correctly parse client messages, identify at least five types of format errors, and return a 400 response code.

<img width="864" height="145" alt="image" src="https://github.com/user-attachments/assets/7cb12fc8-6e09-4be5-a733-c53a6b28214a" />

### 5.2 Implementation of HEAD, GET, and POST

The server successfully fulfilled the requirements of the second week, with the ability to achieve correct response, persistent connection, three methods, five errors, managing buffers and read and write errors, logging, and more.

#### 5.2.1 GET and Post method implementation
(1) GET method: As shown in Figure 5-6, the required URL is successfully returned using the GET method.
 
<img width="738" height="555" alt="image" src="https://github.com/user-attachments/assets/ddb38be4-acd7-4896-a29c-6dc88292bd2a" />

(2) Head method: As shown in Figure 5-7, the head information is successfully returned.

<img width="734" height="433" alt="image" src="https://github.com/user-attachments/assets/315d7700-5400-4ec0-b2c3-286759548240" />

(3) Post method: Successfully implement echo as required, as shown in Figure 5-8.

<img width="696" height="438" alt="image" src="https://github.com/user-attachments/assets/ca62cfdc-d778-459b-9bfb-82871a8aae08" />

#### 5.2.2 Return of Error Requests

(1) 400 error: Verify that the message syntax is wrong, as shown in Figure 5-9.   
 
<img width="716" height="268" alt="image" src="https://github.com/user-attachments/assets/ab2961d8-2dca-4426-98bf-7bdfb6168e17" />

(2) 404 error: The verification server could not find the request resource error, as shown in Figure 5-10.
 
<img width="710" height="291" alt="image" src="https://github.com/user-attachments/assets/3d4d5da8-88f7-4470-8b58-68854afd93fa" />

(3) 501 error: As shown in Figure 5-11, the verification invalidation application error is successful.
 
<img width="806" height="376" alt="image" src="https://github.com/user-attachments/assets/52fe7ba2-fda9-4c83-ae91-dd31da2fbffe" />

(4) 505 error: Verify that the application agreement version is incorrect and successful, as shown in Figure 5-12.
 
<img width="798" height="375" alt="image" src="https://github.com/user-attachments/assets/2c29dd72-cd02-4a32-a476-1203878bd324" />

#### 5.3.3 Log implementation
The following is a screenshot of part of the log. After making several requests, you can see that the log automatically generates a record, as shown in Figure 5-13.

<img width="799" height="221" alt="image" src="https://github.com/user-attachments/assets/7a76d069-0101-4a18-bf97-f38f9f259370" />


### 5.3 HTTP Pipelining Results

The server successfully fulfilled the requirements of the third week, and was able to continuously respond to multiple requests sent by clients using the same TCP connection at the same time, that is, HTTP pipelining. Require the server to  process concurrent HTTP  requests in the order specified by RFC2616. At the same time, for concurrent HTTP requests, if the server thinks one of the requests is wrong and ban the request, the server needs to be able to correctly identify and resolve the next request that is arriving concurrently. 

Experimental results display:

<img width="782" height="438" alt="image" src="https://github.com/user-attachments/assets/c88b2c06-de19-4a85-b471-2298f92d45e9" />

<img width="778" height="542" alt="image" src="https://github.com/user-attachments/assets/f6efb791-6e2a-4832-ac87-a70c800ff5af" />

<img width="865" height="301" alt="image" src="https://github.com/user-attachments/assets/8af19da2-8c55-48ad-ba1f-1a9188c13ee2" />

### 5.4 Multi-Client Concurrency Results

The server successfully handles concurrent requests from multiple clients.

Performance tests were conducted with **1000 requests** and varying concurrency levels (10, 100, 1000).

#### 5.4.1 Throughput (requests per second)

| Concurrency | Throughput |
| --- | --- |
| 10 | 2119.68 |
| 100 | 1681.80 |
| 1000 | 1845.65 |

The throughput initially decreases and then increases slightly as concurrency grows.

#### 5.4.2 Average Time per Request

|Concurrency | Time per request |
|---|---|
|10 | 0.472|
|100 | 0.595|
|1000 | 0.542|

Average processing time generally increases with higher concurrency.

#### 5.4.3 Transfer Rate

|Concurrency | Transfer Rate|
|---|---|
|10 | 2043.09|
|100 | 1621.03|
|1000 | 1778.96|

The transfer rate first decreases and then slightly increases.

#### 5.4.4 Week 3 and Week 4 Server Performance Comparison Test

<img width="736" height="336" alt="image" src="https://github.com/user-attachments/assets/ace80f73-80e9-4ab8-85b2-36545cc713c6" />

As can be seen from the above figure, Apach takes 321ms for 1000 requests; For 10 requests, Siege took 1.03s. With a large gap in the number of requests, the server implemented in the third week (which does not support concurrent clients) is still tested by orders of magnitude slower than the server implemented in the fourth week (which supports concurrent clients).

## 6. Summary

In this experiment, the classic HTTP protocol is reproduced, some simple design and implementation methods of application layer protocols are mastered, and the concurrent design and implementation technology of simple application layer protocols is mastered. Learn more about the HTTP protocol: HTTP Hypertext Transfer Protocol, the heart of the Web.

HTTP is implemented by two programs: a client program and a server program. A web page is made up of objects, an object is just a file, such as an HTML file, a JPEG graphic, and they can be addressed by URL address. Most pages contain an HTML base file and several references.

The URL address consists of two parts: the hostname of the server where the object is stored + the path name of the object. HTTP uses TCP as its underpinning shipping protocol. The HTTP client initiates a TCP connection to the server, and once the connection is established, the browser and server process can access the TCP through the socket interface. The customer sends an HTTP request packet to its socket and accepts an HTTP response packet from his socket interface. The server receives HTTP request packets from its socket interface and sends HTTP response packets from its socket interface. 

### 6.1 Problems encountered in the experiment

1. Various problems encountered in the environment configuration. Our group uses a solution that installs docker on their own Linux virtual machine and then operates on the initial code. When configuring the environment, various problems such as virtual machine crashes and image file path errors are encountered. Finally, it was solved by consulting the information on the Internet.
2. In the writing and implementation of specific code, the deepest experience is that you are not familiar with the specific internal details, which leads to a feeling of powerlessness in the process of debugging. Especially the timeout reached error that is always encountered starting from the third Monday of the play. This is due to the time overflow due to the nesting of multiple layers of loops in the server file, which does not meet the required performance. After discussion with classmates, the function was reconstructed, and finally the problem was solved.
3. Due to the lack of team project programming experience, there is a lack of a systematic grasp of the project as a whole.
    
### 6.2 Impressions of the completion of the experiment

This trial is the first time we have learned about the Internet. Previous courses have never exposed the Internet to knowledge. This is also the first time we have worked on a project task in a group.

After this socket programming, we have also gained a lot, practical ability, teamwork, communication ability, project completion ability, etc., and hope to start in turn, the understanding of computer networks and network programming has reached a higher level, and the code ability has made great progress.

Finally, I would like to point out that I would like to thank the teacher and the two teaching assistants for not only providing us with socket programming tasks that can fully exercise our abilities. Moreover, the teaching assistants not only gave detailed explanations before the weekly tasks, but also put forward various valuable suggestions for our experimental reports, especially our group is not familiar with the functions of the wisdom tree group, and the teaching assistants are troubled to provide us with solutions.

