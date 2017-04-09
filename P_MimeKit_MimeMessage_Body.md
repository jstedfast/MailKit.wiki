# MimeMessage.Body Property 
 

Gets or sets the body of the message.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimeEntity Body { get; set; }
```


#### Property Value
Type: <a href="T_MimeKit_MimeEntity">MimeEntity</a><br />The body of the message.

## Remarks

The body of the message can either be plain text or it can be a tree of MIME entities such as a text/plain MIME part and a collection of file attachments.

For a convenient way of constructing message bodies, see the <a href="T_MimeKit_BodyBuilder">BodyBuilder</a> class.


## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />