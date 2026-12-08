<img width="727" height="76" alt="image" src="https://github.com/user-attachments/assets/ff06c0d1-4304-4e64-9a50-cc14d47b1b17" /># Attacks Against Web Applications

## Injection

Injection is manipulation by adding various parameters to the query sent to the server.

SQL Injection is sending the desired query to the database by manipulating SQL queries. This article is described as assuming a basic knowledge of SQL injection attacks. For detailed information about SQL injection, you can look at our lesson.

### Detecting SQL Injection Attacks

Here, we will briefly touch on which steps a person should try to detect a SQL injection attack. Our main purpose in the detection stages is to receive error messages. Database information used in the error messages we receive, etc. We will get the details.

For this;

- The most basic payload used is the `'` (single quote) character.
- The number of columns can be determined. For this, the payload given below can be used.

```sql
?id=6 ORDER BY 6--
```

All data in a column must have the same data type. For this, the column type can be determined using the payload below.

```sql
?id=6 UNION SELECT 1,null,null--<.p>
```

The following payloads can be used to detect logic-based SQL injection vulnerability.

```sql
test.php?id=6
test.php?id=7-1
test.php?id=6 OR 1=1
test.php?id=6 OR 11-5=6
```

The following payloads can be used to detect time-based SQL injection vulnerability.

```sql
SLEEP(25)--
SELECT BENCHMARK(1000000,MD5('A'));
userID=1 OR SLEEP(25)=0 LIMIT 1-- userID=1) OR SLEEP(25)=0 LIMIT 1-- userID=1' OR SLEEP(25)=0 LIMIT 1-- userID=1') OR SLEEP(25)=0 LIMIT 1-- userID=1)) OR SLEEP(25)=0 LIMIT 1-- userID=SELECT SLEEP(25)--
```

### Example of SQL Injection Attack

In this example, we will consider a web application that simply asks the user for the user id number.

<img width="653" height="68" alt="image" src="https://github.com/user-attachments/assets/4c878632-3bcd-438e-bc5e-fb14093a69de" />

When the ID number is entered, the name and surname information of the user of the entered number is returned.

Details of the information of the user whose ID is 2 are given in the screenshot below:

<img width="654" height="128" alt="image" src="https://github.com/user-attachments/assets/5e0ae7cd-addf-4dd4-82b1-22c91821a056" />

However, if a manipulated query is sent that the application does not expect, the unsecured web application will be exposed to an injection attack.

For example, the database version is drawn with the query `' or 0=0 union select null, version() #` below. While the previous query is completed with quotation marks in this query, the result is always correct with the expression “or 0=0”.” union select null , version()”, version information is also retrieved. Lastly, the "#" sign ensures that the rest of the query remains as a comment line.

<img width="328" height="29" alt="image" src="https://github.com/user-attachments/assets/5d31ac4a-7136-4324-bf11-75eb90f205f3" />

As above, it was manipulated by a sql injection attack with a sql query, which was waiting for id information, and caused data leakage.

<img width="684" height="27" alt="image" src="https://github.com/user-attachments/assets/308825c7-fde9-4fbf-a42b-1446cff99750" />

The following image shows the response returned by the query run.

<img width="373" height="399" alt="image" src="https://github.com/user-attachments/assets/eb3f769d-84ce-4781-8bd9-dff9ba2b72dc" />

### Log Records

It has been determined that the most used characters and words in SQL Injection attacks are `'` , `--` , `union` , `select` , `from` , `or` , `@` , `version` , `char` , `varchar` , `exec` .

When the relevant characters are encoded in the URL, a Linux command as follows is generated for attack detection.

```bash
cat access.log | grep -E “%27|--|union|select|from|or|@|version|char|varchar|exec
```

As a result of the search made in the "access.log" file with the relevant command, the following result is obtained.

<img width="833" height="501" alt="image" src="https://github.com/user-attachments/assets/34b113f3-40cb-4aa3-a2cd-ff88628ba149" />

It appears that the query `' or 0=0 union select null, version() #` is sent when the record URL in the acces.log file is decoded.

<img width="800" height="96" alt="image" src="https://github.com/user-attachments/assets/44dd7ad4-b1fd-465d-b281-b685a82a76f2" />
 
## Protection Methods
- Using prepared query statements
- Checking the sent data
- Filtering the sent data
- Restricting user privileges
measures that can be taken.


## Broken Authentication and Session Management

It is a security weakness caused by not providing full session security.


## Attack Sample
The purpose of this attack will be to change the cookie information and switch to the desired user account without any authentication mechanism.

<img width="727" height="76" alt="image" src="https://github.com/user-attachments/assets/7ac756f9-1659-41bc-94be-04fceb260f37" />

## Login to the system as "user1".

<img width="160" height="93" alt="image" src="https://github.com/user-attachments/assets/cb15bf19-3a49-49cf-955b-5e1ed3356250" />

Then the cookie value is checked. The screenshot of the cookie value of the user "user1" is given below:

<img width="558" height="390" alt="image" src="https://github.com/user-attachments/assets/93dee8a4-f69e-461a-ab4c-f5c83784e5cc" />

As you can see, the cookie value is the same as the username. When the cookie value is changed to admin, if there is an admin user in the system, it will be switched to the admin user.

The screenshot of changing the cookie data is given below:

<img width="557" height="389" alt="image" src="https://github.com/user-attachments/assets/788fe578-951b-4318-a5c7-2b9e06f16b62" />

The screenshot showing the switch to the admin user is given below:

<img width="173" height="173" alt="image" src="https://github.com/user-attachments/assets/f9d5b958-03f0-42e2-86f4-0e727f78219d" />

As a result, without using any password, only the cookie value was changed and the admin user was switched.

### Log Records

When the log records are examined, it is seen that there is no remarkable situation.

The screenshot showing that the user "user1" is logged in the analyzed log records is given below:

<img width="738" height="261" alt="image" src="https://github.com/user-attachments/assets/748a9e4d-4693-4f6d-ba95-27938cdebb04" />

However, when the details of the requests sent with the network traffic were examined, it was seen that there was an abnormality in the cookie values.

<img width="346" height="62" alt="image" src="https://github.com/user-attachments/assets/f27aa590-c985-4012-9ef0-7e3d877dd628" />

A screenshot of the cookie value of the user entering the system from the 192.168.68.1 IP address is given below:

<img width="294" height="57" alt="image" src="https://github.com/user-attachments/assets/51aeae26-3bba-4d7a-8159-66a696334463" />

### Protection Methods

- Providing strong authentication and session management
- Preventing XSS attacks so that cookie information is not stolen

## Cross-Site Scripting (XSS)

XSS is a type of attack that allows the client to run code on a site with the help of HTML and JavaScript. In addition, attacks such as cookie stealing and page redirection can also be organized.

XSS is usually found in sections where GET and POST methods are used. It is found in fields that take input such as search boxes, galleries, messages, and memberships. The payload used for detection is usually in the form of given below. Of course, this payload is a very classic example. Different event handlers (onclick, onload, onmouseover, etc.) can be used depending on the filtering situation. For detailed information about XSS and for examples, you can visit the website.

**Example Payload:**

```html
"><script>alert(1)</script>
```

### Detecting Cross Site Scripting (XSS) Attacks

#### Attack Sample

In this sample attack, the vulnerability will be exploited by adding JavaScript code to the section where a message should be written for the guestbook.

For this, the appropriate JavaScript code is written and sent to the message section first. If the vulnerability is exploited with the code written as an example, "1" will be written on the screen as a pop-up message.

The application is tried to be exploited by writing JS code outside of the expected message in the guestbook.

<img width="578" height="124" alt="image" src="https://github.com/user-attachments/assets/507a071d-11c9-4461-83d8-aa189bf21225" />

Users who visit the page after the message is sent are affected by the code written.

Below is a screenshot showing that the user visiting the page is affected by the JavaScript code.

<img width="670" height="422" alt="image" src="https://github.com/user-attachments/assets/8a55ebb3-fd50-4dff-9ce8-98783b77a99a" />

Looking at the source code of the page, it is seen that the javascript code has been added.

<img width="663" height="68" alt="image" src="https://github.com/user-attachments/assets/42fb69cc-80e6-4a5b-a795-e050caf72dee" />

### Log Records

When the log records are examined, it is seen that data is sent to the page related to the POST method.

<img width="802" height="77" alt="image" src="https://github.com/user-attachments/assets/845235be-d45f-4454-9b69-0cc0f5ab16fb" />

Network traffic is inspected to see the details.

<img width="580" height="97" alt="image" src="https://github.com/user-attachments/assets/6b78fd7a-c41a-4c43-8bc9-f9ad0d55b67d" />

As can be seen in the records of the examined traffic, JavaScript code was injected into the attacker message section.

In order to detect XSS attacks performed with the GET method, it is necessary to filter some keywords in the log files. The most used characters and words in XSS attacks are `<`, `>`, `alert`, `script`, `src`, `cookie`, `onerror`, `document`. While filtering the search with the grep command, it is necessary to search for the URL encoded version of the '<' and '>' characters.

As a result;

```bash
cat access.log | grep -E "%3C|%3E|alert|script|src|cookie|onerror|document"
```

A command appears.

A screenshot of an example XSS attack detection is given below:

<img width="834" height="499" alt="image" src="https://github.com/user-attachments/assets/5bc8037f-0e20-4e53-9600-a7fff328ad97" />

### Protection Methods

- Verifying the input (checking that the data entered is indeed the requested type).
- Using whitelist instead of blacklist.

## Security Misconfiguration

This vulnerability is due to security configurations being left incorrect, weak, or default.

### Attack Sample

In this sample attack, as a result of not changing the password of the "admin" user automatically created by the system, the attacker can log into the system with the default user name and password.

### Protection Methods

- Editing the default configurations.
- Keeping software up to date.
- Disable unused services and ports.

## Cross-Site Request Forgery (CSRF)

CSRF stands for cross-site request forgery. It is a type of attack that is carried out by making the user take action against his will by the attackers.

### Attack Sample

In this sample attack, our goal will be to change the victim's password by sending a request to the target application with a fake web page.

There is only a "click" button on the fake web page. The screenshot of the relevant button is given below:

<img width="547" height="247" alt="image" src="https://github.com/user-attachments/assets/576b6363-aec0-495d-9bb7-6a72c32bca83" />

A screenshot of the source code of the fake page is given below:

<img width="817" height="89" alt="image" src="https://github.com/user-attachments/assets/45a7ee67-2b5c-4062-b36d-1b301e7b93c6" />

The following action will be taken on our fake page; If the victim clicks the "click" button, they will send a request to the target application that they want to change their password to 123456.

And the password of the user who clicked the button will be changed. The relevant screenshot is given below:

<img width="291" height="205" alt="image" src="https://github.com/user-attachments/assets/04ab8f1f-9b0a-42a0-9065-a5532a8be25c" />

### Log Records

When the log records are examined after the attack, it is seen that the victim requested a password to the application and the user's password was changed.

<img width="1025" height="54" alt="image" src="https://github.com/user-attachments/assets/eca6c7db-45db-41e1-ac71-0079348f25e8" />

### Protection Methods

- Using the CSRF protection mechanisms offered by the frameworks.
- Using token and session.
