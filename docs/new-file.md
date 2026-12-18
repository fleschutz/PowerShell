The 'new-file.ps1' Script
========================

This PowerShell script creates a new file from a template located in the data/templates subfolder.

Parameters
----------
```powershell
PS> ./new-file.ps1 [[-path] <String>] [<CommonParameters>]

-path <String>
    Specifies the path and the new filename.
    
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
PS> ./new-file.ps1 my.txt
✅ Created a new 'my.txt' file in 0s (from data/templates/new.txt)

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
	Creates a new file 
.DESCRIPTION
	This PowerShell script creates a new file from a template located in the data/templates subfolder.
.PARAMETER path
	Specifies the path and the new filename.
.EXAMPLE
	PS> ./new-file.ps1 my.txt
	✅ Created a new 'my.txt' file in 0s (from data/templates/new.txt)
.LINK
	https://github.com/fleschutz/PowerShell
.NOTES
	Author: Markus Fleschutz | License: CC0
#>

param([string]$path = "")

try {
	if ($path -eq "") { $path = Read-Host "Enter the path and the new filename" }

	if (Test-Path "$path" -pathType leaf) { throw "File '$path' is already existing" }

	$stopWatch = [system.diagnostics.stopwatch]::startNew()

	$suffix = (Split-Path -Path $path -Leaf).Split(".")[1]

	$templateFile = "$PSScriptRoot/data/templates/new.$($suffix)" 
	if (-not(Test-Path "$templateFile" -pathType leaf)) { throw "No template file 'new.$($suffix)' yet - Please add one" }

	Copy-Item $templateFile "$path"

	[int]$elapsed = $stopWatch.Elapsed.TotalSeconds
	"✅ Created a new '$path' file in $($elapsed)s (from data/templates/new.$suffix)"
	exit 0 # success
} catch {
	"⚠️ ERROR: $($Error[0]) (at script line $($_.InvocationInfo.ScriptLineNumber))"
	exit 1
}
```

*(page auto-generated from PowerShell script by convert-ps2md.ps1 as of 12/18/2026 10:45:19)*
