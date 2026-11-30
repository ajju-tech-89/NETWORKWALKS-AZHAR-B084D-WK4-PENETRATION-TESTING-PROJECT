# 🛡️ NetworkWalks Week 4 --- Penetration Testing

A hands-on **penetration testing and vulnerability assessment** project
completed as part of the NetworkWalks cybersecurity training programme.
This repository documents the workflow followed to assess the **Mediroza
Hospital training environment**, from initial reconnaissance and
authentication testing to document-password analysis, backup discovery,
and final reporting.

> **Project note:** This is an educational assessment write-up based on
> the NetworkWalks Week 4 exercise. It is not a claim of a production
> security engagement. Testing must only be performed within the
> explicitly authorised training scope.

------------------------------------------------------------------------

## 📌 Project Overview

  -----------------------------------------------------------------------
  Field                               Details
  ----------------------------------- -----------------------------------
  Project                             NetworkWalks --- Week 4

  Project type                        Penetration Testing & Vulnerability
                                      Assessment

  Training target                     Mediroza Hospital

  Target URL                          `https://medirozahospital.com`

  Assessment approach                 Black-box web application
                                      assessment

  Environment                         Kali Linux

  Main focus                          Reconnaissance, authentication
                                      security, exposed resources, PDF
                                      password recovery, metadata review,
                                      and SQL backup analysis

  Final deliverable                   Professional penetration testing
                                      report
  -----------------------------------------------------------------------

## 🎯 Objectives

-   Perform domain and DNS reconnaissance to understand the target's
    externally visible information.
-   Review HTTP responses and identify basic web-security observations.
-   Examine the patient portal's login workflow and test input handling.
-   Assess whether authentication controls can be bypassed through SQL
    injection.
-   Identify accessible legacy paths and resources exposed through the
    web server.
-   Recover passwords for the exercise-provided PDF reports using the
    supplied password-analysis tools and wordlists.
-   Decrypt an authorised PDF working copy and inspect its metadata.
-   Locate and review the exercise SQL backup and document the security
    impact.
-   Prepare a structured report containing findings, risk ratings, and
    remediation recommendations.

## 🧪 Assessment Workflow

### M1 --- Initial Access & Reconnaissance

The first milestone focused on collecting information about the target
and reviewing the web application's exposed functionality.

**Activities performed:** - Domain registration lookup using WHOIS. -
DNS and name-resolution checks using `nslookup` and `dig`. - HTTP header
and response review using `curl`. - WAF fingerprinting checks using
`wafw00f`. - Patient portal and login-page inspection. - SQL injection
testing against the login workflow. - Observation of the reported
authentication bypass using an SQL injection test input. -
Identification and retrieval of the exercise-provided PDF reports.

**Security topics:** Information gathering, DNS reconnaissance, HTTP
analysis, SQL injection, and authentication bypass.

### M2 --- PDF Password Recovery & Data Extraction

The second milestone focused on assessing the password protection
applied to the retrieved exercise PDF reports.

**Activities performed:** - Tested the PDF files with the NetworkWalks
Password Cracker. - Used the NetworkWalks Hash Calculator to support
password/hash analysis. - Tried the available wordlist and added
alternative wordlists when the initial list did not produce a match. -
Used John the Ripper and its graphical interface, Johnny, for additional
password-recovery attempts. - Used `qpdf` to create an unlocked working
copy of an authorised PDF after recovering its password.

**Security topics:** Password strength, dictionary-based password
auditing, wordlist selection, and PDF document encryption.

### M3 --- Deep Reconnaissance & Backup Analysis

The third milestone focused on following information discovered during
earlier stages and reviewing the exposed backup-related resources.

**Activities performed:** - Inspected the unlocked PDF's metadata using
ExifTool. - Reviewed the metadata clue referring to the legacy `/old/`
location. - Followed up on the `/old/` path identified during
reconnaissance. - Located the exercise SQL backup file exposed through
that directory. - Downloaded and inspected the SQL backup for the Week 4
exercise objectives. - Reviewed the relevant database structure and
training data.

**Security topics:** Metadata disclosure, directory listing, legacy-file
exposure, database backup exposure, and sensitive information handling.

### M4 --- Penetration Testing Report

The final milestone consolidates the assessment into a professional
report.

The report is organised around the required sections:

1.  Executive Summary
2.  Scope and Methodology
3.  Findings and Proof of Exploitation
4.  Risk Rating
5.  Recommendations and Remediation

The report should distinguish confirmed findings from observations that
still require validation. Risk ratings should be based on demonstrated
impact and supporting evidence.

## 🛠️ Tools & Technologies

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  WHOIS                               Domain registration information

  `nslookup`                          DNS lookup and name resolution

  `dig`                               DNS record queries

  `curl`                              HTTP requests, response headers,
                                      and resource review

  `wafw00f`                           Web Application Firewall
                                      fingerprinting

  NetworkWalks Password Cracker       Password-recovery testing for
                                      exercise PDF files

  NetworkWalks Hash Calculator        Hash and password-analysis support

  John the Ripper                     Password auditing using wordlists

  Johnny                              Graphical interface for John the
                                      Ripper

  `qpdf`                              Decrypting an authorised PDF
                                      working copy

  ExifTool                            Reading document metadata

  Kali Linux                          Assessment environment
  -----------------------------------------------------------------------

## 📁 Repository Structure

``` text
NetworkWalks-Week4-Penetration-Testing/
│
├── Evidence/
│   ├── M1/
│   │   ├── 01-whois.png
│   │   ├── 02-DNS and nslookup.png
│   │   ├── 03-HTTP_Headers.png
│   │   ├── 04-Patient login page available.png
│   │   ├── 05-try to login.png
│   │   ├── 06-Test SQL injection.png
│   │   ├── 07-Bypass the login.png
│   │   └── 08-ALL_Reports.png
│   │
│   ├── M2/
│   │   ├── 01-Crack the password of 1st report.png
│   │   ├── 02-PDF-1-report.png
│   │   ├── 03-Crack the password of 2nd report.png
│   │   ├── 04-PDF-2-report.png
│   │   └── 05-decrypt-PDF-3.png
│   │
│   ├── M3/
│   │   ├──01-backup-exposure-review
│   │   ├──02-backup-exposure-review
│   │   └──03-backup-exposure-review
│   │
│   ├── Report/
│       └── NetworkWalks_Week4_Penetration_Test_Report_Filled.docx
│
└── README.md
```

> Replace the report placeholder with the exact DOCX filename you add to
> `Report/`. The evidence folder is shown to explain the
> working-directory organisation; this README does not embed or display
> screenshots.

## 📊 Key Security Findings

The following security issues were investigated or reported during the
exercise. Confirm each finding against the final report and collected
test results before treating it as a validated vulnerability.

  -----------------------------------------------------------------------
  \#                      Finding                 Description
  ----------------------- ----------------------- -----------------------
  1                       SQL Injection ---       The login workflow
                          Authentication Bypass   reportedly accepted an
                                                  SQL injection test
                                                  input that bypassed the
                                                  normal authentication
                                                  flow.

  2                       Exposed Legacy          The `/old/` location
                          Directory               was found during the
                                                  exercise and reportedly
                                                  exposed a directory
                                                  listing.

  3                       Publicly Accessible SQL A database backup file
                          Backup                  was reportedly
                                                  accessible from the
                                                  exposed legacy
                                                  directory.

  4                       Weak / Recoverable PDF  Password-recovery
                          Passwords               attempts against the
                                                  exercise PDF reports
                                                  were successful using
                                                  password-cracking tools
                                                  and alternative
                                                  wordlists.

  5                       Sensitive PDF Metadata  Metadata from an
                                                  unlocked PDF reportedly
                                                  contained internal
                                                  information that helped
                                                  identify the legacy
                                                  backup location.
  -----------------------------------------------------------------------

**Severity:** Final severity levels should be taken from the completed
assessment report. The impact of an exposed database backup depends on
the data it contains and whether that data is sensitive; do not assign a
severity without validating the impact.

## 🛠️ Remediation Priorities

### Immediate

-   Remove database backups and other sensitive files from publicly
    accessible web directories.
-   Disable directory listing on web-server directories.
-   Review server access logs for unauthorised access to exposed files.
-   Assess and rotate credentials or secrets if they were present in an
    exposed backup.

### High Priority

-   Fix SQL injection using parameterised queries or prepared
    statements.
-   Enforce server-side authentication and authorisation checks.
-   Ensure users can access only the records they are permitted to view.
-   Use strong, unique encryption passwords for sensitive documents and
    protect their distribution.

### Hardening

-   Remove internal comments, paths, and unnecessary metadata from
    documents before release.
-   Store backups outside the public web root and restrict access to
    authorised administrators.
-   Apply secure backup retention, access monitoring, and encryption
    practices.
-   Retest the affected areas after remediation.

## 📚 Key Learnings

-   Reconnaissance provides useful context for later stages of a
    security assessment.
-   DNS and HTTP observations help build an understanding of a web
    application's external exposure.
-   Authentication and authorisation are different security controls and
    both require testing.
-   SQL injection can undermine login controls when applications
    construct database queries unsafely.
-   Legacy directories and publicly accessible backups can expose
    sensitive information.
-   PDF password protection should be evaluated using appropriate
    password-strength practices.
-   Document metadata can unintentionally disclose internal information.
-   A professional penetration-testing report must connect each finding
    to evidence, impact, risk, and practical remediation.

## 🔗 References

-   [NetworkWalks](https://networkwalks.com/)
-   [NetworkWalks Hash
    Calculator](https://networkwalks.com/hash-calculator/)
-   [NetworkWalks Password
    Cracker](https://networkwalks.com/password-cracker/)
-   [OWASP Web Security Testing
    Guide](https://owasp.org/www-project-web-security-testing-guide/)
-   [OWASP Top 10](https://owasp.org/www-project-top-ten/)
-   [John the Ripper](https://www.openwall.com/john/)
-   [qpdf Documentation](https://qpdf.readthedocs.io/)
-   [ExifTool Documentation](https://exiftool.org/)

## ⚖️ Ethical Considerations

This project is documented for educational purposes as part of the
NetworkWalks Week 4 training exercise. All testing must remain within
the scope and rules of the authorised exercise.

Do not use the techniques described here to access, test, or exploit
systems without explicit written permission from the system owner.

## ⚠️ Disclaimer

This repository is a learning and assessment record. It does not
represent an independent audit or a production penetration test.
Findings are based on the exercise work and must be supported by the
final report and its evidence. Sensitive patient, staff, credential, and
other confidential information should not be published in this
repository.

------------------------------------------------------------------------

**NetworkWalks Week 4 --- Penetration Testing & Vulnerability
Assessment**
