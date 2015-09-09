##Syntax
```PowerShell
Move-WinSCPItem -WinSCPSession <Session> -Path <String[]> [-Destination <String>] [-Force] [-PassThru] [ <CommonParameters>]
```

##Comment Based Help
* _SYNOPSIS_
    
  Moves an item from one location to another from an active WinSCP Session.
* _DESCRIPTION_
    
  Once connected to an active WinSCP Session, one or many files can be moved to another location within the same WinSCP Session.

* _INPUTS_
    
  WinSCP.Session.
  
  System.String.

* _OUTPUTS_
    
  WinSCP.FileInfo.

* _PARAMETER_ WinSCPSession
    
  A valid open WinSCP.Session, returned from New-WinSCPSession.

* _PARAMETER_ Path
    
  Full path to remote item to be moved.

* _PARAMETER_ Destination
    
  Full path to new location to move the item to.

* _PARAMETER_ Force
    
  Creates the destination directory if it does not exist.

* _PARAMETER_ PassThru
    
  Returns a WinSCP.RemoteFileInfo of the moved object.

* _EXAMPLE_
```PowerShell
    PS C:\> New-WinSCPSession -Credential (New-Object -TypeName System.Managemnet.Automation.PSCredential -ArgumentList $env:USERNAME, (New-Object -TypeName System.Security.SecureString)) -HostName $env:COMPUTERNAME -Protocol Ftp | Move-WinSCPItem -Path '/rDir/rFile.txt' -Destination '/rDir/rSubDir/'
```

* _EXAMPLE_
```PowerShell
    PS C:\> $credential = Get-Credential
    PS C:\> $session = New-WinSCPSession -Credential $credential -Hostname 'myftphost.org' -SshHostKeyFingerprint 'ssh-rsa 1024 xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx'
    PS C:\> Move-WinSCPItem -WinSCPSession $session -Path '/rDir/rFile.txt' -Destination '/rDir/rSubDir/'
```

* _NOTES_
    
  If the WinSCPSession is piped into this command, the connection will be closed and the object will be disposed upon completion of the command.

* _LINK_
    
  http://dotps1.github.io/WinSCP

* _LINK_ 
    http://winscp.net/eng/docs/library_session_movefile
```