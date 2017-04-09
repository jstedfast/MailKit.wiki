# ContentDisposition.Parameters Property 
 

Gets the parameters.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public ParameterList Parameters { get; }
```


#### Property Value
Type: <a href="T_MimeKit_ParameterList">ParameterList</a><br />The parameters.

## Remarks
In addition to specifying whether the entity should be treated as an attachment vs displayed inline, the Content-Disposition header may also contain parameters to provide further information to the receiving client such as the file attributes.

## See Also


#### Reference
<a href="T_MimeKit_ContentDisposition">ContentDisposition Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />