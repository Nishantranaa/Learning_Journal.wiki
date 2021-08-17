Welcome to my final weeks learning journal. There are two sections to this weeks learning journal. First part is my learning and experience on WordPress Security. The second is group work process in week 10. 

This weeks class we learnt all about maintaining our website to make it better secure on the web. We had to do our own reading and understand common security breaches. This would help use think of  ways we can better secure our WordPress site. 

WordPress sites are breached because there could be a security vulnerability on their hosting platform or using a nulled WordPress theme which has malicious code implemented. There website plugins have been outdated or they do not frequently update the WordPress when a new version has been released. This is where the maintenance comes into play in helping keep the website more secure.
 
I am cautious selecting a hosting company as there is many on the market. Doing research into these companies security policy is really important and general shared hosting can be affordable but not secure as all. I have experience with using multiple shared hosting companies and realized that they have access to our backend of WordPress via cPanel (control panel) or WHMCS (Web Hosting Billing & Automation Platform) even if we are not able to login are able. To be more secure would be using AWS and creating your own Linux instance then deploying WordPress via SSH and you would generate your own private key. This method has a learning curve and does not come with any WordPress support which many hosting companies provide for a fee. 

Shared host or dedicated hosting providers are best for easy managing simple websites. 

These days a lot of websites have been hacked and breached. The biggest is data breaches in this data-driven world, data breaches can affect hundreds of millions or even billions of people at a time. 

Digital transformation has increased the supply of data moving, and data breaches have scaled up with it as attackers exploit the data-dependencies of daily life and this data is what is mostly stored on the world wide web.

Without website systems maintenance the most common security attacks are:

Cross-Site Scripting (XSS)
Injection Attacks
Cross site forgery 
Zero-Day Attack
Path (or Directory) Traversal
Distributed Denial-of-Service (DDoS)
Man-In-The-Middle Attack
Brute Force Attack

During this class I did some research on the first 3 attacks. 

https://www.tripwire.com/state-of-security/featured/most-common-website-security-attacks-and-how-to-protect-yourself/

Cross-Site Scripting (XSS)

Cross-site scripting targets the users of a site instead of the web application itself. The malicious hacker inserts a piece of code into a vulnerable website, which is then executed by the website’s visitor. The code can compromise the user’s accounts, activate Trojan horses or modify the website’s content to trick the user into giving out private information.

How can we protect our website?

To protect your website against XSS attacks by setting up a web application firewall (WAF).

Injection Attacks
The SQL injection method is the most popular practice used by cyber criminals in this category.

The injection attack methods target the website and the server’s database directly. When executed, the attacker inserts a piece of code that reveals hidden data and user inputs, enables data modification and generally compromises the application.

How can we protect our website?

Protecting your website against injection-based attacks mainly comes down to how well you’ve built your codebase. For example, the number one way to mitigate a SQL injection risk is to always use parameterized statements where available, among other methods. Furthermore, you can consider using a third-party authentication workflow to out-source your database protection.

Cross-Site Request Forgery (CSRF) - forces an end user to execute unwanted actions on a web application in which they're currently authenticated. CSRF attacks specifically target state-changing requests, not theft of data, since the attacker has no way to see the response to the forged request.

How can we protect our website?

It is strongly recommended to research if the framework you are using has an option to achieve CSRF protection by default before trying to build your custom token generating system. For example, .NET has built-in protection that adds a token to CSRF vulnerable resources. https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html

A solution to above issues:

Hosting provider - Use AWS or Microsoft Azure to host a website. Keep away from one click WordPress Installers. We have no control and transparency on how these scripts operates.  
Use trusteed plugins - Read the review and view the readme file on what bugs they had fixed and breaches they were prone.

Use security plugins like Loginizer to limit the number of times user logins, this will reduce brutal force attaches as well as dictionary attacks. 

SSL - Make sure that your URL has been encrypted and that your SSL certificate is renewed before it has expired especially if your has a shopping portal.
 
Limiting access - Reduce possible entry points available to a malicious person.

Containment - Minimize the amount of damage that can be done in the event that it is compromised
Preparation and knowledge - Keep backups and know the state of your website installation at regular intervals; have a backup and recovery plan.

Trusted Source - Do not get plugins/themes from untrusted sources; only use official repositories or well known companies.

---------------------------------------------------------------------------------------------------------------------
Group Work Week 10

In this week we updated our content for the website. I managed to contact Jay and delegated a few tasks to him. On Tuesday 10/08/21 I zoomed Davide and he helped me to setup Linux as a virtual box, I was able to then Setup WordPress. On Friday we meet in the library and  had a standup meeting (link attached below). We discussed on our websites content and showed our progress. The images below are the process in collaboration and standup meeting is attached on the slack channel.
https://app.slack.com/client/T1HPNSNKT/C027V587M35/thread/C027V587M35-1627987447.015400

https://myjcuedu-my.sharepoint.com/:i:/g/personal/nishant_rana_my_jcu_edu_au/EdYoSQtl2BlKrI_9OwOrOg8BrHY1SStgYKJ_1gV_jB4d7g?e=zONMuu

https://myjcuedu-my.sharepoint.com/:i:/g/personal/nishant_rana_my_jcu_edu_au/Ed9fKKXSRHlEsvgXcsTPQGIBoWmTEUC4JAH0L7k6CfapsA?e=J2q8Ps

I came across a website reference which I feel is one we can use for ideation. - https://workingmouse.com.au/software-development/ - and shared this with the team for their feedback.
 

Reference 

Helpful Links and Video - 

https://en-au.wordpress.org/about/security/
https://owasp.org/www-community/attacks/csrf
https://support.f5.com/csp/article/K11930
https://www.codeinwp.com/blog/secure-your-wordpress-website/


