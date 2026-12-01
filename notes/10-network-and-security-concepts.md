## Physical Security

Local computer security means protecting access to your stuff from bad guys. Threats include smashing a window and stealing, piggybacking on wifi without permission, and network-based threats. The line between local security and network security blurs.

Users are the greatest threat to their own networks. Attackers pretend to be trusted authorities, and users hand over passwords.

### Threats and Defenses

|Threat|Details|Defense|
|---|---|---|
|Social engineering|Telephone scams and email phishing; attacker pretends to be a trusted authority (example: fake IT call asking for the old password for a password reset)|Don't give passwords to unverified callers or emails|
|Tailgating|Attacker gains access to a secure building, then waits for someone to leave their computer|Lock the computer when you walk away, even briefly; password protect your user account|
|Shoulder surfing|Watching over your shoulder as you type passwords, open secure documents, and communicate|Check for strangers behind you; use a screen filter (screen is only visible directly in front of it)|
|Dumpster diving|Digging through trash for sensitive information|Shred any trash you don't want others to see|

## User Data Encryption

Encryption protects information you don't want to share.

### Plaintext and Ciphertext

- Plaintext: easily readable letters and symbols, not secure
- Don't store PII (personally identifiable information) in plaintext; example: a spreadsheet of employee names and social security numbers
- Ciphertext: result of applying an encryption algorithm to plaintext
- Reading ciphertext requires the algorithm and the key

### Shift Cipher Example

A shift cipher shifts each letter by a set amount.

- No shift (A = A): input and output are the same, plaintext
- Shift of 1 (every A becomes B): message is completely different
- Key = number of letters shifted (shift of 1 = key 1, shift of 2 = key 2)
- To decode: drop the ciphertext into the tool with the key to get the plaintext

### Three States of Data

|State|Details|
|---|---|
|Data at rest|Stored (resting on the hard drive), not being accessed|
|Data in transit|Moving from one device or location to another|
|Data in use|Actively used or accessed in an application|

### Data at Rest

- File-level (file-based) encryption: files and folders stored in an encrypted state
- Disk-level encryption: the entire drive is encrypted instead of just some files
- Mobile devices: encrypt the same way, usually under Settings in a security section
- Disabling encryption on mobile usually requires a factory reset
- iPhones: most are encrypted by default when locked
- Android: generally has to be turned on

### Data in Transit

Examples: sending an email, browsing a website, backing up to cloud storage. Important data should be encrypted.

- Browser: lock icon on the upper left of the address bar
- Email: encrypt the attached file, encrypt the email with a separate tool, or use an email client with built-in encryption
- VPN (virtual private network): creates a tunnel, so data in transit is always encrypted
- VPN downside: sacrifices a little speed for security
- VPN is worth it on public wifi (coffee shop, airport)
- Mobile devices: same features; some companies use software that can lock out or reformat a lost or stolen phone

Always use the strongest encryption possible in every situation.

## Authentication, Authorization, and Accounting (AAA)

AAA is a security framework that controls access to computer resources, enforces policies, and audits usage. It shows who is accessing the environment, whether they are supposed to be there, and whether logs exist to prove it.

### Authentication

Verifies a user's identity before they can access a digital system or network.

|Factor|Examples|
|---|---|
|Something you have|Key card, swipe card, physical key|
|Something you know|Password, passcode, PIN, date of birth, other PII|
|Something you are|Biometrics: fingerprint, voice, retina, facial recognition|

Key cards and passwords can be stolen. Biometrics are much more difficult to fake.

Non-repudiation: a party cannot deny involvement in a transaction or its validity. It means it had to be you.

|Method|Details|
|---|---|
|Single factor|Only one item needed (one password, one key card, or one biometric scan)|
|Multifactor|Two or more items from different types (example: password then biometric scan, key card then fingerprint); increases likelihood it is really you|
|Single sign-on|One set of credentials to log into multiple applications; examples: Google account (Gmail, Drive, Photos, Calendar), Microsoft Active Directory, LDAP (Lightweight Directory Access Protocol)|

### Authorization

Do you have permission to be there? In computers these are called permissions or privileges. Different users get different permissions based on role, job function, geography, hierarchy level, and so on.

- Least privilege: users and programs only get the minimum resources and permissions necessary
- Example: a janitor should not access the company's HR files
- Example: Frank from the Toronto office might not have privileges to access the Florida facility

|Account|Details|
|---|---|
|Admin|Many more permissions, reserved for specific trusted people|
|Normal user|Day-to-day users with a more limited scope of abilities|

### Accounting

Tracks and records user activity on a network or site.

- Logs
- Location tracking (where the user went)
- Browser history (where the user visited on the internet)
- Log: a record of who, what, when, where, and why
- Example: Windows keeps logs of when you log in and log out
- Helps understand security issues in a corporate environment
