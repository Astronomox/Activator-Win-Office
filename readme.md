This folder contains a KMS activation script. Whoever handed it to you probably said "just run it, it activates Windows." Read this first.

## Activation

To Activate this patch run activateWin to activate windows. But read what comes next 

## What it does to your machine

Running it isn't a one-time thing. It leaves behind:

- A generic volume-license key installed on your system
- Your machine configured to check in with a KMS server on the internet that neither you nor anyone you trust controls
- A folder in `C:\Windows\` holding a renewal script
- Hidden scheduled tasks that run **as SYSTEM**, weekly, forever


## If you already ran it but want to get rid of it,

Open PowerShell as admin:

```powershell
Get-ScheduledTask | Where-Object {$_.TaskName -like "*KMS*" -or $_.TaskName -like "*Activation*"}
Get-MpComputerStatus | Select-Object AntivirusEnabled, RealTimeProtectionEnabled
Get-MpPreference | Select-Object ExclusionPath, ExclusionProcess
```

To remove it: delete the scheduled tasks and the `C:\Windows\Online_KMS_Activation_Script` folder, then `slmgr /upk` and `slmgr /cpky` from an admin prompt to clear the key.


#Have fun...💫💓