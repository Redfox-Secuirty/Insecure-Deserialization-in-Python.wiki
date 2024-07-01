In this blog (part of the “Insecure Deserialization” series), we are going to discuss Insecure Deserialization in Python. We briefly discussed “What is Serialization?” and “What is Deserialization?” in our previous [blog](https://redfoxsec.com/blog/insecure-deserialization-in-php/). 

# **Synopsis** 

Python’s pickle module is used for serialization and deserialization in Python. This module serializes or deserializes Python objects only. It does not allow exchange of data between different programming languages. A key thing to note is that it’s well known for its security and interoperability issues. 

## **Exploitation** 
 
For the exploitation part we are going to use [OWASP SKF Lab](https://github.com/blabla1337/skf-labs). To set it up, we’ll need to have Docker installed on our machine. Run the following command to pull the image as shown in screenshot below. 

`docker pull blabla1337/owasp-skf-lab:des-pickle-2`

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/34ad59a4-f03d-4d5b-b280-f6eeb94b6958)

Now, we’ll run a container based on the image. For that we need to run the following command: 

`docker run --rm -ti -p 5000:5000 blabla1337/owasp-skf-lab:des-pickle-2` 

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/5357adf6-86fa-4254-9094-c16aa5e19ebf)

We can access the lab via http://0.0.0.0:5000 as shown below. 

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/aadce172-d63b-41ca-b4a5-8ebbb0dbb41e)

The next logical step is to intercept the requests. For this we will need a proxy tool such as Burp Suite. Make sure your browser is set up with the proxy in order to intercept the appropriate requests. Additionally, we’ll need Python3 to be installed on our system.

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/9140ad95-e000-405e-83b3-c38e19ad16bf)

We’ll start by creating a new user. 

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/296f038e-6f93-4a56-8799-77e54e3d6944)

Enable the Burp Suite interceptor and sign-in using the credentials of the newly created user. Also, enable the “Remember me” checkbox while signing in. 

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/78851d11-d92f-4f0d-b479-00cb5eb142a1)

In the HTTP POST request, we can see the “username” and “password” parameters in the body. The “rememberme” parameter shows up in the Cookie header and its value appears to be base64 encoded. Let’s move forward for now. 

Click on the “Home” button and see where that takes us. 

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/4f8b60ad-8fba-497d-8b87-becb512cf0ec)

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/4494b4c2-7e38-448d-99b9-a16653b5aecd)

In the HTTP POST request, we can see the “action” parameter in the body. The same “rememberme” field shows up in the Cookie header and its value appears to be base64 encoded. Moving forward now. 

Next, we’ll navigate to the login page and click the Submit button without any credentials and see if we can log-in to the application again. 

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/14a0843f-b156-4af7-bfa6-8f7c1245b0e5)

As can be seen above, the parameters “username” and “password” are empty. This should probably give us an active session. This is because the Cookie’s “rememberme” is set, and its value is stored in browser. 

It appears (just a wild guess) that the username and password combination (in some format) is serialized, further encoded as a base64 string, and then saved in the cookie’s “rememberme” field. The base64 value is decoded and then deserialized to obtain the username and password while logging in without credentials. We still lack one thing i.e., the application’s backend language. TL;DR we cannot construct a payload to inject in an HTTP POST request until we are certain about the serialization mechanism and until we know the backend technology stack. 

To identify the application’s technology stack, we’ll use the [whatweb](https://www.kali.org/tools/whatweb) tool. The tool recognizes web technologies including content management systems (CMS), blogging platforms, statistic/analytics packages, JavaScript libraries, web servers, and embedded devices. A quick scan produces the following output: 

`whatweb 0.0.0.0:5000`

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/7abd0e21-d9c2-4e57-9f3a-02218145d362)

We now know that the web application uses Python3. At this point, we’ll assume (again a wild guess) that it uses the pickle module for serialization and deserialization. 

The [pickle](https://docs.python.org/3/library/pickle.html) module implements binary protocols for serializing and deserializing a Python object structure. “Pickling” is the process whereby a Python object hierarchy is converted into a byte stream, and “unpickling” is the inverse operation, whereby a byte stream (from a binary file or bytes-like object) is converted back into an object hierarchy. 

Now let’s take the base64 value of the “rememberme” field and paste it in the [decoder](https://portswigger.net/burp/documentation/desktop/tools/decoder) tool of Burp Suite and decode the string.

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/20347cb7-68fc-465f-bb73-8ea8dd5938fb)

The only thing remaining is to create a base64-encoded serialized string that, when decoded on the application server, triggers a remote code execution or RCE. Then we’ll simply replace the string with the “rememberme” field of the cookie in the HTTP POST request. To create the payload as a base64-encoded serialized string, we will create a small Python script. The code below must be added to a new file called payload.py. 

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/09561b1b-23b3-4aea-b41c-d7df5b148175)

It’s really simple to understand this script as well. A class payload is constructed that returns a system call that simply runs netcat to connect to our host machine’s terminal session, where we will be listening on the same IP address (lhost) and Port (lport) that we will input into the script. An object “deserialpayload” is created from this class, which is serialized and stored in “serialpayload”, which is then further encoded using base64 and placed in “rememberme” and displayed. 

Now let’s run the Python script. As can be seen below we obtain a base64 encoded string (payload). 

`python3 payload.py`  

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/f0485530-777b-4180-b556-a346f3dacec3)

The LHOST value contains the host machine’s IPv4 address. Entering 192.168.0.182 as LHOST and 1337 as LPORT will cause the Docker container to search for a netcat listener. Next, we’ll run the command to launch a netcat listener on the host computer.  

`nc -nvlp 1337` 

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/511240d4-eeea-4abe-8a14-3271d3200c78)

Now let’s start Burp Suite again and intercept the request sent to http://0.0.0.0:5000/login and replace the value of “rememberme” with the payload string we generated above.

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/c3ffc2e6-6e3a-476f-b6e2-5b7d369dc220)

“Forward” the request, and observe the netcat listener. Next, try a few commands to determine if the connection works. 

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/4bc3db2e-2c2b-4257-af09-b769a13824e3)

![image](https://github.com/Redfox-Secuirty/Insecure-Deserialization-in-Python/assets/173128884/6cce432b-ce35-4878-b526-836163f6b966)

We are able to successfully get a remote code execution through a deserialization vulnerability in Python.

**### Mitigation**

User-supplied data, such as URL parameters, POST data payloads, and cookies, must always be regarded as untrusted. TL;DR because the pickle module is insecure, it should never be used to deserialize untrusted data. It doesn’t protect against erroneous or maliciously constructed data. Never unpickle data received from an unauthenticated or untrusted source. 

In this blog, we have explored Insecure Deserialization in Python. We have already discussed [Insecure Deserialization in PHP](https://redfoxsec.com/blog/insecure-deserialization-in-php). In our upcoming blogs (part of the “Insecure Deserialization” series) we will be discussing Insecure Deserialization vulnerabilities in .Net and Java. 

By partnering with Redfox Security, you’ll get the best security and technical skills required to execute an effective and thorough penetration test. Our offensive security experts have years of experience assisting organizations in protecting their digital assets through [penetration testing services](https://redfoxsec.com/services/). To schedule a call with one of our technical specialists, call 1-800-917-0850 now.

Redfox Security is a diverse network of expert security consultants with a global mindset and a collaborative culture. With a combination of data-driven, research-based, and manual testing methodologies, we proudly deliver robust security solutions.

“Join us on our journey of growth and development by signing up for our comprehensive [courses](https://training.redfoxsec.com/), if you want to excel in the field of cybersecurity.”