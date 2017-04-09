# MailboxAddress.IsInternational Property 
 

Gets whether or not the address is an international address.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool IsInternational { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the address is an international address; otherwise, `false`.

## Remarks

International addresses are addresses that contain international characters in either their local-parts or their domains.

For more information, see section 3.2 of <a href="https://tools.ietf.org/html/rfc6532#section-3.2">rfc6532</a>.


## See Also


#### Reference
<a href="T_MimeKit_MailboxAddress">MailboxAddress Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />