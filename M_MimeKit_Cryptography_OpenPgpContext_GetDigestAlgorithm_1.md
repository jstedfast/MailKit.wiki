# OpenPgpContext.GetDigestAlgorithm Method (String)
 

Gets the digest algorithm from the micalg parameter value in a multipart/signed part.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override DigestAlgorithm GetDigestAlgorithm(
	string micalg
)
```


#### Parameters
&nbsp;<dl><dt>micalg</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The micalg parameter value.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a><br />The digest algorithm.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*micalg* is `null`.</td></tr></table>

## Remarks
Maps the micalg parameter value string back to the appropriate <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="Overload_MimeKit_Cryptography_OpenPgpContext_GetDigestAlgorithm">GetDigestAlgorithm Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />