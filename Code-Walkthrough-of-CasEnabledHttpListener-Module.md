This is a description of the code in the CasEnabledHtppListener. Most Yale programmers are more familiar with Java than Powershell or .NET, so it make sense to explain how the code works to make them comfortable that it is both secure and supportable.

The calling program must supply a hostname and an appname. This module is designed to support many applications sharing the default https port 443, and the appname is the top level element of the URL (after the hostname) that distinguishes your application from the others on the same computer.

Hostname is the name the Browser uses to access this computer. Because of https, it is the name in the X.509 Web Server certificate that an administrator installed on port 443, even though the computer may also have other names.

## Startup

Any program using HttpListener has to create an object and configure it:

    $listener = New-Object System.Net.HttpListener
    $listener.Prefixes.Add("http://$hostname/$appname/")
    $listener.Prefixes.Add("https://$hostname/$appname/")
    $listener.IgnoreWriteExceptions=$true

An HttpListener binds to a URL prefix that implies a port number. Here the "https:" schema without and explicit port means it will use the default port 443. The URL matches the $hostname parameter and its path begins with the name you have given to your application. Multiple applications, even those not running as a local administrator of the computer, can share the same port as long as each has a unique application name.

We also bind to port 80, but only in order to Redirect the user to port 443. We will not process unencrypted requests because that would expose the session cookie and allow someone to impersonate users.

    $listener.AuthenticationSchemes = [System.Net.AuthenticationSchemes]::Anonymous

HttpListener can support the IntegratedWindowsAuthentication scheme, but to use CAS protocol we have to supply our own module and from the Microsoft point of view the users appear to be unauthenticated.

We have to Start() the HttpListener object, then loop calling its GetContext() method. Each call stops the application and causes it to wait for the next Web Request to arrive on port 443. You can cancel the process or, if it is running interactively, you can close the Window, but there is no Powershell way to beak out of the wait for the next request. On the other hand, it is relatively easy to go to a Browser and just send some request to the application. This is why it is common to have a "ping" URL operation to determine if the application is running and an "exit" URL operation that only the application administrator can use to shut the application down remotely.
      
    # Loops until this is set to false.
    $global:ContinueHttpProcessing = $true
    $running = $false
    try {
        $listener.Start()
        $running = $true
        while ($global:ContinueHttpProcessing) {
            [System.Net.HttpListenerContext] $context = $listener.GetContext()
            
            # Process the request, as described below
            
        }
 
   } finally {
       if ($running) {$listener.Stop()}
   }

If the request processing sets the global $ContinueHttpProcessing variable to false, then exit the loop, stop the Listener, and terminate the application. 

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