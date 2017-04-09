# CertificateNotFoundException.GetObjectData Method 
 

When overridden in a derived class, sets the <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with information about the exception.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override void GetObjectData(
	SerializationInfo info,
	StreamingContext context
)
```


#### Parameters
&nbsp;<dl><dt>info</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">System.Runtime.Serialization.SerializationInfo</a><br />The serialization info.</dd><dt>context</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">System.Runtime.Serialization.StreamingContext</a><br />The streaming context.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/27cxsdk6" target="_blank">ISerializable.GetObjectData(SerializationInfo, StreamingContext)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/854b9522" target="_blank">_Exception.GetObjectData(SerializationInfo, StreamingContext)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*info* is `null`.</td></tr></table>

## Remarks
Sets the <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with information about the exception.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CertificateNotFoundException">CertificateNotFoundException Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />