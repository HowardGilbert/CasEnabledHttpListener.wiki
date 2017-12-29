This code is intended to provide access by authenticated users to administrative functions running under a higher privileged userid. We need to protect the code from malicious requests, and we need to protect users from malicious web sites they may visit while connected to this service.

Of course, since you write the Powershell code that handles requests, ultimately you are free to write bad code. All we can offer is a general strategy that you can follow to avoid problems.

To discuss the strategy, we need a concrete example. As the code was developed, there was a Reference Model for applications written in this environment. It isn't necessary for you to follow all elements of the model, but sticking to the model keeps things as simple as possible.

## Nothing Fancy

This is a system for delivering backoffice function to Help Desk and Support staff, and a few infrequently used self-service requests to the general user community. Although you are free to add CSS files and JavaScript, the reference model is to keep everything plain, black and white, with simple forms. In other words, the pages look like pages from 20 years ago. If you need dynamic AJAX stuff, use a real Web Server.

## Home Sweet Home

Traditionally Web Servers have a default page that is returned when the user enters a URL with just the name of the application. The default is typically "index.html" or something similar, depending on the Web Server. 

This code expects that every application has a Home Page that acts as an introduction and menu to the services. Displaying the Home Page is always safe and does not change anything in the system. The user is forced to go to the Home Page on initial authentication and then navigate to pages that perform operations. If any security checks fail, then the user is sent back to the Home Page.

## Ask Me No Questions, then I'll Tell You No Lies

Users have to authenticate through CAS, but in this case CAS sends you their Netid and can be trusted. With that one piece of information, the code can look at Active Directory, Azure AD, Google User Directory, and all the IT databases. If a user has changed their first name in the HR or Student system and not wants to propagate that name change to Google G Suite, there is no need to ask the user for any data. You can display the old name, the new name, and ask the user to confirm the operation. If you never have to provide an input text box, you never have to check that the input is valid.

Occasionally there is an operation that cannot be reduced to just Submit/Cancel or choosing one item from a list. How you validate text input depends on the application. 

## Avoid SQL Injection

Powershell makes it particularly easy to insert the values of variables into a quoted string. This means that we have to take special measures to make sure that user input is not injected into commands or database statements.

It is probably a good idea to put any data you get directly from a Form into a hash table with a name like "$UntrustedUserParameters" to be absolutely sure you think before using them directly. User input has to be carefully checked for validity, and then the checked value can be moved to another variable with a more normal name. Of course you can also escape it or use Prepared Statements, as in other languages. Several layers of protection are appropriate.

These are just suggestions for coding techniques you should follow in the DoSomething function you write. There are no queries 

## Cross-Site Request Forgery (CSRF)

This is the technical name of a particular type of attack that applies specifically to this type of application.

A user logs in through CAS and his Netid is stored as part of a "session". That Netid will then be automatically applied to any request that comes in from that Browser. The problem is that the request may not come from the user himself. Another Web site can use Redirect to send a GET from the Browser with parameters, or it can write a Form to the Browser and use JavaScript to press the Submit button before the user even sees it.

To defeat CSRF, we must be able to distinguish input that came from a Form we wrote to the Browser and the user submitted from input that came from a Form written by another computer. More elaborate Web APIs (like ASP.NET) can do a lot of this protection automatically. This code can provide some automatic protection, but to be sure you should add a second layer of protection to your forms.

First, there are two HTTP headers named Referer and Origin that indicate the computer that did the Redirect or wrote the Form. Referer is the older header and is frequently disabled or subverted to avoid privacy problems. Origin is a newer header with fewer privacy issues, but being new it is not always implemented correctly across all browsers. In any event, if either header is present and indicates that the Redirect or Form came from another computer, then the user is sent to the Home Page and the input request and parameters are ignored.

However, if both headers are missing then we need an active measure of protection, which cannot be done without adding support to the HTML forms you create. Because of the CAS Authentication implementation, we have adopted one of the CSRF strategies called the "Double Submit Cookie". The CasClient module already maintains a session table associating a Cookie with the Netid. This is a standard technique used by all CAS clients and many other session management tools. Cookie management in the Browser makes sure that value cannot be attacked by code from any other network server. So the "Double Submit Cookie" technique adds an <input type="hidden" name="CSRFToken" value="..." /> element to the Form with a value equal to the value of the session Cookie. The Browser also protects Form fields from attack by other computers, but only Forms created on this computer know the Cookie value and can correctly store it in the Form.

We only need to protect the Forms that are submitted requesting a change based on the user's authentication (that is, a create, delete, or modify of a directory entry, account, or database row). Such changes are only done by code you write in your DoSomething function. However, the shared code can check before calling DoSomething and pass a parameter indicating if a correct CSRFToken parameter was submitted with the Form. DoSomething can reject all request or just the change requests that fail to provide a correct token.