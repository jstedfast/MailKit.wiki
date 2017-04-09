# CmsRecipient.EncryptionAlgorithms Property 
 

Gets or sets the known S/MIME encryption capabilities of the recipient's mail client, in their preferred order.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public EncryptionAlgorithm[] EncryptionAlgorithms { get; set; }
```


#### Property Value
Type: <a href="T_MimeKit_Cryptography_EncryptionAlgorithm">EncryptionAlgorithm</a>[]<br />The encryption algorithms.

## Remarks
Provides the <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a> with an array of encryption algorithms that are known to be supported by the recpipient's client software and should be in the recipient's order of preference.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CmsRecipient">CmsRecipient Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />