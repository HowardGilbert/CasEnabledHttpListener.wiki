## Computer Preparation

This code does not depend on IIS or any Windows Server features. It can be run on Windows 10, although it is a common practice to require that production services be deployed on Server rather than Desktop versions of systems.

We require SSL encryption, so the machine requires a Certificate. There is [a separate page](Configure-Https-and-Permit-Users-to-Bind-to-URLs) that describes the use of Powershell and netsh (under Command Prompt) to attach the Certificate to port 443 and to allow a user or a group of userids to run applications that bind to the application name on that port.  

## The "Application"

The Application is a Powershell script that imports the CasAuthenticatedHttpListenter module and then starts it. It must provide the DoSomething callback function which will be called by the Listener when a Form is submitted and an operation of some sort must be performed.

The application has a name which forms the top level of the "path" expression in the URL. If the appname is "contacts" then the URL you bind to when developing on your desktop is "https://localhost/contacts/" and the URL on some production server looks like "https://example.yale.edu/contacts/".

That is all that is required by CasAuthenticatedHttpListener, but we strongly suggest that the the next piece of the URL be a verb and that parameters be provided either by the QueryString (on a GET) or by POST data. That means that the URL might continue as "https://hostname/contacts/create" or "https://xxxx/contacts/delete", but each verb is simply something that DoSomething parses and then acts on.

Although it is possible to generate the HTML forms using code in DoSomething, that sort of editing seems tedious. So you create a subdirectory in the directory that contains the application script an put HTML pages in it. You should also create a Home Page which should have the same filename as the applcation name (it is .\html\contacts.html).

The general pattern is that a user navigates to "https://example.yale.edu/contacts/" and displays the home page. That in turn provides a menu of services that link to Forms in the \html\ subdirectory. Each form submits data to a verb implemented by the DoSomething routine.

## The "Contacts" Example 

We need an example application that does something that any organization might want to do that requires higher privileges. A Contact is an Active Directory object that creates entries for people who are not users (they cannot login or use network services) but they have directory information and typically an email address. A common use of a Contact is to create an entry in the Outlook directory for someone who does not have a Yale Microsoft email account.

Since Contacts involve no grant of privilege to anyone, this is a fairly safe thing to allow users to do on demand, but you may want to place limits on what types of Contacts are created and you may want to track who created them so they can be cleaned up later on. Since the requirements, limitations, and conventions are different for each institution, this is a good example because some minimal custom programming is the easiest way to implement the service. 

So in a walk-through, the user navigates to the /contacts/ URL and sees the Home Page. It describes a set of operations like create and delete, although giving specific requirements the operations might be more specific like:

> Create a Contact in the Outlook directory for an undergraduate Email account in the Yale Google G Suite "Eliapps" system.

A more specific operation like this has simpler approval rules (anyone can do it) and simpler traking (the Contact should be deleted when the student graduates and loses his Google Email account). An entirely different set of operations might be associated with crating a Contact for a consultant, or someone at a peer school, or a faculty member on sabbatical. 

The menu option on the Home Page links to an HTML Form (in the \html\ subdirectory) that gets the additional information. In the G Suite example, you might provide the Netid or the G Suite account name.

This could link to a confirmation page that displays more about the user you have selected to make sure this is the right person. Pressing Submit will then trigger the action. Because extracting information about a user involves code, the confirmation could be done by the DoSomething function or by embedding simple PowerShell in an HTML page.

The action will be performed in the DoSomething function. Typically it will be one case in a switch statement based on the verb.

## The Application Script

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