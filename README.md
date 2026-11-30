# NetworkWalks -- Week 4 Penetration Testing

A practical web application penetration-testing exercise documenting
reconnaissance, authentication testing, password-protected PDF analysis,
exposed backup discovery, and database backup review for the **Mediroza
General Hospital** training target.

> **Training and authorization notice:** This repository documents work
> completed as part of the NetworkWalks Week 4 exercise. Testing must
> remain within the target and activities explicitly authorized by the
> exercise. Do not reuse these techniques against systems without
> written permission.

## Project Overview

The repository is organised by the project milestones:

  -----------------------------------------------------------------------
  Milestone               Focus                   Evidence location
  ----------------------- ----------------------- -----------------------
  **M1 -- Initial         Reconnaissance,         `Evidence/M1/`
  Access**                login-page inspection,  
                          SQL injection testing,  
                          login bypass            
                          observation, and        
                          retrieval of the        
                          exercise PDF reports.   

  **M2 -- Data            Password recovery       `Evidence/M2/`
  Extraction**            attempts against the    
                          retrieved PDF reports,  
                          including use of        
                          different wordlists and 
                          PDF decryption.         

  **M3 -- Deep            Review of exposed       `Evidence/M3/`
  Reconnaissance**        backup-related          
                          resources and           
                          supporting evidence     
                          gathered during the     
                          exercise.               

  **M4 -- Reporting**     Consolidated            `Report/`
                          penetration-testing     
                          report, findings, risk  
                          ratings, evidence       
                          references, and         
                          remediation             
                          recommendations.        
  -----------------------------------------------------------------------

**Training target:** `https://medirozahospital.com`

## Repository Structure

``` text
.
├── Evidence/
│   ├── M1/
│   │   ├── 01-whois.png
│   │   ├── 02-DNS and nslookup.png
│   │   ├── 03-HTTP_Headers.png
│   │   ├── 04-Patient login page available.png
│   │   ├── 05-try to login.png
│   │   ├── 06- Test SQL injection.png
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
│   └── M3/
│       ├── 01-backup-exposure-review-*.png
│       ├── 02-backup-exposure-review-*.png
│       └── 03-backup-exposure-review-*.png
│
├── Report/
│   └── NetworkWalks_Week4_Penetration_Test_Report_Filled.docx
│
└── README.md
```

> **Note:** The M3 screenshot filenames are shortened in the supplied
> folder screenshot, so the three entries above use a wildcard. Replace
> these with the exact filenames in your repository if you want the tree
> to be fully literal. The report filename shown is a suggested name;
> use the actual filename you place in `Report/`.

## Activities and Tools

### M1 -- Initial Access

Activities documented in the M1 evidence folder:

-   Domain and registration reconnaissance using **WHOIS**.
-   DNS and name-resolution checks using **dig** and **nslookup**.
-   HTTP response/header inspection using **curl**.
-   Web application and login-page inspection.
-   SQL injection testing against the exercise login form.
-   Observation and evidence capture of the reported login bypass.
-   Identification and retrieval of the exercise PDF reports.

Tools used or reported for this milestone:

-   `whois`
-   `dig`
-   `nslookup`
-   `curl`
-   `wafw00f` (WAF identification)

### M2 -- Data Extraction and PDF Password Recovery

Activities documented in the M2 evidence folder:

-   Password recovery attempts against the exercise PDF reports.
-   Use of the NetworkWalks Password Cracker.
-   Use of the NetworkWalks Hash Calculator:
    <https://networkwalks.com/hash-calculator/>
-   Additional wordlists when the initial wordlist did not recover a
    password.
-   Use of **John the Ripper** and its graphical interface, **Johnny**.
-   Decryption of an authorised PDF working copy using **qpdf**.

Password recovery results should be recorded per PDF in the final
report. Do not publish recovered passwords in this README or commit
password lists containing credentials.

### M3 -- Deep Reconnaissance and Backup Review

Activities reported for this milestone:

-   Review of the PDF metadata after decryption, using **ExifTool**.
-   Follow-up of the `/old/` path identified during the exercise.
-   Review of the exposed directory and the SQL backup artefact.
-   Inspection of the SQL backup for the exercise objectives.

Keep database evidence minimal and redact personal, patient, credential,
or otherwise sensitive values from screenshots and documentation.

### M4 -- Penetration Testing Report

The final report is stored in `Report/`. It should contain:

1.  Executive Summary
2.  Scope and Methodology
3.  Findings and Proof of Exploitation
4.  Risk Rating
5.  Recommendations and Remediation

Attach or reference evidence for each finding. Clearly distinguish
confirmed findings from observations that have not yet been validated.

## Key Security Topics Observed

The exercise covers security topics including:

-   **SQL Injection (SQLi):** unsafe handling of user input in an
    authentication workflow; the reported login bypass should be
    supported by request/response evidence.
-   **Sensitive Directory Exposure / Directory Listing:** an exposed
    `/old/` path and backup file, as reported during the exercise.
-   **Weak or Recoverable PDF Passwords:** password recovery against the
    exercise PDF files using wordlists and password-cracking tools.
-   **Sensitive Metadata Disclosure:** internal information present in
    document metadata.
-   **Exposed Database Backup:** a database backup accessible through a
    web-exposed location.

Severity must be assigned in the report based on demonstrated impact and
evidence, not merely on the presence of a tool output or endpoint.

## Evidence and Reporting Guidelines

-   Keep screenshots in the milestone folder where they belong.
-   Use descriptive filenames and preserve the original evidence.
-   Include the relevant evidence filename or evidence ID in each report
    finding.
-   Record tool versions, commands, dates, HTTP status codes, and
    relevant output where available.
-   Redact passwords, tokens, personal data, patient information, and
    sensitive database values.
-   Do not commit recovered passwords, private keys, real credentials,
    or unredacted sensitive records.
-   Do not claim a vulnerability is confirmed unless the evidence
    demonstrates it.
-   Keep the report in `Report/` and update this README if the report
    filename changes.

## Disclaimer

This repository is intended for educational documentation of the
NetworkWalks Week 4 exercise. The target and activities must be treated
as authorised training scope only. No claim is made that the findings
apply to any production environment beyond the evidence collected during
the exercise.
