# Vulnerabilities in Programming Language

## PHP

The mail() function of PHP and the "Phpmailer" library that uses it is used by millions of people. Remote code execution vulnerability occurs due to the use of the "mail()" function without fully checking the extra parameter sending feature. The code for the relevant vulnerability is “CVE-2016-10033”.

### CVE-2016-10033 Vulnerability Attack Sample

As an example, an application with a security vulnerability is installed.

<img width="423" height="342" alt="image" src="https://github.com/user-attachments/assets/4e2125b5-6494-465e-bfa0-d7185356d717" />

Then the exploit prepared for this vulnerability is run. The relevant exploit can be downloaded from the link given below:

https://github.com/opsxcq/exploit-CVE-2016-10033

The screenshot of the exploit process performed at the target address is given below:

<img width="746" height="60" alt="image" src="https://github.com/user-attachments/assets/368dc7e6-ecd8-4474-9d3e-e7fcf77fe72c" />

After the exploit is performed, the system is waiting for the remote command to be executed.

Below is a screenshot of the vulnerability being exploited and running a remote command.

<img width="764" height="256" alt="image" src="https://github.com/user-attachments/assets/f8f6f125-0617-4b09-ad45-96927cd1e8e3" />

### Log Records

When the network traffic of the vulnerability is examined, it is noticed that GET requests are sent to the “backdoor.php” path.

<img width="548" height="176" alt="image" src="https://github.com/user-attachments/assets/4776386e-47b8-4714-baf3-01ef7952012c" />

When the sent commands are decoded with base64, the commands executed by the attacker are exposed. To access detailed information about base64, you can click here.

<img width="567" height="107" alt="image" src="https://github.com/user-attachments/assets/1c8e23dc-0a07-4ee8-a416-26d45a02244e" />

### Protection Methods

- The vulnerability affects versions 5.2.18 and below. The vulnerability can be avoided by updating.

## Java

Under this title, the "Session Injection" vulnerability that occurs in the Java Play Framework will be discussed. The vulnerability is due to session encode.

### Attack Sample

The target application tells the screen whether the user has admin rights. Here, the attacker's goal will be to gain admin rights.

<img width="314" height="148" alt="image" src="https://github.com/user-attachments/assets/5703f14f-8d0a-4139-92c2-adea288507e1" />

First, registration is made under the user name in a normal way and the submitted requests are examined using Burp Suite software.

<img width="947" height="229" alt="image" src="https://github.com/user-attachments/assets/fc775e33-8172-4047-b5cc-034fed3e03d5" />

Here, assuming the admin user exists, null bytes are used to switch to the admin user.

A new record is created and the "%00%00admin%3a1%00" parameter is added after the user name and the injection is completed. The new session to be created here is misinterpreted by the server with the "admin:1" parameter and access to admin rights. By using empty characters, the "admin:1" parameter is set to the previous parameter. separated from the username.

The user interface of the registration screen is given below:

<img width="403" height="351" alt="image" src="https://github.com/user-attachments/assets/31fd44c4-f4de-47ea-9cc3-cf3ff1f08af3" />

The parameter 00%00admin%3a1%00 is added to the end of the username on the sent request.

<img width="736" height="62" alt="image" src="https://github.com/user-attachments/assets/44c66ec3-d7d5-4fb8-8c93-2795c11cac9a" />

The screenshot showing access to admin rights on the application after the request is made is given below:

<img width="327" height="156" alt="image" src="https://github.com/user-attachments/assets/a4dff56b-c06d-4bdb-9338-096d916bd78b" />

### Log Records

When the log records are examined, it is seen that the "test" user seems to have registered normally, but when the cookie value is examined, an injection attack occurs.

The screenshot of the POST request sent to the Register page is given below:

<img width="729" height="87" alt="image" src="https://github.com/user-attachments/assets/9745d07d-827b-4856-9923-df07d6a12166" />

The screenshot of the post-registration request and the server's response are given below:

<img width="1024" height="434" alt="image" src="https://github.com/user-attachments/assets/3b78bb26-1226-4cc8-8f16-488dcfcdadb7" />

### Protection Methods

- This vulnerability has been fixed with the update. The vulnerability can be mitigated by updating.
