##Syntax
```PowerShell
Invoke-WinSCPCommand -WinSCPSession <Session> -Command <String[]> [ <CommonParameters>]
```

##Comment Based Help
* _SYNOPSIS_

  Invokes a command on an Active WinSCP Session.

* _DESCRIPTION_
    
  Invokes a command on the system hosting the FTP/SFTP Service.

* _INPUTS_
    
  WinSCP.Session.
    
  System.String.

* _OUTPUTS_
    
  WinSCP.CommandExecutionResult.

* _PARAMETER_ WinSCPSession
    
  A valid open WinSCP.Session, returned from New-WinSCPSession.

* _PARAMETER_ Command
    
  Command to execute.

* _EXAMPLE_
```PowerShell
    PS C:\> $credential = Get-Credential
    PS C:\> $session = New-WinSCPSession -Credential $credential -Hostname 'myftphost.org' -SshHostKeyFingerprint 'ssh-rsa 1024 xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx'
    PS C:\> Invoke-WinSCPCommand -WinSCPSession $session -Command ("mysqldump --opt -u {0} --password={1} --all-databases | gzip > {2}" -f $dbUsername, $dbPassword, $tempFilePath)
```

* _NOTES_
    
  If the WinSCPSession is piped into this command, the connection will be closed and the object will be disposed upon completion of the command.

* _LINK_
    
  http://dotps1.github.io/WinSCP

* _LINK_
    
  http://winscp.net/eng/docs/library_session_executecommand