# InsecureShop APK Reverse Engineering & Static Analysis

## Overview

This repository documents my reverse engineering and static analysis of **InsecureShop**, a deliberately vulnerable Android application designed for mobile security training.

The goal of this project was to gain hands-on experience in Android application reverse engineering, understand APK internals, identify security weaknesses, and demonstrate how sensitive information can be exposed through static analysis techniques.

## Target Application

**Application:** InsecureShop

**Official Repository:** https://github.com/hax0rgb/InsecureShop

InsecureShop is intentionally developed with vulnerable implementations to help security researchers, students, and penetration testers practice Android application security testing.

## Objectives

* Analyze Android APK structure
* Perform static application security testing (SAST)
* Reverse engineer application logic
* Identify insecure coding practices
* Discover exposed credentials and sensitive information
* Document findings and remediation recommendations

## Tools Used

### JADX

Used for Java source code decompilation and application logic analysis.

### Apktool

Used for APK decoding, resource extraction, and AndroidManifest.xml analysis.

### Android Platform Tools

Used for APK interaction and testing through ADB.

## Reverse Engineering Methodology

### 1. APK Decompilation

The APK was decompiled using JADX to recover readable Java source code and inspect the application's internal functionality.

Files and components analyzed:

* AndroidManifest.xml
* Activities
* Authentication modules
* Utility classes
* Application resources

### 2. Manifest Analysis

The AndroidManifest.xml file was reviewed to identify:

* Application permissions
* Exported activities
* Broadcast receivers
* Services
* Application entry points

### 3. Source Code Review

The decompiled source code was inspected for:

* Hardcoded credentials
* Authentication mechanisms
* Sensitive information disclosure
* Business logic flaws
* Insecure coding patterns

### 4. Security Assessment

Security weaknesses identified during static analysis were documented along with their potential impact and remediation recommendations.

## Findings

### Finding #1 – Hardcoded Credentials

#### Description

During source code review, hardcoded credentials associated with a test account were identified within the application.

#### Impact

An attacker with access to the APK can recover embedded credentials through reverse engineering techniques, potentially leading to unauthorized access and information disclosure.

#### Risk Level

High

#### Evidence

![View Screenshot 1](../screenshots/hardcoded-credentials.png)

#### Remediation

* Avoid storing credentials in client-side applications.
* Implement server-side authentication.
* Store sensitive secrets securely.
* Apply secure credential management practices.

---

## Future Research

Additional vulnerabilities and security findings discovered during further analysis will be added to this repository.

## Skills Demonstrated

* Android Reverse Engineering
* Mobile Application Security Testing
* APK Analysis
* Android Manifest Analysis
* Source Code Review
* Vulnerability Identification
* Security Documentation
* Secure Coding Awareness

## Key Learning Outcomes

Through this project, I gained practical experience in:

* Android application architecture
* APK reverse engineering workflows
* Static analysis methodologies
* Security assessment techniques
* Credential exposure risks
* Mobile application vulnerability discovery

## Screenshots

Relevant screenshots demonstrating the analysis process and findings are included within the repository.

## Disclaimer

This project was conducted exclusively against an intentionally vulnerable training application in a controlled environment for educational and research purposes. No testing was performed against unauthorized targets, production systems, or real-world user accounts.

