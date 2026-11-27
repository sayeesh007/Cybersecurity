# Introduction to Cybersecurity

A concise, five-module overview of cybersecurity fundamentals, common threats, personal and organizational protection, and career paths. These notes are intended as a beginner-friendly introduction.

## Contents

1. [Introduction to Cybersecurity](#module-1-introduction-to-cybersecurity)
2. [Attacks, Concepts, and Techniques](#module-2-attacks-concepts-and-techniques)
3. [Protecting Your Data and Privacy](#module-3-protecting-your-data-and-privacy)
4. [Protecting the Organization](#module-4-protecting-the-organization)
5. [Will Your Future Be in Cybersecurity?](#module-5-will-your-future-be-in-cybersecurity)

---

## Module 1: Introduction to Cybersecurity

### The world of cybersecurity

Connected devices generate and transmit large volumes of personal and organizational data. **Cybersecurity** protects systems, networks, and data from unauthorized access, damage, or disruption.

Organizations may hold sensitive information and valuable assets, including:

- **Personally Identifiable Information (PII):** customer names, addresses, identification numbers, and financial details.
- **Intellectual Property (IP):** trade secrets, source code, designs, and patents.

High-profile data breaches can expose financial records, payment card data, healthcare records, credentials, or proprietary business intelligence.

### Types of cyber attackers

- **White hats:** Ethical security professionals who test and improve security with permission.
- **Black hats:** Malicious actors who compromise systems for financial gain, espionage, or disruption.
- **Grey hats:** People who may discover and report vulnerabilities without prior permission, potentially operating in legal gray areas.
- **Script kiddies:** Less experienced attackers who rely on pre-built tools and scripts.
- **Hacktivists and cybercriminals:** Threat actors motivated by ideological or financial goals.
- **Cyberwarfare actors:** State-sponsored or nation-state operations that may pursue espionage, disrupt critical infrastructure, or weaken adversaries.

## Module 2: Attacks, Concepts, and Techniques

### How cyber attacks unfold

An attack may involve reconnaissance, gaining access, maintaining persistence, escalating privileges, and ultimately stealing data or disrupting services. The sequence and techniques vary between incidents.

### The CIA triad

The CIA triad is a foundational model for information security:

- **Confidentiality:** Information is accessible only to authorized parties.
- **Integrity:** Information remains accurate, complete, and protected from unauthorized changes.
- **Availability:** Authorized users can access systems and information when needed.

### Common threats and techniques

- **Social engineering:** Manipulating people to reveal information or grant access. Examples include:
  - **Phishing:** Deceptive messages intended to trick recipients.
  - **Pretexting:** Inventing a scenario to persuade someone to share information or take an action.
  - **Tailgating:** Following an authorized person into a restricted area.
  - **Quid pro quo:** Offering a service or benefit in exchange for access or information.
- **Malware:** Malicious software, including viruses, worms, Trojan horses, ransomware, spyware, and adware.
- **Virus:** Attaches to a host file or program and typically spreads when a user runs or shares the infected host.
- **Worm:** Self-replicates and spreads across networks without requiring a user to run an infected file.
- **Trojan horse:** Disguises itself as legitimate software; unlike a worm, it does not self-replicate.
- **Ransomware:** Locks systems or encrypts files and demands payment.
- **Rootkit:** Hides malicious activity and may use privileged (administrator or root) access to maintain control.
- **Denial-of-Service (DoS) and Distributed Denial-of-Service (DDoS):** Attempts to make a service unavailable by overwhelming or disrupting it.
- **Other techniques:** Wi-Fi password attacks, exploitation of vulnerabilities, and SEO poisoning, which manipulates search results to direct users to malicious pages.

### Vulnerabilities and exploits

- A **vulnerability** is a flaw in software, hardware, or configuration that could be targeted.
- A **zero-day vulnerability** is a flaw exploited before a patch is available to address it.
- An **exploit** is code or a technique that takes advantage of a vulnerability.

### The broader threat landscape

- **Blended attacks** combine multiple techniques or delivery methods to increase impact.
- **Advanced Persistent Threats (APTs)** are long-term, targeted campaigns that seek stealthy, prolonged access, often for data theft.
- **Impact reduction** uses security controls and incident response practices to limit damage when an attack occurs.

## Module 3: Protecting Your Data and Privacy

### Protect devices and networks

- Keep operating systems, applications, and firmware up to date with security patches.
- Use a strong, unique password or long passphrase for each account; store them in a password manager.
- Enable **Multi-Factor Authentication (MFA)** or **Two-Factor Authentication (2FA)** where available.
- Avoid using untrusted public Wi-Fi for sensitive tasks. When necessary, use a VPN and secure network connections.

MFA combines factors from different categories:

- **Something you know:** a password or PIN.
- **Something you have:** a phone, hardware token, or smart card.
- **Something you are:** a biometric, such as a fingerprint or face.

### Encryption and hashing

- **Symmetric encryption** uses the same key to encrypt and decrypt data. It is generally fast; **AES** is a common example.
- **Asymmetric encryption** uses a public key to encrypt data and a corresponding private key to decrypt it. **RSA** is one example.
- **Hashing** produces a one-way digital fingerprint used to verify data integrity. **SHA-256** is a common example; a hash is not decrypted back into the original data.

### Maintain your data

- Back up important data regularly, including copies kept offline or separately from your primary device.
- Securely wipe or dispose of storage media that is no longer needed.

### Manage online privacy

- Understand terms of service, data collection practices, and applicable privacy laws.
- Review browser permissions, location sharing, cookies, and social media privacy settings.
- Limit unnecessary exposure of personal information.

Oversharing personal details, clicking unverified links, reusing passwords, and ignoring software update prompts can increase the risk of a breach.

## Module 4: Protecting the Organization

### Security devices and technologies

- **Firewalls** filter incoming and outgoing network traffic according to security rules.
- **Intrusion Detection Systems (IDS)** monitor activity and alert on suspicious behavior.
- **Intrusion Prevention Systems (IPS)** can block detected threats.
- **Virtual Private Networks (VPNs)** create encrypted tunnels over untrusted networks, such as for remote employee access.
- **Data Loss Prevention (DLP)** monitors and restricts unauthorized transfers of sensitive data.

### Access controls and encryption

Organizations can reduce risk by applying the **principle of least privilege**, segmenting networks, and encrypting data both at rest and in transit.

Symmetric encryption, such as AES, is commonly used to efficiently protect data. Asymmetric cryptography can support secure key exchange, while hashing (such as SHA-256) can help verify integrity.

### People, processes, and layered security

Effective security also depends on people and processes. Security awareness training, clear policies, incident response readiness, and a security-conscious culture all contribute to protection.

**Defense in depth** uses multiple security layers across networks, endpoints, cloud environments, and applications. This approach can be supported by threat intelligence and timely detection and response.

### Incident response and botnets

A useful way to think about defense and incident response is **before, during, and after** an attack:

- **Before:** Prevent attacks and harden systems with secure configurations, updates, and preparation.
- **During:** Detect and block threats, then scope and contain the incident.
- **After:** Remediate affected systems, recover operations, and apply lessons learned.

A **botnet** is a network of compromised devices (sometimes called zombies) controlled through command-and-control (C&C) infrastructure. Botnets may be used for activities such as DDoS attacks or spam distribution.

## Module 5: Will Your Future Be in Cybersecurity?

### Legal and ethical responsibilities

Cybersecurity professionals must follow applicable laws, privacy regulations, and professional codes of ethics. Testing or accessing systems without explicit authorization and a clearly defined scope is illegal and unethical.

### Education and career paths

Ways to get started include foundational courses, authorized hands-on labs, and industry certifications. Possible roles include:

- SOC or security analyst
- Incident responder
- Network security engineer
- Penetration tester or ethical hacker
- Governance, Risk, and Compliance (GRC) specialist

---
