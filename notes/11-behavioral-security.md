## Security Awareness

Topics: security awareness, patching and updating, securing physical devices, best practices for software use.

### Patching and Updating

Updates fix security flaws and block vulnerabilities from being exploited by attackers.

- Some applications update automatically, others need a manual update
- Most important to update: operating system and browsers
- Install updates as soon as they are available, for the OS and all apps

### Physical Security

- Cable locks: physically secure laptops and workstations in public or shared spaces
- USB locks: prevent unauthorized access to data and malware infections from rogue USB devices

### Software Licensing

|Type|Details|
|---|---|
|Open source|Users are free to modify and share|
|Proprietary|Comes with restrictions|
|Subscription|Access to updates as long as you pay|
|One-time purchase (perpetual license)|You own the software indefinitely|

Track product keys and serial numbers. They are specific to the product and needed for reinstallation or transfers.

### Downloading Software

- Use legitimate sources: Google Play Store, Apple Store (mobile), the direct manufacturer or OEM website, well-known legitimate platforms
- Avoid shady third-party websites, which can expose the system to malicious files
- Research unknown sources to make sure they are trustworthy


Topics: software piracy, safe browsing, privacy considerations, government regulations.

### Software Piracy

The unauthorized copying, distribution, or use of software.

- Pirated software can contain malware that compromises the system or steals personal data
- No support, updates, or patches that legitimate users receive
- Always choose legal, properly licensed software

### Safe Browsing

Check the website's security certificate.

- Valid: padlock symbol next to the URL in the address bar, usually starts with HTTPS
- Invalid: warning or "not secure" message
- Don't enter sensitive information on an invalid site, it may be vulnerable to attacks

### Privacy Considerations

|Platform|Guidance|
|---|---|
|Social networking (Facebook, TikTok)|Don't share too much personal information; adjust privacy settings to limit who sees posts|
|Email|Watch for phishing scams that try to get you to download malware or give up private information; never click links or download attachments from unknown senders|
|File sharing|Risky if the source is unknown; use trusted services and be mindful of where files come from|
|Instant messages|Avoid sharing sensitive information or PII (full name, address, financial details), especially on public platforms|

### Government Regulations

|Regulation|Details|
|---|---|
|GDPR (General Data Protection Regulation)|European Union; protects personal data and privacy; companies must be transparent about how they collect, use, and store personal data; increasingly relevant elsewhere because data storage is all over the place|
|SOX (Sarbanes-Oxley Act)|US law; regulates financial practices and reporting; includes provisions to protect sensitive financial data|
|PCI DSS (Payment Card Industry Data Security Standard)|Global standard for secure processing of credit card information; any company handling card payments must comply|

## Password Management

Authentication: logging into a computer with a username and password. The computer requires something you know.

- Single-factor authentication: one thing (a password)
- Multifactor authentication: more than one thing, much better security
- ATM example: ATM card (something you have) plus PIN (something you know)
- Personal computing devices are generally stuck with single-factor authentication through a password

### Lame or Game: What Makes a Good Password

|Password|Verdict|Why|
|---|---|---|
|12345|Lame|Too short at five characters|
|Belvidere|Lame|Nine characters is longer, but easily identifiable names are out|
|44$tIcK$|Game|8+ characters, upper and lowercase, numbers, symbols; the industry definition of a good password for a long time|
|IhadafarminAfrica!In1965|Winner|Long, easy for the user to remember, mix of cases, numbers, and symbols|


### Password History

Many organizations prevent reusing recent passwords to reduce breach risk. Create strong, unique passwords every time.

### Password Complexity

A password strength test site shows how long a password takes to crack.

- "password" cracks instantly
- Adding a capital letter barely changes it
- Adding numbers adds a little time
- Adding characters makes it more complex
- Something more random changes the cracking time the most
- Use capital letters, lowercase, numbers, symbols, and make it relatively random
- Random passwords are hard to remember, which is where password managers come in

### Expiration and Reuse

- Expiration: changing passwords regularly minimizes the risk of compromised credentials; update when your organization requires it or when you think the password was compromised
- Reuse: using one password across accounts creates a domino effect if one account is breached; use a unique password for every account
- Use different passwords for email and banking

### Password Managers

Highly recommended. They store and encrypt passwords securely and can generate complex passwords. You don't have to memorize them. Examples: LastPass, KeePass.

### Password Privacy

- Never share passwords with anyone
- Avoid writing them down or storing them in unsecured locations
- If you must share access, use temporary credentials or authorized sharing platforms
- Use a zero trust policy with passwords

### Password Reset

- Follow a secure password reset process
- Ensure the reset request is legitimate
- Verify email authenticity and avoid links from suspicious sources
- Reset on a secure network
- Update immediately if you suspect a breach

### Default Passwords

Change default passwords on any device or service (example: the router in Wi-Fi setup). Factory-set passwords are easy for attackers to guess. Change them as soon as possible to something strong and unique.

## Advanced Security Concepts

### Social Engineering

A tactic attackers use to trick people into revealing confidential information or performing unsafe actions. Exam: understand these.

|Attack|Details|
|---|---|
|Phishing|Fake emails or messages to get you to click a malicious link; example: fake PayPal email with no link or file, the body asks you to call them (not needed for the exam)|
|Pretexting / impersonation|Pretending to be a trusted individual to obtain information; frequent in phishing and other social engineering|
|Baiting|Offering something enticing (free software or music) in exchange for sensitive information|
|Tailgating|Unauthorized person physically follows someone into a secure area|
|Dumpster diving|Searching through discarded materials such as documents and hardware thrown out|

### Malicious Content

Attackers use fake websites, infected downloads, and phishing links to deliver malware. Double check sources and avoid suspicious files and unfamiliar links.

### Securing Devices

- Anti-malware: keeps malicious files off the machine; keep it updated
- Firewall: protects against unauthorized access to the network or device; Windows comes with Microsoft Defender firewall, third-party options exist
- Authentication: strong, unique passwords plus multifactor authentication

### Removing Unwanted Software

Remove software that is unwanted, unnecessary, or malicious.

- Unwanted: software you didn't install intentionally or don't need
- Unnecessary: outdated programs whose vulnerabilities give attackers opportunities
- Malicious: run regular scans and uninstall anything that poses a risk
- Uninstall through the app itself, Control Panel uninstall feature, or an anti-malware application
## Dealing with Malware

Malware from online sources is a danger to every modern computer user. Attackers want your money, personal information, and computing power.

### Malware Types

|Type|Details|
|---|---|
|Spyware|Gathers information about system usage; installs as part of an otherwise benign program or media; some collects websites visited or things purchased; keyloggers report keystrokes including credit card numbers, PINs, expiration dates, and logins|
|Ransomware|Installs on a computer and locks up data at a predetermined time; some encrypt the entire hard drive; demands payment for access (extortion); often piggybacks on infected zip files attached to email|

### Symptoms

- Buggy computer
- Excessive CPU usage and network traffic even when idle
- Misbehaving hardware can cause the same behavior, so scan with anti-malware to find the root cause

### Protection

- Keep the operating system up to date (Windows and macOS do this automatically when connected to the internet)
- Exam: manually updating operating systems
- Run anti-malware regularly (Windows Defender or third-party)
- Keep definition files updated so the program knows the latest malware
- Antivirus programs are older applications; treat them like anti-malware and keep both the application and definition files updated

### Recovering from a Malware Attack

|Step|Action|
|---|---|
|Recognize|Notice symptoms of an infected computer|
|Quarantine|Disconnect from any networks as soon as you suspect something|
|Search and destroy|Run anti-malware to find and remove malware|
|Remediate|Restore lost files or corrupted operating system files|
|Educate|Teach all users about clicking unknown files and visiting dubious websites|

## Clickworthy

Online security starts with education. Know the indicators of safe and dangerous websites and email messages.

|Example|Click Worthy?|Why|
|---|---|---|
|Email selling a product from an unknown source|No|Unsolicited spam, unknown source, asking for money|
|Email from "Mom" with only a link to a picture|No|Email addresses are easy to fake or spoof; contact the sender if it might be legit|
|Email from cousin about a graduation with a link to the commencement site|Yes|Expected message from a known source|
|Popup saying drivers are out of date, click to download|No|Fake security message, the whole popup could put the computer at risk|
|Reddit link to a site for free movies|No|Piracy sites are bad news, including legal issues|
|Google result pointing to npr.org|Yes|A known site is most likely safe|

Force quit a browser to clear a fake popup safely:

- Windows: Alt + F4
- macOS: Command + Q

## Perils of Public Internet

People use public wifi on private devices (smartphone, tablet, laptop) for email, social media, news, traffic, and weather. The way to protect an individual in a public venue is HTTPS.

### HTTPS

Hypertext Transport Protocol with secure protocols SSL and TLS. It lets you connect to a website or other internet server with some surety that the communication won't be crackable.

- Websites: type HTTPS instead of HTTP in the URL; encryption scrambles the signals so thieves can't grab them
- Email clients: option to insist the connection to the email server uses encryption, most clients do this by default
- Example: Mozilla Thunderbird (free email client) defaults to IMAP rather than POP3 for incoming messages (secure rather than unsecure), and STARTTLS for outgoing messages

### Shared Internet Connections

Kiosks at a public library or convention floor: assume the connection has negative security.

- The machine could have keylogging software that tracks what you type
- Email, web mail, or any site needing a username or password may be compromised
