## Computer Preparation

This code does not depend on IIS or any Windows Server features. It can be run on Windows 10, although it is a common practice to require that production services be deployed on Server rather than Desktop versions of systems.

We require SSL encryption, so the machine requires a Certificate. There is [a separate page](Configure-Https-and-Permit-Users-to-Bind-to-URLs) that describes the use of Powershell and netsh (under Command Prompt) to attach the Certificate to port 443 and to allow a user or a group of userids to run applications that bind to the application name on that port.  

## The "Application"

Externally an application is a set of functions performed by URLS under the prefix

    https://$hostname/$appname

The $hostname is replaced by the particular name for the server computer in the X.509 certificate previously bound to port 443 using the netsh command. Each application is a Powershell script that is started under a userid that has been granted permission to bind to this URL prefix by the netsh command. It is also helpful if that userid has Windows permissions to access Active Directory or any other service that uses Windows userid authentication.

Several different scripts with different appnames can share the same port, and they can even share the same directory on disk. They may or may not run under the same userid. Each script imports the CasAuthenticatedHttpListener module and calls the Start-CasEnabledHttpListener function, passing the hostname and appname parameters:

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

After some validity checks (the caller is in an AD Group autorized to use the program, the Netid was provided and exists in AD) then the Set-CurrentNetid cmdlet is called to load information about the user and then the \html\manageuser.html page is displayed. That page happens to contain a lot of script that displays all sorts of information about the selected Netid before presenting a menu of operations valid for that particular user.

## View or Controller?

You can run Powershell script in a case of the DoSomething function that matches the verb in the request, or you can embed Powershell in the HTML file. 

One widely used framework for Web programming is MVC (Model, View, Controller). However, MVC is typically used when the Web Server can maintain some sort of Session so there is data about the operation (the "Model" part) held in memory between requests. We have no such in memory session data. 

However, the DoSomething function can be regarded as the Controller part. It receives a user Request in the form of a verb and some parameters, and if there is going to be any action (an account created, modified, or deleted) then traditionally that is the Controller's job.

The next HTML page returned is the View. After performing an operation, the response may just be a text string. However, if it is a file, then Powershell script embedded in the page can be used to generate and display tables, make decisions about what to display, and suppress from a menu options that are not valid for this user or his current state. 

Put another way, script embedded in a page should never change the state of the system accounts. It should just decide what the user sees.

## DoSomething Arguments

    function global:DoSomething {
    [CmdletBinding()]
    param(
        [System.Net.HttpListenerContext] $Context,
        [string] $RequestedBy,
        $RequestParameters
        )
     ...

The $context parameter gets the HttpListenerContext object returned by the HttpListener when a new request arrives. It has properties for the Request and Response objects that are the usual elements of all Web application APIs (as in the Java Servlet API).

The $RequestedBy parameter is set to the Netid (the user name returned by the CAS authentication).

The $RequestParameters is a hashtable containing the data from the Form. The key is the name of the <input> element and the value is the data returned by HTTP, usually as a POST although it works with GET.

The DoSomething function returns text that is inserted between the "<body>" and the "</body>" in the response sent back to the browser. A simple message can be just sent as a string, but you will probably want to format anything more complicated with actual HTML. Powershell provides the ConvertTo-Html cmdlet to format the properties of an object or list of objects as HTML tables.

If you are used to filling in a Response object yourself, then manipulate the $context.Response object directly, call $context.Response.Close() when you are done, and return $null instead of a text string.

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

## Command Name (Suggestion)

The typical code in DoSomething extracts the command from either the path (after the appname) or from a parameter named command in the query string:

    [System.Net.HttpListenerRequest]$request = $context.Request
    $url= $request.Url
    if ($url.Segments.Length -gt 2) {
        $command = $url.Segments[2]
    } else {
        $command = $request.QueryString["command"]
    }

The Url.Segments property is a text array with a dummy first entry, so if the URL is "https://hostname/useradmin/ping" then $url.Segments[1] is "useradmin" and $url.Segments[2] is "ping".

Once you have a command, it is convenient to use the Powershell "switch" structure with cases. The syntax is:

    switch ($command.toLower()) {
    'ping' {
        return "Running"
    }
    'info' {
        $NetidParameter = $request.QueryString["Netid"]
        return (Get-ADuser $NetidParameter -Properties *|
                ConvertTo-Html -Property GivenName,Surname,mail,Title -Fragment -As List)
    }
    # Other commands go here
 
    default {
        return "Unrecognized command $command"
    }
    }

If the return is a simple sentence, then you do not require HTML formatting. When ping returns "Running" the page that goes back is "<body>Running</body>" which displays correctly.

The info command does a bit of complicated Powershell that should be explained.

Get-ADUser (case insensitive) is a cmdlet to look someone up in Active Directory. The first parameter can be a sAMAccountName which at Yale is the Netid returned by CAS. Since Get-ADUser defaults to generating an object with only a few properties, adding the "-Properties *" parameter causes it to generate an object with every property the AD actually has.

The pipe passes the object on to the next cmdlet.

ConvertTo-HTML takes an object or list of objects and generates a Table. By default the rows are objects and the columns are properties, but since in this case there will be only one object, it is more reasonable to create a table with two columns (Name and Value) and then one row for every Property in the object. This format is selected by the "-As List" option. "-Fragment" tells it to leave out the page level elements (body for example) so you can combine more than one ConvertToHTML commands to produce a page with multiple tables. The "-Property" list selects properties of the object that you want to format (you can't specify the properties in the Get-ADUser because that cmdlet always adds about 10 properties whether you ask for them or not, and here we don't want most of them to print out).

What gets returned from the "info" case in the DoSomething $command switch is:

    <table>
    <tr><td>GivenName:</td><td>Howard</td></tr>
    <tr><td>Surname:</td><td>Gilbert</td></tr>
    <tr><td>mail:</td><td>howard.gilbert@yale.edu</td></tr>
    <tr><td>Title:</td><td>Senior Software Engineer</td></tr>
    </table>

Which can be the only thing in the page or can be part of a more complex set of formatted object using the same basic syntax. 