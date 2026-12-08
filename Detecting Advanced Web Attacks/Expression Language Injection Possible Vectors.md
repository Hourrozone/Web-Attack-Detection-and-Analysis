# Detecting ELI Attacks

## What is Expression Language Injection?

An expression language is a computer language used to specify and manipulate values or expressions. It is commonly used in the context of web development, particularly for web application frameworks, to provide a means of specifying dynamic content and behavior in web pages.

Expression languages are used to embed expressions within markup or configuration files. They can also be used in other contexts, such as in scripting languages or in programming languages that allow for embedded expressions.

One of the most widely used expression languages is the JavaServer Pages (JSP) expression language, which is used to embed expressions within JSP pages. Other popular expression languages include the Unified Expression Language (UEL), used in JavaServer Faces (JSF) web applications, and the Expression Language (EL) used in the Spring Framework for Java web development.

In summary, an expression language provides a way to dynamically specify values or expressions within a larger document or application.

Expression Language (EL) injection is a type of security vulnerability that can occur in web applications that use expression languages, such as the JavaServer Pages (JSP) expression language. It occurs when an attacker is able to inject malicious code into an expression that is evaluated by the expression language interpreter, allowing them to execute arbitrary code or steal sensitive information.

EL injection vulnerabilities typically occur when an application fails to properly validate user input before using it in an expression. Attackers can exploit this vulnerability by submitting specially crafted input that includes malicious code, such as scripts or commands, which are then evaluated by the expression language interpreter.

The consequences of an EL injection attack can be severe, ranging from unauthorized data access to complete system compromise. To prevent this type of vulnerability, developers should validate all user input and sanitize it before using it in any expression language statements. In addition, it is important to restrict the use of expression languages to trusted sources and to disable them altogether in any user-controlled input or data. Web application security scanners can also be used to automatically detect and report EL injection vulnerabilities.

In summary, EL injection is a serious security vulnerability that can occur in web applications that use expression languages, and developers must take precautions to prevent it.

## Expression Language Injection Possible Vectors

Expression Language Injection (ELI) vulnerabilities can occur in web applications that use expression languages, such as JavaServer Pages (JSP), JavaServer Faces (JSF), and Spring Framework. ELI vulnerabilities typically occur when an attacker is able to inject malicious code into an expression that is evaluated by the expression language interpreter.

ELI vulnerabilities can occur in various parts of the application, including:

- **User input fields:** If the application accepts user input and uses it in an expression language statement without proper validation and sanitization, an attacker may be able to inject malicious code.
- **URLs:** If the application uses user-controlled input to construct URLs that are then used in an expression language statement, an attacker may be able to inject malicious code into the URL.
- **Hidden fields:** If the application uses hidden fields to store user input, an attacker may be able to modify the value of the hidden field and inject malicious code.
- **Cookies:** If the application uses cookies to store user data, an attacker may be able to modify the value of the cookie and inject malicious code.
- **HTTP headers:** If the application uses user-controlled input to construct HTTP headers, an attacker may be able to inject malicious code into the header.

In general, any part of the application that uses user input or user-controlled data in an expression language statement may be vulnerable to ELI. Therefore, it is important for developers to properly validate and sanitize all user input before using it in an expression language statement, and to limit the use of expression languages to trusted sources.

## How Expression Language Injection Works?

Expression Language Injection (ELI) works by exploiting vulnerabilities in web applications that use expression languages, such as JavaServer Pages (JSP), JavaServer Faces (JSF), and Spring Framework. Expression languages are used to dynamically generate content in web pages by evaluating expressions that include variables, functions, and operators. ELI occurs when an attacker is able to inject malicious code into an expression that is evaluated by the expression language interpreter, which can lead to various types of attacks.

Here is an example of how ELI works:

Suppose a web application includes a JSP page that displays the balance of a user's account. The JSP page uses an expression language statement to retrieve the user's account balance from a database:

```text
${account.balance}
```

The expression language interpreter will evaluate the expression and display the account balance on the page. However, if the application does not properly validate and sanitize user input, an attacker may be able to inject a malicious expression into the page:

```text
${1+1}
```

In this case, the expression language interpreter will evaluate the expression and display the result (2) on the page instead of the user's account balance.

An attacker may use ELI to perform various types of attacks, such as:

### Cross-site scripting (XSS) attacks

An attacker may be able to inject a script or HTML code into the page that can steal user data or hijack user sessions.

### Remote code execution (RCE) attacks

An attacker may be able to inject code that allows them to execute arbitrary commands on the server, allowing them to take control of the application or the underlying system.

### SQL injection attacks

An attacker may be able to inject SQL commands into the application's database, allowing them to access or modify sensitive data.

In summary, ELI works by exploiting vulnerabilities in web applications that use expression languages, allowing attackers to inject malicious code into expressions that are evaluated by the interpreter and perform various types of attacks.

Here's an example of vulnerable code that is susceptible to Expression Language Injection (ELI):

```java
// This example uses the Spring Framework to generate a dynamic web page

// that displays a list of users and their account balances
```

<img width="1480" height="1156" alt="image" src="https://github.com/user-attachments/assets/57288b28-87e6-408e-8edf-b590000e35e0" />

In this code, the listUsers method retrieves a list of all users from a database using the userService, adds the list to the Model object, and returns the name of the view userList. The view userList uses an expression language statement to iterate over the list and display the name and account balance of each user:

<img width="1346" height="1120" alt="image" src="https://github.com/user-attachments/assets/ac8cfddb-f6b8-410f-8b77-005ff9bee501" />

However, this code is vulnerable to ELI because it uses user input (userId) to retrieve a user from the database in the userDetails method. An attacker can modify the value of the userId parameter to inject a malicious expression into the userDetails view.

<img width="1346" height="672" alt="image" src="https://github.com/user-attachments/assets/d3f38c39-51a4-4737-bbfb-839d05a7ca82" />

In this example, an attacker can modify the userId parameter to inject a malicious expression, such as `${1+1}` or `${user.password}`, which will be evaluated by the expression language interpreter and displayed on the page. The userDetails view does not properly validate or sanitize user input, which makes it vulnerable to ELI attacks.

## Impact of Expression Language Injection

Expression Language Injection (ELI) can have significant impacts on the security and functionality of a web application. Some of the potential impacts of ELI attacks are:

### Data theft

Attackers can use ELI to steal sensitive data, such as user credentials, credit card numbers, or personal information, by injecting malicious expressions into the application and retrieving data from the server.

### Account takeover

Attackers can use ELI to hijack user sessions, bypass authentication controls, or modify user data by injecting malicious expressions into the application.

### Server compromise

Attackers can use ELI to execute arbitrary commands on the server, which can lead to complete system compromise, data destruction, or other types of attacks.

### Application disruption

ELI attacks can disrupt the normal operation of a web application by causing errors, crashes, or other unexpected behavior, which can lead to loss of data or system availability.

### Exploitation of other vulnerabilities

ELI attacks can be used in conjunction with other vulnerabilities, such as SQL injection (SQLi), remote code execution (RCE), or cross-site scripting (XSS), to escalate the impact of the attack and potentially gain full control over the application or server.

In summary, ELI attacks can have significant impacts on the security and functionality of a web application, including data theft, account takeover, server compromise, application disruption, and exploitation of other vulnerabilities. It is important for web developers and security professionals to understand the risks and vulnerabilities associated with ELI and take appropriate measures to prevent, detect, and mitigate these attacks.

## Prevention Methods for Expression Language Injection

It is recommended that applications should minimize the use of user-controllable data in dynamically evaluated code, as it can lead to arbitrary code injection into the server's processing. Safer alternative methods are usually available to implement application functions. However, if it is necessary to incorporate user-supplied data in dynamically evaluated code, it should be strictly validated. It is best to use a whitelist of accepted values or restrict input to short alphanumeric strings to prevent the use of any other data, including code metacharacters, which could be exploited for injection attacks.

## Detecting Expression Language Injection Attacks

