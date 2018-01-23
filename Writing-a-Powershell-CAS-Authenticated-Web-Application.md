## Computer Preparation

This code does not depend on IIS or any Windows Server features. It can be run on Windows 10, although it is a common practice to require that production services be deployed on Server rather than Desktop versions of systems.

We require SSL encryption, so the machine requires a Certificate. There is [a separate page](Configure-Https-and-Permit-Users-to-Bind-to-URLs) that describes the use of Powershell and netsh (under Command Prompt) to attach the Certificate to port 443 and to allow a user or a group of userids to run applications that bind to the application name on that port.  

## The "Application"

Externally an application is a set of functions performed by URLS under the prefix

    https://$hostname/$appname

The $hostname is replaced by the particular name for the server computer in the X.509 certificate previously bound to port 443 using the netsh command. Each application is a Powershell script that is started under a userid that has been granted permission to bind to this URL prefix by the netsh command. It is also helpful if that same userid has Windows permissions to access Active Directory, databases, or any other service that uses Windows userid authentication.

You write the Application scripts, or you at least adapt code that you get from someone else. 

Several different scripts with different appnames can share the same port, and they can even share the same directory on disk. They may or may not run under the same userid. Each script imports the CasAuthenticatedHttpListener module and calls the Start-CasEnabledHttpListener function, passing the hostname and appname parameters. Generally the last two statements in any Application script are:

    Import-Module "$PSScriptRoot\CasEnabledHttpListener.psm1" 
    Start-CasEnabledHttpListener -appname $appname -hostname $hostname

The application script defines a global function named DoSomething to be called whenever an action is requested.

## The Home Page

There would be security problem if a user authenticated to an administrative application like this, and then some other page on some other host were able to Redirect the browser to trigger some administrative function under the established credentials. This is commonly known as Cross System Request Forgery (CSRF). The only way to avoid this is to force the Browser to start at the Home Page and then, under the control of the end user at the keyboard, navigate to a particular operation and provide the necessary parameters manually.

Most Web Servers have a default page frequently named "index.html" which is provided when the URL specifies a directory but no file name. We want to allow a single script directory to support more than one application, so we need a home page file name that is different for every application. We therefore use the \html\$appname.html file. Therefore, the URL "https://$hostname/$appname/" is your preferred bookmark, but it is treated as if it were "https://$hostname/$appname/$appname.html". You should not bookmark any other pages in the application.

The Home Page should provide navigation, directly or through intermediate pages, to every other page/form in the application. You may provide some parameters on the home page, then select an option that requires more information and displays a form with the extra parameters. Because there is no Session, the parameters entered on previous forms must be carried forward to the next form as input (typically hidden) fields. 

Each page including the Home Page must contain a form with the following hidden field:

    <input type='hidden' name='CSRFToken' value='$(Get-CSRFTokenValue)' />

This token is generated at the home page and is then passed from page to page as a guarantee that the person who authenticated at the beginning is in control and entering data.

The action attribute on the form element can be thought of as as "verb". It becomes the third component of the URL path.

    <form action='setnetid' method='POST' >
    <p>Enter the Netid you want to manage. The next page will display the account information.</p>
    <p>Netid:  <input name='Netid' type='text' value='' /></p>
    <input type='hidden' name='CSRFToken' value='$(Get-CSRFTokenValue)' />
    <input type='submit' value='Submit' />
    </form>

In this example, the action='setnetid' causes the Browser to construct a URL of the form "https://$hostname/$appname/setnetid", and it is convenient to structure the DoSomething function to locate "setnetid" in the URL and use it as the selector variable in a big switch/case statement. For each verb used by some form, there is a case with a matching name.

	'manageusers' {
            if (-not $HelpDesk -contains $requestedBy) {
                return "You are not authorized to issue this request"
            }
            if (!$netid) {throw New-HttpError BadRequest "Missing Netid parameter" }
            $testuser = Get-ADUser -Identity $netid
            if (!$testuser) {throw New-HttpError NotFound "$netid not in Active Directory" }

            Set-CurrentNetid $netid
	    $filename = "$PSScriptRoot\html\manageuser.html"
	    return Get-ContentFromFile $filename		
	 }

First come validity checks (the caller is in the HelpDesk AD Group authorized to call this verb, the Netid was provided and exists in AD). Then there is a Yale written function (Set-CurrentNetid) that calls some standard (AD, AzureAD, G Suite) and some Yale-specific modules (Email Alias management, Identity database). It loads into memory all the information about this Netid for use by the next step.

However, this is a preliminary operation and makes no changes. Instead, it sends back the \html\manageuser.html page. It turns out that Powershell in that page displays a lot of the information loaded about the user and decides based on the current state what possible operations might be allowed.

## View or Controller?

One widely used framework for Web programming is MVC (Model, View, Controller). 

