# TnefAttachMethod Enumeration
 

The TNEF attach method.

**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public enum TnefAttachMethod
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.Tnef.TnefAttachMethod.None">**None**</td><td>0</td><td>No AttachMethod specified.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefAttachMethod.ByValue">**ByValue**</td><td>1</td><td>The attachment is a binary blob and SHOULD appear in the <a href="T_MimeKit_Tnef_TnefAttributeTag">AttachData</a> attribute.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefAttachMethod.EmbeddedMessage">**EmbeddedMessage**</td><td>5</td><td>The attachment is an embedded TNEF message stream and MUST appear in the <a href="T_MimeKit_Tnef_TnefPropertyId">AttachData</a> property of the <a href="T_MimeKit_Tnef_TnefAttributeTag">Attachment</a> attribute.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefAttachMethod.Ole">**Ole**</td><td>6</td><td>The attachment is an OLE stream and MUST appear in the <a href="T_MimeKit_Tnef_TnefPropertyId">AttachData</a> property of the <a href="T_MimeKit_Tnef_TnefAttributeTag">Attachment</a> attribute.</td></tr></table>

## Remarks
The TnefAttachMethod enum contains a list of possible values for the <a href="T_MimeKit_Tnef_TnefPropertyId">AttachMethod</a> property.

## See Also


#### Reference
<a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />