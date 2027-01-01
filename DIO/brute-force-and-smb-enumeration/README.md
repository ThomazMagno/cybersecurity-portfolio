# Cybersecurity Lab: Authentication Testing and SMB Enumeration

## 1. Overview

This report documents the practical activities completed during a cybersecurity training module focused on authentication testing, brute-force concepts, FTP access, and SMB enumeration.

The objective was to understand authentication testing on FTP and SMB services, how to create username and password lists, and how to verify information exposed by file-sharing services.

All exercises were performed in an isolated virtual environment using Kali Linux as the testing machine and Metasploitable 2 as the intentionally vulnerable target.

## 2. Lab Environment

| Component | Description |
|---|---|
| Testing machine | Kali Linux |
| Target machine | Metasploitable 2 |
| Virtualization | Oracle VirtualBox |
| Target IP address | `192.168.56.101` |
| Tools | Nmap, Medusa, FTP, enum4linux, smbclient |

## 3. Network Connectivity Check

### Objective

Verify network communication between the Kali Linux machine and the Metasploitable 2 target.

### Command Executed

```bash
ping -c 4 192.168.56.101
```

### Command Breakdown

- `ping`: Checks connectivity with another network device.
- `-c 4`: Sends four ICMP packets.
- `192.168.56.101`: Target machine IP address.

## 4. Network Reconnaissance with Nmap

### Objective

Investigate selected ports on the target machine and identify available network services.

### Tool Used

Nmap (Network Mapper).

### First Command Executed

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

### Second Command Executed

```bash
sudo nmap -n -sV -p 21,22,80,445,139 192.168.56.101
```

The `-n` option was added to disable DNS resolution during the scan.

### Command Breakdown

| Parameter | Description |
|---|---|
| `sudo` | Executes the command with administrative privileges. |
| `nmap` | Starts the network reconnaissance tool. |
| `-n` | Disables DNS name resolution. |
| `-sV` | Attempts to identify service versions. |
| `-p` | Specifies the ports to scan. |
| `21,22,80,445,139` | Selected ports for the scan. |
| `192.168.56.101` | Target machine IP address. |

### Selected Ports

- 21: FTP.
- 22: SSH.
- 80: HTTP.
- 445: SMB.
- 139: NetBIOS Session Service.

## 5. Creating FTP User and Password Lists

### Objective

Create text files containing usernames and passwords for the FTP authentication exercise.

### 5.1. Creating the User List

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > user.txt
```

Contents of `user.txt`:

```text
user
msfadmin
admin
root
```

### 5.2. Creating the Password List

```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

Contents of `pass.txt`:

```text
123456
password
qwerty
msfadmin
```

### Command Explanation

| Element | Description |
|---|---|
| `echo` | Displays or writes text. |
| `-e` | Enables interpretation of special sequences such as `\n`. |
| `\n` | Represents a line break. |
| `>` | Redirects command output to a file, overwriting its previous contents. |

## 6. FTP Authentication Testing with Medusa

### Objective

Perform a controlled authentication test against the FTP service running on Metasploitable 2.

### Tool Used

Medusa — an authentication auditing tool.

### Command Executed

```bash
medusa -h 192.168.56.101 -U user.txt -P pass.txt -M ftp -t 6
```

### Command Breakdown

| Parameter | Description |
|---|---|
| `medusa` | Starts the Medusa tool. |
| `-h` | Specifies the target host. |
| `-U` | Specifies the file containing usernames. |
| `-P` | Specifies the file containing passwords. |
| `-M ftp` | Selects the FTP authentication module. |
| `-t 6` | Sets six concurrent tasks. |

### Observed Result

The tool identified a valid credential combination:

- Username: `msfadmin`
- Password: `msfadmin`

The result demonstrated that a simple and predictable password was accepted by the lab's FTP service.

## 7. FTP Access Verification

### Objective

Verify whether the identified credentials allowed successful authentication to the FTP service.

### Command Executed

```bash
ftp 192.168.56.101
```

After establishing the connection, the following credentials were entered:

```text
Username: msfadmin
Password: msfadmin
```

### Observed Result

Authentication was successful.

The exercise ended after access was confirmed.

## 8. SMB Enumeration with enum4linux

### Objective

Investigate information exposed by the SMB service running on the target machine.

### Tool Used

enum4linux.

### Command Executed

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

### Command Breakdown

| Element | Description |
|---|---|
| `enum4linux` | Tool used for SMB information enumeration. |
| `-a` | Requests a broad set of enumeration checks. |
| `192.168.56.101` | Target machine IP address. |
| `\|` | Passes the output of one command to another. |
| `tee` | Displays the output and saves it to a file. |
| `enum4_output.txt` | File used to store the enumeration output. |

### Viewing the Results

The following command was used to view the stored output:

```bash
less enum4_output.txt
```

The `less` utility allows users to view file contents directly in the terminal, one page at a time.

## 9. Creating SMB User and Password Lists

### Objective

Create text files containing usernames and passwords for the SMB authentication exercise.

### 9.1. Creating the User List

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
```

Contents of `smb_users.txt`:

```text
user
msfadmin
service
```

### 9.2. Creating the Password List

```bash
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

Contents of `senhas_spray.txt`:

```text
password
123456
Welcome123
msfadmin
```

### Explanation

The commands used `echo -e` to interpret line breaks and the `>` operator to write the contents to the respective files.

## 10. SMB Authentication Testing with Medusa

### Objective

Test SMB/NTLM authentication in the lab environment.

### Tool Used

Medusa.

### Command Executed

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

### Command Breakdown

| Parameter | Description |
|---|---|
| `medusa` | Authentication auditing tool. |
| `-h` | Target host address. |
| `-U` | File containing usernames. |
| `-P` | File containing test passwords. |
| `-M smbnt` | SMB/NTLM authentication module. |
| `-t 2` | Sets two concurrent tasks. |
| `-T 50` | Sets the host-level task limit. |

### Observed Result

The valid credential combination identified during the exercise was:

- Username: `msfadmin`
- Password: `msfadmin`

The test identified the credentials accepted by the lab's SMB service.

## 11. SMB Authentication Verification with smbclient

### Objective

Verify authentication to the SMB service and request a list of available shares.

### Tool Used

smbclient.

### Command Executed

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

After execution, the account password was requested:

```text
msfadmin
```

### Command Breakdown

| Parameter | Description |
|---|---|
| `smbclient` | Client utility for interacting with SMB services. |
| `-L` | Requests a list of available server shares. |
| `//192.168.56.101` | SMB server address. |
| `-U msfadmin` | Specifies the username used for authentication. |

### Observed Result

Authentication was successful using the `msfadmin` account.

## 12. Security Analysis

The activities demonstrated several security risks related to authentication and exposed network services.

### Key Observations

**Weak passwords:** Predictable passwords can make valid credentials easier to discover.

**Credential reuse:** The same username and password combination was accepted by both FTP and SMB services in the lab.

**Service exposure:** Network services such as FTP and SMB should only be available when necessary and must be protected by appropriate security controls.

**Information enumeration:** Enumeration tools can help identify information exposed by network services and support security assessments.

### Defensive Recommendations

- Use strong and unique passwords for each service.
- Avoid shared accounts and default credentials.
- Restrict access to FTP and SMB services.
- Apply appropriate access controls and least-privilege principles.
- Monitor authentication attempts.
- Review the need to keep legacy or unnecessary services enabled.
- Use secure authentication protocols and configurations.

## 13. DVWA Automated Login Test – Medusa

### Objective

Evaluate the use of Medusa for testing a web login form in the DVWA environment.

### Environment

- Target: `192.168.56.101/dvwa/login.php`
- Application: DVWA
- Tool: Medusa v2.3
- Security level: High

### Test Results

During the test, Medusa displayed several warnings:

```text
WARNING: Invalid method: PAGE.
WARNING: Invalid method: FORM.
Invalid method: FORM.
```

After these warnings, the tool reported several username/password combinations as:

```text
ACCOUNT FOUND [SUCCESS]
```

However, these results were considered inconclusive.

The method warnings indicated that the HTTP parameters were not being interpreted correctly. Therefore, the reported successful combinations could not be considered reliable evidence of valid authentication.

### Technical Analysis

This test demonstrated that configuring an HTTP authentication module requires understanding the web application's login mechanism and the parameters supported by the tool.

It also highlighted the importance of validating automated tool output instead of assuming that every reported success represents valid credentials.

### Conclusion

The automated DVWA test was documented as an unsuccessful and inconclusive attempt.

Manual authentication and HTTP request inspection were used as complementary analysis methods.

No successful automated authentication through Medusa was confirmed.

## 14. Conclusion

This module provided practical experience with network reconnaissance, username and password list creation, FTP and SMB authentication testing, and service enumeration.

The exercises involved tools such as Nmap, Medusa, enum4linux, FTP, and smbclient.

The identification and verification of the `msfadmin` credentials demonstrated the risks associated with weak and reused passwords.

The lab also provided an opportunity to understand the importance of analyzing exposed services, controlling access, and monitoring authentication activity.

## 15. Lab Scope and Authorization

All documented activities were performed as part of an educational cybersecurity training exercise in an isolated Oracle VirtualBox environment.

Metasploitable 2 was used as an intentionally vulnerable target for learning purposes.

These activities must not be reproduced against third-party systems without explicit authorization.

---

**Status:** Brute-force module completed. Practical challenge assigned by the instructor is pending.

**Evidence:** Screenshots of commands and results organized in the lab's `screenshots/` directory.


## 16. Artificial Intelligence Usage Disclosure

This report was prepared with the assistance of ChatGPT (OpenAI) for content organization, proofreading, technical concept explanations, and documentation of the activities performed.

I personally carried out the practical procedures, commands, and tests in the lab environment described in this document.

