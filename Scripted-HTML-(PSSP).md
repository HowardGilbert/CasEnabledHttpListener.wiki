Most Web application development languages allow you to embed programming in HTML. In Java an example of this is a Java Server Page (JSP). So I invented the Powershell version of this idea and call it a "PowerShell Server Page" (PSSP), although this is just a way to embed code in a *.html file. 

PSSP is based on three Powershell features:

* Powershell expects a function to return a list of objects. An HTML page contains a sequence of elements. So when Powershell is embedded in an HTML page, it tends to generate a <p>...</p> or a <table>...</table> that becomes the next piece of the returned page.

* Powershell has a multiline text literal called a "here string". It begins with a two character introducer @" (which must be the end of that line) and ends with a line containing only the terminating "@. Between these two delimiters, everything is regarded as a quoted string and the line end characters are part of the string.

* In a double-quote string, including a here-string, the $ character introduces a variable (whose value is inserted into the string) and $(...) delimits an expression that is evaluated and the resulting value is inserted into the string. 

This suggested a very simple and cheap way to put active script into an HTML page. These examples always start with the example:

    <h1>Greetings</h1>
    Hello World

Now add one line at the top and one at the bottom to turn this from a text file to a Powershell here-string expression (generating an object that contains the same text as the original file):

    @"
    <h1>Greetings</h1>
    Hello World
    "@

So the first rule is that CasEnabledHttpListener looks at the first two characters of any HTML file it is asked to send back to the user. If those characters are anything other than @", then this is a ordinary HTML file and we send back its contents. If the file begins with @", then it is a Powershell script and we run it.

    @"
    <h1>Greetings</h1>
    Hello World, it is now $(Get-Date).
    "@

First, there is one big operation that generates the quoted text. However, when Powershell gets a double-quote string (either a single line or a multi-line) then it looks for embedded $ characters. They can introduce the name of a variable whose value is inserted into the string, or $(...) is an expression to be evaluated. In this case, we call the Powershell Get-Date function, which returns the current date and time. The result is to return to the Browser:

    <h1>Greetings</h1>
    Hello World, it is now 12/30/2017 14:10:50.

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

When CasEnabledHttpListener received a URL request for an .html file, it read the content of the file into memory. It then looks to see if the first two characters in the file are @". If they are, then it executes the content of the file as a Powershell script and sends back the results of the execution. If the file does not begin with those two characters, then it sends back the content of the file as text (except for the special rule, explained in the Security Strategy page, that the string "$(Get-CSRFTokenValue)" which looks like a Powershell expression is replaced in that text string with the value of the CSRFTokenValue used to defeat Cross System Request Forgery).

The syntax for Powershell in a *.html page is essentially the same as Powershell in one of the cases of the DoSomething function. Generally *.html logic should only be used to generate output and conditionally display options.

This is not a substitute for ASP.NET and it would never be used for business report generation. It just provides a bit more programming flexibility and a bit more information for IT administration functions.

I did not start out intending to write a page scripting system. However, at some point it became clear that I could add one with essentially no work. This would not have been included in the system if it were not possible to add it with just the following code (where $commandOutput contains the content of the *.html file on input and the HTML to be written to the browser at the end):

        if ($commandOutput.StartsWith('@"')) {
            try{
                $commandOutput = Invoke-Expression -Command $commandOutput
            } catch {
                $commandOutput = "Error during execution of the $filename. Report the following error:<br> $_"
            }
        } else {
        	$commandOutput = $commandOutput -replace '\$\(Get-CSRFTokenValue\)',$(Get-CSRFTokenValue)
        }
 
