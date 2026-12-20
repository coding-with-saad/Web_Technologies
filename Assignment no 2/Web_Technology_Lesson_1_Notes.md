# Web Technology Lab -- Lesson 1 Notes

## Introduction to Web Technology

**Preparation source:** Web Technology Theory Assignment #2, Part 1 --
Task 1\
**Purpose:** Exam revision for MCQs, True/False, Fill in the blanks, and
viva.

------------------------------------------------------------------------

## 1. Internet vs World Wide Web (WWW)

### Internet

The Internet is a global network of interconnected computers and devices
that communicate with each other.

**Examples:** Email, online gaming, WhatsApp messaging, and websites use
the Internet.

### World Wide Web (WWW)

The World Wide Web is a collection of interconnected web pages and
resources that users access through web browsers over the Internet.

**Examples:** Google, YouTube, Wikipedia, and university websites.

### Difference

  -----------------------------------------------------------------------
  Internet                            World Wide Web
  ----------------------------------- -----------------------------------
  A global network of connected       A collection of linked web pages
  devices.                            and resources.

  It is the underlying network        It is a service that operates over
  infrastructure.                     the Internet.

  Supports services such as email,    Mainly provides access to websites
  gaming, and the Web.                and web resources.

  Broader concept.                    A part of the Internet.
  -----------------------------------------------------------------------

**Remember:** The Web uses the Internet, but the Internet is not only
the Web.

**Exam definitions** - **Internet:** A global network of interconnected
computers and devices that communicate with each other. - **WWW:** A
collection of interconnected web pages and resources accessed through
the Internet using web browsers.

------------------------------------------------------------------------

## 2. Fundamental Concepts of the WWW

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Web page                            A single document/page on the Web.

  Website                             A collection of related web pages
                                      and resources.

  Homepage                            The main or introductory page of a
                                      website.

  Web browser                         Software used to access and display
                                      web pages.

  URL                                 The address of a web resource.

  HTTP                                A protocol used for communication
                                      between web clients and servers.

  Hyperlink                           A clickable reference that takes a
                                      user to another resource or
                                      location.

  Web server                          Software/computer that receives
                                      requests and serves web resources.
  -----------------------------------------------------------------------

**Example:** When you open `https://www.google.com`: - Chrome is the
browser. - `https://www.google.com` is the URL. - Google is the
website. - The page displayed is a web page. - Google's web
infrastructure responds to the browser's request.

------------------------------------------------------------------------

## 3. Client--Server Architecture

### Client

A client is a device or application that sends a request to a server. A
web browser is a common example.

### Server

A server receives client requests, processes them, and sends responses.

### How it works

1.  The browser sends a request.
2.  The server receives and processes it.
3.  The server may communicate with a database.
4.  The server sends a response.
5.  The browser displays the result.

### Simple diagram

``` text
             Request
Browser --------------------> Web Server
(Client)                       |
                               | Query / Update
                               v
                            Database
                               |
                               | Data/result
                               v
Browser <------------------ Web Server
             Response
```

**Exam definition:** Client-server architecture is a computing model in
which a client sends requests to a server, and the server processes
those requests and returns responses.

**Remember:** Client = request sender; Server = request processor and
response sender; Database = stores and retrieves data.

------------------------------------------------------------------------

## 4. Frontend, Backend, and Database

  -----------------------------------------------------------------------
  Component               Main responsibility     Examples
  ----------------------- ----------------------- -----------------------
  Frontend                Displays the user       HTML, CSS, JavaScript,
                          interface and handles   React
                          user interaction.       

  Backend                 Handles application     Node.js, Express
                          logic, validation, and  
                          requests.               

  Database                Stores and retrieves    MongoDB, MySQL
                          application data.       
  -----------------------------------------------------------------------

### University portal example

-   **Frontend:** Login form, student dashboard, and results screen.
-   **Backend:** Checks login details and applies application rules.
-   **Database:** Stores student records, password hashes, courses, and
    results.

**Communication flow:**

``` text
User → Frontend → Backend → Database
User ← Frontend ← Backend ← Database
```

The frontend normally communicates with the backend; the backend
accesses the database and returns an appropriate result.

------------------------------------------------------------------------

## 5. Browser Request Lifecycle

**Question:** Describe the complete lifecycle of a browser request,
starting from entering a URL until the webpage is displayed.

Example: A user enters `https://www.youtube.com` in a browser.

1.  **URL Entry:** The user enters a URL in the browser.
2.  **DNS Lookup:** DNS resolves the domain name to an IP address.
3.  **TCP Connection:** The browser establishes a transport connection
    with the server (for HTTP/1.1 or HTTP/2 over TCP).
4.  **TLS Handshake:** For HTTPS, TLS negotiates a secure connection and
    verifies the server's certificate.
5.  **HTTP Request:** The browser sends an HTTP request to the server.
6.  **Server Processing:** The server processes the request and may
    retrieve data from a database or other services.
7.  **HTTP Response:** The server returns a status code, headers, and
    usually a response body (for example, HTML).
8.  **Browser Rendering:** The browser processes HTML, CSS, and
    JavaScript, loads required resources, and displays the page.

**Quick sequence:**

``` text
Enter URL
   ↓
DNS Lookup (domain → IP address)
   ↓
Connection setup (TCP; TLS for HTTPS)
   ↓
HTTP Request
   ↓
Server Processing
   ↓
HTTP Response
   ↓
Browser parses and renders the page
```

**Important accuracy note:** Modern HTTP can also use HTTP/3 over QUIC
rather than TCP. For a basic exam explanation, the TCP + TLS sequence is
commonly used for HTTP/1.1 and HTTP/2.

------------------------------------------------------------------------

## 6. Important Web Technologies and Protocols

  -----------------------------------------------------------------------
  Technology                          Role
  ----------------------------------- -----------------------------------
  DNS                                 Resolves domain names to IP
                                      addresses.

  TCP/IP                              Provides network communication; IP
                                      handles addressing/routing and TCP
                                      provides reliable, ordered
                                      delivery.

  HTTP                                Defines request/response
                                      communication between clients and
                                      servers.

  HTTPS                               HTTP protected by TLS to provide
                                      encryption, integrity, and server
                                      authentication.

  Web server                          Receives requests and serves web
                                      content or forwards requests to
                                      application code.

  Browser                             Requests, interprets, and displays
                                      web resources.
  -----------------------------------------------------------------------

### One-line memory tips

-   **DNS:** Domain name → IP address.
-   **IP:** Addressing and routing packets.
-   **TCP:** Reliable, ordered data delivery.
-   **HTTP:** Web request and response.
-   **HTTPS:** HTTP secured with TLS.
-   **Browser:** Displays web pages.
-   **Web server:** Handles/serves web requests.

------------------------------------------------------------------------

## 7. Important Exam Differences

### Frontend vs Backend

  -----------------------------------------------------------------------
  Frontend                            Backend
  ----------------------------------- -----------------------------------
  User-facing part of an application. Server-side part of an application.

  Handles presentation and            Handles logic, processing, and data
  interaction.                        access.

  Example: React.                     Example: Node.js and Express.
  -----------------------------------------------------------------------

### Website vs Web Page

  Website                                  Web Page
  ---------------------------------------- --------------------------
  Collection of related pages/resources.   A single page/document.
  Example: A university portal.            Example: Its login page.

### Browser vs Web Server

  -----------------------------------------------------------------------
  Browser                             Web server
  ----------------------------------- -----------------------------------
  Client-side application.            Server-side software/computer.

  Sends requests and displays         Receives requests and serves
  responses.                          responses.

  Example: Chrome.                    Example: Nginx or Apache HTTP
                                      Server.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 8. Viva Questions with Short Answers

**Q1. What is the Internet?**\
The Internet is a global network of interconnected computers and
devices.

**Q2. What is the WWW?**\
The WWW is a collection of linked web pages and resources accessed over
the Internet.

**Q3. Is the Internet the same as the WWW?**\
No. The Web is one service that operates over the Internet.

**Q4. What is a URL?**\
A URL is the address used to locate a resource on the Web.

**Q5. What is DNS?**\
DNS resolves a human-readable domain name into an IP address.

**Q6. What is client-server architecture?**\
It is a model in which a client sends requests and a server processes
them and returns responses.

**Q7. What is the role of a database?**\
It stores and retrieves application data.

**Q8. What is the difference between HTTP and HTTPS?**\
HTTPS uses TLS to protect HTTP communication through encryption and
integrity protection, and it authenticates the server.

**Q9. What happens after entering a URL?**\
The browser resolves the domain, establishes the required connection,
sends a request, receives a response, and renders the page.

**Q10. What is the difference between frontend and backend?**\
Frontend is the user-facing interface; backend handles server-side logic
and data operations.

------------------------------------------------------------------------

## 9. Quick Self-Revision Checklist

Before moving to Lesson 2, make sure you can: - \[ \] Define Internet
and WWW. - \[ \] Explain why the Internet and WWW are not the same. - \[
\] Define web page, website, homepage, URL, browser, and web server. -
\[ \] Explain client-server architecture and draw its diagram. - \[ \]
Differentiate frontend, backend, and database. - \[ \] Explain the
browser request lifecycle in the correct order. - \[ \] State the roles
of DNS, TCP/IP, HTTP, HTTPS, browser, and web server.

------------------------------------------------------------------------

## 10. Test Result

The first in-chat Lesson 1 practice test contained 8 MCQs. The submitted
answers were all correct.

**Score: 8/8 (100%)**

This is a good start. Continue practising harder, scenario-based
questions so that you can apply the concepts rather than only memorize
definitions.

------------------------------------------------------------------------

**Source alignment:** These notes cover the Lesson 1 concepts from
Assignment #2, Part 1, Task 1: modern web ecosystem and architecture,
browser request lifecycle, DNS, TCP/IP, HTTP/HTTPS, web servers,
browsers, and frontend/backend/database communication.
