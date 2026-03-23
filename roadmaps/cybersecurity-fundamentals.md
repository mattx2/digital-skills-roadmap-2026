# Cybersecurity Fundamentals Roadmap: Breaking Into Information Security

Cybersecurity has a well-documented talent shortage. ISC2's 2025 Cybersecurity Workforce Study estimated a global gap of 3.4 million unfilled positions, and that number continues to grow as organizations face increasingly sophisticated threats. This is one of the few fields where demand so dramatically outpaces supply that employers are actively lowering traditional barriers to entry — making it an excellent target for career changers.

This roadmap covers the path from general IT knowledge to an entry-level cybersecurity role, with realistic timelines, specific skill milestones, and guidance on which credentials actually matter.

## Stage 1: IT and Networking Foundations (Weeks 1-6)

**Goal:** Build the foundational IT knowledge that all cybersecurity work rests on. You cannot secure systems you do not understand.

### What to Learn

- **Networking fundamentals** — TCP/IP, DNS, HTTP/HTTPS, firewalls, VPNs, subnets, and routing. This is non-negotiable. Most security incidents involve network-level activity, and you need to read packet captures and network logs fluently.
- **Operating systems** — become comfortable with both Windows and Linux at the command line. Learn file permissions, process management, service configuration, and log analysis on both platforms. Linux is especially critical; most security tools run on it.
- **Cloud basics** — understand the shared responsibility model, IAM (Identity and Access Management), and how cloud environments (AWS, Azure, GCP) differ from traditional on-premises infrastructure. Most organizations are hybrid or cloud-first in 2026.

### Recommended Activities

- Set up a home lab using VirtualBox or VMware: install Ubuntu Server, Windows Server, and a firewall distribution (pfSense or OPNsense). Practice configuring network services.
- Complete a networking fundamentals course that covers the OSI model, common protocols, and packet analysis with Wireshark.
- Get comfortable with the Linux command line: file navigation, text processing (grep, awk, sed), networking commands (netstat, nmap, curl), and basic scripting.

## Stage 2: Security Concepts and Defensive Skills (Weeks 7-14)

**Goal:** Learn core security principles and develop the skills used in defensive (blue team) security roles.

### What to Learn

- **Security frameworks** — understand NIST Cybersecurity Framework, CIS Controls, and the CIA triad (Confidentiality, Integrity, Availability). These frameworks are the common language of the profession.
- **Threat landscape** — study the most common attack types: phishing, ransomware, SQL injection, cross-site scripting, privilege escalation, and supply chain attacks. Understand how each one works mechanically, not just conceptually.
- **Security operations** — learn how Security Operations Centers (SOCs) function: log analysis with SIEM tools (Splunk, Elastic), incident response procedures, threat intelligence feeds, and alert triage workflows.
- **Identity and access management** — understand authentication vs. authorization, multi-factor authentication, role-based access control, and the principle of least privilege. IAM misconfigurations are one of the most common root causes of breaches.

### Recommended Activities

- Complete hands-on labs on platforms like TryHackMe or Hack The Box (start with their beginner "learning paths" — both have excellent structured curricula).
- Analyze real-world breach reports (Mandiant, CrowdStrike, and Verizon DBIR publish detailed annual reports). For each breach, identify: initial access vector, lateral movement technique, data exfiltrated, and what controls could have prevented it.
- Set up a SIEM in your home lab (Elastic Security or Wazuh are free) and practice writing detection rules for common attack patterns.

## Stage 3: Specialization and Certification (Weeks 15-30)

**Goal:** Choose a specialization, earn a recognized credential, and build a portfolio that demonstrates practical skills.

### Common Entry-Level Specializations

- **SOC Analyst** — monitoring, alert triage, incident response. The most common entry point.
- **GRC (Governance, Risk, Compliance)** — policy development, risk assessments, audit support. Good for people with business backgrounds.
- **Cloud Security** — securing cloud infrastructure, IAM policies, compliance in AWS/Azure/GCP. High demand, higher pay.
- **Penetration Testing** — offensive security, finding vulnerabilities before attackers do. Requires deeper technical skills but is extremely rewarding.

### Certifications That Matter

The cybersecurity field is more credential-driven than most tech careers. The certifications that carry the most weight at the entry level:

- **CompTIA Security+** — the industry standard entry-level certification. Recognized by the US Department of Defense and required for many government contractor positions.
- **Google Cybersecurity Certificate** — newer but rapidly gaining recognition, especially for career changers. Available through Coursera.
- **ISC2 Certified in Cybersecurity (CC)** — free exam and entry-level credential from the organization behind CISSP.
- **edX/university MicroMasters in Cybersecurity** — programs from RIT and others that carry academic weight and can count toward a full degree.

### Learning Format Considerations

One of the most common questions aspiring cybersecurity professionals ask is whether online learning is sufficient or whether in-person training is necessary. The answer has become more nuanced in 2026 — [this comparison of online vs. in-person learning](https://classcoupon.com/news/online-vs-in-person-learning-which-is-better-2026/) breaks down the tradeoffs specifically for technical skill development. The short version: online works exceptionally well for cybersecurity because the field already relies heavily on remote tools, virtual labs, and distributed teams.

### Recommended Activities

- Complete at least 50 hands-on challenges on TryHackMe or Hack The Box. Document your methodology for each one.
- Earn CompTIA Security+ or the Google Cybersecurity Certificate.
- Build a portfolio that includes: home lab documentation, write-ups of CTF (Capture the Flag) challenges, and at least one incident response case study.
- Contribute to an open-source security project or write technical blog posts about what you are learning.

## Making It Affordable

Cybersecurity education costs vary wildly — from free (TryHackMe's introductory rooms, ISC2 CC) to thousands of dollars (SANS courses, bootcamps). The best value tends to come from online certificate programs on major platforms, where [education discounts](https://classcoupon.com/coupons/) can reduce costs by 50-85%. Time your enrollment around platform sales events for maximum savings.

## What "Entry-Level Ready" Looks Like

An entry-level cybersecurity professional can:

- Explain common attack vectors and defensive controls to both technical and non-technical audiences
- Analyze logs and network captures to identify suspicious activity
- Use at least one SIEM tool to investigate security alerts
- Understand and apply security frameworks (NIST CSF, CIS Controls) to real scenarios
- Hold at least one recognized certification (Security+, Google Cybersecurity, or ISC2 CC)
- Demonstrate practical skills through a documented portfolio of labs, challenges, and projects

The cybersecurity talent gap is real and persistent. If you put in the work outlined in this roadmap, you will be a competitive candidate for SOC analyst, junior security engineer, and GRC analyst positions — roles that typically start between $60,000 and $85,000 in the US market.
