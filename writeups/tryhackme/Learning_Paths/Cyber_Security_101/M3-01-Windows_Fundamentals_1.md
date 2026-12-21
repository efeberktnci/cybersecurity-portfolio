![Track](https://img.shields.io/static/v1?label=TRACK&message=APPSEC&color=0B7285&style=for-the-badge)
![Focus](https://img.shields.io/static/v1?label=FOCUS&message=TRYHACKME&color=1D4ED8&style=for-the-badge)
![Path](https://img.shields.io/static/v1?label=PATH&message=CYBER%20SECURITY%20101&color=7C3AED&style=for-the-badge)
![Module](https://img.shields.io/static/v1?label=MODULE&message=M3-01&color=E67700&style=for-the-badge)
![Last Update](https://img.shields.io/static/v1?label=LAST%20UPDATE&message=2026-05-21&color=334155&style=for-the-badge)

# Windows Fundamentals 1

Room link: https://tryhackme.com/room/windowsfundamentals1xbx

## Executive Summary
- This room moves Windows from a "user interface" to an environment you can read from a security perspective.
- The screenshots work step by step through edition differences, system components, the file hierarchy, the user/permission model, and built-in security mechanisms.
- In practice, the aim is not only to find answers but to understand which Windows component reduces which security risk.

## Evidence + Screenshot-based Analysis

### 1) Windows editions and version history
![01](assets/M3-01-01.png)
This screenshot uses the historical timeline to explain why Windows versions change: compatibility, security, enterprise needs, and support lifetime. The Home/Pro distinction is especially important for security because features such as disk encryption can differ between editions. The main idea is that the operating system version is not a cosmetic difference; it is a difference in security capability.

### 2) The Windows interface and basic navigation
![02](assets/M3-01-02.png)
This screen covers the Windows desktop, Start menu, taskbar, and quick access. Navigation matters for security work because tools such as Event Viewer, Services, System Information, and Windows Security are all reached through this layer. The simple UI knowledge here is the way into later defence and investigation steps.

### 3) File system basics and the Windows folder structure
![03](assets/M3-01-03.png)
This section clarifies drives, the folder hierarchy, and the meaning of the system folders. Keeping program files, user data, and core operating system components in separate locations is an important distinction for security. Without it, persistence artefacts, malware drop locations, and misconfigurations are harder to spot.

### 4) System32 / Program Files / Users
![04](assets/M3-01-04.png)
The main question here is "which file lives where?". Knowing that System32 is tied to core operating system functions, that Program Files holds the application layer, and that Users contains user-specific data gives a basic mental map for incident response. The path of a suspicious file is often the first strong clue about its intent.

### 5) The NTFS permission model and file access control
![05](assets/M3-01-05.png)
This screenshot shows the NTFS permission approach in practice: not every user can access everything, and access is managed through ACLs and permission rules. Much of enterprise security relies on this principle; wrong permissions open the door to data leaks, privilege abuse, and lateral movement. It is a valuable foundation for both system administration and application security.

### 6) User accounts and profile structure
![06](assets/M3-01-06.png)
This shows the relationship between local user accounts, profile folders, and the session context. Separate data areas for different accounts on the same machine provide isolation, but poor sharing settings or a weak password policy can break that boundary. The main message is that the user model is not only a login screen; it is a data boundary and a privilege boundary.

### 7) Administrator vs standard user
![07](assets/M3-01-07.png)
This screen covers one of the most important Windows security principles: do not use an administrator account for daily work. Using a standard account reduces the attack surface, because malicious code that runs still has limited rights. A very common mistake is staying logged in with high privileges all the time, and this step turns that into a behavioural security rule.

### 8) UAC (User Account Control) behaviour
![08](assets/M3-01-08.png)
The UAC prompt is where security meets the user. UAC prevents silent privilege elevation and asks for confirmation on critical changes, so it is both a technical and a human-factor control. The takeaway is that the pop-up is not an annoyance but an active brake against privilege escalation.

### 9) Settings, Control Panel, and administrative tools
![09](assets/M3-01-09.png)
This screen helps explain the two layers of Windows management: the modern Settings app and the classic management tools. Security settings are often spread across both, so you need to know where to go for the firewall, updates, Defender, and account policy. Clear navigation is what makes this work faster.

### 10) Verifying inventory with System Information
![10](assets/M3-01-10.png)
System information screens are the basis of legitimate host fingerprinting for internal audits: OS version, build, hardware, boot mode, BIOS/UEFI, and so on. This data is used for patch strategy and compliance. For blue teams, the first official answer to "what state is this host in?" comes from screens like these.

### 11) Processes and reading Task Manager
![11](assets/M3-01-11.png)
Task Manager is not only a performance tool; it is also a panel for behaviour analysis. CPU, RAM, or I/O anomalies, unexpected process names, and mismatched parent-child relationships often give the first warning here. The screenshot shows in practice why awareness of live processes is a basic security skill on Windows.

### 12) The services layer and background components
![12](assets/M3-01-12.png)
Services are the always-running backbone of Windows: security products, log agents, update components, and network services mostly run here. If this layer is misconfigured, defenders lose visibility and attackers gain a persistence opportunity. The key message is to check service names, startup types, and running state regularly.

### 13) Startup items and persistence risk
![13](assets/M3-01-13.png)
Components that start automatically at login affect security as well as user experience. Suspicious startup entries are one of the classic persistence methods used by malware. This screen is a reminder that a security incident is sometimes behind the complaint "my computer is slow".

### 14) Windows Update and patch hygiene
![14](assets/M3-01-14.png)
This screenshot shows the direct security value of disciplined patching: known vulnerabilities are often exploited on systems that have not been updated. Update management is not only about new features; it reduces risk. In enterprise practice, delayed patching measurably increases the attack surface.

### 15) Defender/Windows Security components
![15](assets/M3-01-15.png)
The Windows Security panel brings together protection layers such as threat protection, firewall and network protection, and account/device security. This combined approach matters because layered defence is needed instead of trust in a single control. The screenshot summarises well that host-level defence is a set of controls, not one product.

### 16) Firewall profiles (Domain/Private/Public)
![16](assets/M3-01-16.png)
Different firewall behaviour for different network locations is the context-based side of Windows security. Something allowed on a corporate domain should stay blocked on a public network. This screenshot shows how the wrong profile can create unnecessary exposure and why managing profiles carefully is important.

### 17) Remote access surface and RDP awareness
![17](assets/M3-01-17.png)
Remote access settings improve productivity but also increase the attack surface. When services such as RDP are open, weak passwords, wrong ACLs, or direct access from the internet quickly raise the risk. The screenshot shows why the balance between accessibility and security has to be set correctly.

### 18) Event logs: learning to read event records
![18](assets/M3-01-18.png)
The Windows Event Log is the official source for "what happened?". Failed logins, service errors, policy changes, and security warnings become chronological evidence here. The message is clear: to produce evidence rather than opinion, you have to learn to read logs.

### 19) Basic administration with PowerShell and CMD
![19](assets/M3-01-19.png)
The command line makes many checks that are not visible in the GUI fast and repeatable. In security, being able to script something is often the key to standardising it. The terminal-focused approach here should be read as a step that improves both the speed of audits and the quality of verification.

### 20) File attributes, hidden files, and metadata awareness
![20](assets/M3-01-20.png)
File attributes on Windows (hidden, system, read-only, and so on) matter for both use and security. Attackers sometimes abuse these flags to reduce visibility, and defenders check them during an investigation. The screenshot builds awareness of metadata that looks minor but is important.

### 21) Security questions and concept check
![21](assets/M3-01-21.png)
This screen looks like a quiz, but its real value is that it shows which concepts are considered core: edition differences, privilege separation, UAC, the file/permission model, and security tools. The room's learning outcomes are closed in a measurable way, which helps the move from theory to practice.

### 22) Lab verification and closing the practical steps
![22](assets/M3-01-22.png)
This screenshot confirms that the practical steps were completed. The "correct answer" mark is not important by itself; what matters is the chain of observation that leads to it: opening the right screen, finding the right security setting, and placing the right concept in the right context. It is a small rehearsal for following a runbook in real work.

### 23) Room completion and final consolidation
![23](assets/M3-01-23.png)
The final screen looks like an ending but is really a starting point: there is now a basic map for examining a Windows host from a security perspective. Editions, users and permissions, UAC, updates, Defender, the firewall, and logs start to be considered together. Later rooms use this foundation directly for attack surface analysis and defensive decisions.

## Key Takeaways
- Windows security is not a single setting; it is a set of connected control layers.
- The most important habits: least privilege, regular patching, the right firewall profile, and checking logs first.
- Combining GUI knowledge with terminal, service, and log observation clearly improves operational quality.
- This room teaches you to see Windows as a platform to defend, not only a system to use.
