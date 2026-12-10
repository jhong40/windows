# windows
```
(Get-WmiObject win32_process -Filter "Name='pythonw.exe'").Commandline
```
```
taskkill /f /t /im pythonw.exe
```
```
Get-CimInstance Win32_Process | Select-Object ProcessId,CommandLine | findstr sqlplus
```

```
 Get-Process sqlplus | Select-Object Name, Id, StartTime
```

## How to get the Wifi password
```
netsh wlan show profiles
```
Password is in "Key Content"
```
netsh wlan show profile name="MyWifi" key=clear
```


## How to set all byte -> 0 in HDD
```
diskpart
list disk
select disk 0
detail disk
clean all
```

```
; Find Outlook window
If WinExists("[CLASS:rctrl_renwnd32]") Then
    ; Restore if minimized
    WinSetState("[CLASS:rctrl_renwnd32]", "", @SW_RESTORE)

    ; Bring to foreground
    WinActivate("[CLASS:rctrl_renwnd32]")
EndIf
```

```
; Find Teams window
If WinExists("[CLASS:TeamsWebView]") Then
    WinSetState("[CLASS:TeamsWebView]", "", @SW_RESTORE)
    WinActivate("[CLASS:TeamsWebView]")
EndIf

If WinExists("[REGEXPTITLE:.*Microsoft Teams.*]") Then
    WinSetState("[REGEXPTITLE:.*Microsoft Teams.*]", "", @SW_RESTORE)
    WinActivate("[REGEXPTITLE:.*Microsoft Teams.*]")
EndIf
```
