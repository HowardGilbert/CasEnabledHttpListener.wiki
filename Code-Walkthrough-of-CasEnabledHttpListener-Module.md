This is a description of some of the code in the CasEnabledHtppListener.

Real Powershell programmers can read the code, so this discussion is targeted to Java programmers or Identity and Account administrators (not Windows Sysadmins) who may not be fluent in Powershell. Because of the privilege needed for account administrators, there is emphasis on the Security Strategy.

This code started smaller and then experiences a burst of scope creep. It isn't more complicated, but there is more of it than I started with. The pieces that just perform routine programming functions will be referenced but not described in detail.

There may be several different instances of this code running on the same machine. They may be separated by which type of user logs into them (Help Desk, normal users, other programs), or by different backend systems (to handle requests for Office 365 or G Suite), or different authentication mechanisms (CAS is the normal default, but you can turn that off and use integrated Windows login authentication).

To load and run CasEnabledHttpListener you must provide the Hostname and Appname parameters. The Appname is the first element in the path part of the URL and distinguishes one instance of this script from another. The Hostname is the name of this computer viewed from the point of view of the Browser (not necessarily the actual machine name if there is a load balancer between the users and this computer). If the user talks directly to this computer, then Hostname is the name on the Certificate that was assigned to port 443 during setup.

## Startup

Any program using HttpListener has to create an object and configure it:

    $listener = New-Object System.Net.HttpListener
    $listener.Prefixes.Add("http://$hostname/$appname/")
    $listener.Prefixes.Add("https://$hostname/$appname/")
    $listener.IgnoreWriteExceptions=$true

An HttpListener binds to a URL prefix. Here we bind to the default ports (80 and 443) for http and https, although the only reason to bind to http is so we can redirect everything to https.

    $listener.AuthenticationSchemes = [System.Net.AuthenticationSchemes]::Anonymous

HttpListener can support the IntegratedWindowsAuthentication scheme, but to use CAS protocol Microsoft has to regard the connection as unauthenticated.

We have to Start() the HttpListener object, then loop calling its GetContext() method. Each call stops the application and causes it to wait for the next Web Request to arrive on port 443. You can cancel the process or, if it is running interactively, you can close the Window, but there is no Powershell way to beak out of the wait for the next request. On the other hand, it is relatively easy to go to a Browser and just send some request to the application. This is why it is common to have a "ping" URL operation to determine if the application is running and an "exit" URL operation that only the application administrator can use to shut the application down remotely.
      
    $global:ContinueHttpProcessing = $true
    $listener.Start()
    try {
        while ($global:ContinueHttpProcessing) {
            [System.Net.HttpListenerContext] $context = $listener.GetContext()
            
            # Process the request, as described below
            
        }
 
   } finally {
       $listener.Stop()
   }

This first outer try {} finally{} block is probably unnecessary. It is a common best practice in most programming languages to guarantee that you close anything you open, but in Powershell the objects will be closed when the program ends anyway.

## Referrer

Once the user authenticates, then like all other Web applications we write out a Cookie to represent an ongoing session under that user's authority. To enforce security, we have to make sure that other applications cannot redirect the Browser to this application with a prepackaged request with parameters the user did not control.

Browsers generate an Http "Referrer" header with the URL of the page that contained the form or did the redirect that sent the browser to this page. For our purposes, we check to see that the user came to this page only by typing in a URL manually (no Referrer) or from this application or another application running on the same server.

    [System.Uri] $url = $request.Url
    [System.Uri] $referrer = $request.UrlReferrer
    if ($referrer -and $url.Authority -ne $referrer.Authority) {
        $StatusCode = 403
        $commandOutput = "You were redirected from another computer. This is a security problem."
    }

This code chooses to only test the Uri.Authority property, which means we only match the computer and port, but not the application name in the path. This means we will allow different applications on the same machine to submit requests to each other. If you choose to mix application written by unreliable programmers with application having administrative privilege on the same machine, then you need to extend the check to application name. However, we regard this as a very bad practice and, therefore, have not built it into the module design.

## CAS Authenticate

    $netid = Get-CasUser $context
    if (!$netid) {continue}

This is explained by the CasClient module. It exposes the Get-CasUser function, which returns the userid from CAS or else returns $null if the function redirected the browser to the CAS server in order to login. After this initial redirection, our code has to return to the start of the loop and call GetContext() again.

##Forms

We have no programmable JSP page. HTML pages are static text files, typically rather bland Forms.

Put these HTML pages and the CSS, Javascript, and image files they reference in the "html" subdirectory of your application (under the directory that contains Powershell scripts and modules).

Although the *.html files are in a subdirectory, it is usually convenient to treat them as being in the root directory of the application. Therefore, if the user enters a URL for

https://example.yale.edu/useradmin/unlock-user.html

Then even though the URL makes it appear that menu.html is in the application root directory, this module looks for the file useradmin\html\menu.html. The user can also type the URL:

https://example.yale.edu/useradmin/html/unlock-user.html

to get to the same file, but you have to choose one URL or the other to give to users, so that you can create the correct reference to CSS, JS, and image files (which need an "html/file.css" type reference if the HTML form appears to be in the root, but a simple "file.css" reference if the HTML page appears to be in the "/html/" subdirectory from the point of view of the Browser URL).

Any URL that doesn't reference the "/html/" subdirectory or isn't a "*.html" file in the application root is passed to the DoSomething function for processing.

##DoSomething

After authentication, any URL that is not a file is passed to the DoSomething callback function provided by the application script that loaded this module.
Generate the Response

When DoSomething passes back a text string (which has been stored in the $commandOutput variable), embed that string in an HTTP response:

    [System.Net.HttpListenerResponse]$response = $context.Response
 
    $response.StatusCode = $statusCode
    $response.ContentType = 'text/html'
 
    $buffer = [System.Text.Encoding]::UTF8.GetBytes("$commandOutput")
    $response.ContentLength64 = $buffer.Length
 
    $output = $response.OutputStream
    $output.Write($buffer, 0, $buffer.Length)
    $output.Close()