The "Model" is the business data representing an account, order, invoice, or whatever. For this framework, the Model is typically the set of accounts associated with a user identity: the AD objects, Azure AD objects, Google G Suite User entry, HR database, Student database, Email accounts, etc. Because of the limitations on Powershell, we cannot maintain this type of data in memory between transactions, so all the stuff has to be reloaded every time an HTTP request arrives. This is not typically the way the Model in MVC works.

However, the DoSomething function can be regarded as the Controller part. It receives a user Request in the form of a verb and some parameters, and if there is going to be any action (an account created, modified, or deleted) then traditionally that is the Controller's job.

The next HTML page returned is the View. After performing an operation, the response may just be a text string. However, if it is a file, then Powershell script embedded in the page can be used to generate and display tables, make decisions about what to display, and suppress from a menu options that are not valid for this user or his current state. 

Put another way, code in the DoSomething function can change user accounts, but code in the HTML page should just decide what the user sees in response.

## DoSomething Arguments

    function global:DoSomething {
    [CmdletBinding()]
    param(
        [System.Net.HttpListenerContext] $Context,
        [string] $RequestedBy,
        $RequestParameters
        )
     ...

The $context parameter gets the HttpListenerContext object returned by the HttpListener when a new request arrives. It has properties for the Request and Response objects that are the usual elements of all Web application APIs (as in the Java Servlet API). Google for HttpListenerContext and read the Microsoft document on the class, its fields, and its methods.

The $RequestedBy parameter is set to the Netid (the user name returned by the CAS authentication).

The $RequestParameters is a hashtable containing the data from the Form. The key is the name of the <input> element and the value is the data returned by HTTP, usually as a POST although it works with GET.

The DoSomething function returns text that is inserted between the "<body>" and the "</body>" in the response sent back to the browser. A simple message can be just sent as a string, but you will probably want to format anything more complicated with actual HTML. Powershell provides the ConvertTo-Html cmdlet to format the properties of an object or list of objects as HTML tables.

If you are used to filling in a Response object yourself, then manipulate the $context.Response object directly, call $context.Response.Close() when you are done, and return $null instead of text strings.

If you want to set an error Status Code as well as returning a text message, then you can throw an object generated by the New-HttpError cmdlet instead of returning text.

     $netid = $request.QueryString.Item("netid")
     if (!$netid) {throw New-HttpError BadRequest "Missing Netid parameter" }
     $aduser = Get-ADUser -Identity $netid
     if (!$aduser) {throw New-HttpError NotFound "$netid not in Active Directory" }

New-HttpError takes two parameters.

The first parameter is, under the covers, an HTTP Status Code number like 400 or 301. However, the parameter is declared by New-HttpError to be an "enum" of .NET type [System.Net.HttpStatusCode], and the names of the values in the Enum are the usual HTTP Status Code names (Forbidden, NotFound, etc.). So you can specify this parameter as either the number or the common name for the Status Code, and Google for the enum class name if you want the exact list.

The second argument is the HTML text of the response page sent back to the user (it is processed exactly like the text you pass back with return, only return must generate the normal 200 status code).

If the status code is Redirect, then the text is the destination URL.

## Permission (Suggestion)

You are free to define your own permission system, but if your identities are all in Active Directory it makes sense to base your permissions on AD Groups. In your application script you might consider adding code like this:

     [System.Collections.ArrayList]$ServiceAdmins= (Get-ADGroupMember 'system_admins' -Recursive).Name
     [System.Collections.ArrayList]$useradmins   = (Get-ADGroupMember 'mail_admins' -Recursive).Name
     [System.Collections.ArrayList]$InfoSecurity = (Get-ADGroupMember 'mail_security' -Recursive).Name
     [System.Collections.ArrayList]$HelpDesk     = (Get-ADGroupMember 'mail_helpdesk' -Recursive).Name

With "-Recursive", the Get-ADGroupMember returns AD User objects that are direct members of the named Group or are indirect members because they are members of a Group that itself is a member of the named Group. Assuming that the Name property of AD Users matches the Netid (username returned by CAS) then each statement here creates a collection of all the Netids that have a specific access permission.

With these groups of Netids, you can determine if someone is authorized to perform a command using the expression "$ServiceAdmins -contains $requestedBy" (remember, $requestedBy is passed to DoSomething and is the Netid of the user making the request as determined by their CAS login).

## The Return 

If the return is a simple sentence, then you do not require HTML formatting. A verb "ping" that returns "Running" generates a page "<body>Running</body>" which displays correctly without any formatting.

However, Powershell functions do not just return a single object. They frequently return a List of objects. When this happens, each object in the List is turned into a String, and the objects are combined by inserting a Newline between each successive object.

Since we are generating an HTML page, each object is typically an HTML fragment. It could be a paragraph, table, <input> element, or whatever structure you want to generate. 

The Powershell ConvertTo-HTML function takes an object, or a list of objects of the same type, and generates a Table. This is convenient and saves a lot of work creating one text object that becomes part of the resulting page. 