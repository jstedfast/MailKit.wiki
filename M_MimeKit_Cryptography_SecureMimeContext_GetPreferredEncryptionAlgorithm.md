# SecureMimeContext.GetPreferredEncryptionAlgorithm Method 
 

Gets the preferred encryption algorithm to use for encrypting to the specified recipients.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected virtual EncryptionAlgorithm GetPreferredEncryptionAlgorithm(
	CmsRecipientCollection recipients
)
```


#### Parameters
&nbsp;<dl><dt>recipients</dt><dd>Type: <a href="T_MimeKit_Cryptography_CmsRecipientCollection">MimeKit.Cryptography.CmsRecipientCollection</a><br />The recipients.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_EncryptionAlgorithm">EncryptionAlgorithm</a><br />The preferred encryption algorithm.

## Remarks

Gets the preferred encryption algorithm to use for encrypting to the specified recipients based on the encryption algorithms supported by each of the recipients, the <a href="P_MimeKit_Cryptography_SecureMimeContext_EnabledEncryptionAlgorithms">EnabledEncryptionAlgorithms</a>, and the <a href="P_MimeKit_Cryptography_SecureMimeContext_EncryptionAlgorithmRank">EncryptionAlgorithmRank</a>.

If the supported encryption algorithms are unknown for any recipient, it is assumed that the recipient supports at least the Triple-DES encryption algorithm.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />