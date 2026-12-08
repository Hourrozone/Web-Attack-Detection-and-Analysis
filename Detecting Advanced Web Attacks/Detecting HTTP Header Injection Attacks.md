# Detecting HTTP Header Injection Attacks

## What is HTTP Header Injection?

The rapid growth of web applications and the increasing reliance on the HTTP protocol have brought about new security challenges. One such challenge is the threat of HTTP header injection. Cyber attackers with malicious intent can exploit this vulnerability to manipulate or inject unauthorized content into HTTP headers, potentially leading to severe security breaches. As a website owner or developer, it is crucial to understand the risks associated with HTTP header injection and employ effective detection mechanisms to safeguard your application and its users.

In this training, we will delve into the world of HTTP header injection, exploring its impact and consequences. We will discuss the basics of HTTP headers and their significance in web communication. Furthermore, we will shed light on the various attack vectors that adversaries can employ to inject rogue headers, compromising the integrity and security of your web application.

But fear not! We will not leave you defenseless against these threats. Our focus will also be on proactive measures and practical techniques for detecting HTTP header injection attempts. By implementing proper detection mechanisms, you can fortify your web application's security posture and mitigate the risks posed by this vulnerability.

So, whether you are a web developer concerned about securing your application or a security enthusiast interested in understanding the nuances of HTTP header injection, this training is your comprehensive guide. Let's dive in and equip ourselves with the knowledge and tools needed to detect and prevent HTTP header injection attacks effectively. But first, What is HTTP?

HTTP stands for Hypertext Transfer Protocol. It is a protocol used for communication between a client and a server over the Internet. HTTP is the foundation of data communication for the World Wide Web.

When a client, such as a web browser, makes a request to a server, it sends an HTTP request. The server responds with an HTTP response containing the requested data. The HTTP request and response are composed of different components, including HTTP headers.

HTTP headers are additional pieces of information sent along with an HTTP request or response. They provide metadata about the request or response, allowing the client and server to communicate various details and instructions. Headers are represented as key-value pairs, where the key is the header name, and the value is the header's content.

There are different types of HTTP headers:

1. **Request Headers:** These headers are included in an HTTP request and provide information about the client and the requested resource. Some common request headers include:

   - **User-Agent:** Identifies the client software, such as the web browser or user agent.
   - **Host:** Specifies the domain name of the server.
   - **Accept:** Indicates the MIME types the client can handle in the response.
   - **Cookie:** Contains previously stored cookies from the server.

2. **Response Headers:** These headers are included in an HTTP response and provide information about the server's response. Some common response headers include:

   - **Content-Type:** Specifies the MIME type of the response content.
   - **Content-Length:** Indicates the length of the response content in bytes.
   - **Server:** Identifies the software or server technology used.
   - **Set-Cookie:** Instructs the client to store a cookie.

3. **General Headers:** These headers are used in both requests and responses and provide general information about the message. Some common general headers include:

   - **Cache-Control:** Specifies caching directives for the client or server.
   - **Connection:** Specifies whether the connection should be kept alive or closed.
   - **Date:** Indicates the date and time when the message was generated.

4. **Entity Headers:** These headers are included in both requests and responses when sending entity-related information. Some common entity headers include:

   - **Content-Encoding:** Specifies the encoding applied to the content.
   - **Content-Language:** Indicates the language of the content.
   - **Content-Disposition:** Provides instructions on how the content should be displayed or processed.

HTTP headers play a crucial role in controlling and managing the communication between clients and servers. They allow for customization, content negotiation, and various optimizations in the HTTP protocol.

HTTP header injection refers to a security vulnerability that occurs when an attacker manipulates or injects unauthorized content into HTTP headers. HTTP headers are essential components of the HTTP protocol used for communication between a client (such as a web browser) and a server.

The vulnerability arises when input from an untrusted source is not properly validated or sanitized before being included in an HTTP header. Attackers exploit this weakness by inserting malicious content into headers, which can have detrimental consequences for the affected web application and its users.

The injected content can include arbitrary data such as additional headers, newlines, or even specially crafted commands. The primary goal of HTTP header injection attacks is typically to manipulate the behavior of the web application, deceive users, or gain unauthorized access to sensitive information.

There are several techniques attackers employ to carry out HTTP header injection attacks, including:

1. **CRLF Injection:** Attackers insert Carriage Return (CR) and Line Feed (LF) characters into the header value, allowing them to inject additional headers or modify existing ones. This can lead to various security exploits, such as cross-site scripting (XSS) or session hijacking.

2. **Response Splitting:** By injecting CR and LF characters, attackers can cause the server to generate multiple responses, potentially leading to security breaches, cache poisoning, or information leakage.

3. **Content Spoofing:** Attackers manipulate headers to modify the content-type or content-disposition, tricking the user's browser into processing the response differently than intended. This can result in the execution of malicious scripts or the download of malicious files.

The consequences of successful HTTP header injection attacks can be severe. They may include unauthorized data disclosure, session hijacking, cross-site scripting (XSS), server-side request forgery (SSRF), or remote code execution.

To protect web applications against HTTP header injection, developers should adopt secure coding practices. This involves ensuring proper input validation and sanitization, adhering to strict whitelisting and blacklisting techniques, and employing suitable security measures such as output encoding and secure header configuration.

Detecting HTTP header injection attacks often involves analyzing the application's behavior and scrutinizing the headers for any unexpected or suspicious content. By implementing robust detection mechanisms, web developers can identify and respond to potential attacks promptly, safeguarding the application and its users from malicious exploitation.

## How HTTP Header Injection Works?

HTTP header injection occurs when an attacker is able to manipulate the content of HTTP headers sent by a client or received by a server. This vulnerability can lead to various security risks and attacks.

Here's an overview of how HTTP header injection works:

1. **HTTP Headers:** HTTP headers are part of the HTTP protocol and contain additional information about a request or response. Headers consist of a name-value pair, such as `Content-Type: application/json`.

2. **User Input:** The vulnerability arises when user-controllable input is not properly validated or sanitized before being included in an HTTP header. This input can come from various sources, including user-supplied data, cookies, or even data fetched from other parts of the application.

3. **Malicious Injection:** An attacker can manipulate the user input by injecting special characters or control characters that can modify or add new headers. For example, an attacker may insert line breaks (`%0D%0A` or `\r\n`) to break out of the existing header and create new headers.

4. **Impact:** HTTP header injection can have several consequences depending on the specific context and how the application handles the manipulated headers. Some common impacts include:

   - **Cross-Site Scripting (XSS):** Attackers can inject malicious scripts through headers, leading to XSS attacks.
   - **Cache Poisoning:** Manipulating headers can result in incorrect caching behavior, leading to cache poisoning attacks.
   - **HTTP Response Splitting:** By injecting headers, attackers can manipulate the server's response and potentially inject arbitrary content.
   - **Session Hijacking:** Injected headers can be used to steal or manipulate session-related information, leading to session hijacking.

5. **Exploitation:** Exploiting HTTP header injection vulnerabilities requires careful crafting of the injected data to achieve the desired effect. Attackers may leverage tools or scripts to automate the injection process and perform tests to identify potential vulnerabilities.

Here's an example of vulnerable code that demonstrates an HTTP header injection vulnerability in a Java servlet:

<img width="1076" height="450" alt="image" src="https://github.com/user-attachments/assets/116482e6-3c64-4716-9178-2533c0fa6744" />

In this example, the code retrieves user input from the request parameter "name" and directly includes it in the value of the "X-User" HTTP response header. However, this code does not perform any validation or sanitization on the user input before incorporating it into the header value.

An attacker can exploit this vulnerability by submitting a manipulated value for the "name" parameter that includes line breaks (%0D%0A or \r\n). For instance, consider the following malicious input:

```text
John Doe%0D%0AInjected-Header: Malicious-Value
```

When this input is passed to the vulnerable code, the resulting HTTP response will contain two headers instead of one:

```http
X-User: Welcome, John Doe

Injected-Header: Malicious-Value
```

This allows the attacker to inject an additional header, "Injected-Header," with a value of their choice. Depending on the context and the server's behavior, this injection could lead to various security implications, such as cache poisoning, cross-site scripting (XSS), or other attacks.

Here are a few examples of payloads that attackers may use to exploit HTTP header injection vulnerabilities:

1. **Injecting additional headers:**

   ```http
   User-Agent: Mozilla/5.0\r\nInjected-Header: Malicious-Value\r\n\r\n
   ```

2. **Modifying an existing header:**

   ```http
   Referer: http://www.example.com/%0D%0AInjected-Header: Malicious-Value
   ```

3. **Performing a cache poisoning attack:**

   If-None-Match: "12345"\r\n\r\nHTTP/1.1 200 OK\r\nInjected-Header: Malicious-Value\r\n

4. **Exploiting XSS:**

   ```html
   User-Agent: <script>alert('XSS')</script>
   ```

5. **Manipulating cookies:**

   ```http
   Cookie: sessionID=12345%0D%0AInjected-Header=Malicious-Value
   ```

These payloads demonstrate different ways in which an attacker can manipulate HTTP headers to perform various types of attacks, such as injecting additional headers, modifying existing headers, exploiting XSS vulnerabilities, or manipulating cookies.

It's important to note that these are just examples, and actual payloads may vary depending on the specific context and application being targeted. The payloads can be customized and combined creatively by attackers to achieve their desired goals.

## Impact of HTTP Header Injection

