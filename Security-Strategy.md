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

To defeat CSRF, we must be able to distinguish input that came from a Form we wrote to the Browser and the user submitted from input that came from a Form written by another computer. More elaborate Web APIs (like ASP.NET) that generate the URLs, and Form fields, and Cookie values can provide a multi-layered protection strategy automatically, but since this code is rather limited, it may require your participation.

First, there are two HTTP headers named Referer and Origin. When they are supplied by the Browser, they identity the computer that did the Redirect or wrote the form that is being submitted. Unfortunately, some sites record this data and privacy advocates worry that this can disclose browsing habits while security experts worry that it can inadvertently disclose information the other site did not intend to release. Referer is the older header with more problems and is frequently disabled. Origin is a replacement that should solve privacy and security problems, but it is brand new and not supported correctly by all current browsers.

So if they are provided then we check these headers and refuse requests generated by another computer. Unfortunately, when both headers are missing we cannot distinguish between a valid and invalid request.

So we add a origin security check to forms we write. Since you code the HTML, this means there is an extra element you have to add to each HTML page that requests an action.

This sort of thing is too important to try and make up your own solution. There are a number of suggested protections, and we have chosen the one that is most compatible with the way the CAS Client works. The "Double Submit Cookie" trick is to embed a secure random string in the Form when you write it to the Browser, then check that the same value comes back when the Form is submitted. As it happens, the CasClient already obtains a secure random string from the CAS protocol (the Service Ticket ID) and uses it as the value of the Session Cookie. The Browser guarantees that code from other computers cannot obtain either the Cookies or Form data we write.

You have to include in every Form an additional element:

     <input type="hidden" name="CSRFToken" value="$(Get-CSRFTokenValue)" />

The expression "$(Get-CSRFTokenValue)" is Powershell syntax that can be inserted into a double quoted string to call the Get-CSRFTokenValue function and insert whatever it returns into the string at that point. So if you are using the poor man's PS Server Page trick (where the html page begins with the Powershell block quote introducer @") then this is precisely what you put in the HTML to call a Powershell function and insert the returned string into the value="..." attribute. However, if you code a just plain ordinary HTML page with no scripting, we replace all occurences of the string "$(Get-CSRFTokenValue)" with the value of the Cookie. So it is the same line and has the same effect with or without using scripting. Obviously you cannot actually include this particular string in your HTML for any other purpose, but that is not a real problem.

If the CSRFToken test fails, the best solution is to display a page warning the user of a potential security problem in the system he was just visiting, then give him a chance to start fresh on the Home Page.

We only need to protect the Forms that are submitted requesting a change based on the user's authentication (that is, a create, delete, or modify of a directory entry, account, or database row). Such changes are only done by code you write in your DoSomething function. However, the shared code can check before calling DoSomething and pass a parameter indicating if a correct CSRFToken parameter was submitted with the Form. DoSomething can reject all request or just the change requests that fail to provide a correct token.