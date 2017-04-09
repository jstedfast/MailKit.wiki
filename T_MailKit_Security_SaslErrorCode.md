# SaslErrorCode Enumeration
 

An enumeration of the possible error codes that may be reported by a <a href="T_MailKit_Security_SaslException">SaslException</a>.

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public enum SaslErrorCode
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MailKit.Security.SaslErrorCode.ChallengeTooLong">**ChallengeTooLong**</td><td>0</td><td>The server's challenge was too long.</td></tr><tr><td /><td target="F:MailKit.Security.SaslErrorCode.IncompleteChallenge">**IncompleteChallenge**</td><td>1</td><td>The server's response contained an incomplete challenge.</td></tr><tr><td /><td target="F:MailKit.Security.SaslErrorCode.InvalidChallenge">**InvalidChallenge**</td><td>2</td><td>The server's challenge was invalid.</td></tr><tr><td /><td target="F:MailKit.Security.SaslErrorCode.MissingChallenge">**MissingChallenge**</td><td>3</td><td>The server's response did not contain a challenge.</td></tr><tr><td /><td target="F:MailKit.Security.SaslErrorCode.IncorrectHash">**IncorrectHash**</td><td>4</td><td>The server's challenge contained an incorrect hash.</td></tr></table>

## Remarks
An enumeration of the possible error codes that may be reported by a <a href="T_MailKit_Security_SaslException">SaslException</a>.

## See Also


#### Reference
<a href="N_MailKit_Security">MailKit.Security Namespace</a><br />