HTTP header injection vulnerabilities can have significant impacts on the security and functionality of web applications. Here are some of the potential impacts:

1. **Cross-Site Scripting (XSS):** By injecting malicious content into HTTP headers, attackers can exploit XSS vulnerabilities. This allows them to execute arbitrary scripts in the context of the user's browser, potentially leading to unauthorized actions, data theft, or session hijacking.

2. **Cache Poisoning:** Manipulating headers can lead to incorrect caching behavior. Attackers can inject headers to serve malicious content to unsuspecting users or cause cache poisoning attacks where the server serves manipulated or malicious responses to multiple users.

3. **HTTP Response Splitting:** Injection of headers can allow attackers to manipulate the server's response and potentially inject arbitrary content. This can lead to various security risks, such as response tampering, information disclosure, or HTTP response splitting attacks.

4. **Session Hijacking:** HTTP header injection can be used to tamper with session-related headers, leading to session hijacking. By manipulating headers such as cookies or authentication tokens, attackers can impersonate other users, gain unauthorized access, or perform actions on behalf of legitimate users.

5. **Security Bypass:** In some cases, attackers can exploit header injection vulnerabilities to bypass security controls or filters. By injecting specially crafted headers, they may manipulate the application's behavior, evade security mechanisms, or gain unauthorized access to restricted areas.

6. **Information Disclosure:** Header injection attacks can also result in information disclosure. Attackers may inject headers to reveal sensitive information such as internal IP addresses, server names, or directory structures, which can be leveraged for further attacks or reconnaissance.

It is crucial for developers and security professionals to understand the potential impacts of HTTP header injection vulnerabilities and implement appropriate security measures, such as input validation, output encoding, and secure coding practices, to prevent and mitigate such risks.

## Prevention Methods for HTTP Header Injection

To prevent HTTP header injection vulnerabilities, consider the following best practices:

1. **Input Validation and Sanitization:** Implement strict input validation and sanitization techniques to ensure that user-supplied input is free from any special characters or control characters that can be used for injection. Validate and sanitize all user input before incorporating it into HTTP headers.

2. **Output Encoding:** Encode or escape any user-controllable data that is included in HTTP headers to prevent unintended interpretation of special characters. Use proper encoding techniques such as URL encoding or HTML entity encoding based on the specific context.

3. **Whitelist Validation:** Implement a whitelist-based validation approach to allow only specific characters or patterns in user input. Validate that the user input matches the expected format and reject any input that contains unexpected or disallowed characters.

4. **Contextual Output Encoding:** Ensure that user-controlled data is properly encoded based on the context in which it is used. For example, if user input is placed within an HTTP header value, ensure that it is correctly encoded to prevent header injection.

5. **Separation of Concerns:** Separate user input from HTTP header values whenever possible. Avoid directly incorporating user input into headers and instead use a separate mechanism, such as variables or server-side templates, to construct headers.

6. **Security Libraries and Frameworks:** Utilize security libraries and frameworks that provide built-in protections against header injection vulnerabilities. These tools often include features for automatic encoding, output validation, and secure header handling.

7. **Keep Software Up to Date:** Regularly update and patch your web application framework, server software, and libraries to ensure they are not vulnerable to known header injection exploits. Stay informed about security advisories and apply patches promptly.

By implementing these preventive measures, you can significantly reduce the risk of HTTP header injection vulnerabilities and enhance the security of your web applications.

Here's an updated version of the vulnerable code example, incorporating input validation and proper encoding to prevent HTTP header injection:

<img width="1176" height="486" alt="image" src="https://github.com/user-attachments/assets/f05af987-1fd7-445e-a173-a7baac8211ac" />

In the updated code:

- The user input is passed through a `sanitizeInput()` function, which performs input validation and sanitization to remove or encode any special characters that could be used for injection.

- The sanitized input is then used to construct the header value, ensuring that it does not contain any potentially malicious content.

- By separating user input from the header value construction and applying input validation, we mitigate the risk of HTTP header injection.

The `sanitizeInput()` function should implement appropriate validation and encoding techniques based on your specific requirements and input context. It may include steps such as removing line breaks, encoding special characters, or implementing a whitelist-based validation approach.

Remember to adapt the validation and sanitization process to your application's needs and consider any additional security measures necessary based on the specific use case.

## Detecting HTTP Header Injection Attacks

As a Security Operations Center (SOC) analyst, you can detect potential HTTP header injection attacks by monitoring network traffic and analyzing relevant logs. Here are some approaches to consider:

- **Network Traffic Analysis:** Use network monitoring tools or intrusion detection systems (IDS) to capture and analyze network traffic. Look for abnormal or suspicious patterns in the HTTP headers, such as unexpected line breaks or unusual characters.
- **Log Analysis:** Monitor and analyze relevant logs, such as web server access logs and application logs. Pay attention to the HTTP request and response headers. Look for anomalies, such as headers that contain unexpected or malicious content, or headers that are unusually long or contain special characters.
- **Security Information and Event Management (SIEM) System:** Utilize a SIEM system to aggregate and correlate log data from various sources, including web servers and application servers. Develop specific rules or alerts to detect HTTP header injection patterns or known attack payloads.
- **Regular Expression (Regex) Matching:** Use regular expressions to search for specific patterns or payloads that are indicative of HTTP header injection attacks. Craft regex patterns that match common injection payloads or known attack signatures, and apply them to the relevant log data.
- **Signature-based Detection:** Leverage threat intelligence feeds or security vendors' databases to obtain signatures or indicators of known HTTP header injection attacks. Use these signatures to detect matching patterns in the log data or network traffic.
- **Real-time Monitoring:** Implement real-time monitoring and alerting mechanisms to detect and respond to suspicious HTTP header behavior. Set up alerts for specific conditions, such as headers that exceed defined length limits or headers containing forbidden characters.

Here's an example of an Nginx access log file entry that includes a potential HTTP header injection attack:

<img width="2048" height="412" alt="image" src="https://github.com/user-attachments/assets/ab417dee-8e88-4525-9a89-728b34afdcfb" />

In this example, the log entry shows a GET request to `/example-page` with a suspicious payload in the `User-Agent` header. The payload `<?php system('ls -la'); ?>` indicates a potential attempt to execute arbitrary code on the server using the `system` function.

<img width="2048" height="450" alt="image" src="https://github.com/user-attachments/assets/81d26b79-94d5-4fa4-b411-10708de6f022" />

In this example, the log entry shows a GET request to /example-page with a suspicious payload in the Referer header. The payload includes a line break (%0d%0a) and a custom header X-Payload containing the value malicious-script. This combination suggests a potential HTTP header injection attempt, where the attacker tries to manipulate the Referer header and introduce their own custom header.

<img width="2048" height="896" alt="image" src="https://github.com/user-attachments/assets/9ea9d529-5e08-4a6e-8904-a55dbc358833" />

In these examples:

1. The first log entry demonstrates a potential header injection attack by manipulating the `Referer` header and introducing a custom header `X-Payload` containing an XSS payload.

2. The second log entry shows a potential injection attempt by modifying the `User-Agent` header with a line break (`%0d%0a`) and an additional header `X-Inject` containing an HTML script tag.

3. The third log entry showcases a potential injection attack in a POST request, where the `User-Agent` header is manipulated with a line break (`%0d%0a`). The `Content-Type` header is also tampered with, followed by an additional header `X-Payload` containing JSON data with an XSS payload.

This regex pattern that can help detect potential HTTP header injection in Nginx log files:

```regex
/(?i)\b(GET|POST|HEAD)\b.*HTTP\/\d\.\d".*((?:%[0-9a-fA-F]{2}){2,}|[\x00-\x1F\x7F<>]|(?:[a-zA-Z0-9]+-)*[a-zA-Z0-9]+\[a-zA-Z0-9]+)/gm
```

This regex pattern targets the request line in Nginx log entries and checks for two potential indicators of header injection:

1. **Special Characters:** `[\x00-\x1F\x7F<>]`

   - Matches any control characters or characters with special significance in HTTP headers. These characters should not normally appear in header values.

2. **Encoded Characters:** `(?:%[0-9a-fA-F]{2}){2,}`

   - Matches consecutive occurrences of percent-encoded characters (e.g., `%20`, `%3C`). These can be used to obfuscate malicious content or inject special characters into headers.

To use this regex pattern, you can apply it to the relevant fields in your Nginx log entries, typically the request line or specific header fields. Apply the pattern using a suitable regex matching tool or programming language.

## Summary

In this training, we learned the following key points about detecting HTTP header injection:

- **Understanding HTTP Protocol:** We familiarized ourselves with the structure and format of HTTP requests and responses, gaining a comprehensive understanding of the various headers used.
- **Attack Patterns:** We studied common attack patterns used in header injection attacks, including injecting line breaks, special characters, and encoded payloads into headers.
- **Log Analysis:** We learned to monitor and analyze network traffic or log files generated by web servers, proxies, or WAFs. By looking for abnormal or unexpected patterns in headers, such as unusual line breaks or unexpected headers, we can identify potential header injection attacks.
- **Regular Expressions (Regex):** We explored the use of regex patterns specifically designed to detect HTTP header injection patterns. These patterns can help identify malicious or suspicious payloads within headers.

By applying these lessons, we are equipped with the knowledge and skills to effectively detect and respond to HTTP header injection attacks, strengthening the security of web applications. Next lesson we’ll cover the SSRF.
