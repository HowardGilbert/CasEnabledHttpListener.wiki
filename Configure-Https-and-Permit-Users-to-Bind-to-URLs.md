## Install SSL Certificate to Windows

Normally you install the SSL Certificate to the reverse proxy application. However, when the reverse proxy is built into the Windows Kernel, you then have to install the Certificate to the Windows OS.

Windows has a Certificate store for users and for the computer itself. Typically you just double-click a file containing the Certificate and Key, although you can also get a Certificate from the AD Domain over the network. For SSL, the Certificate goes in the Local Machine store.

You can list the "personal" certificates installed for your Windows computer with the following Powershell command:

    > dir Cert:\LocalMachine\My
    PSParentPath: Microsoft.PowerShell.Security\Certificate::LocalMachine\My
 
    Thumbprint                                Subject                                                                                                          
    ----------                                -------                                                                                                          
    FEF69FFE898B23FD224DB0D7134AD9E9917BC6CD  CN=Microsoft Local Attestation Service                                                                           
    D86CEE369F66E96689F5DA102B48B7BE3201CA48  CN=Microsoft Remote Attestation Service                                                                          
    4AACCF406261DDA6D4565C8966E5D3B13CBAADC9  CN=localhost                                                                                                     
    2FFE0C2262531DC4419AB2F9DBD3DF2727CC5742  CN=example.yu.yale.edu

Powershell treats the Certificate Store as if it were a filesystem. So when you do a "dir" or "ls" on the "Cert:' device with this path name, it lists the Certificate objects associated with the local computer.

The "Thumbprint" is a unique hash calculated from the Certificate contents and serves as the "name" of the certificate (because you could have two certificates in which all the visible attributes like hostname are identical).

You can generate your own self signed test certificate, but when you install Microsoft development tools like the free edition of Visual Studio it installs a certificate for "localhost" that you can use for debugging. Alternately, a computer that has joined the Yale domain also gets a "yu.yale.edu" certificate. To use these certificates you may need to install them into the Browser you will be using for testing. To expose your application to the general public, you want a real Web Server Certificate that all browsers will automatically accept.

To configure the http.sys functions, you run a Command Prompt window in "run as administrator" mode. You can do things in Powershell, but then you have to escape special characters like "{" and "}" that Powershell would otherwise regard as its own. Network administration uses the "netsh" command:

    C:\WINDOWS\system32>netsh http add sslcert ipport=0.0.0.0:443 certhash=4AACCF406261DDA6D4565C8966E5D3B13CBAADC9 appid={00112233-4455-6677-8899-AABBCCDDEEFF}
    SSL Certificate successfully added

The value of certhash is the thumbprint of one of the installed LocalMachine certificates listed above. The appid parameter is required, but the value is junk and the value given here (001122 ...) is perfectly acceptable and completely meaningless. Just type it in, or paste it from the example above.

## Access Control

In many operating systems, in order to bind to port 80 or 443 you have to be running as root or "in administrator mode". In Windows, someone with admin privilege can assign a particular port and application name to a specific user or group. Again, you use the netsh command in "run as administrator" command prompt:
Grant Access

    C:\WINDOWS\system32>netsh http add urlacl url=http://localhost:80/manageusers user=yale\s_usermgmt
    URL reservation successfully added
    C:\WINDOWS\system32>netsh http add urlacl url=https://localhost:443/manageusers user=yale\s_usermgmt
    URL reservation successfully added

At Yale, service accounts (that represent applications instead of people) begin with "s_". These commands reserve the "manageusers" application on port 80 and 443 for the "s_usermgmt" userid in the Yale domain. An administrator must run these commands, but once they are run these users can bind to the port and appname in normal non-admin mode. If you need to run an application under different userids, then use a group name instead of an individual username in these commands. 