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
But during the period where I was trying brute force, I noticed a weakness with the patient portal. When going into the patient portal, it explicitly tells you what is wrong (username is wrong), which should not be so; it is supposed to give general info so that bad actors would not be able to guess which info they have is wrong or right (login failed). So then I decided that getting a username would be easier. Used the username, entered in any password and then decided the SQL Injection would be able to break the login page.

<img width="1209" height="517" alt="final" src="https://github.com/user-attachments/assets/a0239d6c-b274-4099-a60e-bc8a32be2487" />
GOT INTO THE PATIENT PORTAL AND DOWNLOADED THE ENCRYPTED DOCUMENTS.


2️⃣ Milestone 2 — Crack the Encryption
Cracking the encrypted document was much easier and took the least amount of time. The first thing that was done was to get the hash of all the encrypted documents using the Networkwalks Hash Calculator. Once that was achieved, the password cracker was used (you can also use Johnny at this step but the networkwalks tool was used for this project). I also had to use multiple directories/wordlist to get the right password for all three documents.<img width="1031" height="626" alt="pdf1" src="https://github.com/user-attachments/assets/87b1e79a-38c7-4757-95ff-ddbf6caa0c1d" />

Step 1: Extracting PDF Hashes
Each encrypted PDF was submitted separately to the NetworkWalks Hash
Calculator. The tool generated a password-verification hash for each
document.

These hashes were then used in the password recovery exercise.
Step 2: Password Testing with Wordlists
The NetworkWalks Password Cracker was used to test the extracted hashes
against its built-in wordlist.

The first two PDF documents were recovered using common password
candidates.
Step 3: Testing a Larger Wordlist
The third PDF was not recovered using the initial built-in wordlist.

An additional JTR wordlist provided for the lab exercise was then used.
The second attempt successfully recovered the document password.

This demonstrated the importance of strong, unique passwords for
protecting confidential documents.
Step 4: Decrypting the Third PDF
After recovering the password, qpdf was used to create an unlocked copy
of the third report for metadata analysis.

Example command, using a placeholder rather than publishing the
recovered password:
<img width="956" height="574" alt="pdf2" src="https://github.com/user-attachments/assets/27f70658-1a90-46f7-bc36-8a1b4883c07c" />
<img width="868" height="594" alt="pdf 3" src="https://github.com/user-attachments/assets/88c60375-f254-4362-9b7f-badfcd7dccb6" />

<img width="854" height="202" alt="g" src="https://github.com/user-attachments/assets/6c6084bf-8aa5-4b87-b387-c49750f7f1ca" />

3️⃣ Milestone 3 — Deep Reconnaissance
At this point I was told to get some more private information on the hospital website, so I opened a cmd terminal in the documents that have now been unlocked and I used this command 'exiftool report3_open.pdf ' to know if some information was moved or where they are located. This led me to the /old file from the roborts.txt previously. Searched https://medirozahospital.com/old/ and it loaded up the back end information and the hidden server.
Step 1: PDF Metadata Analysis
ExifTool was used to examine the metadata of the unlocked third PDF.
exiftool report3_open.pdf
Two relevant metadata fields were identified:
Comments: DB backup moved to /old before site migration, do not delete
Step 2: Connecting Metadata with Robots.txt
During initial reconnaissance, the robots.txt file had revealed an
/old/ directory.

The PDF metadata also referred to /old/. Connecting these findings
helped identify the directory for further assessment.
Step 3: Examining the Old Directory
The following directory was examined in the authorized environment:

https://medirozahospital.com/old/

Directory listing was enabled, allowing the directory contents to be
viewed.

The following database backup was identified:

mediroza_db_backup_2019.sql

Finding: Publicly Accessible Database Backup
Risk Level: Critical
Step 4: Database Backup Analysis
The SQL backup contained records from the staff and shareholders
tables.

The staff table included employee names, job titles, departments,
contact details, national identifiers, monthly salaries, and joining
dates. The shareholders table included shareholder names, ownership
percentages, shares held, and share classes.

