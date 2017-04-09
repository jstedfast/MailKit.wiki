# OpenPgpContext.SaveSecretKeyRingBundle Method 
 

Saves the secret key-ring bundle.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected void SaveSecretKeyRingBundle()
```


## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An error occured while saving the secret key-ring bundle.</td></tr></table>

## Remarks

Atomically saves the secret key-ring bundle to the path specified by <a href="P_MimeKit_Cryptography_OpenPgpContext_SecretKeyRingPath">SecretKeyRingPath</a>.

Called by <a href="M_MimeKit_Cryptography_OpenPgpContext_ImportSecretKeys">ImportSecretKeys(Stream)</a> if any secret keys were successfully imported.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />