# Networkwalks-B084-week4-Mediroza-Hospital-Penetration-Testing
Penetration testing of a hospital web application, exploring security vulnerabilities, reconnaissance, SQL injection, PDF security, and database exposure.
🔐 PENETRATION TESTING REPORT
Mediroza General Hospital -- Black Box Web Assessment
Pentester Name: Aleesha Naseer
Program/Batch: B084 -- NetworkWalks
Module: Week 4 -- Black Box Penetration Testing
Client/Target: Mediroza General Hospital
Target Website: https://medirozahospital.com\
Authorization: Written authorization secured

1. Introduction
This report documents the Black Box Penetration Testing activities
completed during Week 4 of the NetworkWalks internship program.

The purpose of the assessment was to identify security weaknesses in the
Mediroza General Hospital website and evaluate how these weaknesses
could potentially be connected to expose protected resources and
confidential organizational information.

Black Box Penetration Testing is an assessment approach in which the
tester evaluates a system without prior knowledge of its internal
structure, source code, or infrastructure.

The assessment was organized into four milestones:
1. Initial Access
2. Crack the Encryption
3. Deep Reconnaissance
4. Penetration Testing Report
The assessment identified weaknesses including username enumeration, SQL
injection, weak PDF password protection, sensitive metadata exposure,
directory listing, and an exposed database backup.
2. Project Objectives
- Perform initial reconnaissance on the target website.
- Identify publicly accessible directories and login pages.
- Examine authentication mechanisms for security weaknesses.
- Assess the patient portal for SQL injection.
- Evaluate the password protection of encrypted PDF documents.
- Analyze document metadata for sensitive information.
- Identify exposed database backup files.
- Assess the risks associated with discovered vulnerabilities.
- Document findings and recommend remediation measures.
3. Scope and Authorization
Target: Mediroza General Hospital website
Assessment Type: Black Box Web Application Penetration Testing
Environment: Authorized educational testing environment
Authorization: Written permission secured

All testing activities described in this report were conducted within
the authorized educational assessment scope.
4. Tools and Technologies
  Tool                                Purpose
  Kali Linux                          Operating system used for security
testing

  Oracle VirtualBox                   Running the Kali Linux virtual
machine

  cURL                                Accessing website resources during
reconnaissance

  WHOIS                               Gathering domain registration
information

  WhatWeb                             Identifying website technologies

  NetworkWalks Hash Calculator        Extracting password-verification
hashes from encrypted PDFs

  NetworkWalks Password Cracker       Testing PDF passwords against
wordlists

  ExifTool                            Extracting PDF metadata
qpdf                                Decrypting authorized test PDF
documents

5. Methodology and Project Execution
Milestone 1 -- Initial Access
Objective
The objective was to perform initial reconnaissance, identify the
patient login portal, and examine authentication-related security
weaknesses.
Step 1: Initial Reconnaissance
I began by gathering publicly available information about the target
website. The reconnaissance activities included examining domain
registration information, website technologies, and publicly accessible
resources.

WHOIS and WhatWeb were used for information gathering, while cURL was
used to access website resources.
Step 2: Robots.txt Analysis
I examined the website's robots.txt file to identify directory entries.

<img width="478" height="518" alt="2" src="https://github.com/user-attachments/assets/4da2330c-db79-4aa7-b260-27853fc57bb7" />

Then I decided to use the robots.txt file that all web browsers - it shows what pages can or cannot be accessed in a website.

<img width="728" height="431" alt="2" src="https://github.com/user-attachments/assets/20e40103-041a-46ac-b420-f306fa9e2211" />
<img width="1306" height="639" alt="1" src="https://github.com/user-attachments/assets/b332425e-8af1-4e2c-a724-efd48e91ae62" />

![Uploading 2.PNG…]()

