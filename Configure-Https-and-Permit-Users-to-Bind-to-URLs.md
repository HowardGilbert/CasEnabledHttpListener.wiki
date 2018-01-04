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

## Access Control

In many operating systems, in order to bind to port 80 or 443 you have to be running as root or "in administrator mode". In Windows, someone with admin privilege can assign a particular port and application name to a specific user or group. Again, you use the netsh command in "run as administrator" command prompt:
Grant Access

    C:\WINDOWS\system32>netsh http add urlacl url=http://localhost:80/manageusers user=yale\s_usermgmt
    URL reservation successfully added
    C:\WINDOWS\system32>netsh http add urlacl url=https://localhost:443/manageusers user=yale\s_usermgmt
    URL reservation successfully added

At Yale, service accounts (that represent applications instead of people) begin with "s_". These commands reserve the "manageusers" application on port 80 and 443 for the "s_usermgmt" userid in the Yale domain. An administrator must run these commands, but once they are run these users can bind to the port and appname in normal non-admin mode. If you need to run an application under different userids, then use a group name instead of an individual username in these commands. 