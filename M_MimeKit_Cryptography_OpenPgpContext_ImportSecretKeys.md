# OpenPgpContext.ImportSecretKeys Method 
 

**Note: This API is now obsolete.**

Imports secret pgp keys from the specified stream.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use Import(PgpSecretKeyRingBundle) or Import(PgpSecretKeyRing)")]
public virtual void ImportSecretKeys(
	Stream rawData
)
```


#### Parameters
&nbsp;<dl><dt>rawData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The raw key data.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*rawData* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>
An error occurred while parsing the raw key-ring data

-or-

An error occured while saving the public key-ring bundle.</td></tr></table>

## Remarks

Imports secret pgp keys from the specified stream.

The stream should consist of an armored secret keyring bundle containing 1 or more secret keyrings.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />