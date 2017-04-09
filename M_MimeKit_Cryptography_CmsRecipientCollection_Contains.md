# CmsRecipientCollection.Contains Method 
 

Checks if the collection contains the specified recipient.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool Contains(
	CmsRecipient recipient
)
```


#### Parameters
&nbsp;<dl><dt>recipient</dt><dd>Type: <a href="T_MimeKit_Cryptography_CmsRecipient">MimeKit.Cryptography.CmsRecipient</a><br />The recipient.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the specified recipient exists; otherwise 

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/k5cf1d56" target="_blank">ICollection(T).Contains(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*recipient* is `null`.</td></tr></table>

## Remarks
Determines whether or not the collection contains the specified recipient.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CmsRecipientCollection">CmsRecipientCollection Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />