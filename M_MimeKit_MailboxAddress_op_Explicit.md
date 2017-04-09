# MailboxAddress&nbsp;Explicit Conversion (MailboxAddress to MailAddress)
 

Explicit cast to convert a <a href="T_MimeKit_MailboxAddress">MailboxAddress</a> to a <a href="http://msdn2.microsoft.com/en-us/library/yh392kbs" target="_blank">MailAddress</a>.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static explicit operator MailAddress (
	MailboxAddress mailbox
)
```


#### Parameters
&nbsp;<dl><dt>mailbox</dt><dd>Type: <a href="T_MimeKit_MailboxAddress">MimeKit.MailboxAddress</a><br />The mailbox.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yh392kbs" target="_blank">MailAddress</a><br />The equivalent <a href="http://msdn2.microsoft.com/en-us/library/yh392kbs" target="_blank">MailAddress</a>.

## Remarks
Casts a <a href="T_MimeKit_MailboxAddress">MailboxAddress</a> to a <a href="http://msdn2.microsoft.com/en-us/library/yh392kbs" target="_blank">MailAddress</a> in cases where you might want to make use of the System.Net.Mail APIs.

## See Also


#### Reference
<a href="T_MimeKit_MailboxAddress">MailboxAddress Class</a><br /><a href="Overload_MimeKit_MailboxAddress_op_Explicit">Explicit Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />