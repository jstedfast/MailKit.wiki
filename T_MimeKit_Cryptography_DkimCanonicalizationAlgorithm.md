# DkimCanonicalizationAlgorithm Enumeration
 

A DKIM canonicalization algorithm.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public enum DkimCanonicalizationAlgorithm
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.Cryptography.DkimCanonicalizationAlgorithm.Simple">**Simple**</td><td>0</td><td>The simple canonicalization algorithm tolerates almost no modification by mail servers while the message is in-transit.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.DkimCanonicalizationAlgorithm.Relaxed">**Relaxed**</td><td>1</td><td>The relaxed canonicalization algorithm tolerates common modifications by mail servers while the message is in-transit such as whitespace replacement and header field line rewrapping.</td></tr></table>

## Remarks

Empirical evidence demonstrates that some mail servers and relay systems modify email in transit, potentially invalidating a signature. There are two competing perspectives on such modifications. For most signers, mild modification of email is immaterial to the authentication status of the email. For such signers, a canonicalization algorithm that survives modest in-transit modification is preferred.

Other signers demand that any modification of the email, however minor, result in a signature verification failure. These signers prefer a canonicalization algorithm that does not tolerate in-transit modification of the signed email.


## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />