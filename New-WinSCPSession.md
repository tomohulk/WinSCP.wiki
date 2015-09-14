##Syntax
```PowerShell
New-WinSCPSession -HostName <String> [-Credential <PSCredential>] [-FtpMode <FtpMode>] [-FtpSecure <FtpSecure>] [-GiveUpSecurityAndAcceptAnySshHostKey] [-GiveUpSecureityAndAcceptAnyTlsHostCertificate] [-PortNumber <Int>] [-Protocol <FTP | SFTP | Webdav | SCP>] [-SshHostKeyFingerprint <String>] [-SshPrivateKeyPath <String>] [-SshPrivateKeySecurePassphrase <SecureString>] [-TimeOut <TimeSpan>] [-WebdavSecure] [-WebdavRoot] [-RawSettings <HashTable>] [-DebugLogPath <String>] [-SessionLogPath <String>] [-RecconectTime <TimeSpan>] [-FileTransferProgress <ScriptBlock>] [ <CommonParameters]
```

#Comment Based Help
```
.SYNOPSIS
    Defines information to allow an automatic connection and authentication of the session.
.DESCRIPTION
    Defines all settings that can be configrued for the WinSCP.SessionOptions Object, then opens and returns the WinSCP.Session Object.
.INPUTS
    System.Management.Automation.PSCredential.
.OUTPUTS
    WinSCP.Session.
.PARAMETER Credential
    PSCredential object used for authentication.
.PARAMETER FtpMode
    Possible values are FtpMode.Passive (default) and FtpMode.Active.
.PARAMETER FtpSecure
    FTPS mode. Possible values are FtpSecure.None (default), FtpSecure.Implicit and FtpSecure.Explicit (FtpSecure.ExplicitTls in older versions).
.PARAMETER GiveUpSecurityAndAcceptAnySshHostKey
    Give up security and accept any SSH host key. To be used in exceptional situations only, when security is not required. When set, log files will include warning about insecure connection. To maintain security, use SshHostKeyFingerprint.
.PARAMETER GiveUpSecurityAndAcceptAnyTlsHostCertificate
    Give up security and accept any FTPS/WebDAVS server TLS/SSL certificate. To be used in exceptional situations only, when security is not required. When set, log files will include warning about insecure connection. To maintain security, use TlsHostCertificateFingerprint.
.PARAMETER HostName
    Name of the host to connect to. Mandatory property.
.PARAMETER Protocol
    Protocol to use for the session. Possible values are Protocol.Sftp (default), Protocol.Scp, Protocol.Ftp and Protocol.Webdav.
.PARAMETER SshHostKeyFingerprint
    Fingerprint of SSH server host key (or several alternative fingerprints separated by semicolon). It makes WinSCP automatically accept host key with the fingerprint. Mandatory for SFTP/SCP protocol.
.PARAMETER SshPrivateKeyPath 
    Full path to private key file.
.PARAMETER SshPrivateKeySecurePassphrase
    Passphrase for encrypted private keys.
.PARAMETER TlsHostCertificateFingerprint
    Fingerprint of FTPS/WebDAVS server TLS/SSL certificate to be automatically accepted (useful for certificates signed by untrusted authority).
.PARAMETER Timeout
    Server response timeout. Defaults to 15 seconds.
.PARAMETER WebdavSecure
    Use WebDAVS (WebDAV over TLS/SSL), instead of WebDAV.
.PARAMETER WebdaveRoot
    WebDAV root path.
.PARAMETER RawSettings
    A Hashtable of Settings and Values to add to the WinSCP.SessionOptions Object.
.PARAMETER DebugLogPath
    Path to store assembly debug log to. Default null means, no debug log file is created. See also SessionLogPath. The property has to be set before calling Open.
.PARAMETER SessionLogPath
    Path to store session log file to. Default null means, no session log file is created.
.PARAMETER  ReconnectTime
    Sets time limit in seconds to try reconnecting broken sessions. Default is 120 seconds. Use TimeSpan.MaxValue to remove any limit.
.PARAMETER FileTransferProgress
    Adds the ability to run a script block for each file transfer.
.EXAMPLE
    PS C:\> $session = New-WinSCPSession -HostName $env:COMPUTERNAME -Credential (New-Object -TypeName System.Managemnet.Automation.PSCredential -ArgumentList $env:USERNAME, (New-Object -TypeName System.Security.SecureString)) -Protocol Ftp

    PS C:\> $session


    ExecutablePath                : 
    AdditionalExecutableArguments : 
    DefaultConfiguration          : True
    DisableVersionCheck           : False
    IniFilePath                   : 
    ReconnectTime                 : 00:02:00
    ReconnectTimeInMilliseconds   : 120000
    DebugLogPath                  : 
    DebugLogLevel                 : 0
    SessionLogPath                : 
    XmlLogPath                    : C:\Users\$env:USERNAME\AppData\Local\Temp\wscp6934.0246B60F.tmp
    HomePath                      : /
    Timeout                       : 00:01:00
    Output                        : {winscp> option batch on, batch           on        , reconnecttime   120       , winscp> option 
                                    confirm off...}
    Opened                        : True
    UnderlyingSystemType          : WinSCP.Session
.NOTES
    This function is used to open a WinSCP Session to be used with most other cmdlets in the WinSCP PowerShell Module.
.LINK
    http://dotps1.github.io/WinSCP
.LINK
    http://winscp.net/eng/docs/library_session
.LINK
    http://winscp.net/eng/docs/library_sessionoptions
```