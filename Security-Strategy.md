This module is not an efficient general purpose Web Server. It is intended to provide a user or Help Desk access to Administrative functions performed under a more privileged account. Obviously security is an issue, but we can solve it with a relatively simple strategy.

All the remote user can do is to provide an HTTP Request over the network, which is turned into HttpListener objects like the Context, Request, and Response objects. The script is already loaded and initialized, and generally all it gets from the request is the remote user's Netid (from CAS) and parameters (typically from a Form page you create).

We have adopted the strategy that the URL for a GET will be something like

    https://$hostname/$appname/$verb?parm1=$value1&parm2=$value2

That is, there is a "verb" selecting a function or block of code the user wants you to run and parameters that probably come from the <input> fields of a simple form. If one of the parameters is a new password then you probably want the Form to do a POST so it doesn't show up in the address bar, and we provide code to parse simple parameters from the body of a POST.

## Avoid SQL Injection

It is probably a good idea to put any data you get directly from a Form into a hash table with a name like "$UntrustedUserParameters" to be absolutely sure you think before using them. Data provided by the user should not be used to build executable strings, so any string of the form "SELECT * from EmailAccounts where parm1='$value1'" should be avoided if $value1 comes from a user but is OK if it comes from a IT database.

At Yale, given a Netid we can look up everything we need to know about a user and his current accounts from system data sources, so the only need for user text input is to create something new, like a new Email alias. Frequently such strings already have severe limitation on the length and legal characters and cannot cause a problem.

In most cases we can present the user with a set of possible operations and limit input to checkboxes, buttons, or list selections, but since a user can type in a URL himself, even then you have to be careful that the value that comes in under the list selection element is actually a value you wrote out when you constructed the list, or at least is a valid option for this user.

## Redirection from Other Systems

A programmer can Redirect the browser to this system with the request parameters already filled in. This could allow an untrusted programmer to use the credentials of a visiting Browser to submit an unintended request to this system. Therefore, we only process requests if the Request.UrlReferrer indicates that the Browser is submitting a Form that was written from this host computer. Any other source will result in a response consisting of the application's Home Page. 

However, in this code we do allow another application on the same machine to submit requests to this application. If you want to prohibit transactions across applications on the same machine, you have to tighten up the check to test more than just the host and port.

Of course you can install proxies on a machine or run debuggers that allow you to change your own HTTP headers, but we are not trying to save the authorized user from things he does himself. We are only providing protection for things that a third party Web site can do to you without your consent. 