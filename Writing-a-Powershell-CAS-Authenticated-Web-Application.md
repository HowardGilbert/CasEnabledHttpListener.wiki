## Computer Preparation

In production, this type of application has to run on a Windows Server. It does not use IIS, so do not enable the Windows IIS Web Server features and roles on that server. You can develop the code on any Windows 10 computer.

Because this code must use https encryption, you need a Web Server Certificate and key. Microsoft generates a Certificate for the name "localhost" when you install Microsoft developer tools, like the free version of Visual Studio. Feel free to create your own, or alternately you can use the Certificate generated for your computer when you joined the yu.yale.edu Domain.

At Yale Operations can be asked to obtain a Web Server Certificate when you request the production VM.

As described in the general document on using HttpListener, someone with Admin privilege on the computer must install the Certificate in the LocalMachine Certificate store, then use the "netsh" command to associate that certificate with port 443, and then again use netsh to permit a user or group to run the application name on port 443.

## The "Application"

The application has a name which is part of the URL that navigates to the application.

When you  are developing on your desktop and use the "localhost" Certificate and address, then the URL to access an application named "useradmin" begins with:

https://localhost/useradmin

When the application is deployed to a production server named "example.yale.edu", then the URL to access it begins:

https://example.yale.edu/useradmin

The only technically required use of the application name is as part of the URL, but once you have it, then it makes sense to use the same name for the directory that contains the modules and files, and the Powershell script in that directory that starts the application. So in this example, you might put everything in c:\apps\useradmin and then name the script that starts the application c:\apps\useradmin\UserAdminWebService.ps1.

The application script has to define a global function named "DoSomething", then it has to import the CasEnabledHttpListener.psm1 module, and finally it has to call Start-CasEnabledHttpListener passing the chosen appname and the hostname (specifically the name on the Certificate assigned to Port 443.

The call to Start-CasEnabledHttpListener does not return. It sets up the Listener on port 443, authenticates users to CAS, handles requests for static html/css/js files, and then does a callback to the DoSomething function you provided. DoSomething is passed the HttpListenerContext object which in turn points to the Request object (that contains the URL and parameters) and the Response object used to generate the reply.

Your script runs under whatever userid starts it. That user may have Account Operator privileges in the AD Domain, or it may have special database passwords. It authenticates the caller using CAS, then performs operations requested by the caller using its own elevated privilege and secrets. Coding is as simple as writing a script to run on your desktop, but now you can deliver admin functions to less privileged users through a Web Service interface.

## Suggestions

You can write a DoSomething function that processes any URL syntax you choose. However, we suggest that is is easier to organize an application based on the following URL model:

https://hostname/appname/verb?parameter1=value1&parameter2=value2

If you adopt this model, your application can expose many different operations represented by different versions of the "verb" and appropriate parameters for each operation.

Users can learn to type in the verb and parameter, but the second suggestion is to create simple HTML forms with Action="verb" and <input name="parameter1"> text input fields.

The CasEnabledHttpListener automatically sends back to the user an HTML file in the \html subdirectory of your application. However, even though the file is actually in a subdirectory, the URL can be written as if it were in the root of the application. Therefore:

https://hostname/appname/verb.html

returns the \html\verb.html file in your subdirectory, but if the form specifies Action="verb" then when it is submitted, then generated URL will be

https://hostname/appname/verb

followed of course by any parameters generated from the <input> fields.

For example, if you create a form to add users to a group and write the DoSomething function to expect:

https://hostname/appname/AddToGroup?netid=abc123&group=silly-walkers

Then the \html\AddToGroup.html file looks something like:

    <title>Add User to Group<title>
    <form action='AddToGroup' >
    Netid:  <input name='netid' type='text' /><br>
    Group:  <input name='group' type='text' /><br>
    <input type='submit' value='Submit' />
    </form>

## DoSomething

Although a real application should have verbs and parameters, the first example includes only the minimum amount of logic required to have something that works. This application is called "whoami" and it returns four properties about the CAS authenticated user from his object in AD:

    function global:DoSomething {
    [CmdletBinding()]
    param(
        [System.Net.HttpListenerContext] $Context,
        [string] $RequestedBy
        )
     
    # Example function with only one operation and no parameters (complex Powershell explained later)
    # Return table of 4 properties from the AD entry of the CAS-authenticated user
    return (Get-ADuser $RequestedBy -Properties *| 
        ConvertTo-Html -Property GivenName,Surname,mail,Title -Fragment -As List)
}
 
Import-Module "$PSScriptRoot\CasEnabledHttpListener.psm1" -Force
Start-CasEnabledHttpListener -appname whoami -hostname example.yale.edu -Verbose

The $context parameter gets the HttpListenerContext object returned by the HttpListener when a new request arrives. It has properties for the Request and Response objects that are the usual elements of all Web application APIs (as in the Java Servlet API).

The $RequestedBy parameter is set to the Netid (the user name returned by the CAS authentication).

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