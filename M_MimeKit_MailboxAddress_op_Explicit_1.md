# MailboxAddress&nbsp;Explicit Conversion (MailAddress to MailboxAddress)
 

Explicit cast to convert a <a href="http://msdn2.microsoft.com/en-us/library/yh392kbs" target="_blank">MailAddress</a> to a <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static explicit operator MailboxAddress (
	MailAddress address
)
```


#### Parameters
&nbsp;<dl><dt>address</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yh392kbs" target="_blank">System.Net.Mail.MailAddress</a><br />The mail address.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_MailboxAddress">MailboxAddress</a><br />The equivalent <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.

## Remarks
Casts a <a href="http://msdn2.microsoft.com/en-us/library/yh392kbs" target="_blank">MailAddress</a> to a <a href="T_MimeKit_MailboxAddress">MailboxAddress</a> in cases where you might want to make use of the the superior MimeKit APIs.

## See Also


#### Reference
<a href="T_MimeKit_MailboxAddress">MailboxAddress Class</a><br /><a href="Overload_MimeKit_MailboxAddress_op_Explicit">Explicit Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />