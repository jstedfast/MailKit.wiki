# MimeMessage.Headers Property 
 

Gets the list of headers.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public HeaderList Headers { get; }
```


#### Property Value
Type: <a href="T_MimeKit_HeaderList">HeaderList</a><br />The list of headers.

## Remarks

Represents the list of headers for a message. Typically, the headers of a message will contain transmission headers such as From and To along with metadata headers such as Subject and Date, but may include just about anything.

To access any MIME headers other than <a href="T_MimeKit_HeaderId">MimeVersion</a>, you will need to access the <a href="P_MimeKit_MimeEntity_Headers">Headers</a> property of the <a href="P_MimeKit_MimeMessage_Body">Body</a>.


## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />