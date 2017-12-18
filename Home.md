## Summary

Powershell has simple commands to administer Active Directory, Exchange Mail, Office 365. Because Active Directory is typically the central component in Identity Management, it is the obvious choice for identity and access management. It has drivers to query and update databases, and is an adequate programming language. If you run a service under a userid with administrative permission and configure Azure and Oracle passwords it can provide a powerful tool for creating, updating, and deleting various types of user accounts.

While the Powershell code can run on an adminitrator's desktop, frequently you want to allow less privileged users to trigger changes. The traditional solution has been to run a Web Service under a privileged account, and have end users connect over the Web and authenticate using a protocol like CAS. Powershell is not, however, designed to operate under a Web Server. You can run it as a CGI, but there is a delay at startup as you load modules and connect to services, and adding a 10 or 15 second delay before it can respond is not suitable for most Web services. 

Fortunately, Microsoft Windows provides an "server free" way to load and initialize a program, then allow it to receive a Web request, process it, generate a response, and then wait for the next request. This is provided by the http.sys driver in the Kernel and the .NET HttpListener class object created by the Powershell script.

## Background

Traditional Web Servers like Tomcat, JBoss, and Apache run on both Windows and Linux. They use the Socket interface to bind to one or more combinations of IP address and port number. This approach, however, reserves a port for only one application. So if Apache is using Port 80, then Tomcat on the same machine has to use Port 8080.

If you want several different Web Servers to share a popular port (like the default https port number 443), then you have to use a "reverse proxy" program like nginix. You configure the SSL Certificate to nginix, let it bind to 443, and then configure it to forward traffic for particular URL prefixes to applications listening on other port numbers. Data coming in for any URL beginning "https://example.yale.edu/mailadmin/" could go to Tomcat on port 8080, while URLs beginning "https://example.yale.edu/useradmin/" could go to JBoss on port 9080.

The Microsoft http.sys driver in the Kernel replaces the nginix reverse proxy, and the HttpListener object replaces the application specific Web server (the Tomcat in this example). An administrator attaches and SSL Certificate to the 443 port number, then configures a userid or group allowed to run each application (by name) that shares the port.

## Convert Raw Bytes to Objects

The http.sys driver waits for a connection and then reads ahead in the data stream far enough to determine the hostname and application name for the request. In the case of "https://example.yale.edu/mailadmin" it determines the hostname was "example.yale.edu" (because one machine at one IP address can have multiple host names) and the application is "mailadmin". Some program run by a user authorized to bind to that URL must already have started up the application for "mailadmin", and then the kernel routes the stream of incoming bytes to that process address space.

It is tedious to write a program that handles byte encoding and parses HTTP headers and URL paths. Web Servers provide some API to interact with programs through Request and Response objects and secondary objects like Cookie or QueryString. In Windows .NET, the mechanism to bind to the application URL and a parser to convert raw bytes into objects is combined in the HttpListener class. Unlike CGI, the program or script can initialize before creating the HttpListener, then enter a processing loop to accept a request, process it, generate a response, and accept the next request.

Microsoft has several built-in authentication mechanisms, but in a University environment we bypass .NET authentication and use the CAS login protocol. So this project contains the surprisingly small complete source of a Web Application framework written in Powershell for accepting CAS authenticated Web requests and performing administrative operations either self-service for general users or supporting Help Desk operations. 
