# Identify The Email Provider
The first step to creating an attack profile is understanding what type of email environment and security our target has.
  
**Mail (MX) Records**
  
MX records can be used to see where the provider is directing inbound mail.  In recent years this has changed from locally managed systems to SaaS providers like Microsoft and Google as well as 3rd party email security vendors like Proofpoint.
  
**Dig**
  
Dig is a popular tool used to check DNS records.  We can filter just for MX records by using the following format:

*dig @[dns server] [domain] MX =short*
  
In the output below we can see that the domain learningforfun.net using google as it's email provider.

```bash
dig @8.8.8.8 learningforfun.net MX +short
#[MX Priority] [A Record]
5 alt1.aspmx.l.google.com.
10 alt4.aspmx.l.google.com.
10 alt3.aspmx.l.google.com.
5 alt2.aspmx.l.google.com.
15 lnvnd2jbqe7lnuudqbcq6ihjcvvukyavrzi24o2i36plw4i6s2da.mx-verification.google.com.
1 aspmx.l.google.com.
32767 ms88031382.msv1.invalid.
```
**Online Tools**
  
Websites like mxtoolbox.com will let us check the domains as well as tell us useful information like if the email relay is potentially open to spoofing as well as who the service provider is.
  
![mx_learningforfun.jpg](https://github.com/TechRinger/SecurED/blob/main/docs/images/mx_learningforfun.jpg){.align-center}

It's not uncommon to see organizations with multiple email servers for fallback...or leftover not properly cleaned up after a project migration.

In the example below cite.org has three email servers setup with Microsoft being the primary (lowest preference wins) and mailgun as acting as secondary sources.
  
```bash
dig @8.8.8.8 cite.org MX +short
# command output
10 mxb.mailgun.org.
10 mxa.mailgun.org.
0 cite-org.mail.protection.outlook.com.
```

# Identify The Identity Provider (IdP)

Our main goal for identifying the IdP is see what website we need to clone to trick users into believing they are putting credentials into a valid site...the more realistic the better!

> There doesn't have to be a corelation between the email provider and SaaS products, but they are linked more often than not.  
> Since many organizations don't focus as many resources towards SaaS security auditing this could be a more stealthly way to test domain credentials before going after a primary target.
{.is-info}


## Microsoft Example
If we've identified Microsoft as the email provider we can use the generic Microsoft services login page to see if it's a valid domain by using test emails.  If we are correct Microsoft will redirect us to the targets client login page.
  
Example of a domain not hosted by Microsoft (cite1.org)
  ![ms_bad_domain.jpg](https://github.com/TechRinger/SecurED/blob/main/docs/images/ms_bad_domain.jpg){.align-center}

Example of a domain that's hosted by Microsoft (notice at the top of the page we can see the "cliend_id" for the target).  After we are redirected to the page we can use see it error out when we use a incorrect email and ask for a password when we use the support@cite.org email listed as the help email on the website.
  ![ms_correct_domain.jpg](https://github.com/TechRinger/SecurED/blob/main/docs/images/ms_correct_domain.jpg){.align-center}
Using email found on website to verify no other IdP redirects are done.
  ![ms_correct_email.jpg](https://github.com/TechRinger/SecurED/blob/main/docs/images/ms_correct_email.jpg){.align-center}

## Google Example

Google works a little bit differently, but we can use the same basic theory of tests to find out the login and password for users to login.  Some key differences are:
- The Customer Id (same idea as the MS client_id above) isn't displayed in the URL
- Even if the email domain is hosted by Google, you will get an error unless the email account is also correct

Here's an example of incorrect credentials
![google_bad_info.jpg](https://github.com/TechRinger/SecurED/blob/main/docs/images/google_bad_info.jpg){.align-center}

In this example a correct email was used
![google_correct_domain.jpg](https://github.com/TechRinger/SecurED/blob/main/docs/images/google_correct_domain.jpg){.align-center}

## Google w/ 3rd Party IdP Example
When the SaaS provider leverages a seperate IdP you'll get redirected to thier system.  As with the intigrated iDP, you'll need an actual account to pass the initial tests before redirected to the IdP.

Here's an example of incorrect credentials
![google_3rd_party_idp_fail.jpg](https://github.com/TechRinger/SecurED/blob/main/docs/images/google_3rd_party_idp_fail.jpg){.align-center}

In this example a correct email was used and we can see were redirected over to Okta, the IdP
![google_3rd_party_idp.jpg](https://github.com/TechRinger/SecurED/blob/main/docs/images/google_3rd_party_idp.jpg){.align-center}

## Next Part: Phishing: Cloning the IdP