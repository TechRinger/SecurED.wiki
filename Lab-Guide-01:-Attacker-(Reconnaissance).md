# Opening Remark
Welcome, fellow defenders of the digital realm, to our highly anticipated Red Team Workshop! Today, we embark on a thrilling adventure through the vast and treacherous landscape of cyber warfare. Now, I know what you're thinking: "How can we possibly cover all the attack vectors out there?" Well, fear not, my intrepid attendees, for we shall unleash the power of our imagination to explore one captivating example.

Picture this: you're the daring hero/heroine of a cyberpunk novel, equipped with nothing but a keyboard and an insatiable curiosity for mischief. As we delve into the enigmatic MITRE ATT&CK framework, we'll unravel the secret art of the adversary, learning their tricks, and thwarting their nefarious plans. Together, we'll navigate a labyrinth of tactics, techniques, and procedures, all while ensuring our systems remain impenetrable fortresses.

But wait, before we proceed, let's start with a joke to lighten the mood. Why did the hacker bring a ladder to the office? Because they wanted to elevate their privileges, of course! So grab your virtual grappling hooks and brace yourselves, for this workshop is about to take you on an exhilarating ride through the mind of a cyber miscreant. Let the games begin!

## Phase 1: *Initial Reconnaissance*

Ah, the Reconnaissance phase of the infamous MITRE ATT&CK framework—a crucial stage in any cyber operation. During this clandestine endeavor, adversaries channel their inner spies and gather intelligence about their target. But what exactly are the goals of this intriguing phase, and what impact can it have on our defenses?

The primary objective of Reconnaissance is to amass valuable information about the target organization, its assets, and its vulnerabilities. This can involve scouring the depths of the internet, sifting through publicly available data, and even engaging in social engineering techniques to extract tidbits of information. By meticulously piecing together this puzzle, adversaries gain a comprehensive understanding of their target's infrastructure, personnel, software, and potentially exploitable weaknesses.

The impact of a successful Reconnaissance phase can be devastating. Armed with intimate knowledge of the target, adversaries can launch targeted attacks with surgical precision. They can identify and exploit vulnerabilities, leverage social engineering to deceive unsuspecting employees, or even craft highly convincing spear-phishing emails. The information obtained during Reconnaissance serves as a potent weapon, enabling adversaries to bypass defenses, gain unauthorized access, and establish a foothold within the organization's digital domain. It is essential, therefore, that we become masters of defense, equipped with the knowledge and skills to counter these reconnaissance attempts and safeguard our digital fortresses.

### Tools
In the realm of Reconnaissance, adversaries have an arsenal of tools at their disposal to gather intelligence and probe for vulnerabilities. While it's important to note that these tools can be used by both ethical hackers and malicious actors, here are a few popular ones:

**Shodan:** Often referred to as the "search engine for internet-connected devices," Shodan allows users to discover and explore various internet-facing systems. It helps in identifying open ports, vulnerable devices, and even provides insights into specific software or services running on those systems.

**Maltego:** This powerful open-source intelligence (OSINT) tool enables analysts to visualize and explore relationships and connections between different entities, such as organizations, individuals, and infrastructure. By aggregating data from multiple sources, Maltego assists in uncovering hidden links and patterns, aiding in reconnaissance efforts.

**TheHarvester:** This versatile tool focuses on gathering email addresses, subdomains, virtual hosts, and other related information from public sources, such as search engines, PGP key servers, and social media platforms. It streamlines the process of collecting valuable reconnaissance data for a target.

**Recon-ng:** Designed specifically for reconnaissance purposes, Recon-ng is a powerful and extensible framework that automates the gathering of intelligence from various sources. It integrates multiple modules for footprinting, information gathering, and discovering potential attack vectors.

**Social Engineering Toolkit (SET):** As the name suggests, SET is a go-to tool for simulating and executing social engineering attacks. It provides a wide range of attack vectors, such as spear-phishing emails, malicious website clones, and credential harvesting, to assess an organization's susceptibility to social engineering tactics.

Remember, these tools can be used ethically for security assessments and red teaming purposes. It is essential to ensure proper authorization and adhere to legal and ethical guidelines when utilizing them.

#### Nikto

Nikto is a popular open-source web vulnerability scanner used by security professionals to assess the security of web servers and identify potential vulnerabilities. It is specifically designed to perform comprehensive scans against web servers, looking for known security issues, misconfigurations, and potentially exploitable areas.

Nikto focuses on scanning the target web server for a wide range of vulnerabilities and weaknesses. It checks for outdated server software, known software vulnerabilities, default files and configurations, insecure server settings, and potential misconfigurations in web applications. It also identifies common server misconfigurations, such as exposed directories, outdated or vulnerable plugins, and insecure server headers.

The tool generates detailed reports and provides information about identified vulnerabilities and weaknesses, allowing security analysts to prioritize and address the discovered issues. Nikto is often used as an initial step in web application security assessments and penetration testing engagements to quickly identify potential areas of concern and enhance the overall security posture of web servers.

In this exaple we are scanning a website (https://juice.shop.pwndyou.net) tosee what vulnerabilities are there.

```
┌──(tim㉿kali)-[~]
└─$ nikto -h juice.shop.pwndyou.net
- Nikto v2.5.0
---------------------------------------------------------------------------
+ Target IP:          40.74.252.68
+ Target Hostname:    juice.shop.pwndyou.net
+ Target Port:        80
+ Start Time:         2023-05-24 16:22:31 (GMT0)
---------------------------------------------------------------------------
+ Server: Caddy
+ /: The anti-clickjacking X-Frame-Options header is not present. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options
+ /: The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type. See: https://www.netsparker.com/web-vulnerability-scanner/vulnerabilities/missing-content-type-header/
+ Root page / redirects to: https://juice.shop.pwndyou.net/
+ No CGI Directories found (use '-C all' to force check all possible dirs)
+ 8130 requests: 0 error(s) and 2 item(s) reported on remote host
+ End Time:           2023-05-24 16:23:12 (GMT0) (41 seconds)
---------------------------------------------------------------------------
+ 1 host(s) tested
```
>If you notice above there's an SSL error that's preventing the tool from doing a real scan.

Below is a snipit from running the same command on the http listening port to demonstrate the real scan results.
```
┌──(tim㉿kali)-[~]
└─$ sudo nikto -h juice.shop.pwndyou.net -p 8000
- Nikto v2.5.0
---------------------------------------------------------------------------
+ Target IP:          40.74.252.68
+ Target Hostname:    juice.shop.pwndyou.net
+ Target Port:        8000
+ Start Time:         2023-05-24 16:44:18 (GMT0)
---------------------------------------------------------------------------
+ Server: No banner retrieved
+ /: Retrieved access-control-allow-origin header: *.
+ /: Uncommon header 'x-recruiting' found, with contents: /#/jobs.
+ No CGI Directories found (use '-C all' to force check all possible dirs)
+ /robots.txt: Entry '/ftp/' is returned a non-forbidden or redirect HTTP code (200). See: https://portswigger.net/kb/issues/00600600_robots-txt-file
+ /robots.txt: contains 1 entry which should be manually viewed. See: https://developer.mozilla.org/en-US/docs/Glossary/Robots.txt
+ /: The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type. See: https://www.netsparker.com/web-vulnerability-scanner/vulnerabilities/missing-content-type-header/
+ /juiceshop.tar: Potentially interesting backup/cert file found. . See: https://cwe.mitre.org/data/definitions/530.html
+ /archive.pem: Potentially interesting backup/cert file found. . See: https://cwe.mitre.org/data/definitions/530.html
+ /juice_shop_pwndyou_net.cer: Potentially interesting backup/cert file found. . See: https://cwe.mitre.org/data/definitions/530.html
+ /pwndyou.cer: Potentially interesting backup/cert file found. . See: https://cwe.mitre.org/data/definitions/530.html
+ /juice.shop.pwndyou.net.war: Potentially interesting backup/cert file found. . See: https://cwe.mitre.org/data/definitions/530.html
+ /pwndyou.tgz: Potentially interesting backup/cert file found. . See: https://cwe.mitre.org/data/definitions/530.html
...
+ /public/: This might be interesting.
+ /wp-content/plugins/nextgen-gallery/products/photocrati_nextgen/modules/nextgen_addgallery_page/static/jquery.filetree/connectors/jqueryFileTree.php: NextGEN Gallery LFI. See: https://seclists.org/fulldisclosure/2014/Feb/171
+ /wordpress/wp-content/plugins/nextgen-gallery/products/photocrati_nextgen/modules/nextgen_addgallery_page/static/jquery.filetree/connectors/jqueryFileTree.php: NextGEN Gallery LFI. See: https://seclists.org/fulldisclosure/2014/Feb/171
+ 7969 requests: 2 error(s) and 179 item(s) reported on remote host
+ End Time:           2023-05-24 16:46:03 (GMT0) (105 seconds)
---------------------------------------------------------------------------
+ 1 host(s) tested


```



#### Project Discovery

##### Golang & app installation
We are going to need at least Golang version 1.20 or above for these packages.  To install Golang 10.2.5 on Linux run the following commands
```bash
wget https://go.dev/dl/go1.20.5.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.20.5.linux-amd64.tar.gz
#This next line is optional, but copies the binary to the primary user location
sudo cp /usr/local/go/bin/go /usr/bin
```
Now that we have the requirements installed we can install httpx, Nuclei, & Subfinder by issuing the following commands:

```ash
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
go install -v github.com/projectdiscovery/nuclei/v2/cmd/nuclei@latest
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
```
_You can also copy these binaries to the user location to avoid using the full path to run them by:_
```bash
sudo cp ~/go/bin/* /usr/bin
```

###### Nuclei

Nuclei is a powerful open-source vulnerability scanning and detection tool used for security assessments and penetration testing of web applications. It is designed to efficiently identify security issues and misconfigurations by leveraging a vast collection of pre-defined templates known as "nuclei-templates."

Nuclei excels in its ability to scan at scale, making it suitable for large-scale security assessments and continuous monitoring of web applications. With its extensible template format, community-contributed templates, and regular updates, Nuclei provides security professionals with a versatile tool for automating vulnerability detection and helping secure web applications against potential attacks.

Below is the same scan we did with Nikto to https://juice.shop.pwndyou.net


```
┌──(tim㉿kali)-[~]
└─$     nuclei -u https://juice.shop.pwndyou.net

                     __     _
   ____  __  _______/ /__  (_)
  / __ \/ / / / ___/ / _ \/ /
 / / / / /_/ / /__/ /  __/ /
/_/ /_/\__,_/\___/_/\___/_/   v2.9.4

                projectdiscovery.io

[INF] Current nuclei version: v2.9.4 (latest)
[INF] Current nuclei-templates version: v9.5.0 (latest)
[INF] New templates added in latest release: 62
[INF] Templates loaded for current scan: 5958
[INF] Targets loaded for current scan: 1
[INF] Templates clustered: 1061 (Reduced 1001 Requests)
[owasp-juice-shop-detect] [http] [info] https://juice.shop.pwndyou.net
[tech-detect:caddy] [http] [info] https://juice.shop.pwndyou.net
[fingerprinthub-web-fingerprints:apilayer-caddy] [http] [info] https://juice.shop.pwndyou.net
[fingerprinthub-web-fingerprints:qm-system] [http] [info] https://juice.shop.pwndyou.net
[INF] Using Interactsh Server: oast.site
[kubelet-metrics] [http] [info] https://juice.shop.pwndyou.net/metrics
[prometheus-metrics] [http] [medium] https://juice.shop.pwndyou.net/metrics
[ssl-issuer] [ssl] [info] juice.shop.pwndyou.net:443 [Let's Encrypt]
[ssl-dns-names] [ssl] [info] juice.shop.pwndyou.net:443 [juice.shop.pwndyou.net]
[http-missing-security-headers:access-control-allow-headers] [http] [info] https://juice.shop.pwndyou.net
[http-missing-security-headers:content-security-policy] [http] [info] https://juice.shop.pwndyou.net
[http-missing-security-headers:clear-site-data] [http] [info] https://juice.shop.pwndyou.net
[http-missing-security-headers:access-control-expose-headers] [http] [info] https://juice.shop.pwndyou.net
[http-missing-security-headers:access-control-max-age] [http] [info] https://juice.shop.pwndyou.net
[http-missing-security-headers:access-control-allow-methods] [http] [info] https://juice.shop.pwndyou.net
[http-missing-security-headers:strict-transport-security] [http] [info] https://juice.shop.pwndyou.net
[http-missing-security-headers:x-permitted-cross-domain-policies] [http] [info] https://juice.shop.pwndyou.net
[http-missing-security-headers:cross-origin-embedder-policy] [http] [info] https://juice.shop.pwndyou.net
[http-missing-security-headers:access-control-allow-credentials] [http] [info] https://juice.shop.pwndyou.net
[http-missing-security-headers:cross-origin-resource-policy] [http] [info] https://juice.shop.pwndyou.net
[http-missing-security-headers:permissions-policy] [http] [info] https://juice.shop.pwndyou.net
[http-missing-security-headers:referrer-policy] [http] [info] https://juice.shop.pwndyou.net
[http-missing-security-headers:cross-origin-opener-policy] [http] [info] https://juice.shop.pwndyou.net
[x-recruiting-header] [http] [info] https://juice.shop.pwndyou.net [/#/jobs]
[tls-version] [ssl] [info] juice.shop.pwndyou.net:443 [tls12]
[tls-version] [ssl] [info] juice.shop.pwndyou.net:443 [tls13]
[security-txt] [http] [info] https://juice.shop.pwndyou.net/.well-known/security.txt [ mailto:donotreply@owasp-juice.shop]
[openssh-detect] [tcp] [info] juice.shop.pwndyou.net:22 [SSH-2.0-OpenSSH_8.9p1 Ubuntu-3ubuntu0.1]
[swagger-api] [http] [info] https://juice.shop.pwndyou.net/api-docs/swagger.json
[robots-txt-endpoint] [http] [info] https://juice.shop.pwndyou.net/robots.txt
[robots-txt-endpoint] [http] [info] https://juice.shop.pwndyou.net/ftp
[openssh-detect] [tcp] [info] juice.shop.pwndyou.net:22 [SSH-2.0-OpenSSH_8.9p1 Ubuntu-3ubuntu0.1]
```
###### subfinder + httpx
Subfinder and HTTPx are both popular tools that make domain & technology enumeration easy and fast. Let's take a closer look at each of them:

Subfinder: Subfinder is an open-source subdomain discovery tool. It helps security professionals and researchers identify subdomains associated with a target domain. By leveraging various techniques, such as DNS brute-forcing, search engine scraping, and certificate transparency logs, Subfinder rapidly collects subdomains that may be of interest for further analysis. It aids in expanding the attack surface during security assessments and assists in identifying potential entry points that adversaries might exploit.

HTTPx: HTTPx is a versatile and fast web application reconnaissance and scanning tool. It is primarily used for probing web servers and analyzing their responses. HTTPx can efficiently send HTTP requests, handle responses, and gather valuable information about the target web application. This information includes server headers, SSL certificate details, supported HTTP methods, available endpoints, and more. By examining the responses from the server, HTTPx aids in identifying potential vulnerabilities, misconfigurations, or security weaknesses that might exist in the web application.

Both Subfinder and HTTPx play crucial roles in the reconnaissance phase of security assessments. Subfinder helps in expanding the scope of the assessment by discovering subdomains, while HTTPx assists in gathering detailed information about web servers and their associated web applications. These tools, when used together, contribute to a more comprehensive understanding of the target's digital footprint and potential attack vectors.


>Below we are running the command to enumerate the learningforfun.net domain without knowing anything except the root domain.  The output shows both http & https websites from multiple subdomain levels.  If we wanted to we can filter out any resonce codes (like 502) by adding the "-fc [status_code]" 

```
┌──(tim㉿kali)[~]
└─$ subfinder -d learningforfun.net -silent| httpx -title -tech-detect -status-code

    __    __  __       _  __
   / /_  / /_/ /_____ | |/ /
  / __ \/ __/ __/ __ \|   /
 / / / / /_/ /_/ /_/ /   |
/_/ /_/\__/\__/ .___/_/|_|
             /_/

                projectdiscovery.io

[INF] Current httpx version v1.3.1 (latest)
https://arousers.cloud.learningforfun.net [502] [] [Caddy,HTTP/3]
https://aquarius.cloud.learningforfun.net [502] [] [Caddy,HTTP/3]
http://server.cloud.learningforfun.net [308] [] [Caddy]
https://preshown.cloud.learningforfun.net [502] [] [Caddy,HTTP/3]
http://noob3.cloud.learningforfun.net [308] [] [Caddy]
https://vpn.learningforfun.net [200] [] [HSTS]
https://xsoar.learningforfun.net [200] [Cortex XSOAR] [HSTS]
https://steelier.cloud.learningforfun.net [200] [Tiny File Manager] [Bootstrap:5.2.2,Caddy,HTTP/3,PHP:8.2.1]
https://hiawatha.cloud.learningforfun.net [200] [Tiny File Manager] [Bootstrap:5.2.2,Caddy,HTTP/3,PHP:8.2.1]
https://kilogram.cloud.learningforfun.net [200] [Tiny File Manager] [Bootstrap:5.2.2,Caddy,HTTP/3,PHP:8.2.1]
```

