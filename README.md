# Vulnverse: MediLabs NG - Complete Walkthrough

## 📋 Overview

This walkthrough documents my complete penetration test of the MediLabs NG vulnerable machine from the Vulnverse collection. As my first-ever vulnerable machine with no available walkthroughs, this represents a journey from initial reconnaissance to full root compromise.

**Difficulty**: Beginner to Intermediate  
**Author**: [w1t3ack3r ](https://github.com/w1t3ack3r)  
**Github Repository**: [Vulnverse (GitHub)](https://github.com/w1t3ack3r/vulnverse/tree/main/MediLabs-NG)

## 🎯 Objectives

- [x] User flag: `FLAG{Us3r_Fl4g_F0r_M3diL4bs_NG_D3vAcct}`
- [x] Root flag: `FLAG{R00t_Fl4g_SUID_M4st3ry_@_M3diL4bs}`

## 🔍 Attack Summary

| Phase | Technique | Vulnerability |
|-------|-----------|---------------|
| Reconnaissance | Network Scanning | Service Discovery |
| Initial Access | Credential Guessing | Weak Passwords |
| Enumeration | Source Code Analysis | Information Disclosure |
| Exploitation | Local File Inclusion | Input Validation Bypass |
| Privilege Escalation | Database Manipulation | Insecure Direct Object Reference |
| Persistence | Web Shell Upload | Unrestricted File Upload |
| Privilege Escalation | SUID Exploitation | Misconfigured Binaries |

## 🛠️ Tools Used

- `netdiscover` - Network discovery
- `nmap` - Port scanning
- `nikto` - Web vulnerability scanning
- Browser DevTools - Source code analysis
- phpMyAdmin - Database management

## 🚀 Step-by-Step Walkthrough

### Phase 1: Discovery & Enumeration

1. **Network Discovery**
   ```bash
   sudo netdiscover -r
   # Found target: 192.168.56.103
   ```

2. **Service Enumeration**
   ```bash
   nmap -sV 192.168.56.103
   # Port 80: HTTP - Apache web server
   ```

3. **Web Application Analysis**
   - Visited `http://192.168.56.103`
   - Discovered login page with source code comments
   - Found credentials hint: `user1` and admin `richad`

### Phase 2: Initial Access

1. **Authentication Bypass**
   - Successfully logged in with `user1:password`
   - Gained access to user dashboard

2. **Vulnerability Discovery**
   - Explored blog functionality
   - Found LFI vulnerability in `article_preview` parameter
   - Accessed sensitive files through path traversal

### Phase 3: Privilege Escalation to Admin

1. **Database Credential Harvesting**
   - Used LFI to read `/var/www/html/medilabs_ng/includes/db.php`
   - Extracted database credentials

2. **Database Access**
   - Discovered phpMyAdmin at `/phpmyadmin` using `nikto`
   - Logged in with harvested credentials
   - Modified `user1` role from `user` to `admin`

3. **Admin Access Achieved**
   - Logged in as `user1` with admin privileges
   - Accessed admin dashboard and file upload functionality

### Phase 4: Remote Code Execution

1. **Web Shell Deployment**
   - Uploaded PHP web shell via unrestricted file upload
   - Gained command execution capabilities

2. **System Enumeration**
   - Identified current user as `www-data`
   - Discovered SUID binaries including `/usr/bin/viewlog`

### Phase 5: Root Compromise

1. **Privilege Escalation**
   - Analyzed `viewlog` SUID binary
   - Leveraged binary to read protected files
   - Captured root flag from `/root/root.txt`

## 🎯 Vulnerabilities Exploited

1. **Local File Inclusion (LFI)** - `article_preview` parameter
2. **Information Disclosure** - Source code comments
3. **Weak Credentials** - Default passwords
4. **Insecure Direct Object Reference** - Database role manipulation
5. **Unrestricted Filhttps://forums.kali.org/e Upload** - No file validation
6. **SUID Misconfiguration** - Privileged binary abuse

## 🔧 Key Techniques Demonstrated

- **File Inclusion Exploitation** - Reading source code and system files
- **Database Manipulation** - Privilege escalation via direct access
- **Web Shell Operations** - Remote command execution
- **SUID Privilege Escalation** - Leveraging misconfigured binaries
- **Vulnerability Chaining** - Combining multiple flaws for full compromise

## 💡 Lessons Learned

- Always check source code comments for hints
- File inclusion vulnerabilities can reveal critical information
- Database access often enables privilege escalation
- SUID binaries are common privilege escalation vectors
- Persistence and methodology triumph over individual techniques

## 🛡️ Mitigation Recommendations

1. Implement proper input validation for all parameters
2. Use parameterized queries to prevent database manipulation
3. Implement file type verification for uploads
4. Regularly audit SUID binaries and remove unnecessary privileges
5. Avoid storing credentials in plaintext configuration files

---

**Disclaimer**: This walkthrough is for educational purposes only. Always ensure you have proper authorization before testing any system

**More Detailed Walkthrough**: [Medium](https://medium.com/@bharatbagadi923/vulnverse-medilabs-ng-walkthrough-a60f77f6101b)

**Happy Hacking!** 🎯
