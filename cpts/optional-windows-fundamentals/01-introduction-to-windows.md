# Section 01: Introduction to Windows

Optional Module: Windows Fundamentals

---

## Questions & Answers

### 1. What is the Build Number of the target workstation?

Context:
- Use this RDP command in order to show full task bar of the Windows machine
```bash
┌─[eu-academy-2]─[10.10.14.216]─[htb-ac-2162140@htb-yj7gs2tppt-htb-cloud-com]─[~]
└──╼ [★]$ KRB5_CONFIG=/dev/null xfreerdp /v:10.129.49.244 /u:htb-student /p:'Academy_WinFun!' /dynamic-resolution /cert:ignore +clipboard
```
- Open Powershell terminal:
```powershell
PS C:\Users\htb-student> Get-WmiObject -Class win32_OperatingSystem | select Version,BuildNumber

Version    BuildNumber
-------    -----------
10.0.19041 19041


PS C:\Users\htb-student>
```

**Answer:** `19041`

---

### 2. In which year was the first version of Windows CE, developed for use in embedded systems, released?

**Answer:** `1996`

---

### 3. In which year was the Windows operating system first released?

**Answer:** `1985`

---

### 4. Which Windows NT version is installed on the workstation? (i.e. Windows X - case sensitive)


**Answer:** `Windows 10`

---

[Back to Module Index](./README.md)
