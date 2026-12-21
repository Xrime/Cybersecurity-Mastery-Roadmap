🛡️ 90-Day Cybersecurity Roadmap

Penetration Testing First, Then Cybersecurity Engineering & Architecture

Study Target: 90 DaysMain Focus: Penetration Testing (Days 1–70), followed by a focused introduction to Security Engineering & Architecture (Days 71–90).Daily Allocation: 8 hrs Cybersecurity • 2 hrs Linux + Bash • 2 hrs C/C++ (plus breaks, meals, and exercise)Starting Point: Basic IP addressing, ports, DNS, TCP/IP, basic Linux commands, basic Python, 16 GB RAM laptop, Coursera Premium.

📌 Note on Your Courses:Keep your Coursera Cybersecurity Architecture course in your plan as a supporting theory course during the pentesting phase (Days 1–70), and make it your main theory focus during Days 71–90. Any IBM ethical-hacking courses mentioned below are optional additions—verify availability in your Coursera Premium account.

📋 Table of Contents

The Learning Route at a Glance

Daily Timetable & Weekly Rhythm

The 90-Day Plan

Phase 1: Foundations & Home Lab (Days 1–14)

Phase 2: Network Pentesting Foundations (Days 15–35)

Phase 3: Web Application Pentesting (Days 36–60)

Phase 4: Pentesting Consolidation & Capstone (Days 61–70)

Phase 5: Cybersecurity Engineering & Architecture (Days 71–90)

Coursera Strategy

Daily Track: Linux + Bash (2 Hours/Day)

Daily Track: C/C++ (2 Hours/Day)

Portfolio Projects & GitHub Structure

16 GB Laptop Lab Setup

Certification & Completion Targets

Weekly Review & Safe Practice Rules

Day 90: What Success Looks Like

1. The Learning Route at a Glance

flowchart TD
    A["DAYS 1–14<br/>FOUNDATIONS<br/>Linux • Networking • Python basics • Home lab"]
    B["DAYS 15–35<br/>NETWORK PENTESTING<br/>Nmap • Enumeration • Vulnerability assessment"]
    C["DAYS 36–60<br/>WEB PENTESTING<br/>HTTP • Burp Suite • OWASP • PortSwigger"]
    D["DAYS 61–70<br/>PENTESTING CONSOLIDATION<br/>Windows/AD basics • Reporting • Capstone test"]
    E["DAYS 71–90<br/>SECURITY ENGINEERING & ARCHITECTURE<br/>Hardening • IAM • Segmentation • Monitoring • Design"]
    F["DAY 90 OUTCOME<br/>Pentest report + secure architecture portfolio"]

    A --> B --> C --> D --> E --> F

How to read the route: Build the foundations first, learn how to assess systems in authorised labs, complete a small penetration-testing capstone, and then use what you learned to design and explain stronger security controls. You do not need to become an expert pentester before beginning architecture; this 90-day sequence simply gives pentesting the first and larger share of your study time.

Priority Split Across the 90 Days

Period

Primary Focus

Approximate Emphasis

Days 1–14

Foundations and lab setup

70% foundations / 30% security concepts

Days 15–35

Network pentesting

80% offensive practice / 20% defensive interpretation

Days 36–60

Web application pentesting

80% offensive practice / 20% secure fixes

Days 61–70

Pentest consolidation and capstone

70% pentesting / 30% remediation

Days 71–90

Security engineering and architecture

80% defensive design / 20% attack-informed validation

2. Daily Timetable & Weekly Rhythm

Note: "HC & Bash" is mapped here as Linux + Bash (2 hours total). If "HC" represents a different subject, swap the label and keep the 2-hour block.

Time

Activity

Duration

2:00 – 4:00 AM

Cybersecurity Block 1 — Theory & guided learning

2 h

4:00 – 4:30 AM

Break

30 min

4:30 – 6:30 AM

Cybersecurity Block 2 — Practical labs

2 h

6:30 – 7:30 AM

Breakfast

1 h

7:30 – 9:30 AM

Linux + Bash

2 h

9:30 – 10:00 AM

Break

30 min

10:00 AM – 12:30 PM

Cybersecurity Block 3 — Focused labs / course work

2.5 h

12:30 – 1:30 PM

Lunch

1 h

1:30 – 3:30 PM

C/C++

2 h

3:30 – 4:00 PM

Exercise

30 min

4:00 – 5:30 PM

Cybersecurity Block 4 — Project, report, or revision

1.5 h

5:30 – 6:30 PM

Free time

1 h

6:30 – 8:00 PM

Personal time / Dinner

1.5 h

8:00 PM – 2:00 AM

Sleep

6 h

⚠️ Important Sleep Adjustment:Six hours is below the 7–9 hours most adults need for memory consolidation, focus, and technical retention. Do not sacrifice sleep to hit study-hour targets. If you need more rest, shift your 2:00 AM start time later or move bedtime earlier without changing the structure of your study blocks.

What to Do in Each Cybersecurity Block

Block

Main Job

What It Should Look Like

2:00 – 4:00 AM

Theory / Coursera

Learn one topic, take concise notes, understand the underlying protocol or security concept.

4:30 – 6:30 AM

Hands-on labs

Apply that topic in TryHackMe, PortSwigger, or your isolated home lab.

10:00 AM – 12:30 PM

Deep practical work

Complete a longer lab, investigate results, and repeat without a walkthrough.

4:00 – 5:30 PM

Build & document

Project work, write a finding, explain remediation, update GitHub, and revise.

Weekly Rhythm

Monday – Friday: Follow the current roadmap topic.

Saturday: Finish unfinished labs, take a short self-test, write up the week's work, and update your portfolio.

Sunday: Rest. If you choose to study, keep it light (reading or flashcards only).

3. The 90-Day Plan

Phase 1 — Foundations and Home Lab (Days 1–14)

Goal: Get comfortable enough with Linux, networking, and your lab environment to begin structured pentesting.

Days 1–3: Linux Environment

Install VirtualBox and create an Ubuntu VM (4 GB RAM, 2 CPU cores, 35–40 GB storage).

Update Ubuntu and learn the filesystem, terminal, users, groups, and permissions using Linux Journey.

Practise: pwd, ls -la, cd, cat, grep, find, chmod, chown, ps, ss, systemctl, journalctl.

Deliverable: Ubuntu VM setup notes and a screenshot of your working terminal.

Days 4–6: Linux Practice & Bandit

Work through OverTheWire Bandit levels 0–10 (continue further if ready).

Practise SSH, hidden files, searching, reading files, pipes, and redirection.

Create a cybersecurity-portfolio folder with subdirectories for notes, labs, scripts, and reports.

Deliverable: Bandit notes explaining the command or concept learned at each level.

Days 7–9: Networking & Wireshark

Review TCP vs UDP, DNS, DHCP, ARP, HTTP/HTTPS, ports, and subnetting.

Install Wireshark, capture traffic from your own machine, and identify a DNS lookup and TCP 3-way handshake.

Deliverable: One-page packet-analysis report using your own capture.

Days 10–12: Python & Bash Foundations

Python: Data types, conditions, loops, functions, files, and exceptions.

Bash: Variables, conditions, loops, functions, pipes, and redirection.

Write a simple Python log parser and a Bash system-information script.

Deliverable: Two scripts with explanations and safe sample input.

Days 13–14: Security Foundations & Checkpoint

Learn the CIA triad, authentication vs. authorisation, hashing vs. encryption, vulnerabilities, risk, and security controls.

Read the OWASP Top 10 overview and continue your Coursera Cybersecurity Architecture course (secondary priority for now).

Phase 1 Checkpoint:

[ ] Ubuntu VM works cleanly.

[ ] Bandit levels 0–10 completed or documented attempts made.

[ ] Can explain DNS resolution and a TCP handshake without notes.

[ ] Wireshark report completed.

[ ] One Python script and one Bash script completed.

Core Resources: Linux Journey • OverTheWire Bandit • Ubuntu Desktop • VirtualBox • Wireshark • Python Tutorial • Bash Manual

Phase 2 — Network Penetration-Testing Foundations (Days 15–35)

Goal: Learn how to identify hosts and services, enumerate an authorised target, understand vulnerabilities, and write a clear assessment.

Days 15–19: Reconnaissance & Nmap

Learn the purpose and limits of reconnaissance (IP ranges, ports, services, banners, DNS records).

Learn Nmap target selection, host discovery, scan types, service/version detection, and output formats.

Practise only against your own lab or explicitly authorised training targets.

Deliverable: Lab asset and service inventory, explaining what each discovered service does.

Days 20–24: Enumeration & Service Understanding

Investigate discovered services rather than blindly running tools (SSH, HTTP, DNS, SMB).

Use Wireshark to inspect network conversations and complete beginner TryHackMe networking/enumeration rooms.

Deliverable: Enumeration worksheet (observation, evidence, meaning, next step).

Days 25–29: Vulnerability Assessment

Learn CVE, CVSS, vulnerability validation, false positives, and risk prioritisation.

Run a scanner on an intentionally vulnerable lab target, manually validate findings, and research patches/fixes.

Deliverable: Vulnerability assessment report (finding, evidence, impact, severity, remediation).

Days 30–35: Network Assessment Mini-Project

Define a scope for your isolated lab, perform discovery and enumeration, review risks, and recommend mitigations (patching, disabling services, firewall rules, access restrictions).

Deliverable — Project 1: Network Discovery and Vulnerability Assessment Report.

Phase 2 Checkpoint:

[ ] Explain the difference between a port and a service.

[ ] Run and interpret Nmap scans in your lab.

[ ] Explain at least five common network services.

[ ] Produce an evidence-based vulnerability report with risk mitigations.

Core Resources: TryHackMe • Nmap Reference Guide • Wireshark Docs • NIST NVD

Phase 3 — Web Application Penetration Testing (Days 36–60)

Goal: Build a repeatable web-testing workflow and become comfortable using Burp Suite.

Days 36–40: HTTP & Burp Suite

Study HTTP methods, status codes, headers, cookies, sessions, authentication, and APIs.

Configure Burp Suite Community with a dedicated browser profile; master Proxy, HTTP History, Repeater, and Scope.

Deliverable: Annotated HTTP request/response notes.

Days 41–46: SQL Injection & Authentication

Learn basic SQL, why unsafe queries cause injection, and how parameterised queries prevent it.

Complete beginner PortSwigger SQLi and authentication/session labs.

Deliverable: Lab notes detailing root cause, evidence, and secure fixes.

Days 47–52: XSS & Access Control

Study reflected, stored, and DOM-based XSS, plus Access Control, IDOR, and CSRF.

Complete beginner PortSwigger labs and compare requests across two test accounts.

Deliverable: Short web vulnerability guide with training examples and defensive fixes.

Days 53–56: Other Important Web Vulnerabilities

Study path traversal, file upload risks, SSRF concepts, and API authorisation.

Deliverable: Reusable web testing checklist.

Days 57–60: Web Assessment Mini-Project

Deploy OWASP Juice Shop locally, define scope, test selected vulnerability classes with Burp Suite, and document findings.

Deliverable — Project 2: Web Application Security Assessment Report.

Phase 3 Checkpoint:

[ ] Use Burp Proxy and Repeater confidently.

[ ] Complete and document at least 12–15 PortSwigger labs (understanding > count).

[ ] Explain SQL injection, XSS, access control, and CSRF.

[ ] Complete a scoped Juice Shop assessment with remediation for every finding.

Core Resources: PortSwigger Web Security Academy • Burp Suite • OWASP Top 10 • OWASP Juice Shop

Phase 4 — Pentesting Consolidation and Assessment (Days 61–70)

Goal: Connect your skills into a controlled assessment process and learn Windows/Active Directory basics.

Days 61–63: Windows & Active Directory Concepts

Learn Windows users/groups, NTFS permissions, services, Windows Firewall, Event Viewer, domains, domain controllers, GPOs, LDAP, and Kerberos.

Use guided TryHackMe rooms if your laptop struggles with multi-VM labs.

Deliverable: Simple Active Directory diagram and glossary.

Days 64–66: Methodology & Reporting

Learn scope, rules of engagement, evidence handling, and plain-language reporting (what is wrong, why it matters, evidence, impact, remediation).

Deliverable: Reusable penetration-test report template.

Days 67–70: Pentesting Capstone

Select an intentionally vulnerable training target or local app, define scope/rules, execute a full assessment, validate findings safely, and write a client-ready report.

Deliverable — Project 3: End-to-End Beginner Penetration-Test Report.

Day 70 Pentesting Milestone:

[ ] Network assessment report completed.

[ ] Web assessment report completed.

[ ] Burp Suite workflow demonstrated.

[ ] Windows/AD fundamentals explained.

[ ] Capstone report includes evidence, risk, and remediation.

Phase 5 — Cybersecurity Engineering and Architecture (Days 71–90)

Goal: Turn your understanding of vulnerabilities into secure system design, implementation, and monitoring skills.

Days 71–74: Hardening & Secure Configuration

Harden your Ubuntu VM (updates, least privilege, SSH hardening, services, firewall, logs) and review Windows security basics.

Deliverable: Linux hardening checklist with before/after evidence.

Days 75–78: Network Security Architecture

Study firewalls, VLANs, segmentation, DMZs, VPNs, IDS/IPS, defence in depth, and Zero Trust.

Design a small organisation's network with separate user, server, guest, and management zones.

Deliverable: Network security architecture diagram and design notes.

Days 79–82: IAM & Threat Modelling

Study least privilege, RBAC, MFA, SSO, OAuth 2.0, and OpenID Connect.

Create an IAM role/permission matrix and threat-model your network diagram (assets, trust boundaries, threats, mitigations) informed by your pentest findings.

Deliverable: Threat model and IAM matrix.

Days 83–86: Monitoring & Incident Response

Learn logs, SIEM concepts, alert triage, event correlation, and IR basics.

Deploy a lightweight Wazuh lab (if RAM allows) or use sample logs to investigate a benign failed-login or config-change event.

Deliverable: Monitoring demonstration notes and one incident investigation report.

Days 87–90: Architecture Capstone & Portfolio

Complete your Coursera Cybersecurity Architecture course assessments.

Design a secure reference architecture for a fictional small business (segmentation, identity, endpoint protection, logging, backups, IR) mapping risks from your pentesting phase to controls.

Polish your GitHub portfolio.

Deliverable — Project 4: Secure Enterprise Architecture Proposal.

Day 90 Checkpoint:

[ ] Linux hardening checklist completed.

[ ] Network security architecture diagram completed.

[ ] Threat model and IAM matrix completed.

[ ] Monitoring/incident investigation exercise completed.

[ ] Enterprise architecture proposal completed & all projects documented in GitHub.

Core Resources: Coursera Cybersecurity Architecture Course • NIST CSF • MITRE ATT&CK • Wazuh • Microsoft Learn • OWASP

4. Coursera Strategy

Keep one major Coursera course active at a time so coursework never crowds out hands-on labs.

Timeline

Course Focus

How to Use It

Days 1–70

Current Cybersecurity Architecture course

Keep ticking over in 2–3 theory sessions/week; prioritise pentesting in lab blocks.

Days 15–70

Ethical Hacking / Pentesting (Optional)

Check if IBM Ethical Hacking with Open Source Tools is included in your Coursera Premium plan.

Days 71–90

Current Cybersecurity Architecture course

Make this your main theory focus and complete all assessments.

After Day 90

Specialist study

Choose a follow-on pentesting or cloud/security architecture course based on identified gaps.

5. Daily Track: Linux + Bash (2 Hours/Day)

Days

Focus

Key Practice

1–4

Filesystem & shell

Navigate, search, create, copy, and edit files

5–8

Users, groups & permissions

useradd/adduser, groups, chmod, chown, sudo

9–12

Processes & services

ps, top, systemctl, journalctl, ss

13–18

Bash scripting

Variables, conditions, loops, functions

19–25

Text & log processing

grep, awk, sed, cut, pipes, redirection

26–35

Networking commands

ip, ss, ping, dig, curl, traceroute

36–50

Security-focused Linux

SSH, permissions review, updates, firewall, logs

51–70

Automation & lab support

Improve scripts, parse sample logs, document lab tasks

71–90

Linux hardening

Apply and document secure configurations

Bash Projects to Finish:

System-information script

Sample authentication-log analyser (use sample or lab logs only)

Backup and file-integrity checking script

6. Daily Track: C/C++ (2 Hours/Day)

C/C++ builds deep intuition for memory, OS behaviour, and secure software development. Keep it separate from Python/Bash automation.

Period

Focus

Days 1–15

C fundamentals: variables, types, conditions, loops, functions, arrays

Days 16–30

Pointers, strings, structs, memory layout, debugging

Days 31–45

C++ basics: classes, objects, references, standard library

Days 46–60

Files, error handling, compilation, debugging

Days 61–75

Memory safety concepts, bounds checking, safe coding

Days 76–90

Small secure-programming project and code review

Project: Build a small CLI log-summary or file-integrity utility focused on safe input handling and error checking.

Resources: Learn-C.org • LearnCpp.com • GCC Docs • C++ Reference

7. Portfolio Projects & GitHub Structure

Create one unified GitHub repository and populate it as you progress:

cybersecurity-portfolio/
├── 01-home-lab-and-linux/
├── 02-network-assessment/
├── 03-web-application-assessment/
├── 04-pentest-capstone/
├── 05-linux-hardening/
├── 06-security-architecture/
└── README.md

Project

Target Days

What to Include

Home Lab & Linux Setup

1–14

VM setup, network mode, Linux notes, and scripts

Network Assessment

15–35

Scope, Nmap inventory, findings, and mitigations

Web App Assessment

36–60

Burp workflow, lab evidence, findings, and fixes

Pentest Capstone

61–70

Scope, methodology, evidence, risk ratings, and report

Secure Architecture Proposal

71–90

Diagram, threat model, IAM matrix, controls, and rationale

Include in Every Project: Objective & authorised scope • Lab environment & tools • Methodology • Sanitised evidence • Findings & impact • Remediation • Lessons learned.

8. What to Install on Your 16 GB Laptop

Keep your lab lightweight—run 1 to 2 VMs at a time, isolate vulnerable VMs on a host-only/internal network, and take snapshots before experimenting.

Tool

Purpose

When to Install

VirtualBox

Run virtual machines

Days 1–3

Ubuntu VM

Linux learning and hardening

Days 1–3

Git

Version control

Week 1

Wireshark

Packet analysis

Days 7–9

Kali Linux VM

Pentesting toolkit (use only when needed)

~Day 15

Nmap

Network discovery in authorised labs

Days 15–19

Burp Suite Community

Web application testing

Days 36–40

OWASP Juice Shop

Local vulnerable web application

Days 53–60

Wazuh

Security monitoring (only if RAM allows)

Days 83–86

9. Certification and Completion Targets

Coursera:

[ ] Complete your current Cybersecurity Architecture course.

[ ] Complete one optional ethical-hacking/pentesting course if included in Coursera Premium.

[ ] Save course notes and project evidence—not just completion badges.

Practical Milestones:

[ ] TryHackMe beginner/junior pentesting path (or equivalent rooms).

[ ] 12–15+ PortSwigger labs completed and understood.

[ ] OverTheWire Bandit levels 0–10+.

[ ] 3 pentesting/security assessment reports + 1 security architecture proposal.

After Day 90, evaluate job descriptions and your practical readiness before booking an independent exam like eJPT or CompTIA Security+.

10. Weekly Review & Safe Practice Rules

End-of-Week Review Questions

What can I explain without looking at notes?

Which labs did I complete independently?

What did I build or document?

What did I get wrong, and how did I correct it?

For each vulnerability I studied, what is the defensive fix?

What is the most important gap to work on next week?

Safe Practice Rules

Test only systems you own or have explicit written permission to assess.

Keep vulnerable VMs isolated from your home/work network and take snapshots before risky changes.

Understand what a tool is doing—never blindly copy commands from walkthroughs.

For every offensive finding, learn how to detect, fix, and prevent it.

Sanitise all evidence (no passwords, tokens, private keys, or personal data) before publishing to GitHub.

11. Day 90: What Success Looks Like

By Day 90, you should be able to:

Set up and operate a lightweight Linux-based security lab.

Explain core networking concepts and interpret basic packet captures.

Perform beginner-level network and web assessments using Nmap and Burp Suite.

Explain common web vulnerabilities and recommend secure code/configuration fixes.

Write clear, evidence-backed penetration-test reports.

Apply Linux hardening and explain IAM, network segmentation, and monitoring concepts.

Present a small enterprise security architecture proposal backed by a GitHub portfolio.

💡 Reality Check:Ninety days at this intensity is ambitious. It will build a strong foundation and a credible portfolio of beginner projects, but it will not make you an expert penetration tester or cybersecurity architect overnight. Consistent practice, feedback, and real-world experience after Day 90 are what turn foundations into mastery.
