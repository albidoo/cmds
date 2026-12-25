Get-Service -Name "ArmouryCrateControlInterface","ASUSLinkNear","ASUSLinkRemote","DiagTrack","MapsBroker","ASUSSoftwareManager","ASUSSwitch","AsusAppService","ASUSSystemAnalysis","ASUSSystemDiagnosis","ASUSOptimization" -ErrorAction SilentlyContinue |
    Format-Table Name, Status, StartType -AutoSize
