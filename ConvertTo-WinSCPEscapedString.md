###Syntax
```PowerShell
ConvertTo-WinSCPEscapedString -FileMask <String> [ <CommonParameters>]
```


###Comment Based Help
* _SYNOPSIS_
  
  Escapes special characters in string.

* _DESCRIPTION_

  Escapes special characters so they are not misinterpreted as wildcards or other special characters.

* _INPUTS_
  
  System.String.

* _OUTPUTS_
    
  System.String.

* _PARAMETER_ FileMask
    
  File path to convert.

* _EXAMPLE_
```PowerShell
    PS C:\> ConvertTo-WinSCPEscapedString -FileMask 'FileWithA*InName.txt'

    FileWithA[*]InName.txt
```

* _EXAMPLE_
```PowerShell
    PS C:\> $credential = Get-Credential
    PS C:\> $session = New-WinSCPSession -Credential $credential -Hostname 'myftphost.org' -SshHostKeyFingerprint 'ssh-rsa 1024 xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx'
    PS C:\> $searchString = ConvertTo-WinSCPEscapedString -FileMask 'FileWithA*InName.txt'
    PS C:\> Receive-WinSCPItem -WinSCPSession $session -RemoteItem "/rDir/$searchString" -LocalItem 'C:\lDir\'

    Transfers                    Failures IsSuccess
    ---------                    -------- ---------
    {/rDir/FileWithA*InName.txt} {}       True
```
* _NOTES_

  Useful with Send-WinSCPItem, Receive-WinSCPItem, Remove-WinSCPItem cmdlets.

* _LINK_
    
  http://dotps1.github.io/WinSCP

* _LINK_

  http://winscp.net/eng/docs/library_session_escapefilemask
