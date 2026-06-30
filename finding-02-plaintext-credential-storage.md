# Finding #02 – Plaintext Credential Storage in SharedPreferences

## Summary

During static analysis of the InsecureShop APK, it was observed that user credentials are stored directly in Android `SharedPreferences` without any encryption or secure storage mechanism.

Both the username and password are written and retrieved using the standard `putString()` and `getString()` methods.

## Severity

**Medium**

## CWE

* **CWE-312:** Cleartext Storage of Sensitive Information

## Tools Used

* JADX

## Discovery Process

### Step 1 – Source Code Analysis

The application source code was decompiled using JADX.

### Step 2 – SharedPreferences Review

The `Prefs` class was examined to understand how user information was stored locally.

The following methods were identified:

```java
sharedPreferences.edit().putString("username", value).apply();

sharedPreferences.edit().putString("password", value).apply();
```

The stored values are later retrieved using:

```java
sharedPreferences.getString("username", "");

sharedPreferences.getString("password", "");
```

No encryption or secure storage mechanism was observed before persisting the credentials.

## Evidence

### SharedPreferences Initialization

![SharedPreferences Initialization](../screenshots/sharedpreferences-init.png)

### Username and Password Storage

![Plaintext Credential Storage](../screenshots/sharedpreferences-storage.png)

## Impact

If an attacker gains access to the application's private storage (for example, on a rooted device, through a backup, or via another vulnerability), stored credentials may be recovered.

Potential consequences include:

* Credential disclosure
* Unauthorized account access
* User privacy compromise

## Root Cause

Sensitive information is stored directly in `SharedPreferences` without encryption or Android Keystore protection.

## Remediation

* Avoid storing passwords locally whenever possible.
* Use authentication tokens instead of passwords.
* Encrypt sensitive data before storage.
* Use the Android Keystore System for key management.
* Remove credentials after logout.

## Lessons Learned

Through this finding, I learned:

* How Android applications use `SharedPreferences`.
* How to trace data storage during static analysis.
* Why plaintext credential storage is considered insecure.
* How local data storage can introduce security risks.

## Status

Verified through static analysis.
