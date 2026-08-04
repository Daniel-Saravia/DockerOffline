Get-ChildItem -Path $env:USERPROFILE -Filter *.cer -Recurse -ErrorAction SilentlyContinue |
Sort-Object LastWriteTime -Descending |
Select-Object -First 10 FullName, LastWriteTime
