##Syntax
```PowerShell
Get-WinSCPItem -WinSCPSession <Session> [-Path <String[]>] [ <CommonParameters>]
```

##Comment Based Help
* _SYNOPSIS_
    
  Retrieves information about a File or Directory from an active WinSCP Session.

* _DESCRIPTION_    

  Retrieves Name, FileType, Length, LastWriteTime, FilePermissions, and IsDirectory Properties on an Item from an Active WinSCP Session.

* _INPUTS_

  WinSCP.Session.
  
  System.String.

* _OUTPUTS_

  WinSCP.RemoteFileInfo.

* _PARAMETER_ WinSCPSession
    
  A valid open WinSCP.Session, returned from New-WinSCPSession.

* _PARAMETER_ Path
    
  Full path to remote Item.

* _EXAMPLE_
```PowerShell
    PS C:\> New-WinSCPSession -Credential (New-Object -TypeName System.Managemnet.Automation.PSCredential -ArgumentList $env:USERNAME, (New-Object -TypeName System.Security.SecureString)) -HostName $env:COMPUTERNAME -Protocol Ftp | Get-WinSCPItem -Path '/rDir/rSubDir'
    
    FileType             LastWriteTime     Length Name                                                                                                                                                                                                                                        
    --------             -------------     ------ ----                                                                                                                                                                                                                                        
    D             1/1/2015 12:00:00 AM          0 /rdir/rSubDir
```

* _EXAMPLE_
```PowerShell
    PS C:\> $credential = Get-Credential
    PS C:\> $session = New-WinSCPSession -Credential $credential -Hostname 'myftphost.org' -SshHostKeyFingerprint 'ssh-rsa 1024 xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx'
    PS C:\> Get-WinSCPItem -WinSCPSession $session -Path '/rDir/rSubDir'

    FileType             LastWriteTime     Length Name                                                                                                                                                                                                                                        
    --------             -------------     ------ ----                                                                                                                                                                                                                                        
    D             1/1/2015 12:00:00 AM          0 /rdir/rSubDir
```

* _NOTES_
    
  If the WinSCPSession is piped into this command, the connection will be closed and the object will be disposed upon completion of the command.

* _LINK_
    
  http://dotps1.github.io/WinSCP
* _LINK_
    
  http://winscp.net/eng/docs/library_session_getfileinfo