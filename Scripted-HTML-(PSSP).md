Most Web application development languages allow you to embed programming in HTML. In Java this is a Java Server Page (jsp), so in PowerShell we have made up the term "Powershell Server Page" (PSSP). A PSSP is very similar to code in one case of the DoSomething function, except that it is expected to be mostly HTML and we regard it as bad practice to include any code that performs an action (that changes something). This is just intended to display information that requires some sort of active query.

PSSP is based on three Powershell features:

* Unlike other languages, Powershell naturally expects a function to return a list of objects instead of a single value. When the purpose is to generate output to the user, the list should contain text ([string] objects) or objects that can easily be converted to text. The list is "joined" by concatenating each element with a newline and then the next element. If the user output is through a Web Browser, the text should generate an HTML page.

* Powershell also has a multiline text literal called a "here string". It begins with a two character introducer @" (which must be the end of that line) and ends with a line containing only the terminating "@. Between these two delimiters, everything is regarded as a quoted string and the line end characters are part of the string.

* In a double-quote string, including a here-string, the $ character introduces a variable (whose value is inserted into the string) and $(...) delimits an expression that is evaluated and the resulting value is inserted into the string. 

This suggested a very simple and cheap way to put active script into an HTML page. These examples always start with

    <h1>Greetings</h1>
    Hello World

This is the content of a file named greeting.html and if you ask for it you get a greeting on the browser. Now because the file does not contain any $ characters, suppose we convert it to a Powershell expression:

    @"
    <h1>Greetings</h1>
    Hello World
    "@

If you execute this in Powershell it generates the exact same character string that you get by reading the contents of the previous greeting.html file into memory and converting it to a single string. However, now add a bit more content:

    @"
    <h1>Greetings</h1>
    Hello World, it is now $(Get-Date).
    "@

If you execute this in Powershell, when it hits the $( part it executes the content of the parentheses as powershell code and embeds the generated result into the text string. The result is:

    <h1>Greetings</h1>
    Hello World, it is now 12/30/2017 14:10:50.

which will also display fine in a Browser. 

You are free to put arbitrarily complicated expressions in the $(), but that makes the page hard to read. So we take advantage of the rule that Powershell expects code to produce a list of objects, and the normal behavior is to convert each element of the list to a string and join the elements of the list adding a newline between elements.

    @"
    <h1>Greetings</h1>
    Hello World, it is now 
    "@

    Get-Date

    ". In Universal time it is "

    (Get-Date).toUniversalTime()
    "."

This "program" creates a list of 5 items. 

    1: <h1>Greetings</h1>
    Hello World, it is now 
    2: Saturday, December 30, 2017 2:33:47 PM
    3: . In Universal time it is
    4: Saturday, December 30, 2017 7:33:47 PM
    5: .

They get concatenated together with newlines between the items, but HTML ignores newlines and formats based only on markup tags. So in the Browser the elements (after the header) display as one paragraph of text.

When CasEnabledHttpListener received a URL request for an .html file, it read the content of the file into memory. It then looks to see if the first two characters in the file are @". If they are, then it executes the content of the file as a Powershell script and sends back the results of the execution. If the file does no begin with those two characters, then it sends back the content of the file as text (except for the special rule, explained in the Security Strategy page, that the string "$(Get-CSRFTokenValue)" which looks like a Powershell expression is replaced in that text string with the value of the CSRFTokenValue used to defeat Cross System Request Forgery)

The rules for coding PowerShell in one of the DoSomething cases is essentially the same, so in theory you can write exactly the same kind of code in an active HTML page or a DoSomething case. The main difference is that in DoSomething you probably first create, delete, or update something and then you generate the HTML to report the results, while in the HTML page you just format data (or dynamically generate buttons or list elements or table rows from system data).

This is not a substitute for ASP.NET and it would never be used for business report generation. It just provides a bit more programming flexibility and a bit more information for IT administration functions.

I did not start out intending to write a page scripting system. However, at some point it became clear that I could add one with essentially no work. This would not have been included in the system if it were not possible to add it with just this code (where $commandOutput contains the content of the *.html file on input and the HTML to be written to the browser at the end):

        if ($commandOutput.StartsWith('@"')) {
            try{
                $commandOutput = Invoke-Expression -Command $commandOutput
            } catch {
                $commandOutput = "Error during execution of the $filename. Report the following error:<br> $_"
            }
        } else {
        	$commandOutput = $commandOutput -replace '\$\(Get-CSRFTokenValue\)',$(Get-CSRFTokenValue)
        }
 
