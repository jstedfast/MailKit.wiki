# DefaultSecureMimeContext.DefaultDatabasePath Field
 

The default database path for certificates, private keys and CRLs.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static readonly string DefaultDatabasePath
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks

On Microsoft Windows-based systems, this path will be something like `C:\Users\UserName\AppData\Roaming\mimekit\smime.db`.

On Unix systems such as Linux and Mac OS X, this path will be `~/.mimekit/smime.db`.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_DefaultSecureMimeContext">DefaultSecureMimeContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />