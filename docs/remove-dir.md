The 'remove-dir.ps1' Script
========================

This PowerShell script removes the given directory. It removes all files and all subfolders in the directory!
NOTE: Use with care! This cannot be undone!

Parameters
----------
```powershell
PS> ./remove-dir.ps1 [[-path] <String>] [<CommonParameters>]

-path <String>
    Specifies the path to the directory tree to remove
    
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
PS> ./remove-dir.ps1 C:\Temp
⏳ Removing directory C:\Temp and all subfolders... (please wait)
✅ Directory C:\Temp\ removed in 9s.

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
        Removes a directory
.DESCRIPTION
        This PowerShell script removes the given directory. It removes all files and all subfolders in the directory!
	NOTE: Use with care! This cannot be undone!
.PARAMETER path
        Specifies the path to the directory tree to remove
.EXAMPLE
        PS> ./remove-dir.ps1 C:\Temp
	⏳ Removing directory C:\Temp and all subfolders... (please wait)
	✅ Directory C:\Temp\ removed in 9s.
.LINK
        https://github.com/fleschutz/PowerShell
.NOTES
        Author: Markus Fleschutz | License: CC0
#>

param([string]$path = "")

try {
	if ($path -eq "" ) { $path = Read-Host "Enter the path to the directory to remove" }

	$stopWatch = [system.diagnostics.stopwatch]::startNew()
	if (!(Test-Path "$path" -pathType container)) { throw "Cannot access directory at: '$path'" }

	"⏳ Removing directory $path and all subfolders... (please wait)"
	$lastExitCode = 0
	Remove-Item -force -recurse -confirm:$false $path
	if ($lastExitCode -ne 0) { throw "'Remove-Item $path' failed with exit code $lastExitCode" }
	if (Test-Path "$path" -pathType container) { throw "Removal of '$path' failed, it's still available" }

	[int]$elapsed = $stopWatch.Elapsed.TotalSeconds
	"✅ Directory $path removed in $($elapsed)s."
	exit 0 # success
} catch {
	"⚠️ ERROR: $($Error[0]) (in script line $($_.InvocationInfo.ScriptLineNumber))"
        exit 1
}
```

*(page auto-generated from PowerShell script by convert-ps2md.ps1 as of 12/18/2026 10:45:21)*
