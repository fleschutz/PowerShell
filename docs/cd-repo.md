The 'cd-repo.ps1' Script
========================

This PowerShell script changes the current working directory to the given Git repository.

Parameters
----------
```powershell
PS> ./cd-repo.ps1 [[-folderName] <String>] [<CommonParameters>]

-folderName <String>
    Specifies the folder name of the Git repository
    
    Required?                    false
    Position?                    1
    Default value                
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
PS> ./cd-repo.ps1 rust
📂C:\Repos\rust entered, branch at: ## main ... origin/main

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
	Set working directory to a repo
.DESCRIPTION
	This PowerShell script changes the current working directory to the given Git repository.
.PARAMETER folderName
	Specifies the folder name of the Git repository
.EXAMPLE
	PS> ./cd-repo.ps1 rust
	📂C:\Repos\rust entered, branch at: ## main ... origin/main
.LINK
	https://github.com/fleschutz/PowerShell
.NOTES
	Author: Markus Fleschutz | License: CC0
#>

#requires -version 5.1

param([string]$folderName = "")

function GetPathToRepos {
	if (Test-Path "~/Repositories"       -pathType container) { return "~/Repositories"
	} elseif (Test-Path "~/repositories" -pathType container) { return "~/repositories"
	} elseif (Test-Path "~/Repos"        -pathType container) { return "~/Repos"
	} elseif (Test-Path "~/repos"        -pathType container) { return "~/repos"
	} elseif (Test-Path "~/Git"          -pathType container) { return "~/Git"
	} elseif (Test-Path "~/git"          -pathType container) { return "~/git"
	} elseif (Test-Path "/Repositories"  -pathType container) { return "/Repositories"
	} elseif (Test-Path "/repositories"  -pathType container) { return "/repositories"
	} elseif (Test-Path "/Repos"         -pathType container) { return "/Repos"
	} elseif (Test-Path "/repos"         -pathType container) { return "/repos"
	} elseif (Test-Path "/Git"           -pathType container) { return "/Git"
	} elseif (Test-Path "/git"           -pathType container) { return "/git"
	} elseif (Test-Path "~/source/repos" -pathType container) { return "~/source/repos" # Visual Studio default
	} elseif (Test-Path "D:/Repos"	     -pathType container) { return "D:/Repos"       # on second HDD
	} else {
		throw "No Git repositories folder in your home directory or in the root folder yet"
	}
}

try {
	if ("$folderName" -eq "") { $folderName = Read-Host "Please enter the Git repository's folder name" }

	$path = (GetPathToRepos)
	$dirs = (Get-ChildItem -Path "$path" -attributes Directory)
	foreach ($dir in $dirs) {
		if ("$($dir.Name)" -eq "$folderName") {
			$path = Resolve-Path -Path "$path/$($dir.Name)"
			Set-Location "$path"
			Write-Host "📂$path entered, branch at: " -noNewline
			& git status --branch --short 
			exit 0 # success
		}
	}
	"🤷 Sorry, there's no folder '$folderName' under $path."
	exit 1
} catch {
	"⚠️ ERROR: $($Error[0]) (at line $($_.InvocationInfo.ScriptLineNumber))"
	exit 1
}
```

*(page auto-generated from PowerShell script by convert-ps2md.ps1 as of 12/18/2026 10:45:12)*
