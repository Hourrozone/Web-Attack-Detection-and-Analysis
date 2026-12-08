# Detecting Server-Side Request Forgery Attacks

## What is Server-Side Request Forgery?

Welcome to the training session on Server-Side Request Forgery (SSRF) vulnerability and detection techniques. In today's digital landscape, web application security is of utmost importance to protect sensitive data and ensure the integrity of online systems. SSRF is a critical web security vulnerability that can have severe consequences if left unaddressed. During this training, we will explore what SSRF is, how it can be exploited, its potential impacts, and effective mitigation techniques. By understanding SSRF and its implications, you'll be better equipped to identify, prevent, and address this vulnerability in your web applications.

## Understanding SSRF

Server-Side Request Forgery (SSRF) is a web security vulnerability that allows an attacker to manipulate server-side requests initiated by a web application. It occurs when an attacker can control the URL or parameters of a request made by the server to other internal or external systems. Typically, web applications need to make requests to various resources such as databases, APIs, or other web services. SSRF occurs when an attacker is able to manipulate these requests to access unauthorized resources or gain sensitive information.

## Example: SSRF Exploitation Scenario

Consider a web application that allows users to provide a URL to fetch the content of a web page and display it on the site. The application retrieves the content by making a server-side request to the specified URL. Here's how an attacker could exploit SSRF in this scenario:

1. The attacker discovers the URL input field in the web application and realizes that it is susceptible to SSRF.

2. The attacker submits a malicious URL, such as "http://internal-server/api/get-sensitive-data," pointing to an internal API that is not intended to be publicly accessible.

3. The web application blindly makes a server-side request to the provided URL without proper validation or restrictions.

4. The server initiates the request, targeting the attacker's supplied URL and attempting to fetch the content.

5. Since the attacker controlled the URL, the server unwittingly sends the request to the internal API, breaching the intended security boundaries.

6. The internal API responds to the request and sends back the sensitive data, thinking it is a legitimate request from within the trusted network.

7. The server-side application receives the response from the internal API and may process or display the sensitive data within the web application.

As a result of this SSRF exploit, the attacker successfully accessed the internal API and retrieved sensitive data that was not meant to be exposed publicly. The attacker could further exploit this data or use it for malicious purposes.

This example demonstrates how an attacker can leverage SSRF to bypass security measures and gain unauthorized access to internal resources. It highlights the importance of proper input validation, secure coding practices, and defense mechanisms to mitigate the risk of SSRF vulnerabilities in web applications.

It's important to note that this example is just one scenario, and SSRF can be exploited in various ways depending on the specific vulnerabilities and configurations of the targeted application and infrastructure.

Here's an example of code that showcases a vulnerable implementation susceptible to SSRF:

<img width="1362" height="896" alt="image" src="https://github.com/user-attachments/assets/bb3cddf8-890a-45b2-adca-b18b76226c68" />

In this example, we have a simple Flask application that exposes an endpoint `/fetch` to retrieve the contents of a webpage specified by the `url` query parameter. However, this implementation is vulnerable to SSRF due to inadequate input validation.

An attacker can exploit this vulnerability by providing a malicious URL that points to an internal or sensitive resource. For instance, the attacker can craft a request like `http://internal-server/api/get-sensitive-data`, where internal-server is an internal network resource.

When the vulnerable server receives this request, it will blindly make a server-side request to the supplied URL using the `requests.get()` function, without properly validating or restricting the input.

As a result, the server-side application will initiate a request to the attacker's specified URL, potentially accessing internal resources or sensitive data. The response obtained from the malicious request can then be further processed or displayed within the application, exposing confidential information.

## Exploitation Techniques

Common exploitation techniques used in SSRF attacks:

1. **URL Manipulation:**

   - Attackers manipulate the target URL provided to the vulnerable application.

   - They may modify the scheme, domain, path, or query parameters of the URL to redirect the request to a different resource.

   - For example, an attacker can change `https://example.com` to `https://attacker.com` to make the server-side request to their controlled domain.

<img width="874" height="450" alt="image" src="https://github.com/user-attachments/assets/746b4810-944c-4282-b370-abfa26aadf8a" />

2. **IP Address Abuse:**

   - Attackers can use IP addresses instead of domain names in the URL to bypass DNS resolution.

   - By providing the IP address of an internal server, the attacker can attempt to access internal resources that are not meant to be exposed publicly.

<img width="992" height="412" alt="image" src="https://github.com/user-attachments/assets/cfc7251c-ec4f-41b1-91ca-aeab57bf8d4b" />

3. **Protocol Abuse:**

   - SSRF is not limited to HTTP requests. Attackers can exploit other protocols such as FTP, SMB, SMTP, or `file://` to interact with different services or systems.

   - For example, an attacker can use `ftp://attacker.com/malicious-file` to retrieve a file from their FTP server.

<img width="958" height="412" alt="image" src="https://github.com/user-attachments/assets/6328adc6-dd4e-47ad-a973-eaa84199ab79" />

4. **Port Scanning and Service Enumeration:**

   - Attackers can abuse SSRF to scan ports and enumerate services running on internal networks.

   - By making requests to various ports on internal IP addresses, attackers can determine which ports are open and potentially discover vulnerable services.

<img width="1294" height="598" alt="image" src="https://github.com/user-attachments/assets/78ae3322-c078-48a0-b67f-66d79859133e" />

5. **SSRF to SSRF:**

   - In some cases, attackers can chain multiple SSRF vulnerabilities together to escalate their attack.

   - They can exploit SSRF vulnerabilities in one system to target another system within the same infrastructure, thus bypassing network boundaries.

<img width="1548" height="412" alt="image" src="https://github.com/user-attachments/assets/a75790f9-0d3f-47f7-aaf7-9c0c47f57208" />

6. **Request Smuggling:**

   - Attackers can utilize SSRF in combination with request smuggling techniques to manipulate and control the flow of requests.

   - By injecting specific headers or modifying the request structure, attackers can bypass security mechanisms and gain unauthorized access to internal systems.

<img width="2048" height="450" alt="image" src="https://github.com/user-attachments/assets/6498ec0b-682c-4136-80ff-4f7942beb6f5" />

These examples illustrate different exploitation techniques that attackers can employ to manipulate server-side requests and leverage SSRF vulnerabilities. It's important to understand these techniques to effectively identify and prevent SSRF vulnerabilities in web applications.

For the example payloads please check Server Side Request Forgery Payloads.

## Impacts of SSRF

1. **Information Disclosure:**

   - SSRF can lead to the unauthorized disclosure of sensitive information.

   - Attackers can target internal resources and retrieve data that should not be publicly accessible.

   - This can include confidential user data, proprietary information, or internal documentation.

2. **Access to Internal Systems:**

   - SSRF allows attackers to bypass network boundaries and access internal systems or services.

   - Attackers can target APIs, databases, or internal administration interfaces that are not intended to be accessed externally.

   - This unauthorized access can result in data manipulation, unauthorized actions, or compromise of internal resources.

3. **Remote Code Execution (RCE):**

   - In certain scenarios, SSRF can be leveraged to execute arbitrary code on the targeted server.

   - Attackers may exploit SSRF to send crafted requests that execute commands or upload malicious payloads.

   - This can lead to a complete compromise of the server and enable further exploitation of the underlying system.

4. **Server-Side Request Smuggling (SSRS):**

   - SSRF can be combined with request smuggling techniques to manipulate the flow of requests and bypass security controls.

   - Attackers can abuse SSRF to inject or manipulate headers, leading to request smuggling attacks.

   - This can result in data leakage, privilege escalation, or bypassing of authentication and authorization mechanisms.

5. **Escalation of Other Vulnerabilities:**

   - SSRF can be used as a stepping stone to exploit other vulnerabilities within the target infrastructure.

   - Attackers can leverage SSRF to pivot and gain deeper access to the network, compromising additional systems or launching further attacks.

   - For example, SSRF can be used to initiate attacks such as SQL injection, XML external entity (XXE) attacks, or server-side template injection (SSTI).

The impacts of SSRF can vary depending on the specific vulnerability, the nature of the targeted application, and the underlying infrastructure. However, the potential consequences are significant, ranging from information exposure and unauthorized access to system compromise and further exploitation of vulnerabilities. Implementing proper mitigation measures and maintaining a robust security posture is essential to protect against these impacts.

## Best Practices for Prevention

1. **Input Validation and Whitelisting:**

   - Implement strong input validation on all user-supplied URLs or parameters.

   - Validate and sanitize user input to ensure it conforms to expected formats and patterns.

   - Employ whitelisting techniques to only allow specific URLs or domains that are deemed safe and necessary.

2. **Secure Configuration:**

   - Configure firewalls, routers, and server environments to restrict unnecessary outbound requests.

   - Disable unnecessary protocols or services that could be exploited through SSRF.

   - Limit or block access to internal IP addresses and sensitive resources from external networks.

3. **User Access Controls:**

   - Apply appropriate access controls to ensure that users have access only to the resources they require.

   - Implement strong authentication and authorization mechanisms to prevent unauthorized access to sensitive APIs or services.

4. **URL Whitelisting/Blacklisting:**

   - Maintain a comprehensive list of trusted external domains that can be accessed by the application.

   - Use URL whitelisting to explicitly allow only trusted URLs and domains to be accessed.

   - Consider implementing URL blacklisting to block known malicious or risky URLs.

5. **Network-Level Protection:**

   - Implement network-level protections, such as web application firewalls (WAFs), to detect and block malicious SSRF attempts.

   - Regularly monitor network traffic for suspicious patterns or requests indicative of SSRF attacks.

6. **Regular Updates and Patches:**

   - Keep all software, frameworks, libraries, and dependencies up to date with the latest security patches.

   - Stay informed about security vulnerabilities and updates related to the technologies used in your application.

Here's an updated version of the code that includes fixes to address the SSRF vulnerability:

<img width="1176" height="1268" alt="image" src="https://github.com/user-attachments/assets/14ce9071-b2d9-49fe-acf3-42a7be24fd04" />

In this updated version, the following fixes have been applied:

1. **Whitelisting:**

   - A whitelist of trusted domains (`allowed_domains`) has been defined.

   - The `urlparse` function is used to extract the domain from the provided URL.

   - The extracted domain is checked against the whitelist to ensure it's an allowed domain.

   - If the domain is not in the whitelist, the request is rejected with a 403 Forbidden response.

By implementing this whitelist-based approach, only URLs from trusted domains will be allowed, mitigating the risk of SSRF attacks. It's important to maintain and update the `allowed_domains` list with the domains that your application needs to access.

Note that this code snippet focuses on the SSRF vulnerability fix, and it assumes that other security practices (e.g., input validation, secure coding practices) are already in place. Additionally, it's crucial to consider other security measures, such as rate limiting, network-level protections, and secure configuration, to further enhance the security of your application.

## Cloud SSRF

Cloud Server-Side Request Forgery (SSRF) refers to SSRF attacks that target resources and services within cloud environments, such as virtual machines, containers, or cloud-based APIs. Cloud SSRF attacks pose unique challenges due to the complex and dynamic nature of cloud infrastructures. One technique commonly used in AWS exploitation is the exploitation of Server-Side Request Forgery (SSRF) vulnerabilities to gain unauthorized access to the EC2 metadata service.

