# BodyPartCollection.Item Property 
 

Get the body part at the specified index.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public BodyPart this[
	int index
] { get; }
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index.</dd></dl>

#### Property Value
Type: <a href="T_MailKit_BodyPart">BodyPart</a><br />The body part at the specified index.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is out of range.</td></tr></table>

## Remarks
Gets the body part at the specified index.

## See Also


#### Reference
<a href="T_MailKit_BodyPartCollection">BodyPartCollection Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />