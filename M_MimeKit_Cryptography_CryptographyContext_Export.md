# CryptographyContext.Export Method 
 

Exports the keys for the specified mailboxes.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public abstract MimePart Export(
	IEnumerable<MailboxAddress> mailboxes
)
```


#### Parameters
&nbsp;<dl><dt>mailboxes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MimeKit_MailboxAddress">MailboxAddress</a>)<br />The mailboxes.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_MimePart">MimePart</a><br />A new <a href="T_MimeKit_MimePart">MimePart</a> instance containing the exported keys.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*mailboxes* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*mailboxes* was empty.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>Exporting keys is not supported by this cryptography context.</td></tr></table>

## Remarks
Exports the keys for the specified mailboxes.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />