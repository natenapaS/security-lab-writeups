# Lab Writeup — Password Auditing with Hydra

**Author:** Natenapa Srimek · 2026-11-26

A self-contained penetration-testing lab: using THC-Hydra on Kali Linux to test
the authentication strength of a deliberately vulnerable target, and the defenses
that prevent such attacks.

> ⚠️ All work was performed on a self-owned, network-isolated lab. See the Ethical & Legal Note.

## 1. Objective

Test the strength of login authentication on a deliberately vulnerable host using
THC-Hydra (online brute-force) on Kali. The exercise covers the full online-attack
workflow: confirm connectivity, run Hydra, recover a credential, and log in to
confirm access.

## 2. Lab Setup

Two VirtualBox VMs on a Windows host, communicating over an isolated host-only
network, so the deliberately vulnerable target is never exposed to the internet.

| Role | VM | Operating system | Network adapters | IP address |
| --- | --- | --- | --- | --- |
| Attacker | Kali Linux 2026.2 | Debian-based | NAT + Host-only | 192.168.56.102 (DHCP) |
| Target | Metasploitable 2 | Ubuntu 8.04 (32-bit) | Host-only only | 192.168.56.101 |

Kali keeps a NAT adapter for internet access and a second host-only adapter to
reach the target. Metasploitable has a host-only adapter only, keeping it sealed
inside the lab network.

```
     Internet
        |
      [ NAT ]
        |
  +-----------+      host-only 192.168.56.0/24      +------------------+
  |   Kali    | <---------------------------------> |  Metasploitable  |
  | (attacker)|                                     |    (target)      |
  +-----------+                                     +------------------+
   .56.102                                             .56.101
```

## 3. Methodology

Steps were performed from the Kali VM against the target at `192.168.56.101`.

1. **Confirm connectivity** over the host-only network:
   ```
   ping 192.168.56.101
   ```
2. **Attempt SSH brute-force** first (the most common remote-login service):
   ```
   hydra -l msfadmin -P /usr/share/wordlists/rockyou.txt 192.168.56.101 ssh
   ```
3. **Pivot to FTP** after the SSH attempt failed to negotiate (see Findings):
   ```
   hydra -l msfadmin -P /usr/share/wordlists/rockyou.txt 192.168.56.101 ftp
   ```
4. **Verify the recovered credential** by logging in over FTP:
   ```
   ftp 192.168.56.101
   ```

## 4. Findings

**SSH failed to connect — not a password issue.** The SSH attempt never reached
the guessing stage. The modern Kali client and the target's legacy SSH daemon
could not agree on a MAC algorithm:

```
[ERROR] could not connect to ssh://192.168.56.101:22 - kex error : no match for method mac algo
```

**FTP brute-force succeeded.** Running Hydra against FTP recovered a valid credential:

![Hydra recovering the FTP credential](images/figure1-hydra.png)

*Figure 1: Hydra recovering the FTP credential (msfadmin:password).*

**Credential confirmed by login.** The recovered credential logged in over FTP and
listed the target's files:

![Confirming access via FTP login](images/figure2-ftp-login.png)

*Figure 2: Confirming access by logging in over FTP and listing files.*

## 5. Analysis

**Why SSH failed.** Metasploitable 2 ships a 2010-era OpenSSH that offers only
legacy MAC algorithms (hmac-md5, hmac-sha1). Current Kali has dropped those for
security reasons, so the two sides could not agree on a cipher and the handshake
aborted before any password was tried. This illustrates that hardening
cryptographic standards can itself block legacy, insecure connections.

**Why one credential opened multiple services.** `msfadmin` is a system account
defined in the target's `/etc/passwd`, not a password specific to FTP. Services
such as FTP, Telnet, and SSH all authenticate against that same system account
through PAM, so a single recovered password unlocks every service the account is
allowed to use. FTP exposed only file access, while Telnet would grant an
interactive shell — different levels of access behind the same authentication check.

**When this does _not_ hold.** The "one credential, many doors" effect depends on
shared authentication. It breaks when a service keeps its own separate credential
store (for example MySQL or a web app's user table), when the account is different,
when a service forbids that account from logging in, or when the host is a different
machine with its own accounts (unless a central directory such as LDAP or Active
Directory links them).

## 6. Remediation & Defenses

The attack succeeded only because the target used a weak, guessable password over
an unencrypted service. The following controls would have prevented or detected it:

- **Strong, unique passwords** — long and complex, not present in common wordlists; never reused across accounts or services.
- **Multi-factor authentication (MFA)** — a second factor means a leaked password alone is not enough to log in.
- **Rate limiting and account lockout** — tools such as fail2ban lock the account or block the source IP after repeated failures.
- **Log monitoring and IDS** — bursts of failed logins are a clear signal; alerting on them enables a fast response.
- **Least privilege** — limit what each account can reach, so one compromised credential does not expose every service.
- **Replace plaintext protocols** — FTP and Telnet send credentials in the clear; use SFTP or FTPS and SSH instead.

## 7. Ethical & Legal Note

Every action in this exercise was performed against a self-owned Metasploitable 2
virtual machine on an isolated host-only network, with no connection to the internet
or to any third-party system. Tools like Hydra may only be used on systems you own
or have explicit written authorization to test. In Thailand, accessing someone
else's computer system without authorization is an offense under the Computer Crime
Act, carrying penalties of imprisonment and fines. This writeup is intended solely
to demonstrate defensive understanding in a controlled lab.
