![](powershell_black_icon_64x64.png) PowerShell FAQs
====================================================

<sub>(click to expand)</sub>

<details><summary>What is PowerShell?</summary>
 
**PowerShell is a cross-platform task automation solution made up of a command-line shell, a scripting language, and a configuration management framework. PowerShell is free and runs on Linux, Mac OS, and Windows.**
</details>

<details><summary>Why use PowerShell?</summary>
 
* **It's powerful** - fully control your computer.
* **It's easy to learn** - see the tutorial at: https://www.guru99.com/powershell-tutorial.html.
* **It's cross-platform** for Linux, Mac OS and Windows.
* **It's open-source and free** - see the Github repository at: https://github.com/PowerShell/PowerShell.
* **It supports modern features** such as Unicode, metadata header, try-catch-blocks, and a lot more.
* **Use PowerShell scripts** to automate tasks.
* **And it's fully documented** - see the official documentation at: https://docs.microsoft.com/en-us/powershell.
</details>

<details><summary>How to learn PowerShell?</summary>

* Please find **Tutorials** at: https://www.guru99.com/powershell-tutorial.html
* Or visit **Video Tutorials** at: https://www.youtube.com/results?search_query=PowerShell
* There's also a **PowerShell Guide** at: https://powershellguide.com/PowerShell/Guide
* And a **Cheat Sheet** at: [PowerShell/Docs/cheat-sheet.md](cheat-sheet.md)
* The official **PowerShell Documentation** is at: https://docs.microsoft.com/en-us/powershell/
</details>

<details><summary>How to install PowerShell on Linux?</summary>
 
1. **Your Linux supports Snap packages? Then execute:**
```
 $ sudo snap install PowerShell
 $ sudo ln -s /snap/bin/pwsh /usr/bin/pwsh
```
2. **Otherwise, visit:** https://github.com/PowerShell/PowerShell **and scroll down to: *Get PowerShell*.**
3. **Want to set PowerShell as your default shell?**
   * Make sure the file **/etc/shells** (contains valid login shells) has a **/usr/bin/pwsh** line, otherwise add it.
   * Now execute: `chsh -s /usr/bin/pwsh <USERNAME>` (replace &lt;USERNAME&gt; by your user name).
4. **SSH login is too verbose?**
   * Just execute: `echo > ~/.hushlogin`
</details>

<details><summary>How to install PowerShell on MacOS?</summary>

**Please visit:** https://github.com/PowerShell/PowerShell **and scroll down to: 'Get PowerShell'.**
</details>

<details><summary>How to install PowerShell on Windows?</summary>

**It's already preinstalled, but disabled by default** (script execution policy is *restricted*). Open: *Windows Settings > System > Advanced > Terminal* and enable PowerShell. 

**NOTE:** the group policy object (GPO) settings of your organization might disallow changes. In that case contact your system administrator for help.
</details>

<details><summary>Which PowerShell version to use?</summary>

* **2.0 and lower** are out-dated and have been removed from Windows 11 on.
* **5.1** is preinstalled on Windows 10 and 11 and currently the standard.
* **7.7.0** is the latest (in Nov 2026), but needs to be installed manually.
* On Nov 17, 2026 Microsoft announced: [PowerShell 7 is coming to Windows!](https://devblogs.microsoft.com/powershell/powershell-7-coming-to-windows/). That's a big deal: PowerShell 7 and PowerShell 7 scripts will be THE standard on Linux, MacOs, and Windows from 2027 on!
* The **Version History** including all details can be found here: https://github.com/PowerShell/PowerShell/releases
* **NOTE:** It's strongly recommended to specify the required version in scripts, e.g.: `#Requires -Version 5`. This also helps to identify out-dated scripts.  
</details>

<details><summary>How to safely use PowerShell scripts?</summary>

1. **DO NOT execute scripts or executables from untrusted sources! Watch out for fake profiles!**
2. **CHECK the script content prior execution.**
3. **Prefer SSH Remoting instead of PowerShell Remoting**
4. **More recommendations by NSA and cyber security centers in the U.S. (CISA), New Zealand (NZ NCSC), and the U.K. (NCSC-UK) can be found here:** https://media.defense.gov/2022/Jun/22/2003021689/-1/-1/1/CSI_KEEPING_POWERSHELL_SECURITY_MEASURES_TO_USE_AND_EMBRACE_20220622.PDF
 </details>


<details><summary>How to get the 600+ PowerShell scripts?</summary>
 
1. **When using Git, execute in a terminal window:** `git clone https://github.com/fleschutz/PowerShell`
2. **Otherwise, download and unzip it from:** https://github.com/fleschutz/PowerShell/archive/master.zip
</details>

<details><summary>How to execute PowerShell scripts?</summary>

1. **In the Windows desktop:** right-click the script and select: *Execute with PowerShell*
2. **On the command-line (CLI):** launch a terminal application (e.g. *Windows Terminal*), then type: `cd <PATH>`, then: `./<SCRIPT-NAME>.ps1`.
3. **By remote login:** use *SSH* to login to the remote machine, then type: `cd <PATH>`, then: `./<SCRIPT-NAME>.ps1`.
4. **By context menu:** see below.
5. **By voice commands:** see repo [talk2windows](https://github.com/fleschutz/talk2windows) for more information.
6. **By GUI:** see [gui/README.md](../gui/README.md) for more information.
7. **By automation software:** see [Jenkins.io](https://www.jenkins.io) or [AutoHotKey.com](https://www.autohotkey.com/) for more information.
8. **Automatically on login:** see below.
 </details>
 
<details><summary>How to execute PowerShell scripts in Windows context menus?</summary>
   
* To enable "right-click > New > Windows PowerShell Script" execute `Add_ps1_to_New_context_menu.reg` in subfolder [data/](../scripts/data)
* To disable this execute `Remove_ps1_from_New_context_menu.reg` in subfolder [data/](../scripts/data)
</details>

<details><summary>How to execute PowerShell scripts automatically on login in Windows?</summary>

1. **Open the *File Explorer* with your Autostart folder** (usually at: `C:\Users\YOUR_USERNAME\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`).
2. **Copy the script (or a link to it) into this folder.**
</details>
 
<details><summary>How to execute PowerShell scripts in Jenkins?</summary>
 
1. **Install the Jenkins plugin** *"PowerShell plugin"* from https://plugins.jenkins.io/. The plugin uses PowerShell.exe on Windows and pwsh on Linux.
2. **Add the script content to your Jenkins job or reference the script it in your Jenkinsfile.**
</details>


 <details><summary>How to get the ultimate PowerShell experience? (Pro tip)</summary>

1. **Install *PowerShell* (free)** on all your Linux/Mac OS/Windows machines and configure it as your default shell.
2. **Install *SSH client & server* (free)** on all your Linux/Mac OS/Windows machines for remote control via SSH.
3. **Install this *PowerShell* repo** and set the PATH environment variable to the 📂scripts subfolder with 600+ scripts.
4. **Install *Windows Terminal* (free)** on Windows with 80% transparency, font 'Fira Code' and no PowerShell banner message.
5. **Install *Visual Studio Code* (free)** with plugin 'PowerShell' to edit your PowerShell scripts.
6. **Set an own *PowerShell* profile** by executing: ` ./update-powershell-profile.ps1 `
7. **Install *Jenkins* (free)** together with the *PowerShell plugin* and use PowerShell scripts in your Jenkins jobs.
</details>


<details><summary>Why do some scripts show gibberish characters?</summary>
  
**Older terminal applications aren't supporting Unicode characters used in the PowerShell scripts.**

**Please use a modern terminal application such as *Windows Terminal*.**
</details>

<details><summary>How to set a custom PowerShell profile?</summary>
   
**Execute: `./update-powershell-profile.ps1` in the *Scripts* subfolder, this will install **my-profile.ps1** as your PowerShell profile. It's a nice looking basic profile and can easily be adapted to your needs.**
</details>

 <details><summary>How to add the scripts to the search path?</summary>

Want to use the PowerShell scripts everywhere on the command-line? Then you need to add the Scripts/ subfolder to the search path:

* **On Linux using Bash:** edit .profile in your home directory and add the line: PATH="$PATH:/path/to/PowerShell/scripts (replace '/path/to/)."
* **On Windows:** open Settings > System > About > Advanced system settings > Environment Variables, edit the user's variable "Path", and add the full path to the Scripts/ directory.
   </details>

<details><summary>Which editor to use for PowerShell scripts?</summary>

* **Visual Studio Code** - it supports syntax highlighting, on-the-fly problem checking and an integrated PowerShell Console (available for free on Linux, Mac OS and Windows, now recommended by Microsoft).
* **PowerShell ISE** (Integrated Scripting Environment) - the former official PowerShell development environment included with Microsoft Windows.
* **PowerShell Studio** - a powerful PowerShell IDE with module, help, and user interface development tools, high DPI support and regular updates.
* **PowerShell Plus** - an all in one IDE.
* **Atom package** - an add-on with PowerShell language support for Atom.
* **SublimeText package** - an add-on with PowerShell language support for Sublime Text.
* or simply your **favorite text editor** as an alternative.
</details>

<details><summary>How to remove the banner message in PowerShell?</summary>

* **In general:** start powershell.exe with option '-nologo'.
* **For Windows Terminal:** open Settings > Profiles > Windows PowerShell > Command line and add " -nologo".
</details>

<details><summary>Where to find even more scripts?</summary>

* [PowerShellGallery.com](https://www.powershellgallery.com/) - The central repository for sharing and acquiring PowerShell code including PowerShell modules, scripts, and DSC resources.
* [ScriptShare.io](https://www.scriptshare.io/) - ScriptShare is an evergrowing library of scripts and automations.
</details>


<details><summary>How to write good PowerShell scripts?</summary>
 
**Good scripts are both user-friendly and platform-independent. I recommend as a starting point:**

* Naming scheme `<verb>-<object>[-<detail>].ps1` for the filename, e.g. *new-symlink.ps1*. Official approved verbs can be found here: [https://learn.microsoft.com/en-us/powershell/scripting/developer/cmdlet/approved-verbs-for-windows-powershell-commands](https://learn.microsoft.com/en-us/powershell/scripting/developer/cmdlet/approved-verbs-for-windows-powershell-commands)
* **UTF-8 BOM** file encoding to support Unicode characters in your script.
* **Synopsis block** (a comment-based help) at script begin containing: `.SYNOPSIS`, `.DESCRIPTION`, `.PARAMETER`, `.EXAMPLE`, `.LINK`, and `.NOTES`.
* **Requirements** listed at script begin, e.g. `#Requires -RunAsAdministrator`, or `#Requires -Version 5`
* **No secrets** like passwords, keys, PC names, client names, sensitive information of any sort. Use parameters instead!
* **Set-StrictMode -Version Latest** to enable additional error checking.
* Check the **command-line parameters** first, otherwise ask the user for input.
* **lowerCamelCase** to name variables/functions/etc to improve readability.
* **Announce** steps in advance with an output line, e.g. "Step 2 - Copying files..."
* Set execute file permissions for Linux: **chmod a+rx <filename>**
* On success exit with error code 0 (**exit 0**), otherwise print the error with keyword **ERROR:** (to support log parsers) and exit the error code (mostly 1)
 </details>

<details><summary>How to protect my PowerShell scripts?</summary>
 
See [PowerShell Pro Obfuscator](https://www.pelock.com/products/powershell-pro-obfuscator) for details.
</details>

<details><summary>How to contribute or how to report a bug?</summary>

**If you find something bad (like a bug, error, or any issue), please report it here by opening an Issue.**

**Or even better: Fork the repository, add or fix the script and submit a pull request, so others can participate too.**
</details>

<details><summary>How to donate?</summary>

**Please follow this link:** [https://www.paypal.com/paypalme/Fleschutz](https://www.paypal.com/paypalme/Fleschutz) &nbsp; ❤️ **Thank you for your help!**
</details>

<details><summary>What if my question is not answered here?</summary>
 
**Please send your question by e-mail to:** `markus.fleschutz [at] gmail.com`
</details>
