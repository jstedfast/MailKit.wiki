# MimeMessage.Sign Method (FormatOptions, DkimSigner, IList(String), DkimCanonicalizationAlgorithm, DkimCanonicalizationAlgorithm)
 

Digitally sign the message using a DomainKeys Identified Mail (DKIM) signature.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Sign(
	FormatOptions options,
	DkimSigner signer,
	IList<string> headers,
	DkimCanonicalizationAlgorithm headerCanonicalizationAlgorithm = DkimCanonicalizationAlgorithm.Simple,
	DkimCanonicalizationAlgorithm bodyCanonicalizationAlgorithm = DkimCanonicalizationAlgorithm.Simple
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_FormatOptions">MimeKit.FormatOptions</a><br />The formatting options.</dd><dt>signer</dt><dd>Type: <a href="T_MimeKit_Cryptography_DkimSigner">MimeKit.Cryptography.DkimSigner</a><br />The DKIM signer.</dd><dt>headers</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The list of header fields to sign.</dd><dt>headerCanonicalizationAlgorithm (Optional)</dt><dd>Type: <a href="T_MimeKit_Cryptography_DkimCanonicalizationAlgorithm">MimeKit.Cryptography.DkimCanonicalizationAlgorithm</a><br />The header canonicalization algorithm.</dd><dt>bodyCanonicalizationAlgorithm (Optional)</dt><dd>Type: <a href="T_MimeKit_Cryptography_DkimCanonicalizationAlgorithm">MimeKit.Cryptography.DkimCanonicalizationAlgorithm</a><br />The body canonicalization algorithm.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*signer* is `null`.

-or-

*headers* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*headers* does not contain the 'From' header.

-or-

*headers* contains one or more of the following headers: Return-Path, Received, Comments, Keywords, Bcc, Resent-Bcc, or DKIM-Signature.</td></tr></table>

## Remarks
Digitally signs the message using a DomainKeys Identified Mail (DKIM) signature.

## Examples

**C#**<br />
``` C#
public static void DkimSign (MimeMessage message)
{
    var headers = new HeaderId[] { HeaderId.From, HeaderId.Subject, HeaderId.Date };
    var headerAlgorithm = DkimCanonicalizationAlgorithm.Simple;
    var bodyAlgorithm = DkimCanonicalizationAlgorithm.Simple;
    var signer = new DkimSigner ("privatekey.pem") {
        SignatureAlgorithm = DkimSignatureAlgorithm.RsaSha1,
        AgentOrUserIdentifier = "@eng.example.com",
        QueryMethod = "dns/txt",
    };

    // Prepare the message body to be sent over a 7bit transport (such as older versions of SMTP).
    // Note: If the SMTP server you will be sending the message over supports the 8BITMIME extension,
    // then you can use `EncodingConstraint.EightBit` instead.
    message.Prepare (EncodingConstraint.SevenBit);

    message.Sign (signer, headers, headerAlgorithm, bodyAlgorithm);
}
```


## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="Overload_MimeKit_MimeMessage_Sign">Sign Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />