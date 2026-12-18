The 'check-repo.ps1' Script
========================

This PowerShell script verifies the integrity of a local Git repository and performs maintenance tasks.

Parameters
----------
```powershell
PS> ./check-repo.ps1 [[-path] <String>] [<CommonParameters>]

-path <String>
    Specifies the file path to the local Git repository (default: current working directory)
    
    Required?                    false
    Position?                    1
    Default value                "$PWD"
    Accept pipeline input?       false
    Aliases                      
    Accept wildcard characters?  false

[<CommonParameters>]
    This script supports the common parameters: Verbose, Debug, ErrorAction, ErrorVariable, WarningAction, 
    WarningVariable, OutBuffer, PipelineVariable, and OutVariable.
```

Example
-------
```powershell
PS> ./check-repo.ps1 C:\MyRepo
⏳10% Searching for Git executable...  git version 2.41.0.windows.3
⏳20% Checking local repository...     C:\MyRepo
⏳30% Querying remote URL...           git@github.com:fleschutz/PowerShell.git
⏳40% Querying current branch...       main
⏳50% Fetching remote updates...       OK
⏳60% Querying latest tag...           v0.8 (at commit 02171a401d83b01a0cda0af426840b605e617f08)
⏳70% Verifying data integrity...
...

```

Notes
-----
Author: Markus Fleschutz | License: CC0

Related Links
-------------
https://github.com/fleschutz/PowerShell

Script Content
--------------
```powershell
<#
.SYNOPSIS
	Checks a Git repo
.DESCRIPTION
	This PowerShell script verifies the integrity of a local Git repository and performs maintenance tasks.
.PARAMETER path
	Specifies the file path to the local Git repository (default: current working directory)
.EXAMPLE
	PS> ./check-repo.ps1 C:\MyRepo
	⏳10% Searching for Git executable...  git version 2.41.0.windows.3
	⏳20% Checking local repository...     C:\MyRepo
	⏳30% Querying remote URL...           git@github.com:fleschutz/PowerShell.git
	⏳40% Querying current branch...       main
	⏳50% Fetching remote updates...       OK
	⏳60% Querying latest tag...           v0.8 (at commit 02171a401d83b01a0cda0af426840b605e617f08)
	⏳70% Verifying data integrity...
	...
.LINK
	https://github.com/fleschutz/PowerShell
.NOTES
	Author: Markus Fleschutz | License: CC0
#>

param([string]$path = "$PWD")

try {
	$stopWatch = [system.diagnostics.stopwatch]::startNew()

	Write-Host "⏳10% Searching for Git executable...  " -noNewline
	& git --version
	if ($lastExitCode -ne 0) { throw "Can't execute 'git' - make sure Git is installed and available" }

	Write-Host "⏳20% Checking local repository...     " -noNewline
	$FullPath = Resolve-Path "$path"
	if (!(Test-Path "$FullPath" -pathType Container)) { throw "Can't access folder: $FullPath" }
	"$FullPath"

	Write-Host "⏳30% Querying remote URL...           " -noNewline
	& git -C "$FullPath" remote get-url origin
	if ($lastExitCode -ne 0) { throw "'git remote get-url origin' failed with exit code $lastExitCode" }

	Write-Host "⏳40% Querying current branch...       " -noNewline
	& git -C "$FullPath" branch --show-current
	if ($lastExitCode -ne 0) { throw "'git branch --show-current' failed with exit code $lastExitCode" }

	Write-Host "⏳50% Fetching remote updates...       " -noNewline
	& git -C "$FullPath" fetch --all --recurse-submodules --tags --force --quiet
	if ($lastExitCode -ne 0) { throw "'git fetch' failed with exit code $lastExitCode" }
	Write-Host "OK"

	Write-Host "⏳60% Querying latest tag...           " -noNewline
        $latestTagCommitID = (git -C "$FullPath" rev-list --tags --max-count=1)
        $latestTagName = (git -C "$FullPath" describe --tags $latestTagCommitID)
        Write-Host "$latestTagName (at commit $latestTagCommitID)"

	Write-Host "⏳70% Verifying data integrity..."
	& git -C "$FullPath" fsck 
	if ($lastExitCode -ne 0) { throw "'git fsck' failed with exit code $lastExitCode" }

	Write-Host "⏳80% Running maintenance tasks..."
	& git -C "$FullPath" maintenance run
	if ($lastExitCode -ne 0) { throw "'git maintenance run' failed with exit code $lastExitCode" }

	Write-Host "⏳90% Checking submodule status..."
	& git -C "$FullPath" submodule status
	if ($lastExitCode -ne 0) { throw "'git submodule status' failed with exit code $lastExitCode" }

	Write-Host "⏳95% Checking repo status...         " -noNewline
	& git -C "$FullPath" status 
	if ($lastExitCode -ne 0) { throw "'git status --short' failed with exit code $lastExitCode" }

	$repoDirName = (Get-Item "$FullPath").Name
	[int]$elapsed = $stopWatch.Elapsed.TotalSeconds
	"✅ Repo '$repoDirName' has been checked in $($elapsed)s."
	exit 0 # success
} catch {
	"⚠️ ERROR: $($Error[0]) (at line $($_.InvocationInfo.ScriptLineNumber))"
	exit 1
}
```

*(page auto-generated from PowerShell script by convert-ps2md.ps1 as of 12/18/2026 10:45:13)*
