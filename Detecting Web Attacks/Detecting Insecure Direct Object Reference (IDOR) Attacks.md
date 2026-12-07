# Detecting Insecure Direct Object Reference (IDOR) Attacks

## What is IDOR?

Insecure Direct Object Reference (IDOR) is a vulnerability caused by the absence or improper use of an authorization mechanism. It allows one person to access an object that belongs to another.

<img width="600" height="98" alt="image" src="https://github.com/user-attachments/assets/e43a8c03-4c5c-43d2-b5b6-52649514ade8" />

IDOR, or "Broken Access Control", is the number one web application vulnerability listed in the 2021 OWASP.

## How IDOR Works

IDOR is not a vulnerability caused by poor sanitation like other web application-based vulnerabilities. The attacker manipulates the parameters sent to the web application, gains access to an object that doesn't belong to him, and is then able to read, modify, or delete the contents.

Here’s an example to better understand how the IDOR vulnerability is exploited.

Imagine a simple web application. It retrieves the “id” variable from the user and then displays data that belongs to the user who made the request.

**URL:** https://letsdefend.io/get_user_information?id=1

When a request like the one above is made in our web application, it displays the information of the user with an id value of 1.

If I am the user who made the request and my ID value is 1, everything will work normally. When I make the request, I see my personal information.

But what happens if we make a request with 2 as the “id” parameter? Or 3?

If the web application does not check that the "id" value in the request belongs to the person making the request, then anyone can make that request and see the user's information. This web vulnerability is called IDOR.

Attackers can access items that do not belong to them by changing parameters such as the "id". The type of information they can access may vary depending on the web application, but either way, you wouldn't want anyone to access your personal information, so this is very critical.

## How Attackers Take Advantage of IDOR Attacks

What an attacker can do is limited by the scope of an IDOR vulnerability. However, the most common areas are usually pages where a user's information is received. If an attacker were to exploit an IDOR vulnerability, they could:

- Steal personal information
- Access unauthorized documents
- Take unauthorized actions (such as deleting, modifying)

## How to Prevent IDOR

Always check that the person making the request is authorized to provide a secure environment without an IDOR vulnerability.

In addition, unnecessary parameters should be removed and only the minimum number of parameters should be taken from the user. If we think about the previous example, we don't need to get the "id" parameter. Instead of getting the "id" parameter from the user, we can use the session information to identify the person who made the request.

## Detecting IDOR Attacks

IDOR attacks are harder to detect than other attacks. This is because it does not have certain payloads such as SQL injection and XSS.

HTTP responses would help identify IDOR attacks. However, HTTP responses are not logged for several reasons. This makes it more difficult to identify IDOR attacks.

A number of methods can be used to identify IDOR attacks. These are:

- **Check all parameters:** An IDOR vulnerability can occur in any parameter. Therefore, do not forget to check all parameters.
- **Look at the number of requests made to the same page:** When attackers discover an IDOR vulnerability, they usually want to access the information of all the other users, so they typically perform a brute-force attack. This is why you may see many requests for the same page from one source.
- **Try to find a pattern:** Attackers will plan a brute-force attack to reach all objects. Since they will be performing the attack on successive and predictable values, such as whole numbers, you can try to find a pattern in the requests you see. For example, if you see requests like id=1, id=2, id=3, you might be suspicious.

## A Detection Example

Below is a screenshot of logs found on a web server running WordPress.

![Uploading image.png…]()

As with our other examples, let's start with a general, broad search. As there are no special characters in the requests made, we can easily read the logs.

If you have used Wordpress before, you may know that the "wp-admin/user-edit.php?user_id=" page contains information about registered Wordpress users. It might seem normal to be able to access this page, in fact, if you have more than one registered user you might be able to access it with more than one "user_id:" parameter. But it is abnormal to have so many different "user_id" parameters.

It looks like we have an IDOR attack on our hands.

When we look at the source IP, we see that it belongs to Cloudflare. This means that the web application for which we have got the access log was using a service provided by Cloudflare. So the requests were being sent to the web application through Cloudflare.

The fact that the access logs record 15-16 requests within the short time frame shows us that the attack is being carried out with an automated device. If we look at the User-Agent header, we can see that it says "wfuzz/3.1.0". Wfuzz is a tool that is often used by attackers. So not only have we established that this attack was carried out by an automated scanning tool, but we have also established that it was carried out by a tool called Wfuzz.

But we still haven't answered the most important question. Was the attack successful?

Did the attacker gain access to the users' information?

Our job would be easier if we had the HTTP responses. But since we don't have the HTTP responses, let's look at the response size in the access logs and make an inference.

As we mentioned earlier, the requested page displayed user information. Information such as user names, surnames, and the total size of the user names will not be the same. Therefore, we can ignore requests with a response size of 479 bytes.

Looking at the requests with response sizes 5691 and 5692, we can see that the response code is 302 (redirect). Successful web requests are usually returned with a response code of 200. So we can assume that the attack was unsuccessful. However, this information alone may not be enough to determine that the attack was definitely unsuccessful.

There are 10 requests with the response size of 5692 and 4 with the response size of 5691.

As we mentioned before, there is a very small chance that the sum of all information such as user name, surname, and username will be the exact same. This increases the likelihood that the attack was not successful.
