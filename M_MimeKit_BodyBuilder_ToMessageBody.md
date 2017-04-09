# BodyBuilder.ToMessageBody Method 
 

Constructs the message body based on the text-based bodies, the linked resources, and the attachments.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimeEntity ToMessageBody()
```


#### Return Value
Type: <a href="T_MimeKit_MimeEntity">MimeEntity</a><br />The message body.

## Remarks
Combines the <a href="P_MimeKit_BodyBuilder_Attachments">Attachments</a>, <a href="P_MimeKit_BodyBuilder_LinkedResources">LinkedResources</a>, <a href="P_MimeKit_BodyBuilder_TextBody">TextBody</a>, and <a href="P_MimeKit_BodyBuilder_HtmlBody">HtmlBody</a> into the proper MIME structure suitable for display in many common mail clients.

## See Also


#### Reference
<a href="T_MimeKit_BodyBuilder">BodyBuilder Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />