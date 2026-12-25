$paths = @(
    "HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*",
    "HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*",
    "HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*"
)

$report = @(
    "=== 1. INSTALLED DESKTOP PROGRAMS ==="
    (Get-ItemProperty $paths -ErrorAction SilentlyContinue |
        Where-Object { $_.DisplayName } |
        Select-Object DisplayName, Publisher |
        Sort-Object DisplayName -Unique |
        Format-Table -AutoSize | Out-String -Width 200)

    "=== 2. NON-MICROSOFT STORE APPS ==="
    (Get-AppxPackage |
        Where-Object { -not $_.IsFramework -and $_.Name -notlike "Microsoft*" } |
        Select-Object Name |
        Sort-Object Name |
        Format-Table -AutoSize | Out-String -Width 200)

    "=== 3. ASUS / OEM SERVICES ==="
    (Get-Service |
        Where-Object { $_.Name -match "asus|rog|armoury|glidex|aura|mcafee|norton|gamefirst|lighting|myasus" -or $_.DisplayName -match "asus|rog|armoury|glidex|aura|mcafee|norton|gamefirst|lighting|myasus" } |
        Select-Object Name, DisplayName, Status, StartType |
        Sort-Object Name |
        Format-Table -AutoSize | Out-String -Width 200)

    "=== 4. NON-MICROSOFT SCHEDULED TASKS ==="
    (Get-ScheduledTask |
        Where-Object { $_.TaskPath -notlike "\Microsoft\*" } |
        Select-Object TaskPath, TaskName, State |
        Sort-Object TaskPath, TaskName |
        Format-Table -AutoSize | Out-String -Width 200)
) -join "`r`n"

$file = "$env:USERPROFILE\Downloads\asus_audit.txt"
$report | Out-File $file -Encoding utf8
$report | Set-Clipboard
notepad $file
