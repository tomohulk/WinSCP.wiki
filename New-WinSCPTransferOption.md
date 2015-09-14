##Syntax
```PowerShell
New-WinSCPTransferOption [-FileMask <String>] [-FilePermissions <FilePermissions>] [-PreserveTimeStamp] [-State <Default | On | Off | Smart>] [-Threshold <Int>] [-SpeedLimit <Int>] [-TransferMode <Binary | Ascii | Automatic>] [ <CommonParameters>]
```

##Comment Based Help

* _SYNOPSIS_
    
  Sets options for file transfers.

* _DESCRIPTION_
    
  Sets available options for file transfers between the client and server.

* _INPUTS_

  None.

* _OUTPUTS_
    
  WinSCP.TransferOptions.

* _PARAMETER_ FileMask
    
  http://winscp.net/eng/docs/file_mask

* _PARAMETER_ FilePermissions
    
  Permissions to applied to a remote file (used for uploads only).

* _PARAMETER_ State
    
  Sets what files will be transferred with resume support/to temporary filename. Use TransferResumeSupportState.Default for built-in default (currently all files above 100 KB), TransferResumeSupportState.On for all files, TransferResumeSupportState.Off for no file (turn off) or TransferResumeSupportState.Smart for all files above threshold (see Threshold).

* _PARAMETER_ Threshold
    
  Threshold (in KB) for State.Smart mode.

* _PARAMETER_ SpeedLimit
     
  Limit transfer speed (in KB/s).

* _PARAMETER_ PreserveTimeStamp
    
  Preserve timestamp (set last write time of destination file to that of source file). Defaults to true.

* _PARAMETER_ TransferMode
    
  Possible values are TransferMode.Binary (default), TransferMode.Ascii and TransferMode.Automatic (based on file extension).

* _EXAMPLE_
```PowerShell
    PS C:\> New-WinSCPTransferOption -PreserveTimeStamp:$false -TransferMode Binary

    PreserveTimestamp : False
    FilePermissions   : 
    TransferMode      : Binary
    FileMask          : 
    ResumeSupport     : default
    SpeedLimit        : 0
```

* _EXAMPLE_
```PowerShell
    PS C:\> New-WinSCPTransferOption -FilePermissions (New-WinSCPFilePermissions -GroupExecute -OtherRead)

    PreserveTimestamp : True
    FilePermissions   : 
    TransferMode      : Binary
    FileMask          : 
    ResumeSupport     : default
    SpeedLimit        : 0
```

* _NOTES_
    
  New-WinSCPTransferOption is equivialnt to New-Object -TypeName WinSCP.TransferOptions.

* _LINK_

  http://dotps1.github.io/WinSCP

* _LINK_
    
  http://winscp.net/eng/docs/library_transferoptions