# OpenPgpContext.KeyServer Property 
 

Get or set the key server to use when automatically retrieving keys.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Uri KeyServer { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a><br />The key server.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*value* is not an absolute URI.</td></tr></table>

## Remarks

Gets or sets the key server to use when verifying keys that are not already in the public keychain.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>Only HTTP and HKP protocols are supported.</td></tr></table>

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />