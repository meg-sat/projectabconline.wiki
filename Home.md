# Cross site scripting
 Can attacker change JavaScript of any website without access?

Yes it's possible, it is called Cross site scripting or XSS as commonly known. This is also a part off OWASP top 10 vulnerabilities
XSS mainly happens on client side when an attacker injects or places a script/payload at any entry point of a web page.  The malicious script is usually written in client-side programming language, which is mostly JavaScript. 
XSS attack takes advantage of dynamically generated web content based on
user input provided on web pages.
An attacker tries to inject commands in input fields provided on web pages. This could be via comment boxes, login forms, or search boxes. If the web server is unable to validate input fields on a web page properly, then it will execute the command provided by the attacker.
XSS vulnerability in a web application allows attackers to
inject untrusted data and execute it as part of a regular  query.
Attackers use specially crafted malicious commands or queries to exploit
these vulnerabilities which may result in exposure of sensitive data.
Injection attacks are possible because of poor web development capabilities.


Why do attackers perform this attack?

There can be multiple reasons why hackers  would use this attack. These attacks give direct access to the website and all the information within. The attacker could get access to session token, steal cookies, personal information, and deface the website. 
Application holding sensitive data, such as banking transactions, emails, or healthcare records is open to hackers with xss attacks.
Types of Cross Site Scripting
Reflected Xss - This type of XSS attack takes place when the web application returns a response that contains some or all of the website details. The script or the payload is not stored in the website or webpage. 
Stored Xss - This kind of attack is similar to reflected Xss however the payload/script remains in the website and everytime the page is loaded the malicious attack happens.
DOM Xss -This attack can also be delivered via a URL containing a dangerous script. However, instead of loading the payload in the HTTP response, the attack is carried out by maliciously manipulating the DOM environment.
How do you prevent this?
Validate input - All the user inputs should be validated, for example the email ID input field ensure it is a properly formatted email address
Sanitize every script/input - Configure the filter to identify some common scripting strings and edit them or delete them before accepting the input data. Example - the script can be nested so to avoid that you can use this simple code which will replace any command using script with a blank $name = preg_replace( ‘/<(.*)s(.*)c(.*)r(.*)i(.*)p(.*)t/i, ‘ ‘ , 
Regular testing of the website by the security team.
Output encoding -  translating special characters into some different but equivalent variable.