EC2 instances typically have access to the metadata service at the IP address `169.254.169.254`. This service provides valuable information about the instance, such as its IP address and security group name. If an IAM role is attached to the EC2 instance, the metadata service may also contain IAM credentials associated with that role. By exploiting an SSRF vulnerability, an attacker can potentially extract these credentials.

Here are a few other examples related to SSRF vulnerabilities and AWS metadata service:

1. **AWS Instance Metadata Version Detection:**

   - By making a request to `http://169.254.169.254/latest/meta-data/iam/security-credentials/`, an attacker can determine the version of the Instance Metadata Service (IMDS) in use.

   - This information can be valuable for exploiting specific SSRF vulnerabilities or bypassing certain security controls that may exist in different IMDS versions.

2. **Accessing User Data:**

   - User Data is a feature in AWS that allows users to provide custom scripts or configurations to EC2 instances during launch.

   - An attacker with SSRF capabilities can make a request to `http://169.254.169.254/latest/user-data/` to access any sensitive information that may have been included in the user data, such as credentials, keys, or configuration details.

3. **Exploiting Metadata Path Traversal:**

   - In some cases, SSRF vulnerabilities can allow an attacker to traverse the metadata path and access sensitive information beyond the typical metadata endpoints.

   - For example, an attacker might try accessing `http://169.254.169.254/latest/meta-data/iam/security-credentials/../` to traverse up the directory and access information from a higher-level metadata path.

4. **Stealing Temporary Security Credentials:**

   - When an EC2 instance has an associated IAM role, the metadata service provides temporary security credentials.

   - An attacker can retrieve these credentials by making a request to `http://169.254.169.254/latest/meta-data/iam/security-credentials/<role-name>/`.

   - The stolen credentials can then be used to access AWS services and resources, potentially leading to further compromise or unauthorized actions.

5. **SSRF and AWS Metadata Service Endpoint Overrides:**

   - In certain configurations, AWS allows the override of the metadata service endpoint to a custom URL.

   - An attacker with SSRF capabilities can abuse this feature to redirect requests to an attacker-controlled server and capture sensitive metadata information or perform further attacks.

## Detecting Server-Side Request Forgery Attacks

As a Security Operations Center (SOC) analyst, here are some methods you can use to detect Server-Side Request Forgery (SSRF) attacks:

### Log Analysis

- Analyze web server logs, application logs, and proxy logs for suspicious activity.

- Look for abnormal or unauthorized outgoing requests that may indicate SSRF attempts.

- Pay attention to requests containing internal IP addresses, unusual ports, or uncommon protocols.

### Network Traffic Monitoring

- Monitor network traffic using Intrusion Detection/Prevention Systems (IDS/IPS) or network traffic analysis tools.

- Look for unexpected connections to internal IP ranges or uncommon ports that should not be accessed from the application.

- Identify unusual traffic patterns, such as a high volume of requests to external resources or repetitive requests to the same URL.

### Endpoint Protection

- Leverage endpoint protection solutions to monitor processes and applications on critical systems.

- Detect and analyze suspicious behavior, such as unusual network connections, processes accessing sensitive resources, or making unauthorized requests.

### SIEM and Security Event Correlation

- Utilize Security Information and Event Management (SIEM) systems to aggregate and correlate security events.

- Develop custom correlation rules or use pre-built rules to identify patterns that indicate potential SSRF attacks.

- Correlate events such as access to internal IP addresses, requests to uncommon ports, or multiple failed requests to the same URL.

### Web Application Firewall (WAF) Logs

- Review WAF logs to identify and analyze any alerts or anomalies related to SSRF attacks.

- Look for requests containing suspicious parameters or URLs that are indicative of SSRF attempts.

### Behavioral Analytics

- Employ behavioral analytics techniques to establish a baseline of normal behavior for your application.

- Use anomaly detection algorithms or machine learning models to identify deviations from the baseline, such as sudden spikes in requests or access to unauthorized resources.

To analyze Nginx access logs for SSRF, you can employ various techniques including regular expressions (regex) and custom scripts. Here are some approaches to help you get started:

### Identify SSRF Patterns with Regex

- Use regex patterns to match URLs or request parameters that may indicate SSRF attempts.

- For example, you can use the following regex patterns to detect potential SSRF indicators:

  - `file:\/\/` - Matches URLs using the file protocol.

  - `\b(?:https?|ftp):\/\/\S+` - Matches URLs starting with `http://`, `https://`, or `ftp://`.

  - `\b(?:https?|ftp):\/\/(?:\d{1,3}\.){3}\d{1,3}\b` - Matches IP addresses in URLs.

  - `^(?![A-Za-z]+:\/\/)(?:[A-Za-z]+:\/\/)?[A-Za-z0-9.-]+` - Matches URLs without a protocol prefix.

- Customize these patterns based on your specific requirements and known SSRF indicators.

Here's an example of an Nginx access log entry that contains a potential SSRF attack:

<img width="2048" height="486" alt="image" src="https://github.com/user-attachments/assets/f2d0b2c9-f1dd-4c8d-a75e-0b1e0e0e119a" />

Let's break down the components of this log entry:

- `192.168.1.100` - The IP address of the client making the request.

- `- -` - The hyphen placeholder for the remote user and authenticated user (not available in this example).

- `[25/May/2023:10:30:15 +0000]` - The timestamp of the request.

- `"GET /vulnerable?target=http://169.254.169.254/latest/meta-data/iam/security-credentials/ HTTP/1.1"` - The HTTP request line, indicating a GET request to the `/vulnerable` endpoint with a query parameter `target` pointing to an AWS metadata URL.

- `200` - The HTTP status code of the response (in this case, a successful response).

- `532` - The size of the response in bytes.

- `"-"` - The referrer field (not available in this example).

- `"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36"` - The user agent string indicating the client's browser.

In this example, the log entry shows a GET request made to the `/vulnerable` endpoint with a query parameter `target` pointing to an AWS metadata URL (`http://169.254.169.254/latest/meta-data/iam/security-credentials/`). This is a potential indicator of an SSRF attack, as the client is attempting to access the AWS metadata service endpoint.

The following regular expression (regex) pattern can be used for detecting AWS metadata URLs:

```regex
\b(https?:\/\/169\.254\.169\.254\/.+)\b
```

This regex pattern matches URLs starting with `http://` or `https://` followed by the AWS metadata IP address `169.254.169.254` and any path or query parameters after it.

Please note that this is a simplified example, and in real-world scenarios, SSRF attacks can take various forms and may be more complex. Analyzing the complete context, additional log entries, and patterns across multiple log entries can provide a more comprehensive understanding of potential SSRF attacks in Nginx access logs.

Another example:

<img width="2048" height="1120" alt="image" src="https://github.com/user-attachments/assets/345f3822-97cf-4060-be78-4c7ce33ce321" />

In this example, each log entry represents a different request made to the Nginx server. The lines contain various HTTP methods (GET, POST), query parameters, and URLs that potentially indicate SSRF activity.

Detecting all possible SSRF payloads in Nginx access logs with a single regex pattern can be challenging due to the wide range of potential payloads. However, you can use a combination of regex patterns and filtering techniques to identify common SSRF indicators. Here's an example of an approach to detect SSRF payloads in Nginx access logs:

```regex
^(?=.*?(GET|POST))(?=.*?(http:\/\/|https:\/\/))(?=.*?(169\.254\.169\.254|127\.0\.0\.1|attacker-site\.com|example\.com|admin-site\.com)).*$
```

By using this regex pattern and applying it to your Nginx access logs, you can identify log entries that contain potential SSRF indicators. However, please note that this regex pattern is not an exhaustive solution and may require customization based on your specific use case and known SSRF indicators.

## Summary

In this lesson we covered SSRF vulnerability, in the next session, we’ll cover the NoSQL injections.
