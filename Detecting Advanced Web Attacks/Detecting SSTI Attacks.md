# Detecting SSTI Attacks

## What is Server-Side Template Injection?

For a better understanding of Server-Side Template Injection let’s quickly have a look at what is Template Engine.

A template engine is a software component that enables web developers to generate dynamic content by combining static templates with data from a database or other source. Templates are pre-designed layouts or HTML code that can be reused across multiple pages of a website or web application, allowing developers to save time and maintain consistency in the appearance and structure of their site.

Template engines provide a way to populate templates with data by using placeholders, called variables, that are replaced with actual values at runtime. For example, a template for a blog post might contain variables for the post title, author, and content. When a user requests the blog post, the template engine retrieves the data from the database and inserts it into the template to generate a fully-formed HTML page.

Some popular template engines used in web development include Mustache, Handlebars, Twig, and Jinja2. These engines provide features such as conditional logic, looping constructs, and filters to enable developers to create complex templates that can be customized based on user input or other factors.

Here's an example of how Jinja, a popular Python-based template engine, can be used to generate dynamic HTML pages:

<img width="1412" height="1046" alt="image" src="https://github.com/user-attachments/assets/bc5e582e-cd3a-4e17-9f2e-58a8ee3ca2a7" />

In this example, we have a basic HTML template that includes variables and control structures defined using Jinja syntax. Here's what each section of the template does:

- `{{ page_title }}`: This is a variable that will be replaced with the title of the page.
- `{{ user_name }}`: This is a variable that will be replaced with the name of the user viewing the page.
- `{% for post in recent_posts %}` and `{% endfor %}`: This is a control structure that will loop through a list of recent blog posts and generate an HTML list with links to each post.
- `{{ post.url }}` and `{{ post.title }}`: These are variables that will be replaced with the URL and title of each recent blog post.
- `{{ current_date.strftime('%B %d, %Y') }}`: This is a variable that will be replaced with today's date in a specific format.

To use this template in a Python web application, we would pass in values for the variables and control structures using a context object:

<img width="1142" height="934" alt="image" src="https://github.com/user-attachments/assets/8b3cb954-2fa3-4d6d-a3b6-268776800ba8" />

In this example, we create a Template object from the HTML file containing our Jinja template. We then create a context dictionary with values for each of the variables and control structures in the template. Finally, we render the template with the context using the render method and get back the fully-formed HTML page as a string.

While template engines can be powerful tools for generating dynamic content, they can also introduce security vulnerabilities if not used properly. For example, Server-Side Template Injection (SSTI) is a type of vulnerability that occurs when an attacker is able to inject malicious code into a template engine, leading to potential compromise of the web application or server. Therefore, it is important for developers to carefully validate and sanitize all user input before passing it to the template engine to prevent such attacks.

Server-Side Template Injection (SSTI) is a type of vulnerability that occurs when an attacker is able to inject malicious code into a web application's template, which is then executed on the server-side. Templates are commonly used in web applications to generate dynamic content and present data to users.

In an SSTI attack, the attacker exploits a vulnerability in the web application's template engine, such as a lack of input validation or sanitization, to inject arbitrary code into the template. The injected code is then executed on the server-side, which can lead to a range of serious consequences, such as data theft, remote code execution, and complete compromise of the server.

SSTI attacks are particularly dangerous because they can be difficult to detect and prevent. Unlike other types of attacks, such as SQL injection or cross-site scripting (XSS), which typically target user input, SSTI attacks target the template engine itself. This means that the attacker does not need to have direct access to the application's database or server-side code to carry out the attack.

## Server-Side Template Injection Possible Vectors

Server-Side Template Injection (SSTI) vulnerabilities can occur in web applications that use template engines to generate dynamic content. These vulnerabilities allow attackers to inject and execute their own code on the server-side, potentially leading to complete compromise of the web application or server.

There are several possible vectors of SSTI attacks that can be exploited by attackers. Some of the most common vectors include:

1. **User input:** SSTI vulnerabilities can occur when user-supplied data is not properly sanitized or validated before being passed to a template engine. This can allow an attacker to inject malicious code into the template and execute it on the server-side.

2. **Query string parameters:** Attackers can also inject malicious code into query string parameters used to construct a URL. This can cause the web application to execute the injected code on the server-side.

3. **Form data:** Attackers can also inject malicious code into form data submitted by users, which is then passed to the template engine to generate dynamic content.

4. **Cookies:** SSTI vulnerabilities can also occur when cookies are used to store user data that is then passed to the template engine. If an attacker is able to manipulate the data stored in the cookie, they can inject and execute their own code on the server-side.

5. **Other sources of data:** In addition to user input, SSTI vulnerabilities can also occur when data is sourced from other places such as APIs or databases, and not properly sanitized before being passed to the template engine.

## How Server-Side Template Injection Works?

Server-Side Template Injection (SSTI) works by exploiting vulnerabilities in web applications that use server-side templating engines to generate dynamic content. In a typical web application, the server generates HTML pages dynamically by using a templating engine to fill in predefined placeholders in a template with values provided by the server.

SSTI vulnerabilities occur when the server fails to properly sanitize user-supplied data or other sources of data before passing it to the templating engine. Attackers can exploit these vulnerabilities by injecting malicious code into the template that is executed on the server-side.

Here's an example of how SSTI can work:

1. The attacker sends a request to the web application that includes a specially crafted payload in a user input field.
2. The web application receives the request and passes the user input to the templating engine without proper sanitization.
3. The templating engine interprets the payload as valid code and executes it on the server-side.
4. The attacker's code is executed on the server-side and can perform actions such as accessing sensitive data, modifying files, or executing arbitrary commands.

For example, an attacker might inject the following payload into a user input field:

```text
{{ 7*'7' }}
```

If this payload is passed to a templating engine that supports arithmetic operations, it will be interpreted as valid code and executed on the server-side. The result of this expression would be the string '7777777', which would then be included in the generated HTML page.

However, an attacker could also inject more malicious code, such as executing operating system commands, reading files, or accessing sensitive data. This can allow an attacker to take control of the server or gain access to sensitive information.

To prevent SSTI attacks, it is important to properly sanitize all user input and other sources of data before passing them to the templating engine. This can involve validating input against a strict whitelist of allowed characters or using specialized libraries or frameworks designed to prevent SSTI attacks.

Here is an example of code that contains an SSTI vulnerability:

<img width="1260" height="784" alt="image" src="https://github.com/user-attachments/assets/9239e875-0b4b-4c75-ba24-e7da7b9303ca" />

In this code, the Flask web application takes a user-supplied parameter 'name' from the URL query string, and passes it directly to the render_template_string function without proper sanitization or validation. This means that an attacker could potentially inject malicious code into the 'name' parameter and execute it on the server-side.

For example, an attacker could inject the following payload into the 'name' parameter:

```text
{{ 7*'7' }}
```

If the web application is vulnerable to SSTI, this payload would be interpreted as valid code by the render_template_string function, and the resulting HTML page would contain the string '7777777'.

An attacker could also inject more malicious code, such as executing system commands, reading sensitive files, or accessing database information. This could allow the attacker to take control of the server or gain access to sensitive information.

## Impact of Server-Side Template Injection

Server-Side Template Injection (SSTI) vulnerabilities can have a significant impact on the security of a web application and the data it handles. Here are some of the potential impacts of an SSTI attack:

### Data Disclosure

An attacker could use SSTI to access sensitive information such as user credentials, database contents, configuration files, and other data stored on the server.

### Code Execution

An attacker could execute arbitrary code on the server-side, potentially leading to the takeover of the entire server. The attacker could use this access to launch further attacks or steal additional data.

### Malware Injection

An attacker could inject malicious code or scripts into the web application, infecting users who visit the site with malware or other malicious software.

### Denial of Service (DoS)

An attacker could use SSTI to overwhelm the server with requests, causing it to crash or become unresponsive, leading to a denial of service for legitimate users.

### Reputation Damage

An SSTI attack could damage the reputation of the web application and the organization that hosts it. Users may lose trust in the web application, leading to a loss of business and revenue.

Overall, SSTI vulnerabilities are serious security risks that need to be addressed promptly to prevent data breaches, server takeovers, and other malicious activities. Regular security testing and patching of web applications can help to identify and mitigate SSTI vulnerabilities before they can be exploited by attackers.

## Prevention Methods for Server-Side Template Injection

Preventing SSTI vulnerabilities requires a multi-layered approach that involves several best practices and techniques. Here are some of the ways you can prevent SSTI vulnerabilities in your web applications:

1. **Use a secure template engine:** Choose a template engine that is known to be secure and has built-in protections against SSTI vulnerabilities. For example, Jinja2 and Twig are widely used template engines that have built-in protections against SSTI vulnerabilities.

2. **Use a Content Security Policy (CSP):** Implement a CSP that limits the sources of JavaScript and other executable code on the web page. This can help to prevent XSS attacks that could be used to inject SSTI payloads.

3. **Input validation:** Validate all user input and other sources of data before passing them to the template engine. This can involve using specialized libraries or frameworks designed to prevent SSTI attacks or writing custom code to validate input against a strict whitelist of allowed characters.

4. **Use Context-Specific Escaping:** Use context-specific escaping to protect against XSS and SSTI attacks. This involves encoding user input in a way that prevents it from being interpreted as executable code.

5. **Sanitize User Input:** Sanitize user input to remove potentially harmful characters or sequences. This can involve stripping out any code or characters that could be used to execute malicious code.

6. **Keep software up to date:** Keep the web application and its components up-to-date with the latest security patches and updates. This helps to reduce the risk of known vulnerabilities being exploited.

By following these best practices, web developers can prevent SSTI vulnerabilities and protect their applications from potential security breaches. It's important to remember that no single solution can prevent all vulnerabilities, so a multi-layered approach to security is always recommended.

Here is a fixed version of the vulnerable code provided earlier, with added input validation to prevent SSTI attacks:

<img width="1260" height="896" alt="image" src="https://github.com/user-attachments/assets/2aa0c481-380c-4068-9d45-0fce51eb3bef" />

In this fixed version of the code, we have added input validation to the 'name' parameter before passing it to the render_template_string function. The regular expression allows only alphanumeric characters and underscores in the 'name' parameter. If the 'name' parameter contains any other characters, the function returns an error message instead of rendering the template.

By validating user input in this way, we can prevent SSTI attacks by ensuring that the 'name' parameter does not contain any malicious code or special characters that could be interpreted as code by the template engine.

## Detecting Server-Side Template Injection Attacks

In the first part, we gave a brief overview of Server-Side Template Injection and provided methods for preventing this vulnerability. In this section, we will explore various techniques for detecting SSTI vulnerabilities and provide tips to make the detection process easier. Before we proceed, let's take a quick look at some example payloads that can be used to exploit the Server-Side Template Injection vulnerability.

### Example SSTI Payloads

```text
{{2*2}}[[3*3]]
{{3*3}}
{{3*'3'}}
<%= 3 * 3 %>
${6*6}
${{3*3}}
@(6+5)
#{3*3}
#{ 3 * 3 }
{{dump(app)}}
{{app.request.server.all|join(',')}}
```

Here is an example of an Nginx log entry that may indicate an SSTI attack:

<img width="2048" height="450" alt="image" src="https://github.com/user-attachments/assets/c196824f-f096-4c5b-9a6d-a2ddaf3812fb" />

In this example, an HTTP GET request was made to the '/greet' endpoint, with a query string parameter 'name' that contains an SSTI payload: `{{%20config.items()%20}}`.

The `%20` characters are URL-encoded spaces, which are used to separate the different parts of the payload. The `config.items()` method is a Python function that retrieves a dictionary of all the configuration variables in the application.

If the application is vulnerable to SSTI, this payload could cause the template engine to execute the `config.items()` function and return a dictionary of configuration variables to the attacker.

This log entry can help to detect SSTI attacks by indicating that an SSTI payload was sent to the application and potentially executed by the template engine. By monitoring the web server logs and looking for unusual or suspicious payloads, security analysts can identify potential SSTI attacks and take action to mitigate them.

<img width="2048" height="412" alt="image" src="https://github.com/user-attachments/assets/39f5df8f-e475-47be-b666-11bf10db7288" />

<img width="2048" height="636" alt="image" src="https://github.com/user-attachments/assets/81799cef-1dad-4625-9b57-a2c56e3c44ae" />

In the first log entry, an HTTP GET request was made to the '/greet' endpoint with a payload of `{{7*7}}`, which represents an SSTI payload that will be evaluated by the server-side template engine. The response code was 200, indicating a successful request.

In the second log entry, an HTTP POST request was made to the '/search' endpoint with no payload, but this does not necessarily mean that the request was not vulnerable to SSTI. It's possible that the payload was sent in a request parameter or in the request body, which may not be visible in the Nginx access log.

In the third log entry, an HTTP GET request was made to the '/admin' endpoint with a payload of `{{1+2}}`, which is another SSTI payload that will be evaluated by the template engine. However, in this case, the server returned a response code of 500, indicating that an error occurred during template evaluation. This could be a sign that the server has some protection mechanisms in place to detect and prevent SSTI attacks.

So it can clearly be seen user sends to SSTI payload from source IP 203.0.113.3 on dates 15/Apr/2023:15:10:05 and 15/Apr/2023:15:12:35.

In conclusion, Server-Side Template Injection is a dangerous vulnerability that can have serious consequences if left unchecked. It can be used by attackers to gain unauthorized access to sensitive data, execute arbitrary code, and take control of the server. However, by understanding the techniques used by attackers, detecting and preventing SSTI attacks can be easier.

In this lesson, we covered the Server-Side Template Injection attack. We talked about how the vulnerability appears, and prevention&detection methods. Next lesson we’ll cover ELI injection.
