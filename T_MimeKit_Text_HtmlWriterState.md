# HtmlWriterState Enumeration
 

An enumeration of possible states of a <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a>.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public enum HtmlWriterState
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.Text.HtmlWriterState.Default">**Default**</td><td>0</td><td>The <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a> is not within a tag. In this state, the <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a> can only write a tag or text.</td></tr><tr><td /><td target="F:MimeKit.Text.HtmlWriterState.Tag">**Tag**</td><td>1</td><td>The <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a> is inside a tag but has not started to write an attribute. In this state, the <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a> can write an attribute, another tag, or text.</td></tr><tr><td /><td target="F:MimeKit.Text.HtmlWriterState.Attribute">**Attribute**</td><td>2</td><td>The <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a> is inside an attribute. In this state, the <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a> can append a value to the current attribute, start the next attribute, or write another tag or text.</td></tr></table>

## Remarks
An enumeration of possible states of a <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a>.

## See Also


#### Reference
<a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />