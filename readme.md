$removeNow = @(
    "WebAdvisor by McAfee",
    "ASUS Smart Display Control",
    "ASUS Device Check",
    "Copilot",
    "NVIDIA GeForce Experience 3.26.0.160",
    "NVIDIA FrameView SDK 1.3.8107.31782123"
)

foreach ($app in $removeNow) {
    Write-Host "Uninstalling $app..." -ForegroundColor Cyan
    winget uninstall --name "$app" --exact --accept-source-agreements
}
