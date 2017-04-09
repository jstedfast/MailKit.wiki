# BodyPartBasic.ContentTransferEncoding Property 
 

Gets the Content-Transfer-Encoding of the body part.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public string ContentTransferEncoding { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The content transfer encoding.

## Remarks

Gets the Content-Transfer-Encoding of the body part.

Hint: Use the <a href="M_MimeKit_Utils_MimeUtils_TryParse_1.htm">MimeUtils.TryParse</a> method to parse this value into a usable <a href="T_MimeKit_ContentEncoding">ContentEncoding</a>.


## See Also


#### Reference
<a href="T_MailKit_BodyPartBasic">BodyPartBasic Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />