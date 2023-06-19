# <span style="color:orange"> LFI exposure due to poor system hygiene using MSF<span>
 
This lab demonstrates the importance of good system hygiene and how attackers can leverage misconfigured web servers to gain shell access. The target machine in our environment allows for LFI via PHP because certain security features were not enabled. One of the security functions that is exploited in this lab is the built-in web-server's (apache2) php.ini file setting that allows for "include" statements which allow files to be opened on the web-server via URL. Here is a healthy web server config that disables this setting along with the screenshot of a subsequent attempt to exploit the server:
![screen_shot_2023-04-25_at_11.25.00_am.png](https://github.com/TechRinger/SecurED/tree/main/docs/images/screen_shot_2023-04-25_at_11.25.00_am.png)
![screen_shot_2023-04-25_at_11.31.48_am.png](https://github.com/TechRinger/SecurED/tree/main/docs/images/screen_shot_2023-04-25_at_11.31.48_am.png)

Here is a web server with the configuration enabled and subsequent sessions establishment:
![screen_shot_2023-04-25_at_11.33.11_am.png](https://github.com/TechRinger/SecurED/tree/main/docs/images/screen_shot_2023-04-25_at_11.33.11_am.png)
![screen_shot_2023-04-25_at_11.28.47_am.png](https://github.com/TechRinger/SecurED/tree/main/docs/images/screen_shot_2023-04-25_at_11.28.47_am.png)
## DVWA on Ubuntu 20.0
Requires LAMP to be installed.....much fail until I stumbled upon these to articles:

  	* LAMP - https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-20-04
    * DVWA - https://askubuntu.com/questions/956268/how-do-i-setup-dvwa-on-ubuntu
    
## Kali Linux with MSF installed
Open a terminal session on your Kali box and enter the following commands to start the Metasploit Framework's Console

```bash
~ >msfconsole
```

### Now we need to load the exploit into MSFC so we can set the appropriate options

```bash
use exploit/unix/webapp/php_include
```
### To see the options that are available to exploit this type of vulnerability you can enter "show options":

![screen_shot_2023-04-25_at_10.40.42_am.png](https://github.com/TechRinger/SecurED/tree/main/docs/images/screen_shot_2023-04-25_at_10.40.42_am.png)

### We can see what options are available, required, and what their current settings are. For this lab we will need to change the following options:
* RHOSTS
* PHPURI
* PATH
* HEADERS

### NOTE: To grab the appropriate header information you will need to open a web browser on your Kali machine and go to \<IP ADDRESS>/DVWA and open developer tools, go to the application tab, look at the "Cookies" information and write it down in a text editor for use in the next step:

![screen_shot_2023-04-25_at_11.04.53_am.png](https://github.com/TechRinger/SecurED/tree/main/docs/images/screen_shot_2023-04-25_at_11.04.53_am.png)

### To set these options the syntax is \<set OPTION VALUE >. Your values for "RHOSTS" and "HEADERS" will be different so be sure to grab the vicitm machine address as well as your cookie for the exploit:
![screen_shot_2023-04-25_at_10.49.29_am.png](https://github.com/TechRinger/SecurED/tree/main/docs/images/screen_shot_2023-04-25_at_10.49.29_am.png)

### Finally, we need to set the payload we want delivered to the vulnerable service. In this case we are going to send a bind shell back to our listening Kali machine to gain shell access. To set the payload we will enter \<set payload php/meterpreter/bind_tcp>. 

### Now with all options set we can attempt to exploit the target with the "exploit" command. If all the options were entered successfully we should now see a "meterpreter \>" prompt:
![screen_shot_2023-04-25_at_10.54.09_am.png](https://github.com/TechRinger/SecurED/tree/main/docs/images/screen_shot_2023-04-25_at_10.54.09_am.png)

### In the meterpreter window we can now issue commands as if we were on the web server itself:
![screen_shot_2023-04-25_at_10.59.20_am.png](https://github.com/TechRinger/SecurED/tree/main/docs/images/screen_shot_2023-04-25_at_10.59.20_am.png)

## Congratulations! You can now begin enumerating the server to gather more data to escalate your privileges.

*You can execute more commands than the meterpreter session supports by typing "shell" in the meterpreter window which will give you full shell access to the target machine. Enjoy playing around!*