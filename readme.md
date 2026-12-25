Stop-Service -Name "ArmouryCrateControlInterface" -Force -ErrorAction SilentlyContinue
Set-Service -Name "ArmouryCrateControlInterface" -StartupType Disabled
Get-Service -Name "ArmouryCrateControlInterface" | Format-Table Name, Status, StartType -AutoSize
