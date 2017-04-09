# BodyPartText.IsPlain Property 
 

Gets whether or not this text part contains plain text.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public bool IsPlain { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the text is html; otherwise, `false`.

## Remarks
Checks whether or not the text part's Content-Type is text/plain.

## See Also


#### Reference
<a href="T_MailKit_BodyPartText">BodyPartText Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />