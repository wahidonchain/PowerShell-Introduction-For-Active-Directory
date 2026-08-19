<p align="center">
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/headers/active-directory-1.jpg" alt="Active Directory"/>
</p>

<h1>Active Directory Inside VirtualBox 💿 - PowerShell Introduction</h1>
Everything up to this point has been done through a GUI. This lab moves to the command line — covering how PowerShell is structured, how to discover commands you do not already know, and then installing the Active Directory module so the domain can be queried directly rather than clicked through. <br /> (Link Back to Main Project Contents Page is at the Bottom of this Repo)

<h2>Why Bother When the GUI Works</h2>

For a single user, clicking through Active Directory Users and Computers is fine. For fifty, it is not. PowerShell is what makes the difference between administering a domain and doing data entry on one — and the next lab builds directly on this to automate user creation entirely.

The thing worth internalising here is the **Verb-Noun** structure. Every cmdlet follows it: `Get-Command`, `Get-Help`, `Get-ADUser`, `New-ADUser`. Once that clicks, you can often guess a command before looking it up, and `Get-Command` fills in the rest.

<h2>Environments and Technologies Used</h2>

- Lenovo IdeaPad 5 Pro 16" AMD Ryzen 7, 16GB RAM
- Oracle VirtualBox
- Windows PowerShell
- RSAT: Active Directory Domain Services module
- Windows 11 workstation joined to the domain

<h2>Operating Systems Used</h2>

- Local Windows 11 Home
- Windows Server 2022 Evaluation (Virtual Machine)
- Windows 11 (Virtual Machine, domain-joined workstation)

<h2>List of Prerequisites</h2>

- A domain-joined Windows 11 workstation from Part 4
- Domain users to query
- Administrator rights on the workstation to install optional features

<h2>Installation, Setup, Resource Setup, Executing Functions</h2>

1. Opening PowerShell on the Windows 11 VM. The `PS` at the start of the prompt is the giveaway that this is PowerShell rather than Command Prompt or a Bash shell.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__1.-Opened-powershell-in-Windows-11-VM---can-see-from-the-PS-that-we-are-using-Powershell-not-Bash-.jpg" alt="PowerShell open on the Windows 11 workstation"/>
</p>
<br />

2. Many familiar Command Prompt commands still work. PowerShell keeps them as aliases so you are not forced to relearn the basics before you can do anything.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__2.-we-can-run-similar-commands-in-Powershell-that-we-can-in-CMD.jpg" alt="Command Prompt commands working inside PowerShell"/>
</p>
<br />

3. `dir` listing directory contents.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__3.-dir-also-works-in-powershell-listing-out-all-the-directories-.jpg" alt="Using dir in PowerShell"/>
</p>
<br />

4. `cd` navigating between directories.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__4.-cd-also-works-in-Powershell-to-navigate-through-directories.jpg" alt="Using cd in PowerShell"/>
</p>
<br />

5. Cmdlets follow a Verb-Noun layout. `Get-Command` lists what is available, and passing a module as an argument narrows it down — here to Microsoft.PowerShell.Management. This is how you find commands you did not know existed.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__5.-Using-Cmdlets-and-Modules-to-do-things---Verb-Noun-layout---Get-Command---then-specify-argument-%28module-Microsoft.Powershell.-Management%29.jpg" alt="Using Get-Command to list available cmdlets in a module"/>
</p>
<br />

6. Entering a cmdlet without its parameters — PowerShell prompts for what it needs rather than failing. Useful when you know the command but not its syntax.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__6.-Entering-Cmdlet-just-like-this---Powershell-prompts-us-to-specify-the-parameter.jpg" alt="PowerShell prompting for a required parameter"/>
</p>
<br />

7. `Get-Help` on a cmdlet returns its full documentation — parameters, syntax and examples. Between this and `Get-Command`, PowerShell largely documents itself.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__7.-Get-Help-command-to-show-more-info-for-the-Cmdlet.jpg" alt="Using Get-Help to read cmdlet documentation"/>
</p>
<br />

8. Creating a file on the desktop called test.txt, specifying the item type, and writing a phrase into it in a single command.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__8.-here-we-have-created-a-file-on-the-desktop-called-test.txt%2C-specfied-the-file-type-and-written-the-quoted-phrase-inside-the-file-.jpg" alt="Creating a file with content using PowerShell"/>
</p>
<br />

9. Listing the desktop contents to verify the file exists.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__9.-listred-out-the-contents-of-the-desktop-and-can-verify-the-file-is-there.jpg" alt="Verifying the file was created"/>
</p>
<br />

10. `Get-Item` returns the properties of any item — mode, timestamps, length, name. Worth noting that PowerShell returns objects rather than plain text, which is why those properties can be filtered and piped into other commands.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__10.-the-Get-Item-Cmdlet-will-enable-you-to-get-the-info-for-any-item-from-within-Powershell-%28explain-the-variables-given-by-this-Cmdlet%29.jpg" alt="Using Get-Item to inspect file properties"/>
</p>
<br />

11. `Get-Content` displays what is inside an item.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__11.-the-Get-Content-Cmdlet-will-display-the-contents-of-an-item.jpg" alt="Using Get-Content to read a file"/>
</p>
<br />

12. Installing a custom module — Windows Settings, Optional Features, Add an optional feature, then searching for RSAT. Remote Server Administration Tools is what lets a workstation manage the domain without logging into the server itself.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__12.-installing-a-custom-module---navigate-to-windows-system-settings---optional-features---add-an-optional-feature-at-the-top---search-RSAT---add-the-selected-one.jpg" alt="Installing RSAT from Windows optional features"/>
</p>
<br />

13. Confirming the Active Directory module installed successfully.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__13.-running-this-Cmdlet-shows-confirmation-that-AD-Module-was-installed-successfully-.jpg" alt="Confirming the AD module is installed"/>
</p>
<br />

14. Listing every cmdlet the module provides. This is the same `Get-Command` approach as earlier, now pointed at Active Directory — and it is how you find out what is possible without hunting through documentation.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__14.-this-command-shows-all-the-Cmdlets-available-for-this-AD-Module.jpg" alt="Listing all cmdlets available in the AD module"/>
</p>
<br />

15. `Get-ADUser` returning information about a specific user — the command line equivalent of opening their properties in ADUC.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__15.-Get-ADUser-command-shows-info-about-a-specific-user.jpg" alt="Querying a user with Get-ADUser"/>
</p>
<br />

16. Filtering that output to return only specific properties — in this case password information. This is where PowerShell pulls ahead of the GUI: you can ask a precise question across every account at once rather than opening them one by one.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__16.-here-we-can-use-a-filter-for-the-previous-command-to-decide-to-exactly-what-we-want-to-see-for-that-user---in-this-case-password-information.jpg" alt="Filtering Get-ADUser output to specific properties"/>
</p>
<br />

<h2>What Went Wrong</h2>

A few environment problems came up during this lab — a script that hung partway through, a network connection error on the VM, and some resource pressure visible in Task Manager while both machines were running.

<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__0.-so-the-script-is-currently-stuck-at-this-stage.jpg" alt="Script hanging partway through execution"/>
</p>
<br />
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__0.-VM-network-connection-error.jpg" alt="Network connection error on the virtual machine"/>
</p>
<br />
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__7.-POWERSHELL-INTRO__0.-Tmanager-numbers.jpg" alt="Task Manager showing resource usage"/>
</p>
<br />

<h2>Outcome</h2>

A working understanding of how PowerShell is structured, how to discover commands without documentation, and a workstation with the RSAT Active Directory module installed and querying the domain. The next lab uses this to automate account creation with a script.

<p>
LINK BACK TO THE MAIN PROJECT CONTENTS PAGE - https://github.com/wahidonchain/AD-Inside-Virtualbox
</p>
