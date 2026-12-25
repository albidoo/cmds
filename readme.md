# Safe Step 1B (keeps Word / Office / OneNote untouched)
winget uninstall --name "Microsoft OneDrive" --exact --accept-source-agreements
winget uninstall --name "AI Noise Cancelation Audio Software" --exact --accept-source-agreements

# Optional: Remove MyASUS (skip if you haven't checked BIOS/warranty yet)
Get-AppxPackage -AllUsers -Name "B9ECED6F.ASUSPCAssistant" | Remove-AppxPackage -AllUsers -ErrorAction SilentlyContinue
Get-AppxPackage -Name "B9ECED6F.ASUSPCAssistant" | Remove-AppxPackage -ErrorAction SilentlyContinue
Get-AppxProvisionedPackage -Online | Where-Object { $_.DisplayName -eq "B9ECED6F.ASUSPCAssistant" } | Remove-AppxProvisionedPackage -Online -ErrorAction SilentlyContinue | Out-Null
