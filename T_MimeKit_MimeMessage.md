# MimeMessage Class
 

A MIME message.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.MimeMessage<br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class MimeMessage
```

The MimeMessage type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage__ctor">MimeMessage()</a></td><td>
Initializes a new instance of the MimeMessage class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage__ctor_2">MimeMessage(Object[])</a></td><td>
Initializes a new instance of the MimeMessage class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage__ctor_1">MimeMessage(IEnumerable(InternetAddress), IEnumerable(InternetAddress), String, MimeEntity)</a></td><td>
Initializes a new instance of the MimeMessage class.</td></tr></table>&nbsp;
<a href="#mimemessage-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MimeKit_MimeMessage_Attachments">Attachments</a></td><td>
Gets the attachments.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_Bcc">Bcc</a></td><td>
Gets the list of addresses in the Bcc header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_Body">Body</a></td><td>
Gets or sets the body of the message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MimeKit_MimeMessage_BodyParts">BodyParts</a></td><td>
Gets the body parts of the message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_Cc">Cc</a></td><td>
Gets the list of addresses in the Cc header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_Date">Date</a></td><td>
Gets or sets the date of the message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_From">From</a></td><td>
Gets the list of addresses in the From header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_Headers">Headers</a></td><td>
Gets the list of headers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_HtmlBody">HtmlBody</a></td><td>
Gets the html body of the message if it exists.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_Importance">Importance</a></td><td>
Get or set the value of the Importance header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_InReplyTo">InReplyTo</a></td><td>
Gets or sets the Message-Id that this message is in reply to.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_MessageId">MessageId</a></td><td>
Gets or sets the message identifier.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_MimeVersion">MimeVersion</a></td><td>
Gets or sets the MIME-Version.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_Priority">Priority</a></td><td>
Get or set the value of the Priority header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_References">References</a></td><td>
Gets or sets the list of references to other messages.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_ReplyTo">ReplyTo</a></td><td>
Gets the list of addresses in the Reply-To header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_ResentBcc">ResentBcc</a></td><td>
Gets the list of addresses in the Resent-Bcc header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_ResentCc">ResentCc</a></td><td>
Gets the list of addresses in the Resent-Cc header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_ResentDate">ResentDate</a></td><td>
Gets or sets the Resent-Date of the message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_ResentFrom">ResentFrom</a></td><td>
Gets the list of addresses in the Resent-From header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_ResentMessageId">ResentMessageId</a></td><td>
Gets or sets the Resent-Message-Id header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_ResentReplyTo">ResentReplyTo</a></td><td>
Gets the list of addresses in the Resent-Reply-To header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_ResentSender">ResentSender</a></td><td>
Gets or sets the address in the Resent-Sender header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_ResentTo">ResentTo</a></td><td>
Gets the list of addresses in the Resent-To header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_Sender">Sender</a></td><td>
Gets or sets the address in the Sender header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_Subject">Subject</a></td><td>
Gets or sets the subject of the message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_TextBody">TextBody</a></td><td>
Gets the text body of the message if it exists.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_To">To</a></td><td>
Gets the list of addresses in the To header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeMessage_XPriority">XPriority</a></td><td>
Get or set the value of the X-Priority header.</td></tr></table>&nbsp;
<a href="#mimemessage-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_Accept">Accept</a></td><td>
Dispatches to the specific visit method for this MIME message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_CreateFromMailMessage">CreateFromMailMessage</a></td><td>
Creates a new MimeMessage from a <a href="http://msdn2.microsoft.com/en-us/library/8t22a8ww" target="_blank">MailMessage</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_Encrypt">Encrypt</a></td><td>
Encrypt the message to the sender and all of the recipients using the specified cryptography context.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_GetTextBody">GetTextBody</a></td><td>
Gets the text body in the specified format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_Load_4">Load(Stream, CancellationToken)</a></td><td>
Load a MimeMessage from the specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_Load_5">Load(String, CancellationToken)</a></td><td>
Load a MimeMessage from the specified file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_Load_3">Load(Stream, Boolean, CancellationToken)</a></td><td>
Load a MimeMessage from the specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_Load_1">Load(ParserOptions, Stream, CancellationToken)</a></td><td>
Load a MimeMessage from the specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_Load_2">Load(ParserOptions, String, CancellationToken)</a></td><td>
Load a MimeMessage from the specified file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_Load">Load(ParserOptions, Stream, Boolean, CancellationToken)</a></td><td>
Load a MimeMessage from the specified stream.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_Prepare">Prepare</a></td><td>
Prepare the message for transport using the specified encoding constraints.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_Sign">Sign(CryptographyContext)</a></td><td>
Sign the message using the specified cryptography context and the SHA-1 digest algorithm.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_Sign_1">Sign(CryptographyContext, DigestAlgorithm)</a></td><td>
Sign the message using the specified cryptography context and digest algorithm.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeMessage_Sign_2">Sign(DkimSigner, IList(HeaderId), DkimCanonicalizationAlgorithm, DkimCanonicalizationAlgorithm)</a></td><td>
Digitally sign the message using a DomainKeys Identified Mail (DKIM) signature.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeMessage_Sign_3">Sign(DkimSigner, IList(String), DkimCanonicalizationAlgorithm, DkimCanonicalizationAlgorithm)</a></td><td>
Digitally sign the message using a DomainKeys Identified Mail (DKIM) signature.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeMessage_Sign_4">Sign(FormatOptions, DkimSigner, IList(HeaderId), DkimCanonicalizationAlgorithm, DkimCanonicalizationAlgorithm)</a></td><td>
Digitally sign the message using a DomainKeys Identified Mail (DKIM) signature.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeMessage_Sign_5">Sign(FormatOptions, DkimSigner, IList(String), DkimCanonicalizationAlgorithm, DkimCanonicalizationAlgorithm)</a></td><td>
Digitally sign the message using a DomainKeys Identified Mail (DKIM) signature.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_SignAndEncrypt">SignAndEncrypt(CryptographyContext)</a></td><td>
Sign and encrypt the message to the sender and all of the recipients using the specified cryptography context and the SHA-1 digest algorithm.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_SignAndEncrypt_1">SignAndEncrypt(CryptographyContext, DigestAlgorithm)</a></td><td>
Sign and encrypt the message to the sender and all of the recipients using the specified cryptography context and the specified digest algorithm.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current MimeMessage.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeMessage_Verify_1">Verify(Header, IDkimPublicKeyLocator, CancellationToken)</a></td><td>
Verify the specified DKIM-Signature header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeMessage_Verify">Verify(FormatOptions, Header, IDkimPublicKeyLocator, CancellationToken)</a></td><td>
Verify the specified DKIM-Signature header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_WriteTo_2">WriteTo(Stream, CancellationToken)</a></td><td>
Writes the message to the specified output stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_WriteTo_3">WriteTo(String, CancellationToken)</a></td><td>
Writes the message to the specified file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_WriteTo">WriteTo(FormatOptions, Stream, CancellationToken)</a></td><td>
Writes the message to the specified output stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeMessage_WriteTo_1">WriteTo(FormatOptions, String, CancellationToken)</a></td><td>
Writes the message to the specified file.</td></tr></table>&nbsp;
<a href="#mimemessage-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MimeMessage_op_Explicit">Explicit(MailMessage to MimeMessage)</a></td><td>
Explicit cast to convert a <a href="http://msdn2.microsoft.com/en-us/library/8t22a8ww" target="_blank">MailMessage</a> to a MimeMessage.</td></tr></table>&nbsp;
<a href="#mimemessage-class">Back to Top</a>

## Remarks

A message consists of header fields and, optionally, a body.

The body of the message can either be plain text or it can be a tree of MIME entities such as a text/plain MIME part and a collection of file attachments.


## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />