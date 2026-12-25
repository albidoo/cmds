# Archive manager & instant NTFS file search
winget install -e --id 7zip.7zip --source winget
winget install -e --id voidtools.Everything --source winget

# Screenshots/GIF recording & Windows power utilities (FancyZones, Color Picker, Text Extractor)
winget install -e --id Microsoft.PowerToys --source winget

# Code editor
winget install -e --id Microsoft.VisualStudioCode --source winget




Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
scoop install git nodejs-lts python
scoop bucket add extras

scoop install fnm main/uv


winget install -e --id Google.AntigravityIDE --source winget

winget install -e --id Anysphere.Cursor --scope user --source winget

winget install --id 9PLM9XGG6VKS -s msstore

winget install -e --id CognitionAI.DevinDesktop --source winget

wsl --install

winget install -e --id Docker.DockerDesktop --source winget

winget show --id Anomaly.OpenCode.Desktop --source winget

winget install -e --id Anomaly.OpenCode.Desktop --source winget




[wsl2]
memory=4GB
processors=4
swap=2GB


