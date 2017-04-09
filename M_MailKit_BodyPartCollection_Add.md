# BodyPartCollection.Add Method 
 

Add the specified body part to the collection.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public void Add(
	BodyPart part
)
```


#### Parameters
&nbsp;<dl><dt>part</dt><dd>Type: <a href="T_MailKit_BodyPart">MailKit.BodyPart</a><br />The body part.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/63ywd54z" target="_blank">ICollection(T).Add(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*part* is `null`.</td></tr></table>

## Remarks
Adds the specified body part to the collection.

## See Also


#### Reference
<a href="T_MailKit_BodyPartCollection">BodyPartCollection Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />