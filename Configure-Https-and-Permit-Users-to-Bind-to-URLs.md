## Install SSL Certificate to Windows

To use https: (encrypted HTTP) you need a Certificate and a Private Key associated with port 443. In other arrangements you install the Certificate to a Web Server (apache, Tomcat, Jetty, nginix), but when you are using Windows built in HTTP support, you install them into Windows itself.

This is not the place to discuss Certificates and how you get them. Some administrator already knows how this is done for every other type of Server. So if you have a Certificate, then copy it as a file to the Windows Server and double click it in File Explorer. This will launch the Certificates utility which will give you the opportunity to install it in the default place, which should be the LocalMachine part of the Certificate store. 

Once installed, it will show up when you list the Certificates belonging to the computer with the following Powershell command:

    > dir Cert:\LocalMachine\My
    PSParentPath: Microsoft.PowerShell.Security\Certificate::LocalMachine\My
 
    Thumbprint                                Subject                                                                                                          
    ----------                                -------                                                                                                          
    FEF69FFE898B23FD224DB0D7134AD9E9917BC6CD  CN=Microsoft Local Attestation Service                                                                           
    D86CEE369F66E96689F5DA102B48B7BE3201CA48  CN=Microsoft Remote Attestation Service                                                                          
    4AACCF406261DDA6D4565C8966E5D3B13CBAADC9  CN=localhost                                                                                                     
    2FFE0C2262531DC4419AB2F9DBD3DF2727CC5742  CN=example.yu.yale.edu

The "Thumbprint" is a unique hash calculated from the Certificate contents and serves as the "name" of the certificate (because you could have two different certificates in which all the visible attributes like hostname are identical).

A self-signed development Certificate for "localhost" may already have been installed by Microsoft development tools. If not, you can create it. This is the easiest way to debug an application on your desktop, by binding to and using "https://localhost/$appname". However, to use it you have to install that Certificate as an Exception in you Chrome of Firefox browser. To install in production on a Windows Server, you need a real Certificate that Browsers already accept.

So from this list you choose the thumbprint of the Certificate you want to associate with 443 (or install a different certificate and rerun the list). Copy the thumbprint to the clipboard.

You configure networking features on the Windows system with a utility called "netsh.exe". You cannot run this program in Powershell (it is on a vary short list of programs Powershell will not run), and it requires "Run as administrator" mode in Command Prompt (cmd.exe). 

    netsh http add sslcert ipport=0.0.0.0:443 certhash=4AACCF406261DDA6D4565C8966E5D3B13CBAADC9 appid={00112233-4455-6677-8899-AABBCCDDEEFF}
    SSL Certificate successfully added

In Administrator mode Command prompt, past the first part up to the certhash=. Now past the thumbprint of the certificate you selected above from the list. Then add the appid={...} trash from the example above (the applid is required but meaningless, so you can paste any junk value you want as long as you keep the format).

Don't close the netsh window because you have one more thing to do.

## Access Control

In most operating systems to bind to a low numbered port like 80 or 443 you have to be running as "root". However, here we are not trying to control the entire port, just to share it for one $appname, so an administrator can issue a command allowing one specific userid (or all the users in one specific local group) to bind to that appname. Again this is done with netsh:

    netsh http add urlacl url=http://localhost:80/manageusers user=yale\s_usermgmt
    URL reservation successfully added

    netsh http add urlacl url=https://localhost:443/manageusers user=yale\s_usermgmt
    URL reservation successfully added

The user= can be defined on the local machine or the AD domain, and it can be a userid of one developer or a group. The command has to be entered exactly as shown (with both https: and :443 although in other contexts the port is assumed). The $appname on the end ("manageusers" in this example) then becomes available to programs run by the user or group configured.
 
Repeat this netsh command for each $appname you want to use or each alternate hostname that someone may use to connect to the app on this computer (https://example.yu.yale.edu:443/manageusers for example is the hostname on the SSL certificate).

This command binds the user or group to the combination of hostname, port, and appname. If you want to change the user or group, you have to delete the current urlacl and then define a new one with a different user=.