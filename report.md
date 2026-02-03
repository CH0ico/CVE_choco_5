#sourcecodester.com Simple Responsive Tourism Website V1.0 /tourism/classes/Master.php?f=register cross site scripting

# firstname OF AFFECTED PRODUCT(S)

- Simple Responsive Tourism Website

## Vendor Homepage

- sourcecodester.com

#AFFECTED AND/OR FIXED VERSION(S)

## submitter

-  

## Vulnerable File

- /tourism/classes/Master.php?f=register

## VERSION(S)

- V1.0

## Software Link

- https://www.sourcecodester.com/php/14838/simple-responsive-tourism-website-using-php-free-source-code.html

#PROBLEM TYPE

## Vulnerability Type

- XSS

## Root Cause

- An XSS vulnerability was found in the '/tourism/classes/Master.php?f=register' file of the 'Simple Responsive Tourism Website' project. The reason for this issue is that attackers inject malicious script code from the parameter 'firstname' and the system outputs the user input directly to the web page without appropriate encoding or filtering. This allows attackers to execute arbitrary script code in the victim's browser, thereby performing unauthorized operations.
Impact

- Attackers can exploit this XSS vulnerability to steal cookies, session tokens, or other sensitive information of the victim, perform actions on behalf of the victim, deface web pages, redirect users to malicious websites, and even gain control of the victim's browser, posing a serious threat to user privacy and system security.
firstnameRIPTION

- During the security review of "Simple Responsive Tourism Website", I discovered a critical XSS vulnerability in the "/tourism/classes/Master.php?f=register" file. This vulnerability stems from insufficient user input validation and output encoding of the 'firstname' parameter, allowing attackers to inject malicious script code. Therefore, attackers can execute arbitrary scripts in the victim's browser, steal sensitive information, and perform operations on behalf of the victim. Immediate remedial measures are needed to ensure system security and protect user data.

# Description

- A cross-site scripting (XSS) vulnerability exists in the `register` functionality (`/tourism/classes/Master.php?f=register`) of Simple Responsive Tourism Website version 1.0. The vulnerability is caused by improper neutralization of user input in the `firstname` parameter (and potentially other parameters) during output. The application fails to adequately validate, filter, or encode user-supplied data before reflecting it back in the HTTP response. An unauthenticated remote attacker can exploit this vulnerability by injecting malicious JavaScript payloads into the `firstname` field (or other vulnerable fields). Successful exploitation allows the execution of arbitrary script code within the context of a victim's browser session. This can lead to session hijacking, theft of sensitive information (such as cookies or session tokens), defacement of the website, or redirection to malicious sites. The vulnerability poses a direct threat to user privacy and application security.

## No login or authorization is required to exploit this vulnerability

##Vulnerability details and POC

## Vulnerability location:

- 'firstname' parameter

## Payload:

<script>alert('XSS')</script>
## The following are screenshots of some specific information obtained from testing and running with the relevant tool:

```bash
  "http://10.20.33.16 /tourism/classes/Master.php?f=register" --data="firstname=%3Cscript%3Ealert(1)%3C%2Fscript%3E&lastname=%3Cscript%3Ealert(1)%3C%2Fscript%3E&username=%3Cscript%3Ealert(1)%3C%2Fscript%3E&password=%3Cscript%3Ealert(1)%3C%2Fscript%3E" 
```
![](./assets/1.png)

![](./assets/2.png)

##Suggested repair

1.Output encoding:
Encode user input when outputting it to the web page. Different contexts (such as HTML, JavaScript, CSS, URL) require different encoding methods to ensure that the input is treated as pure text and not executed as code.

2.Input validation and filtering:
Strictly validate and filter user input data. Only allow input that conforms to the expected format and reject or escape any potentially malicious content, such as script tags, event handlers, etc.

3.Use Content Security Policy (CSP):
Implement a strict CSP to restrict the sources of scripts that can be executed on the web page, preventing the execution of unauthorized inline scripts and external scripts.

4.Set secure and HttpOnly flags for cookies:
For sensitive cookies (such as session cookies), set the HttpOnly flag to prevent access via JavaScript, and set the Secure flag to ensure they are only transmitted over HTTPS, reducing the risk of cookie theft.

5.Regular security audits:
Regularly conduct code and system security audits to promptly identify and fix potential XSS vulnerabilities and other security issues.








