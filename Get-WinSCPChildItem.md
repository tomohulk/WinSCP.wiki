##Syntax
```PowerShell
Get-WinSCPChildItem -WinSCPSession <Session> [-Path <String[]>] [-Filter <String>] [-Recurse] [ <CommonParameters>]
```

##Comment Based Help
* _SYNOPSIS_

  Shows the contents of a remote directory.

* _DESCRIPTION_

  Displays the contents within a remote directory, including other directories and files.

* _INPUTS_

  WinSCP.Session.
    
  System.String.

* _OUTPUTS_

  System.Array.

* _PARAMETER_ WinSCPSession
    
  A valid open WinSCP.Session, returned from New-WinSCPSession.

* _PARAMETER_ Path
    
  Specifies a path to one or more locations. Wildcards are permitted. The default location is the home directory of the user making the connection.

* _PARAMETER_ Filter
    
  Filter to be applied to returned objects.

* _PARAMETER_ Recurse
    
  Return items from all subdirectories.

* _EXAMPLE_
```PowerShell
    PS C:\> New-WinSCPSession -Credential (New-Object -TypeName System.Managemnet.Automation.PSCredential -ArgumentList $env:USERNAME, (New-Object -TypeName System.Security.SecureString)) -HostName $env:COMPUTERNAME -Protocol Ftp | Get-WinSCPChildItem -Path '/rDir/'
    
       Directory: /rDir

    FileType             LastWriteTime     Length Name                                                                                                                                                                                                                                        
    --------             -------------     ------ ----                                                                                                                                                                                                                                        
    D             1/1/2015 12:00:00 AM          0 rSubDir                                                                                                                                                                                                                                     
    -             1/1/2015 12:00:00 AM          0 rTextFile.txt 
``` 
* _EXAMPLE_
```PowerShell
    PS C:\> $credential = Get-Credential
    PS C:\> $session = New-WinSCPSession -Credential $credential -Hostname 'myftphost.org' -SshHostKeyFingerprint 'ssh-rsa 1024 xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx'
    PS C:\> Get-WinSCPChildItem -WinSCPSession $session -Path '/rDir/' -Recurse

       Directory: /rDir

    FileType             LastWriteTime     Length Name                                                                                                                                                                                                                                        
    --------             -------------     ------ ----                                                                                                                                                                                                                                        
    D             1/1/2015 12:00:00 AM          0 rSubDir                                                                                                                                                                                                                                     
    -             1/1/2015 12:00:00 AM          0 rTextFile.txt                                                                                                                                                                                                                               


       Directory: /rDir/rSubDir

    FileType             LastWriteTime     Length Name                                                                                                                                                                                                                                        
    --------             -------------     ------ ----                                                                                                                                                                                                                                        
    -             1/1/2015 12:00:00 AM          0 rSubDirTextFile.txt
```
* _NOTES_
    
  If the WinSCPSession is piped into this command, the connection will be closed and the object will be disposed upon completion of the command.

* _LINK_
    
  http://dotps1.github.io/WinSCP
* _LINK_

  http://winscp.net/eng/docs/library_session_listdirectory