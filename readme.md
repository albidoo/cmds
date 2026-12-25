$targets = "ArmouryCrateControlInterface","LightingService","ASUSLinkNear","ASUSLinkRemote","ASUSSwitch","ASUSSoftwareManager","AsusCertService","DiagTrack","MapsBroker","Spooler"
Get-Service -Name $targets -ErrorAction SilentlyContinue | Format-Table Name, Status, StartType -AutoSize
