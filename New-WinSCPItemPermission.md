##Syntax
```PowerShell
New-WinSCPItemPermission [-GroupExecute] [-GroupRead] [-GroupWrite] [-Numeric <Int>] [-Octal <String>] [-OtherExecute] [-OtherRead] [-OtherWrite] [-SetGid] [-SetUid] [-Sticky] [-Text <String] [-UserExecute] [-UserRead] [-UserWrite] [ <CommonParameters>]
```

##Comment Based Help
* _SYNOPSIS_

  Represents *nix-style remote file permissions.

* _DESCRIPTION_
    
  Creates a new WinSCP.FilePermmissions object that can be used with Send-WinSCPItem to apply permissions.

* _INPUTS_

  None.
* _OUTPUTS_
    
  WinSCP.FilePermissions.

* _PARAMETER_ GroupExecute
    
  Execute permission for group.

* _PARAMETER_ GroupRead
    
  Read permission for group.

* _PARAMETER_ GroupWrite
    
  Read permission for group.

* _PARAMETER_ Numeric
    
  Permissions as a number.

* _PARAMETER_ Octal
    
 Permissions in octal format, e.g. "644". Octal format has 3 or 4 (when any special permissions are set) digits.

* _PARAMETWER_ OtherExecute
    
  Execute permission for others.

* _PARAMETER_ OtherRead
    
  Read permission for others.

* _PARAMETER_ OtherWrite
    
  Write permission for others.

* _PARAMETER_ SetGid
    
  Grants the user, who executes the file, permissions of file group.
* _PARAMETER_ SetUid
    
  Grants the user, who executes the file, permissions of file owner.

* _PARAMETER_ Sticky
    
  Sticky bit.

* _PARAMETER_ Text
    
  Permissions as a text in format "rwxrwxrwx".

* _PARAMETER_ UserExecute
    
  Execute permission for owner.

* _PARAMETER_ UserRead
    
  Read permission for owner.

* _PARAMETER_ UserWrite
    
  Write permission for owner.

* _EXAMPLE_
```PowerShell
    PS C:\> New-WinSCPItemPermission

    Numeric      : 0
    Text         : ---------
    Octal        : 000
    OtherExecute : False
    OtherWrite   : False
    OtherRead    : False
    GroupExecute : False
    GroupWrite   : False
    GroupRead    : False
    UserExecute  : False
    UserWrite    : False
    UserRead     : False
    Sticky       : False
    SetGid       : False
    SetUid       : False
```

* _EXAMPLE_
```PowerShell
    PS C:\> New-WinSCPItemPermission -GroupExecute -GroupRead -UserExecute -UserRead

    Numeric      : 360
    Text         : r-xr-x---
    Octal        : 550
    OtherExecute : False
    OtherWrite   : False
    OtherRead    : False
    GroupExecute : True
    GroupWrite   : False
    GroupRead    : True
    UserExecute  : True
    UserWrite    : False
    UserRead     : True
    Sticky       : False
    SetGid       : False
    SetUid       : False
```

* _NOTES_
    
  Can only be used with File Uploads.

* _LINK_
    
  http://dotps1.github.io/WinSCP

* _LINK_
    
  http://winscp.net/eng/docs/library_filepermissions