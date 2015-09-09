##Syntax
```PowerShell
Get-WinSCPItemChecksum -WinSCPSession <Session> -Algorithm <String> -Path <String[]> [ <CommonParameters>]
```

##Comment Based Help
* _SYNOPSIS_

  Calculates a checksum of a remote file.

* _DESCRIPTION_
    
  Use IANA Algorithm to retrive the checksum of a remote file.

* _INPUTS_

  WinSCP.Session.
  System.String.

* _OUTPUTS_
    
  System.Array.

* _PARAMETER_ WinSCPSession
    
  A valid open WinSCP.Session, returned from New-WinSCPSession.

* _PARAMETER_ Algorithm
    
  A name of a checksum algorithm to use. Use IANA name of algorithm or use a name of any proprietary algorithm the server supports (with SFTP protocol only). Commonly supported algorithms are sha-1 and md5.

* _PARAMETER_ Path
     
  A full path to a remote file to calculate a checksum for.  

* _EXAMPLE_
```PowerShell
    PS C:\> New-WinSCPSession -Credential (New-Object -TypeName System.Managemnet.Automation.PSCredential -ArgumentList $env:USERNAME, (New-Object -TypeName System.Security.SecureString)) -Hostname 'myftphost.org' -Protocol Ftp | Get-WinSCPItemChecksum -Algorithm 'sha-1' -Path '/rDir/file.txt'
```

* _NOTES_
    
  If the WinSCPSession is piped into this command, the connection will be closed and the object will be disposed upon completion of the command.

* _LINK_
    
  http://dotps1.github.io/WinSCP
* _LINK_
    
  http://winscp.net/eng/docs/library_session_calculatefilechecksum