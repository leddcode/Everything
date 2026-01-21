# 💻 System Security & Pentesting

This section covers tools for system exploitation, privilege escalation, password cracking, and lateral movement.

## ⚔️ Exploitation Frameworks
*   [**Metasploit Framework**](https://github.com/rapid7/metasploit-framework) - The world's most used penetration testing framework.
*   [**Cobalt Strike**](https://www.cobaltstrike.com/) - Software for adversary simulation and red team operations. (Commercial)

## 💣 Exploit Development
*   [**Pwntools**](https://github.com/Gallopsled/pwntools) - A CTF framework and exploit development library.
*   [**ROPgadget**](https://github.com/JonathanSalwan/ROPgadget) - Let's you search your gadgets on your binaries to facilitate ROP exploitation.
*   [**mona.py**](https://github.com/corelan/monapy) - Corelan's tool for automated exploit development and ROP preparation in WinDbg/Immunity.
*   [**Ropper**](https://github.com/sashs/Ropper) - Display information about files in different file formats and find gadgets to build ROP chains.
*   [**GEF (GDB Enhanced Features)**](https://github.com/hugsy/gef) - (Also in RE) Multi-architecture GDB extension for exploiters and reverse-engineers.

## 🔑 Credential Dumping & Cracking
*   [**Mimikatz**](https://github.com/gentilkiwi/mimikatz) - A little tool to play with Windows security (extracts plaintexts passwords, hash, PIN code and kerberos tickets from memory).
*   [**Hashcat**](https://hashcat.net/hashcat/) - The world's fastest and most advanced password recovery utility.
*   [**John the Ripper**](https://www.openwall.com/john/) - A fast password cracker.
*   [**LaZagne**](https://github.com/AlessandroZ/LaZagne) - Credentials recovery project used to retrieve lots of passwords stored on a local computer.

## 🪜 Privilege Escalation & Enumeration
*   [**PEASS-ng**](https://github.com/carlospolop/PEASS-ng) - Privilege Escalation Awesome Scripts SUITE (WinPEAS / LinPEAS).
*   [**Mimipenguin**](https://github.com/huntergregal/mimipenguin) - A tool to dump the login password from the current linux desktop user.
*   [**Linux Exploit Suggester**](https://github.com/mzet-/linux-exploit-suggester) - Assessing a system for security issues and suggesting exploits.
*   [**Seatbelt**](https://github.com/GhostPack/Seatbelt) - A C# project for performing a wide variety of local system health checks and enumerating interesting data.

## 🙈 Evasion & Obfuscation
*   [**Chameleon**](https://github.com/klezVirus/chameleon) - A tool to obfuscate C# programs.
*   [**Donut**](https://github.com/TheWover/donut) - Generates x86, x64, or dual-mode shellcode payloads from .NET assemblies, PE files, and many other file types.
*   [**Invoke-Obfuscation**](https://github.com/danielbohannon/Invoke-Obfuscation) - PowerShell Obfuscator.

## 🛡️ EDR & AV Bypass
*   [**SharpBlock**](https://github.com/CCob/SharpBlock) - A tool that allows you to bypass EDR by hooking and blocking EDR specific DLLs.
*   [**EDR-Parallel-ASLR**](https://github.com/Gage-S-Tellez/EDR-Parallel-ASLR) - Bypassing EDRs with Parallel ASLR.
*   [**SysWhispers2**](https://github.com/jthuraisamy/SysWhispers2) - Tool for generating direct system calls for AV/EDR bypass.
*   [**Sliver**](https://github.com/BishopFox/sliver) - Advanced C2 with built-in evasion.
*   [**MalDev Academy**](https://maldevacademy.com/) - (Educational) Premium course on malware development and evasion.

## 🪟 Windows Internals & Kernel
*   [**WinObj**](https://learn.microsoft.com/en-us/sysinternals/downloads/winobj) - View the Windows Object Manager namespace.
*   [**Process Hacker / System Informer**](https://systeminformer.sourceforge.io/) - Advanced multi-purpose system utility.
*   [**WinDbg**](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/debugger-download-tools) - The multi-purpose debugger for Windows (User/Kernel mode).
*   [**Kernel Exploit Library**](https://github.com/lucasg/linux-kernel-exploits) - (Linux focus) Collection of public exploits.

## 🏰 Active Directory & Trust
*   [**Certipy**](https://github.com/ly4k/Certipy) - Offensive tool for enumerating and exploiting Active Directory Certificate Services (AD CS).
*   [**Adalanche**](https://github.com/lkarlslund/Adalanche) - Active Directory ACL visualizer and explorer.
*   [**PyWhisker**](https://github.com/mubix/pywhisker) - A Python tool for manipulating ‘msDS-KeyCredentialLink’ on AD objects.

## 🐝 eBPF & Observability
*   [**Tracee**](https://github.com/aquasecurity/tracee) - Runtime security and forensics tool for Linux using eBPF.
*   [**Tetragon**](https://github.com/cilium/tetragon) - eBPF-based security observability and runtime enforcement.
*   [**BadBPF**](https://github.com/pathtofile/bad-bpf) - A collection of malicious eBPF programs for research and education.


## ➡️ Lateral Movement & Active Directory
*   [**Impacket**](https://github.com/fortra/impacket) - A collection of Python classes for working with network protocols. Essential for AD attacks (psexec, wmiexec, packet crafting).
*   [**BloodHound**](https://github.com/BloodHoundAD/BloodHound) - Uses graph theory to reveal the hidden and often unintended relationships within an Active Directory environment.
*   [**CrackMapExec**](https://github.com/Porchetta-Industries/CrackMapExec) - A swiss army knife for pentesting networks.
*   [**Kerbrute**](https://github.com/ropnop/kerbrute) - A tool to quickly bruteforce and enumerate valid Active Directory accounts through Kerberos Pre-Authentication.

## 🎓 Learning Hub
### 🏰 Practice Labs
*   [**Hack The Box - Active Directory Track**](https://www.hackthebox.com/) - Essential for AD mastery.
*   [**TryHackMe - Windows Internals**](https://tryhackme.com/module/windows-internals) - Learning the foundation of Windows.
*   [**MalDev Academy**](https://maldevacademy.com/) - Premium course on malware development and evasion.

### 📖 Essential Reading
*   [**Windows Internals (Part 1 & 2)**](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) - The bible of Windows operating system.
*   [**The Art of Memory Forensics**](https://www.amazon.com/Art-Memory-Forensics-Detecting-Malware/dp/1118825098) - Detect malware and threats in Windows memory.
*   [**Practical Malware Analysis**](https://nostarch.com/malware) - The hands-on guide to dissecting malicious software.
