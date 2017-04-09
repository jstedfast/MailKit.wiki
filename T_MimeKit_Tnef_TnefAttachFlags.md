# TnefAttachFlags Enumeration
 

The TNEF attach flags.

**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum TnefAttachFlags
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.Tnef.TnefAttachFlags.None">**None**</td><td>0</td><td>No AttachFlags set.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefAttachFlags.InvisibleInHtml">**InvisibleInHtml**</td><td>1</td><td>The attachment is invisible in HTML bodies.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefAttachFlags.InvisibleInRtf">**InvisibleInRtf**</td><td>2</td><td>The attachment is invisible in RTF bodies.</td></tr><tr><td /><td target="F:MimeKit.Tnef.TnefAttachFlags.RenderedInBody">**RenderedInBody**</td><td>4</td><td>The attachment is referenced (and rendered) by the HTML body.</td></tr></table>

## Remarks
The TnefAttachFlags enum contains a list of possible values for the <a href="T_MimeKit_Tnef_TnefPropertyId">AttachFlags</a> property.

## See Also


#### Reference
<a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />