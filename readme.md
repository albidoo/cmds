Stop-Service -Name "ArmouryCrateControlInterface" -Force -ErrorAction SilentlyContinue
Set-Service -Name "ArmouryCrateControlInterface" -StartupType Disabled
sc.exe config ArmouryCrateControlInterface start= disabled | Out-Null
Get-Service -Name "ArmouryCrateControlInterface" | Format-Table Name, Status, StartType -AutoSize
