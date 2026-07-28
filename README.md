Get-FileHash -Algorithm SHA256 -Path @(
    ".\DPS_WebServer.backup",
    ".\DPS_WebServer.project",
    ".\DPS_WebServer_2026_6_22_8_15_25_Backup.project"
) | Format-Table Path,Hash -AutoSize
