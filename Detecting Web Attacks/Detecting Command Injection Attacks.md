# Detecting Command Injection Attacks

## What are Command Injection Attacks?

Command injection attacks are attacks that occur when data received from a user is not sanitized and is passed directly to the operating system shell.

<img width="479" height="153" alt="image" src="https://github.com/user-attachments/assets/aa0cb537-b3c1-404d-b367-05d18212a7a5" />

Attackers exploit command injection vulnerabilities to execute commands directly on the operating system. Since the attacker's priority is to take control of the system, these vulnerabilities are more critical than other vulnerabilities.

A misconfigured web application would grant the attacker access with admin rights because the command the attacker sends uses the rights of the web application user.

## How does Command Injection work?

Command injection vulnerabilities occur when the data received from the user is not sanitized. Let's examine command injection vulnerabilities with an example.

Suppose we have a basic web application that copies the user's file to the "/tmp" folder. The web application code is shown below:

<img width="457" height="113" alt="image" src="https://github.com/user-attachments/assets/9e71a1f6-33b2-432f-85eb-cd77ce7a7817" />

Under normal circumstances, if used correctly, the application will work normally. For example, if we upload a file called "letsdefend.txt", it will successfully copy the file to the "/tmp" folder.

So what if we upload a file called "letsdefend;ls;.txt"? The command would be:

**Command:**

`cp letsdefend;ls;.txt`

The ";" indicates that the command has ended. So if we look at the payload above, there are three different commands that the operating system executes. These are:

1. `cp letsdefend`
2. `ls`
3. `.txt`

<img width="557" height="106" alt="image" src="https://github.com/user-attachments/assets/b1be290e-7306-41b7-b501-bf0fbc62d312" />

The first command is for the copying process, but if the parameters are not entered correctly it will not work correctly.

Command #2 is the directory listing command that the attacker wants to execute. The user does not receive the command output, so the attacker cannot see the files in the directory, but the operating system successfully executes the command.

If the operating system tries to run command number 3, it will get an error message because there is no ".txt" command.

As you can see, the code has been executed in the web server's operating system. So what if the attacker were to upload a file called "letsdefend;shutdown;.txt"? The operating system would shut down and the web application would not be able to function.

With the correct payload, the attacker can create a reverse shell in the operating system.

## How attackers can exploit Command Injection Attacks

Attackers can execute commands on an operating system by exploiting command injection vulnerabilities. This means that the web application and all other components on the server are at risk.

## How to Prevent Command Injection

- **Always sanitize data you receive from a user:** Never trust anything you receive from a user. Not even a file name!
- **Limit user privileges:** Whenever possible, set web application user rights at a lower level. Few web applications require users to have administrator rights.
- **Use virtualization technologies such as dockers.**

## Detecting Command Injection Attacks

I think we all understand the criticality of the command injection vulnerability. If such a critical vulnerability is exploited and goes undetected, the targeted company can lose a great deal of money and reputation.

So how do we detect command injection attacks?

Actually, there is more than one way. These are:

- **When examining a web request, look at all areas:** The command injection vulnerability may be in different areas depending on how the web application works. Therefore, you should check all areas of the web request.
- **Look for keywords related to the terminal language:** Check the data received from the user for keywords related to terminal commands such as dir, ls, cp, cat, type, etc.
- **Learn about commonly used command injection payloads:** When attackers discover a command injection vulnerability, they usually create a reverse shell to make their work easier. Therefore, knowing commonly used command injection payloads will make it easier to detect a command injection attack.

## A Detection Example

In this example, we will not be looking at access logs, but instead at an HTTP request.

```http
GET / HTTP/1.1

Host: yourcompany.com

User-Agent: () { :;}; echo "NS:" $(</etc/passwd)

Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9

Accept-Encoding: gzip, deflate

Accept-Language: en-US,en;q=0.9

Connection: close
