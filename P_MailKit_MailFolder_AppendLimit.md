# MailFolder.AppendLimit Property 
 

Get the maximum size of a message that can be appended to the folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public Nullable<uint> AppendLimit { get; protected set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>)<br />The append limit.

#### Implements
<a href="P_MailKit_IMailFolder_AppendLimit">IMailFolder.AppendLimit</a><br />

## Remarks

Gets the maximum size of a message that can be appended to the folder.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>If the value is not set, then the limit is unspecified.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_MailFolder">MailFolder Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />