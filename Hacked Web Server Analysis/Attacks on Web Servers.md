# Attacks on Web Servers

Attacks on web servers are usually caused by the vulnerability of the web server itself, the vulnerabilities of the application server, or the web application that has not taken adequate security measures.

## Application Servers

In this section, we will examine the security vulnerabilities arising from application servers such as tomcat, jboss, glassfish.

## Tomcat Application Server

The vulnerability is caused by the server using `mod_jk` and the application server allowing the URL addresses sent by the client to be decoded.

The purpose here is to use the directory traversal vulnerability by encoding the `..` parameter twice.

```text
“..” → “%2e” →“%252e”
```

The page cannot be accessed when the "/manager/html" path of the target address is accessed.

However, when trying to go to the “/examples/jps/%252e%252e/%252e%252e/manager/html” path , the login panel is encountered.

<img width="514" height="304" alt="image" src="https://github.com/user-attachments/assets/9f818db5-6a13-4f26-8fa2-a8ea70fb5d4f" />

After trying the default user name and password, access to the admin panel is provided. Before the prepared webshell is loaded, “/examples/jsp/%252e%252e/%252e%252e/” is added to the beginning of the action part of the deploy button. After the process, the webshell is loaded.

The screenshot of the action part of the Deploy button is given below:

<img width="488" height="358" alt="image" src="https://github.com/user-attachments/assets/1f82661e-5b26-461e-a944-47fe0671c18d" />

Then, the desired commands can be run by going to the "/examples/jsp/%252e%252e/%252e%252e/test" path.

The screenshot of the path with Webshell is given below:

<img width="647" height="334" alt="image" src="https://github.com/user-attachments/assets/157c8d63-f62b-4163-afd4-1aec2a106c3d" />

### Log Records

Requests made to the login panel are listed with the command below. When the requests were examined, it was seen that the address was reached with the URL encode.

**Command:**

```bash
cat access.log | grep manager/html | grep 200
```

The relevant screenshot is given below:

<img width="870" height="57" alt="image" src="https://github.com/user-attachments/assets/a8023767-5c50-4185-a82f-d388553fbc2a" />


When filtering the logs with the IP address of the attacker reaching the panel; The requests sent by the attacker were examined. The POST request sent is noteworthy.

With the following command, all 200 http response code requests of the target are listed.

**Command:**

```bash
cat access.log | grep 192.168.68.1 | grep 200
```

<img width="876" height="592" alt="image" src="https://github.com/user-attachments/assets/dfe7ef82-62a7-418e-b038-ad2ea251f66c" />

Using the Wireshark filter below, the relevant request is found and examined.

**Wireshark filter:**

```text
ip.src == 192.168.68.1 && http.request.method == POST
```

<img width="753" height="166" alt="image" src="https://github.com/user-attachments/assets/9e6466a5-8111-49c9-966d-49ee7f168671" />

As seen in the screenshot above, the attacker installed the test.war file on the system.

### Protection Methods

The vulnerability can be avoided by updating “mod_jk”.

## GlassFish

This section will discuss CVE-2011-0807 and the remote code execution vulnerability. You can access the vulnerability details by clicking here.

The panel is accessed using various methods such as authentication bypass, default user name, and password, and remote access is provided by uploading a malicious file to the system. The target system has Sun GlassFish Enterprise Server 2.1 and Java System Application Server 9.1. In this case, the target system is exploited using the "exploit/multi/http/glassfish_deployer" exploit in the Metasploit Framework.

First of all, the target is scanned with nmap and it is tried to determine the open ports on the system and what the ports are used for.

<img width="638" height="327" alt="image" src="https://github.com/user-attachments/assets/e4d95d8c-f211-4726-a01f-bb2ff229204e" />

As seen in the image above, GlassFish 2.1 is running on the target system. Exploits created for GlassFish are searched with the help of msfconsole.

<img width="734" height="490" alt="image" src="https://github.com/user-attachments/assets/37111204-0d01-480c-a083-f841ee53860c" />

The exploit is selected with the “use” command and necessary adjustments are made. The settings for the exploit are given in the screenshot below:

<img width="721" height="526" alt="image" src="https://github.com/user-attachments/assets/92e7d670-4a8b-4a17-abec-aa914672f33a" />

The exploit is run by issuing the "run" command.

<img width="665" height="287" alt="image" src="https://github.com/user-attachments/assets/79f8e7f2-2b25-4db3-841d-468e0092b418" />

After the exploit is run, our meterpreter session is prepared and we can run commands on the target.

Below is a screenshot showing that the Meterpreter session is active and the command is executable on the target.

<img width="538" height="172" alt="image" src="https://github.com/user-attachments/assets/ac7b9720-7e19-4bb4-9642-f319da440568" />

### Log Records

With the "netstat -an" command, the addresses that the system communicates with are displayed and it is seen that it is communicating with an unrecognized address on port 4444.

<img width="557" height="330" alt="image" src="https://github.com/user-attachments/assets/ab001ba0-e02e-409d-a578-cacd7ae4d739" />

When the network traffic is examined, it is seen that the attacker sent three different GET requests. Relevant requests are given in the screenshot below:

<img width="1024" height="52" alt="image" src="https://github.com/user-attachments/assets/12f7ba19-b9c7-4d9a-9772-bc567a6991d9" />

After GET requests, lots of TCP traffic occurs over 4444 ports. However, since Metasploit encrypts the data with AES, we cannot learn which commands the attacker executed over the network traffic.

### Protection Methods

- Not leaving the username and password as default.
- Installing updates.

## Jboss

In this section, the remote code execution vulnerability running in Jboss AS versions 3,4,5, and 6 will be examined. The target system is running Jboss 6 on Ubuntu 14.04. Exploit ID number 36575 in exploit-db;

https://www.exploit-db.com/exploits/36575/

The vulnerability will be exploited.

After the exploit is downloaded, the target address and port number are specified and the attack is started with command below.

```bash
python 36575.py http://192.168.2.105:8080
```

<img width="811" height="460" alt="image" src="https://github.com/user-attachments/assets/945f2463-bc08-44a0-9f61-ecdbfe87276d" />

Then the exploit is performed and the shell appears on the screen. "Whoami" and "uname -a" commands are run on this screen.

<img width="807" height="462" alt="image" src="https://github.com/user-attachments/assets/77d26dea-d377-4d71-85c0-59a0d9b163ee" />

### Log Records

When the HTTP requests to the server are examined, parameters such as id, whoami, uname -a draw attention.

<img width="642" height="81" alt="image" src="https://github.com/user-attachments/assets/7a52ba07-f9d3-48db-84f4-2ba71576bec8" />

When the details of the relevant packets are examined, the response returned by the server and the address of the request is seen.

<img width="1024" height="290" alt="image" src="https://github.com/user-attachments/assets/87118a57-d0be-45fd-b782-f36a31b6433b" />

As seen in the records, requests are made to "/jbossass/jbossass.jps" path.

The file where the request is made is searched on the server with the command below:

```bash
find /opt/jboss-6.0.0.Final/ -type f -name "jbossass.jsp"
```

<img width="721" height="87" alt="image" src="https://github.com/user-attachments/assets/be0de631-2298-4d89-b503-72aa5b59f775" />

Below is a screenshot of the source code of the "jbossass.jsp" file. When the related file is examined, as seen that it is a webshell.

<img width="731" height="510" alt="image" src="https://github.com/user-attachments/assets/2b7588d2-cb08-41a7-a95b-5e5114d4ca21" />

### Protection Methods

- Upgrade to JBoss EAP 7.
- Running software with an unauthorized user.
