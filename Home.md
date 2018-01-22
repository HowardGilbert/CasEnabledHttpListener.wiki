## Summary

Powershell has simple commands to administer Active Directory, Exchange Mail, Office 365. Because Active Directory is typically the central component in Identity Management, it is the obvious choice for identity and access management. It has drivers to query and update databases, and is an adequate programming language. If you run a service under a userid with administrative permission and configure Azure and Oracle passwords it can provide a powerful tool for creating, updating, and deleting various types of user accounts.

While the Powershell code can run on an adminitrator's desktop, frequently you want to allow less privileged users to trigger changes. The traditional solution has been to run a Web Service under a privileged account, and have end users connect over the Web and authenticate using a protocol like CAS. Powershell is not, however, designed to operate under a Web Server. You can run it as a CGI, but there is a delay at startup as you load modules and connect to services, and adding a 10 or 15 second delay before it can respond is not suitable for most Web services. 

Fortunately, Microsoft Windows provides an "server free" way to load and initialize a program, then allow it to receive a Web request, process it, generate a response, and then wait for the next request. This is provided by the http.sys driver in the Kernel and the .NET HttpListener class object created by the Powershell script.

## Background

Traditional Web Servers like Tomcat, JBoss, and Apache run on both Windows and Linux. They use the Socket interface to bind to one or more combinations of IP address and port number. This approach, however, reserves a port for only one application. So if Apache is using Port 80, then Tomcat on the same machine has to use Port 8080.

If you want several different Web Servers to share a popular port (like the default https port number 443), then you have to use a "reverse proxy" program like nginix. You configure the SSL Certificate to nginix, let it bind to port 443, and then configure it to forward traffic for particular URL prefixes to applications listening on other port numbers. Data coming in for any URL beginning "https://example.yale.edu/mailadmin/" could go to Tomcat on port 8080, while URLs beginning "https://example.yale.edu/useradmin/" could go to JBoss on port 9080.

In Windows (desktop or server) there is an extra driver in the kernel that provides the reverse proxy function. A machine administrator selects for the port an SSL certificate installed in Windows, then configures a group of userids that can use each URL prefix. The users in the "mailadmin-apps" group could be permitted to run programs that bind to the "https://example.yale.edu/mailadmin/" prefix. While one of these programs is running, Windows will deliver incoming Web requests one at a time to that program. Other prefixes are delivered to other programs.

There is no "Web Server" process running. Specifically you do not need to (and probably should not) install IIS on the computer. However, Windows will only deliver the HTTP transaction in the form of a stream of bytes. 

## Convert Raw Bytes to Objects

Programmers do not want to parse or generate HTTP headers. They expect the objects of every modern Web API. If you want a full function API, you need to run IIS and ASP.NET. However, a slightly more limited API that works in this case is provided by the HttpListener class. It binds to a URL prefix as described above, but parses the byte stream and creates objects for Context, Request, Response, and secondary collections like Cookies, QueryString, Headers, and such.

What are the limitations? First, Powershell is a single threaded runtime so you have to handle one request at a time. It can handle simple requests, but if you want to upload files then you have to parse the multipart MIME contents yourself. There is no Session object, although this code provides a replacement using Cookies. You do not use this code to build a real Web site. You use it to make administrative operations available on request over the Web to users, and that doesn't require more than simple forms. Demand for these services will be low enough that the single threading is not a problem.

Microsoft has several built-in authentication mechanisms, but in a University environment we bypass .NET authentication and use the CAS login protocol. So this project contains the surprisingly small complete source of a Web Application framework written in Powershell for accepting CAS authenticated Web requests and performing administrative operations either self-service for general users or supporting Help Desk operations.

## Powershell in Transition

Traditional Windows Powershell is transitioning to Powershell Core 6.0 with .NET Core. This is an open source project that is portable across operating systems, but the HttpListener depends on the http.sys driver that is only in the Windows OS. There in a new version of the same function that used to be called WebListener and was recently renamed HttpSysServer, but while these modules add additional features they provide nothing important for this type of use. More importantly, the new modules are under active development and have poorly documented APIs. While it may be appropriate to migrate to the new environments in the future, trying to change things at this point would be premature. 
