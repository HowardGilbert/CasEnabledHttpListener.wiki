This module is not an efficient general purpose Web Server. It is intended to provide a user or Help Desk access to Administrative functions performed under a more privileged account. Obviously security is an issue, but we can solve it with a relatively simple strategy.

All the remote user can do is to provide an HTTP Request over the network, which is turned into HttpListener objects like the Context, Request, and Response objects. The script is already loaded and initialized, and generally all it gets from the request is the remote user's Netid (from CAS) and parameters (typically from a Form page you create).

We have adopted the strategy that the URL for a GET will be something like

    https://$hostname/$appname/$verb?parm1=$value1&parm2=$value2

That is, there is a "verb" selecting a function or block of code the user wants you to run and parameters that probably come from the <input> fields of a simple form. If one of the parameters is a new password then you probably want the Form to do a POST so it doesn't show up in the address bar, and we provide code to parse simple parameters from the body of a POST.

It is probably a good idea to put any data you get directly from a Form into a hash table with a name like "UntrustedUserParametersDontInjectThemInSqlStatements" to be absolutely sure you do not make the one security mistake you can make in this environment. Data provided by the user should not be used to build executable strings, so any string of the form "SELECT * from EmailAccounts where parm1='$value1'" should immediately raise a red flag, and creating some variable name that will remind you not to do it is a very good practice.

For administrative services, you can look up a submitted Netid in a database or AD. Don't use fields that the user can change, which is true of much of the AD User object under default access control. At Yale we have a central identity database table with most information, and if you do a lookup and then use values from that table then there will be no threat of SQL injection.

If you have to allow a user to enter a string, then make sure it is short and contains no special characters before you insert it into a table as a new Email alias or job title.

However, in most cases we can present the available options for a request and the user only clicks checkboxs, radiobuttons, list selections, or push a button. Remember that we do allow a user to type in a complete URL herself,  

First, validate the netid by looking it up in Active Directory or any other identity system you use. Then get all the other information about the user from your systems and databases. Variables that you get from protected systems protect you from SQL injection and other tricks. The only opportunity a remote user has to cause trouble is from the data that can be entered into the Form, and if there is no data (just a checkbox or button indicating the nature of the request) and all the data comes from reliable sources, then there is no way to cause trouble.

Since the only input is a verb/command and some data parameters, we have to protect against a bad page on another system that redirects the browser to this application with the parameters already filled in. A version of this trick redirects the browser to CAS with a pre-filled in service= string that specifies this application with a path and query string that pre-specifies parameters. To avoid this, we impose a rule that when the UrlReferrer indicates that the Browser is being referred to this application from any other machine, then parameters are ignored and the user must start with the Home Page of the application. The only Forms that can be effectively submitted are the ones the application itself sends to the Browser.

This means that this version of the code cannot be used to host a Restful Web Service. You need to change the code slightly and come up with an authentication mechanism that checks every Request separately without maintaining a session. 