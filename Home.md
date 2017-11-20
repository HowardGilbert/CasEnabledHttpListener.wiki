## Summary

Powershell is a powerful tool for Windows administration, including AD, Exchange, and O365. Powershell is also a suitable language to query and update databases associated with those systems and is a general purpose scripting language. If you have permissions and passwords, you can run Powershell commands on your desktop computer.

However, administrators often want to package specific operations for use by less privileged users. At Yale, we have traditionally written these tools in Java and delivered the service as a Web application, but these tools are large, complex, expensive to develop, and difficult to maintain. You can run Powershell on an ordinary Web Server as a CGI program, but Powershell is slow to load modules and establish connections at startup.

The alternative is to use the modern Windows Web Application API using the .NET HttpListener class. This allows you to initialize Powershell once, then have it wait for incoming HTTP requests, process the request when it arrives, then go back and wait for the next one.

No scripting language is efficient for high volume transactions, but this is not an E-Commerce situation. Users make relatively few Identity Management requests each day, so the volume of traffic is easily handled by Powershell.

## Background

Traditional Web Servers like Tomcat, JBoss, and Apache run on both Windows and Linux. They use the Socket interface to bind to one or more combinations of IP address and port number. This approach, however, reserves a port for only one application. So if Apache is using Port 80, then Tomcat on the same machine has to use Port 8080.

If you want several different Web Servers to share a popular port (like the default https port number 443), then you have to use a "reverse proxy" program like nginix. You configure the SSL Certificate to nginix, let it bind to 443, and then configure it to forward traffic for particular URL prefixes to applications listening on other port numbers. Data coming in for any URL beginning "https://example.yale.edu/mailadmin/" could go to Tomcat on port 8080, while URLs beginning "https://example.yale.edu/useradmin/" could go to JBoss on port 9080.

The Microsoft http.sys driver replaces all the Web Servers in the traditional design. It handles the SSL Certificate and encryption for everyone and delivers data efficiently to many different programs running in different processes under different userids with different permissions. Each application is free to select its own API, although the obvious choice for .NET is the HttpListener class.

## Convert Raw Bytes to Objects

The http.sys driver waits for a connection and then reads ahead in the data stream far enough to get all the headers needed to reconstruct the target URL. It then selects the right process address space and forwards the original raw byte stream to the program.

Of course you can write a program like CGI that reads the raw data and in and parses headers. However, today we expect the Web Server to construct Objects containing information extracted from the HTTP Request and providing services to generate the Response. For example, we expect the Request to have a collection of Cookie objects and the Response should provide a way of adding a Cookie that can be written back to the browser.

In Windows, the raw bytes are always converted into objects in the application address space, even when you use the ASP.NET interface. For programs that bypass IIS and use http.sys directly, there is a .NET class called HttpListener. It creates .NET objects that are essentially the same as Request and Response objects that you find in the Java Servlet API. Powershell can use it natively. The one restriction is that this environment is single threaded, so you have to finish processing the previous request before you can begin to process the next request.

Microsoft has several built-in authentication mechanisms, but in a University environment we bypass .NET authentication and use the CAS login protocol. So this project contains the surprisingly small complete source of a Web Application framework written in Powershell for accepting CAS authenticated Web requests and performing administrative operations either self-service for general users or supporting Help Desk operations. 
