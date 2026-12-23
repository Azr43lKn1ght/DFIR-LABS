![DFIR LABS](dfir-labs-logo.png)

## About

**DFIR LABS** is a compilation of challenges that aims to provide practice in simple to advanced concepts in the following topics: Digital Forensics, Incident Response, Malware Analysis and Threat Hunting.

This is aimed at Professionals, Security Researchers, Students, CTF Players as well as DFIR & Malware Analysis Enthusiasts in the field of Cyber Security who want to practice or have an interest in the aforementioned topics.

Though the final goal of the challenges is CTF-styled flags, most of the challenges are in the traditional and effective learning method of answering an incident response scenario.

The first release of DFIR LABS is focused primarily on Windows-based challenges. Future and upcoming editions will broaden the scope to include Linux, MacOS, and Android, offering a comprehensive range of DFIR challenges across diverse platforms.

Our vision is to create a comprehensive resource that grows with the community, incorporating modern threats and techniques, and fostering collaboration across diverse cybersecurity domains. Whether you're a beginner or an expert, DFIR LABS offers a unique opportunity to sharpen your skills and stay ahead in this ever-evolving field.

## Important Notice

Individuals are strongly advised against executing any executables or binaries provided in the challenge files, as they may contain potentially malicious software. Authors of DFIR LABS holds no responsibility for any consequences resulting from the use of these files, including but not limited to system compromise, data loss, or operational disruptions. To mitigate risks, all activities should be conducted within a secure, isolated environment such as a virtual machine or sandboxed setup. Ensure your testing infrastructure is robust and appropriately configured to handle potential threats.

> **Warning** <br>
> The challenges in DFIR LABS are designed to simulate real-world scenarios and may contain potentially harmful softwares like ransomware, trojan, stealers, c2, etc., Always exercise caution and use a secure, isolated environment when working with these challenges.

> **Antivirus false positives** <br>
> Because DFIR LABS ships real malicious artifacts on purpose (phishing emails, encrypted payloads, C2 traffic captures, webshells), antivirus products — most notably Windows Defender — may flag the downloaded repository archive (e.g. `Trojan:Win32/Ravartar!rfn` on `DFIR-LABS-main.zip`) or individual challenge handouts as dangerous. This is expected: the files are intentionally malicious DFIR training material, not an infection of the repository. Verify the checksums published with each challenge, work only inside an isolated VM as described in [Environment Setup](#environment-setup), and allow or exclude the archive in your antivirus if you trust the download source.

## Challenges

| **Chall-Name**            | **Difficulty** | **Author(s)**                                       |
| ---                       | ---            | ---                                                 |
| [Gotham Hustle](Gotham%20Hustle/)              | Easy           | Azr43lKn1ght                                          |
| [Trinity Of Secrets](Trinity%20Of%20Secrets/)        | Easy           | rudraagh, kr4z31n, __ m1m1 __                    |
| [2-layer security](2-layer%20security/)          | Easy           | bquanman                                              |
| [Winserpart](Winserpart/)                 | Easy           | Azr43lKn1ght,jl_24, gh0stkn1ght, sp3p3x               |
| [Kn1ghtfl4r3](Kn1ghtfl4r3/)              | Medium         | kr4z31n, __ m1m1 __, rudraagh                         |
| [Verboten](verboten/)                  | Medium         | sp3p3x, jl_24, gh0stkn1ght, hrippi.x_                 |
| [Covid Crime Scenario](Covid%20Crime%20Scenario/)       | Medium         | ws1004                                                |
| [pf-ing](pf-ing/)                    | Medium         | k.eii                                                 |
| [The Malware Crusade](The%20Malware%20Crusade/)      | Medium         | Azr43lKn1ght, sp3p3x, jl_24 , gh0stkn1ght, 5h4rrk     |
| [Compromised](Compromised/)             | Medium           | Abdelrhman                                     |
| [DFIR 2025 Ⅰ - Lost In Router](DFIR%202025%20%E2%85%A0%20-%20Lost%20In%20Router/) | Medium           | Suyun|
| [Shiunji-ouka](Shiunji-ouka/)          | Medium           | k.eii|
| [Famous AMOS](Famous%20AMOS/)             | Medium           | warlocksmurf                                     |
| [The Saint Bat](The%20Saint%20Bat/)           | Medium           | Azr43lKn1ght              |
| [Stealth](Stealth/)                   | Hard           | bquanman                                              |
| [Interesting](Interesting/)             | Hard           | k.eii                                              |
| [Thugs on a boat](Thugs%20on%20a%20boat/)        | Hard           | bquanman              |
| [Batman Investigation I](Batman%20Investigation%20I/)   | Hard           | Azr43lKn1ght                                          |
| [Not My Mod Files Bestie](Not%20My%20Mod%20Files%20Bestie/) | Hard           | mooofinnn    |
| [Master of DFIR - Phishing](Master%20of%20DFIR%20-%20Phishing/) | Hard           | crazyman, F0rest, yuro                           |
| [Master of DFIR - Coffee](Master%20of%20DFIR%20-%20Coffee/)   | Hard           | crazyman, F0rest                                    |
| [ReAL File System](ReAL%20File%20System/)           | Hard           | 5h4rrk                                                |
| [Hidden Gem Mixtape](Hidden%20Gem%20Mixtape/)         | Hard           | bquanman                                              |
| [Kn1ghtF4LL](Kn1ghtF4LL/)              | Hard           | Azr43lKn1ght, sp3p3x, jl_24, gh0stkn1ght              |
| [Breadcrumbs](Breadcrumbs/)               | Insane           | Abdelrhman                                       |
| [ DFIR 2025 Ⅱ - fake news](DFIR%202025%20%E2%85%A1%20-%20fake%20news/) | Insane           | crazyman, bquanman, F0rest, yuro |
| [ DFIR 2025 III - who is spyder](DFIR%202025%20Ⅲ%20-%20who%20is%20spyder/) | Insane           | crazyman, F0rest |
| [Batman Investigation II](Batman%20Investigation%20II/)   | Insane         | Azr43lKn1ght                                          |
| [Batman Investigation III](Batman%20Investigation%20III/)  | Insane         | Azr43lKn1ght                                          |
| [Kn1ghtw4r3](Kn1ghtw4r3/)              | Insane         | Azr43lKn1ght, gh0stkn1ght, jl_24, sp3p3x, hrippi.x_   |
| [S4nct1m0ny](S4nct1m0ny/)              | Insane           | gh0stkn1ght              |
| [Kn1ghtm4r3](Kn1ghtm4r3/)                | Insane         | Azr43lKn1ght                                          |
| [Batman Investigation IV](Batman%20Investigation%20IV/)    | Insane         | Azr43lKn1ght, jl_24, sp3p3x, gh0stkn1ght              |
| [Kage No Nazo](Kage%20no%20Nazo/)  | Insane         | jl_24 |
| [Batman Investigation V](Batman%20Investigation%20V/)  | Insane         | Azr43lKn1ght, Kr4z31n |
| [Batman Investigation VI](Batman%20Investigation%20VI/)  | Insane         | Azr43lKn1ght |
> **Note** <br>
> The difficulty level of each challenge is subjective and may vary based on individual experience and skill level.
> The challenges are designed to be completed in a specific order, with each challenge building upon the previous one. However, participants are free to attempt the challenges in any order they prefer.

## Environment Setup

To ensure a secure and efficient analysis environment, follow these steps:

- Isolated Virtual Machine: Use a dedicated virtual machine (VM) for DFIR LABS challenges. Recommended platforms include VMware, VirtualBox, or Hyper-V. Ensure the VM is configured with sufficient resources (CPU, memory, and disk space) for smooth operation.

- Operating System: Install a clean version of Windows or any favourable OS. Apply all security patches and updates.

- Network Configuration: Disable internet access on the VM to prevent unintended data exfiltration or malware communication. Use a host-only or internal network configuration.

- Forensic Tools: Install industry-standard forensic tools, such as Autopsy, Volatility, or FTK Imager, depending on the nature of the challenge. Ensure all tools are updated to their latest stable versions.

- Snapshot Management: Take an initial snapshot of the VM after setup and before beginning any analysis. This allows for easy rollback in case of system compromise or misconfiguration.

- Secure Storage: Store challenge files and findings in an isolated container.

## Feedback/ Suggestions

Any and all feedbacks, suggestions or improvements are welcome! We would appreciate any feedbacks from the community. 

Send your feedback on X: [Azr43lKn1ght](https://twitter.com/Azr43lKn1ght)

## How to Contribute

If you are interested in contributing to DFIR LABS, please refer to the [CONTRIBUTING.md](CONTRIBUTING.md) file for more information.

## Usage

DFIR Labs is absolutely free for anyone to use. If you wish/want to use DFIR Labs in your workshops, Sessions or anywhere else, Please always use the original links to the labs and also mention the author's name and the labs as well. For any other queries, please contact me via [email](nithinchenthur@gmail.com) or twitter/X : [Azr43lKn1ght](https://twitter.com/Azr43lKn1ght)

## Circle of Gratitude

We extend our deepest gratitude to everyone who has played a part in the success of DFIR LABS. This project thrives on the passion, expertise, and unwavering dedication of our core contributors and supporters. A special acknowledgment goes to the incredible teams that have supported and enriched this initiative:

- [bi0s](https://bi0s.in)
- [Traboda CyberLabs](https://traboda.com)
- [r3kapig](https://r3kapig.com)
- [idek](https://idek.team)
- [l3ak](https://www.l3ak.team)
- [m53](https://m53.team)
- [ws1004](https://blog.forensicresearch.kr)

We are profoundly grateful for the continued encouragement, insightful feedback, and inspiration from the global DFIR and cybersecurity community. Your support fuels the growth and evolution of DFIR LABS, and we are honored to have you alongside us on this journey!


## Tools and Resources

Here are some of the most used open-source tools that will help you in solving the challenges:
#### Network Analysis
- [Wireshark](https://www.wireshark.org/)
- [NetworkMiner](https://www.netresec.com/?page=NetworkMiner)

#### Memory Forensics
- [Volatility](https://github.com/volatilityfoundation/volatility/)
- [MemProcFS](https://github.com/ufrisk/MemProcFS)

#### Disk, File System and Windows Forensics
- [autopsy](https://www.sleuthkit.org/autopsy/)
- [EZ Tools](https://ericzimmerman.github.io/#!index.md)
- [FTK Imager](https://accessdata.com/products-services/forensic-toolkit-ftk)
- [The Sleuth Kit](https://www.sleuthkit.org)
- [Active@ Disk Editor](https://www.disk-editor.org/)

#### Debugging and Reverse Engineering
- [WinDbg](https://docs.microsoft.com/en-us/windows-hardware/drivers/debugger/)
- [IDA](https://www.hex-rays.com/products/ida/)
- [Ghidra](https://ghidra-sre.org/)
- [x64dbg](https://x64dbg.com/)

### Process Analysis
- [Process Hacker](https://processhacker.sourceforge.io/)
- [Sysinternals Suite](https://docs.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite)

### Binary and PE Analysis
- [010editor](https://www.sweetscape.com/010editor/)
- [PEStudio](https://www.winitor.com/)
- [CFF Explorer](https://ntcore.com/?page_id=388)
- [PE Bear](https://hshrzd.wordpress.com/pe-bear/)


Here are some of the most used resources that will help you in solving the challenges:

#### Blogs:
- [Azr43lKn1ght's Blog](https://azr43lkn1ght.github.io)
- [ws1004's Blog](https://blog.forensicresearch.kr)
- [crazymaan's Blog](https://crazymanarmy.github.io)
- [warlocksmurf's Blog](https://warlocksmurf.github.io)
- [Abdelrhman Shaban's Blog](https://abdelrahme.github.io)
- [cyber5w](https://blog.cyber5w.com)
- [Ashemery](https://www.ashemery.com/index.html)
- [Stuxn3t's Blog](https://stuxnet999.github.io)
- [G4rud4's Blog](https://g4rud4.gitlab.io)
- [This Week in 4n6](https://thisweekin4n6.com/)
- [frsecure](https://frsecure.com/blog/)
- [Sans Blog](https://www.sans.org/blog/) 
- [DFIR training](https://www.dfir.training/blog)

#### CTF Writeups
- [bquanman's CTF writeups](https://github.com/bquanman/CTF-Writeup/)
- [bi0s Blog](https://blog.bi0s.in/)

#### YouTube Channels
- [Ali Haadi](https://www.youtube.com/@binaryz0ne)
- [13cubed](https://www.youtube.com/@13Cubed)
- [MyDFIR](https://www.youtube.com/@MyDFIR)
- [All Things IDA](https://www.youtube.com/@allthingsida/videos)

#### Guides and References
- [MemLabs](https://github.com/stuxnet999/MemLabs)
- [Volatility Labs](https://volatilityfoundation.org/volatility-blog/)
- [Volatility Command Reference](https://github.com/volatilityfoundation/volatility/wiki/Command-Reference)
- [MAS Series](https://exploitreversing.com/)
- [aboutdfir](https://aboutdfir.com/)

#### Books
- [The art of memory forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics%3A+Detecting+Malware+and+Threats+in+Windows%2C+Linux%2C+and+Mac+Memory-p-9781118825099)
- [Practical Malware Analysis](https://nostarch.com/malware)
- [Malware Analyst's Cookbook](https://www.wiley.com/en-us/Malware+Analyst%27s+Cookbook+and+DVD%3A+Tools+and+Techniques+for+Fighting+Malicious+Code-p-9780470613030)

## Discord

Join our Discord server to connect with the DFIR community, share insights, and collaborate on cybersecurity challenges. The server is open to all cybersecurity enthusiasts, students, professionals, and researchers. We welcome diverse perspectives and encourage active participation in discussions, workshops, and CTF events.

[DFIR LABS Community Discord](https://discord.gg/EqaVYVwahy)

Also join the Digital Forensics Discord server for more discussions and resources on DFIR topics.

[Digital Forensics Discord](https://www.dfir.training/dfir-groups/discord/576-digital-forensics-discord/file)


## Chief Author and Maintainer

**Azr43lKn1ght -** [Twitter](https://twitter.com/Azr43lKn1ght) | [Linkedin](https://www.linkedin.com/in/azr43lkn1ght) | [Github](https://github.com/Azr43lKn1ght)