To detect Expression Language Injection (ELI) in a web application, it is important to first understand how the application uses expression language evaluation. One common approach is to look for input validation failures or unexpected behavior in response to user input. This could include unexpected output, errors or exceptions, or unexpected behavior in the application.

Another approach is to analyze server logs, such as access logs and error logs, for suspicious requests that contain expression language syntax or payloads. Such payloads could include ELI payloads that attempt to execute arbitrary code on the server or access sensitive information.

One could also perform automated testing with tools specifically designed to detect ELI vulnerabilities in web applications. These tools may perform a combination of static analysis of the application code, as well as dynamic analysis of the application behavior under different inputs.

Ultimately, detecting ELI injection requires a combination of manual and automated testing, as well as a thorough understanding of the application's use of expression language evaluation. Regular security testing and code review can also help identify and prevent ELI vulnerabilities in web applications.

Assuming that the web application is using the Spring framework with a vulnerable implementation of expression language evaluation, an example of a malicious payload that could trigger ELI could be:

```text
${T(java.lang.Runtime).getRuntime().exec('ls')}
```

This payload attempts to execute the 'ls' command on the server by invoking the Runtime.getRuntime() method in Java, which allows running arbitrary commands in the underlying operating system. If this payload is not properly validated or encoded by the web application, it could be interpreted as a valid expression and executed by the server, resulting in arbitrary code execution.

If such a payload is used in a request to a vulnerable web application, it could potentially be logged by the web server in its access logs or error logs. The exact format and content of these logs would depend on the configuration of the web server and the logging settings in use.

(image here)

In this example, the user has made a GET request to the vulnerable endpoint of the web application, passing the ELI payload `${T(java.lang.Runtime).getRuntime().exec('ls')}` as a parameter named param. The server has responded with a 200 status code and a response size of 496 bytes. The user agent string indicates that the request was made using the Chrome browser on a Windows 10 system.

Note that the exact format and content of Nginx access logs can vary depending on the server configuration and logging settings. This is just one example of how an ELI payload could potentially be logged in an Nginx access log.

There are a number of popular Expression Language Injection (ELI) payloads that attackers may use to exploit vulnerable web applications. Some examples of these payloads include:

```text
${T(java.lang.Runtime).getRuntime().exec('command')}
${T(java.lang.Class).forName('java.lang.Runtime').getMethod('getRuntime',null).invoke(null,null).exec('command')}
${request.getSession().setAttribute('attr',value)}
${request.setAttribute('attr',value)}
${sessionScope.attr}
${pageContext.request.contextPath}
${session.setAttribute('attr',value)}
```

These are just a few examples of common ELI payloads that attackers may use. It is important for developers and security professionals to be aware of these payloads and take steps to prevent and detect ELI vulnerabilities in web applications. To detect ELI attacks in Nginx logs, you can look for log entries that contain ELI payloads or suspicious patterns that are commonly used in such attacks. For example, you can search for log entries that contain the following strings:

- `${`: This is the opening syntax for an ELI payload, and may indicate that the request is attempting to inject code into the application.
- `session.`, `pageContext.`, `application.`: These prefixes are commonly used in ELI attacks to access variables or objects in the application context.
- `Runtime`, `ProcessBuilder`, `System`: These are classes or objects that may be used in ELI attacks to execute commands or access system resources.

### Regular Expressions for Detecting ELI

```regex
GET.*\$\%7b.*\%7d.*HTTP\/.*
```

This regular expression looks for HTTP GET requests that contain any expression language syntax enclosed in `${}` brackets. This syntax is commonly used in ELI attacks to inject arbitrary code into a web application. You can modify the regular expression to look for other HTTP methods or different ELI payloads as needed. Also specific keywords can also used like;

```regex
GET.*ProcessBuilder\'.* HTTP\/.*
```

Keep in mind that regular expressions may not catch all ELI attacks, as attackers may use different syntax or payloads to evade detection. It is important to use regular expressions in combination with other security measures, such as input validation and application monitoring, to detect and prevent ELI vulnerabilities in web applications.
