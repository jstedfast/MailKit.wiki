# SecureMimeContext.TryGetEncryptionAlgorithm Method 
 

Attempts to map a AlgorithmIdentifier to a <a href="T_MimeKit_Cryptography_EncryptionAlgorithm">EncryptionAlgorithm</a>.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected static bool TryGetEncryptionAlgorithm(
	AlgorithmIdentifier identifier,
	out EncryptionAlgorithm algorithm
)
```


#### Parameters
&nbsp;<dl><dt>identifier</dt><dd>Type: AlgorithmIdentifier<br />The algorithm identifier.</dd><dt>algorithm</dt><dd>Type: <a href="T_MimeKit_Cryptography_EncryptionAlgorithm">MimeKit.Cryptography.EncryptionAlgorithm</a><br />The encryption algorithm.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the algorithm identifier was successfully mapped; `false` otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*identifier* is `null`.</td></tr></table>

## Remarks
Attempts to map a AlgorithmIdentifier to a <a href="T_MimeKit_Cryptography_EncryptionAlgorithm">EncryptionAlgorithm</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />