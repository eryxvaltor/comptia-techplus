## The CIA Triad 

Cybersecurity has three main concerns: confidentiality, integrity, and availability of information. This is remembered as the CIA triangle.

---

## Confidentiality

Only authorized individuals have access to information and resources. This is what most people think of as information security, and where security professionals spend most of their time.

| Attack | Details | Protection |
|---|---|---|
| Snooping | Wandering around the office looking for information; sensitive papers left on desks or in public areas | Clean desk policy: put away sensitive materials whenever you step away |
| Dumpster diving | Searching the trash or recycling for sensitive documents | Paper shredder: destroy documents before discarding |
| Eavesdropping | Physical: positioning yourself where you can overhear conversations (cafeteria, hallway) | Rules limiting where sensitive conversations happen (closed office or conference room) |
| Wiretapping | Electronic eavesdropping: gaining network access and monitoring data sent electronically | Encryption of data sent over the network |
| Social engineering | Psychological tricks to get employees to give up sensitive information or access (urgent assignment from a senior leader, impersonating IT, phishing email) | User education to recognize the dangers and intervene; hard to protect against |

Exam: five confidentiality attacks: snooping, dumpster diving, eavesdropping, wiretapping, social engineering.

---

## Integrity

No unauthorized changes to information, whether by a hacker intentionally altering data or a service disruption accidentally affecting it.

| Attack | Details | Protection |
|---|---|---|
| Unauthorized modification | Attacker gets into a system and makes changes that violate policy; external (intruder issuing themselves checks) or internal (employee raising their own salary) | Principle of least privilege: limit employees to the smallest set of permissions needed |
| Impersonation | Pretending to be someone else (manager, executive, IT technician) to get someone to change data; extension of social engineering; sometimes electronic | Strong user education |
| Man in the middle (on-path) | Attacker intercepts traffic as a user logs in and pretends to be the system; sits in the middle relaying information while monitoring everything; may steal the password | Encryption of communications |
| Replay | Attacker observes a legitimate login, captures the login information, and replays it later to gain access (not in the middle of the communication) | Encryption of communications; example: TLS for web traffic |

Exam: four integrity attacks: unauthorized modification, impersonation, man in the middle (on path), replay.

---

## Availability

Information and systems remain available to authorized users when needed.

| Event | Details | Protection |
|---|---|---|
| Denial of service | Bombarding a system with overwhelming traffic so it can't answer legitimate requests | Firewalls that block illegitimate requests; partner with ISPs to block attacks before they reach your network |
| Power outage | Local or regional; demand overloading the grid, natural disasters | Redundant power sources and backup generators |
| Hardware failure | Servers, hard drives, network gear fail | Built-in redundancy so another component picks up the slack |
| Equipment destruction | Intentional or accidental damage, or a larger disaster (fire, hurricane) | Redundant systems for small scale; backup data centers in remote locations or the cloud for large scale |
| Service outage | Programming errors, equipment failure, other causes | Systems resilient against errors and hardware failures |

Exam: five availability concerns: denial of service, power outages, hardware failures, equipment destruction, service outages.

---

## Device Security

A single insecure device can open a network to attack.

- Anti-malware: on every device; protects from viruses, worms, ransomware, Trojan horses; scans files stored or downloaded and blocks malicious files from running
- Host firewalls: block unwanted inbound connections by restricting the systems and ports that can communicate with the device; a typical end user computer needs no inbound connections
- Exception: remote management tools for IT support; limit access to help desk computers and the specific port used
- Passwords: enable on devices; remove default passwords that came configured
- Updates: patches fix security vulnerabilities exploited by malware and hackers

### Physical Security

| Control | Details |
|---|---|
| Cable locks | Tether a device (such as a laptop) to a fixed object like a desk or table; key or combination; useful in offices, conferences, schools |
| USB locks | Inserted into USB ports on computers, printers, and other devices to block physical access; prevent USB flash drives and unauthorized USB devices (data theft or malware); can fully block the port or be part of a managed solution allowing only authorized devices |

### Safe Browsing

- Prompt users to confirm before downloading any software a website tries to install
- Run accepted software through a malware scan
- HTTPS protects against eavesdroppers with encryption, which depends on the website having a valid digital certificate
- Invalid certificate: the browser shows a warning that the certificate is invalid and you shouldn't continue, because communication with the web server would be insecure

---

## Software Security

Software may have errors or intentional flaws. A compromised system running insecure software can jeopardize the whole network.

- Analyze new software for security risks before installing
- Validate that it came directly from a legitimate source: a trusted vendor or trusted application store
- Research the company or developer and what the software does
- Major developers (Microsoft, Apple, SAP) are more trustworthy than unknown companies
- Download from the vendor's website (OEM, original equipment manufacturer), not a third-party site, since a third party may have modified it and created a vulnerability
- Keep monitoring installed software; remove software that is suspected malicious, unwanted, or no longer needed
- Reducing the attack surface: keep the amount of software on a system to the smallest possible amount

---

## Privacy

IT professionals care about their own private information, educating users on protecting theirs, and helping privacy officials protect personal information the organization holds.

| Term | Meaning |
|---|---|
| PII (personally identifiable information) | All information that can be tied to a specific individual; examples: Social Security numbers, driver's license numbers, passport numbers |
| PHI (protected health information) | Healthcare records regulated under HIPAA (Health Insurance Portability and Accountability Act) |

### Reasonable Expectation of Privacy

Privacy programs are based on this legal principle. Many laws depend on whether the person had a reasonable expectation of privacy when they disclosed information.

| Situation | Expectation |
|---|---|
| Social media posts and comments | None, it is public or a large group |
| Email, instant messaging, or file sharing with a specific person or small group | More, though unencrypted messages can still be eavesdropped |
| Private information given to a government agency (taxes, medical insurance registration) | Much greater; most countries have laws requiring it be kept private |
| Employer's computers and networks | Generally none; the employer owns the equipment and can legally monitor its use, including personal internet use at work |

Also safeguard passwords and company confidential information.

### Laws and Regulations

- First figure out which laws and regulations apply to the data you work with
- Which jurisdictions can regulate data is complicated, and compliance risks affect an organization's risk posture
- GDPR (EU) applies to the personal information of all EU residents wherever they are
- GDPR data subject rights include the right to be forgotten: people can ask companies to purge their personal information, which can be technically complicated
- Be aware of global standards plus national, local, and regional laws
- Noncompliance consequences: fines and sanctions, contractual obligations, reputational damage
- Tell users clearly that they should have no expectation of privacy on organization systems and networks

---

## Access Control: Identification, Authentication, Authorization

| Step | Meaning | Building Example | Digital Example |
|---|---|---|---|
| Identification | Individual claims an identity, with no proof; could be a false claim | Telling the security desk your name | Username |
| Authentication | Individual proves identity to the access control system | Showing a driver's license | Password (other methods come later) |
| Authorization | System checks whether you are allowed access | Guard checks the list of that day's appointments | Access control lists itemizing file system permissions for a user or group |

Accounting: access control systems also track user activity and reconstruct it from logs, including user location. Monitoring must stay within the law and the organization's privacy policy.

Authentication, authorization, and accounting together are AAA, the basis of a secure identity and access management program.

---

## Password Policy Controls

- Enable passwords or other authentication on all systems, applications, and services that restrict access
- Length: minimum number of characters; at least 8 is good practice, some require more; longer is harder to guess
- Complexity: require different character types (uppercase, lowercase, digits, special characters)
- Expiration: force periodic changes (example: 180 days); many organizations no longer require it and only require a change if the password is compromised
- History: system remembers previous passwords and blocks reuse
- Change: users should be able to change passwords quickly, easily, and privately, any time they suspect compromise
- Reset process: evaluate it carefully for forgotten passwords; poorly designed ones let attackers do unauthorized resets
- Reuse: encourage users not to reuse passwords across sites (hard to enforce); if one site is compromised, attackers test that password on other sites
- Password managers: secure password vaults, often protected by biometrics; create and store unique passwords and auto-fill them
- Sharing: don't share passwords; enforce policies against it, educate on the risks, use single sign-on and multi-factor authentication to reduce the need to share
- Defaults: change default usernames and passwords on setup (they are well known and publicly documented); identify all devices and software with defaults; use complex passwords and non-obvious usernames; keep a secure record of changes

---

## Authentication Factors

| Factor | Details | Examples |
|---|---|---|
| Something you know | Most common | Password, PIN, answers to security questions |
| Something you are | Biometrics measuring a physical characteristic | Fingerprint, eye pattern, face, voice |
| Something you have | Physical possession of a device | Smartphone running a software token app, hardware key fob, smart card (generate one-time passwords) |

Each has drawbacks alone: a password can be stolen by phishing; a smart card can be lost.

### Multi-Factor Authentication (MFA)

Combine techniques from different factors.

- Password (know) + smart card (have): a thief with only one can't get in
- Fingerprint reader (are) + PIN (know)
- Techniques must come from different factors
- A password plus a security question answer is not MFA, both are something you know
- Exam: a common mistake is treating two "something you know" techniques as MFA

### Single Sign-On (SSO)

Shares authenticated sessions across systems. Users log into the first SSO-enabled system and the session persists across other systems until it expires. Example: expiration set to a business day means logging in once a day.

---

## Authorization and Least Privilege

Authorization is the final step of access control. It decides the privileges an authenticated individual has to access resources and information.

Principle of least privilege: an individual should only have the minimum permissions necessary to do their job.

- Minimizes damage from an insider attack; example: an accountant can't deface the company website
- Limits an external attacker who compromises an account; unless they get a system administrator account, they are limited to that account's privileges

---

## Account Types

| Type | Details |
|---|---|
| Standard user | Assigned to an individual, routine access; everyone from receptionist to CEO; monitor for compromise; follow a life cycle process for creation and removal |
| Privileged (administrator) | Extensive privileges to change system configurations; use privileged account management; log every action; treat suspicious activity as high priority; admins use a standard account for routine work and elevate when needed (log in with a different account, assume an administrative role, or use the sudo command) |
| Guest | Temporary access (example: visitor on the wireless network); tie to unique individuals; expire after a reasonable time |
| Shared / generic | More than one person uses the account; generally a bad idea, hard to trace who did what, and everyone has plausible deniability |
| Service | Used internally by a system to run a process or other actions; typically privileged and carefully controlled; configure so it can't log on interactively; nobody should know its password |

---

## Encryption

Encryption uses math to transform information into a format unreadable by anyone but the authorized user.

- Plain text: information in normal form, readable by anyone
- Encryption algorithm (the math formula) + encryption key (basically the password to the data) turn plain text into ciphertext
- Ciphertext: unreadable nonsense until decrypted
- Decrypt with the decryption algorithm and decryption key; without the correct key it won't work
- Protecting the key is vital

| Where | Details |
|---|---|
| Data at rest | Stored data: individual files, entire disks, contents of a mobile device |
| Data in transit | Data moving over a network; HTTP is unencrypted, HTTPS is encrypted; also email, mobile apps to their servers, and VPN (virtual private network) for entire network connections |

Exam: encryption turns plain text into ciphertext and protects data at rest and in transit.

---

## Non-Repudiation

Repudiation means denying that something is true. Non-repudiation prevents someone from falsely denying it.

- Example: a signed contract for buying a car proves you agreed, where a handshake could be denied
- Physical signatures: contracts, receipts, paper documents
- Digital signatures: use encryption to give non-repudiation for electronic documents (no details needed for the exam)
- Biometrics (fingerprint, facial recognition) prove someone was in a facility or performed an action
- Video surveillance serves the same purpose

---

## Wireless Network Security

### SSID and Admin Password

- SSID (service set identifier): the network's name
- By default networks broadcast the SSID; disable broadcasting to hide the network from users who don't know about it
- The access point has an administrative password; change the default (printed in the manual or on a label) to a strong password known only to administrators

### Network Types

| Type | Details |
|---|---|
| Open | Available to anyone |
| Pre-shared key (PSK) | Simplest authentication, common on home Wi-Fi; an encryption key controls access and users enter it on each device; limits: changing the key means reconfiguring every device, and you can't identify individual users or revoke one user's access without changing the key on all devices |
| Enterprise authentication | An authentication server verifies each user's credentials; users enter their own username and password |
| Captive portal | Authentication on unencrypted networks; users are redirected to a web page before getting access; may be accepting terms of service, an account password, or a credit card payment; used in hotels, airports, coffee shops |

---

## Wireless Encryption

Encryption hides the true content of network traffic from anyone without the decryption key. It makes insecure radio waves secure.

| Standard | Details |
|---|---|
| WEP (wired equivalent privacy) | Original; serious vulnerabilities; never use on a modern network; basically equivalent to no encryption |
| WPA | Replaced WEP in 2003; used TKIP (Temporal Key Integrity Protocol) to change the encryption key per packet; vulnerabilities found, a poor choice now |
| WPA2 | Released 2004; based on AES (Advanced Encryption Standard); uses CCMP (Counter Mode Cipher Block Chaining Message Authentication Code Protocol); potential issues found but still secure and widely used |
| WPA3 | New wireless devices required to support it since 2020; supports CCMP and adds SAE (simultaneous authentication of equals), a secure key exchange protocol based on Diffie-Hellman for a more secure initial setup |

Don't run unencrypted networks (vulnerable to eavesdropping). Use WPA2 or WPA3.

---

## Security Awareness Training

Security awareness training is an ongoing process that equips people to recognize and respond to threats, including social engineering. The goal is to make every individual a proactive participant in security.

Social engineering uses psychological tricks to manipulate people into actions or sharing sensitive information; it is the online version of running a con. Example: an attacker posing as a help desk technician tricks a user into giving their password by phone.

### Six Principles Social Engineers Exploit

| Principle | Details |
|---|---|
| Authority and trust | People defer to someone with an air of authority; suit, distinguished age |
| Intimidation | Scaring people and threatening that something bad will happen |
| Consensus and social proof | Not knowing how to react, people copy others (herd mentality) |
| Scarcity | Making people believe they'll miss out if they don't act fast |
| Urgency | Pressuring people that time is running out |
| Familiarity and liking | People say yes to someone they like; flattery, false compliments, fake relationships |

The best defense is educating users. One mistake by a single user can undermine many security controls.

### Training vs Awareness

| Component | Details |
|---|---|
| Security training | Gives users the detailed information needed to protect the organization; imparts knowledge; takes time and attention |
| Security awareness | Reminds employees of lessons already learned; no sitting down to learn new material; posters, videos, emails keep security top of mind |