For this public report, personally identifying details have been
excluded. The two summary tables below use anonymous labels while
retaining job, department, salary, ownership percentage, share count,
and share class information.
Step 5: Connecting the Metadata Clue
Milestone 3 Result: The assessment identified an exposed database
backup containing confidential employee and shareholder information.
6. Database Exposure -- Anonymized Findings
The following tables summarize the information categories exposed in the
database backup. Employee and shareholder names have been replaced with
anonymous labels. Contact details, national identifiers, and other
direct identifiers are intentionally omitted.

Table 1: Salaries of All Hospital Employees
Source table: staff
Total employees represented: 30
Currency: South African Rand (ZAR)
 1 Employee 01   Chief Pathologist          Diagnostics Lab                     138,000
 2 Employee 02   Chief Financial Officer    Finance                             152,000
 3 Employee 03   Medical Director           Management                          160,000
 4 Employee 04   Consultant Cardiologist    Cardiology                          132,000
 5 Employee 05   Consultant Physician       Internal Medicine                   128,000
 6 Employee 06   Senior Registrar           Emergency & Trauma                   74,000
 7 Employee 07   HR Director                Human Resources                      96,000
 8 Employee 08   HR Officer                 Human Resources                      32,000
 9 Employee 09   IT Systems Administrator   IT                                   58,000
10 Employee 10   Network Engineer           IT                                   46,000
11 Employee 11   Registered Nurse           Emergency & Trauma                   34,000
12 Employee 12   Registered Nurse           Pediatrics                           33,000
13 Employee 13   Registered Nurse           Cardiology                           35,000
14 Employee 14   Nursing Sister             Theatre                              42,000
15 Employee 15   Pharmacist                 Pharmacy                             61,000
16 Employee 16   Pharmacy Assistant         Pharmacy                             26,000
17 Employee 17   Radiographer               Radiology                            44,000
18 Employee 18   Radiographer               Radiology                            43,000
19 Employee 19   Lab Technologist           Diagnostics Lab                      41,000
20 Employee 20   Lab Technician             Diagnostics Lab                      35,000
21 Employee 21   Consultant Radiologist     Radiology                           130,000
22 Employee 22   Pediatrician               Pediatrics                          118,000
23 Employee 23   Physiotherapist            Rehabilitation                       48,000
24 Employee 24   Anaesthetist               Theatre                             135,000
25 Employee 25   Facilities Manager         Operations                           52,000
26 Employee 26   Billing Administrator      Finance                              29,000
27 Employee 27   Security Supervisor        Operations                           27,000
28 Employee 28   Receptionist               Front Office                         19,000
29 Employee 29   Procurement Officer        Supply Chain                         38,000
30 Employee 30   Ward Clerk                 Administration                       21,000


Table 2: Shareholders Details of the Hospital
Source table: shareholders
Total shareholders represented: 10

 1 Shareholder 01                  18%       180,000 Ordinary
 2 Shareholder 02                  15%       150,000 Ordinary
 3 Shareholder 03                  12%       120,000 Ordinary
 4 Shareholder 04                  11%       110,000 Ordinary
 5 Shareholder 05                  10%       100,000 Ordinary
 6 Shareholder 06                   9%        90,000 Ordinary
 7 Shareholder 07                   8%        80,000 Preferential
 8 Shareholder 08                   7%        70,000 Ordinary
 9 Shareholder 09                   6%        60,000 Ordinary
10 Shareholder 10                   4%        40,000 Preferential
Total ownership represented: 100%
Total shares: 1,000,000


Data protection note: These tables are included to demonstrate the
categories and extent of information exposed by the backup. The original
database also contained direct identifiers and confidential records that
should not be published in a public repository.

Milestone 4 -- Penetration Testing Report

Risk Assessment
Critical Risk
- SQL injection allowing authentication bypass.
- Publicly accessible database backup.
- Directory listing exposing sensitive backup files.
High Risk
- Protected PDF documents accessible after login bypass.
- Weak PDF passwords recoverable through wordlist testing.
Medium Risk
- Username enumeration.
- Sensitive information stored in PDF metadata.
8. Recommendations and Remediation
Based on the identified vulnerabilities, the following improvements are
recommended.
8.1 Fix Username Enumeration
The application should display the same generic error message for
incorrect usernames and passwords.

Recommended message:
Invalid username or password.
This prevents attackers from identifying valid accounts through login
responses.
8.2 Prevent SQL Injection
Use parameterized queries or prepared statements instead of directly
inserting user input into SQL queries.

Additional recommendations:
- Validate user input.
- Avoid exposing database errors to users.
- Apply least-privilege database permissions.
- Implement secure authentication practices.
8.3 Improve PDF Access Control
Sensitive PDF documents should not be publicly accessible.

Recommended actions:
- Store confidential documents outside the public web root.
- Require proper authentication and authorization.
- Use strong, unique passwords where encryption is required.
- Review access permissions regularly.
8.4 Strengthen PDF Password Protection
Avoid common or easily guessed passwords.

Recommended actions:
- Use long and unique passwords.
- Avoid dictionary words and predictable patterns.
- Use modern encryption standards.
- Apply secure document-sharing policies.
8.5 Remove Sensitive PDF Metadata
Before distributing confidential documents, remove unnecessary metadata.

This helps prevent accidental disclosure of author names, comments, and
internal information.
8.6 Disable Directory Listing
Directory listing should be disabled on web server directories.

Recommended actions:
- Disable automatic directory indexing.
- Restrict access to sensitive directories.
- Review web server configuration.
- Remove unnecessary public directories.
8.7 Secure Database Backups
Database backups should never be stored in publicly accessible web
directories.

Recommended actions:
- Move backups outside the web root.
- Restrict access using appropriate permissions.
- Encrypt backups at rest.
- Implement secure backup storage policies.
- Regularly audit backup locations.
- Remove outdated and unnecessary backup files.
9. Key Learning Outcomes
Through this project, I gained practical experience in several areas of
cybersecurity:
1. Reconnaissance: Identifying publicly accessible directories and
   gathering website information.
2. Authentication Security: Understanding username enumeration and
   login-related weaknesses.
3. SQL Injection: Learning how insecure database queries can expose
   applications to unauthorized access.
4. Password Security: Practicing PDF hash extraction and password
   recovery using wordlists.
5. Metadata Analysis: Understanding how document metadata can
   reveal sensitive internal information.
6. Database Security: Learning the risks associated with publicly
   exposed database backups.
7. Vulnerability Reporting: Documenting findings, assessing risk
   levels, and recommending remediation.
10. Conclusion
The Week 4 Black Box Penetration Testing assessment provided practical
experience in identifying and analyzing web application security
vulnerabilities.

The assessment demonstrated how multiple weaknesses can be connected to
form an attack chain, beginning with information gathering and
authentication weaknesses and potentially leading to the exposure of
confidential organizational data.

The most significant findings included SQL injection, publicly
accessible database backups, and directory listing misconfiguration.
These vulnerabilities were classified as Critical because they could
potentially result in unauthorized access to sensitive information.

The assessment also highlighted the importance of strong document
encryption, secure metadata handling, proper access controls, and secure
database backup management.

Overall, this project strengthened my understanding of penetration
testing methodologies, web application security, vulnerability
assessment, and professional security reporting.

I recommend that all Critical and High-risk findings be addressed
immediately, followed by a security review and retesting to verify that
the recommended fixes have been implemented successfully.
11. Liability Disclaimer
This project was conducted in an authorized educational testing
environment with written permission.

All activities documented in this report were performed for educational
and cybersecurity research purposes.

The techniques discussed in this report must not be used against
systems, websites, or networks without explicit written authorization
from their owners.

Unauthorized access, data extraction, or misuse of security testing
techniques may result in legal consequences.

This report is intended to demonstrate cybersecurity learning,
responsible security testing, and vulnerability remediation.

Project: NetworkWalks B084 -- Week 4
Pentester: Aleesha Naseer
Assessment: Mediroza General Hospital -- Black Box Penetration
Testing
Purpose: Educational and authorized security assessment
