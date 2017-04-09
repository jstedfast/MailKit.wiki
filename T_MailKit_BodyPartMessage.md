# BodyPartMessage Class
 

A message/rfc822 body part.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MailKit_BodyPart">MailKit.BodyPart</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_BodyPartBasic">MailKit.BodyPartBasic</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MailKit.BodyPartMessage<br />
**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public class BodyPartMessage : BodyPartBasic
```

The BodyPartMessage type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_BodyPartMessage__ctor">BodyPartMessage</a></td><td>
Initializes a new instance of the BodyPartMessage class.</td></tr></table>&nbsp;
<a href="#bodypartmessage-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_BodyPartMessage_Body">Body</a></td><td>
Gets the body structure of the message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_BodyPartBasic_ContentDescription">ContentDescription</a></td><td>
Gets the Content-Description of the body part, if available.
 (Inherited from <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_BodyPartBasic_ContentDisposition">ContentDisposition</a></td><td>
Gets the Content-Disposition of the body part, if available.
 (Inherited from <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_BodyPartBasic_ContentId">ContentId</a></td><td>
Gets the Content-Id of the body part, if available.
 (Inherited from <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_BodyPartBasic_ContentLanguage">ContentLanguage</a></td><td>
Gets the Content-Language of the body part, if available.
 (Inherited from <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_BodyPartBasic_ContentLocation">ContentLocation</a></td><td>
Gets the Content-Location of the body part, if available.
 (Inherited from <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_BodyPartBasic_ContentMd5">ContentMd5</a></td><td>
Gets the MD5 hash of the content, if available.
 (Inherited from <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_BodyPartBasic_ContentTransferEncoding">ContentTransferEncoding</a></td><td>
Gets the Content-Transfer-Encoding of the body part.
 (Inherited from <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_BodyPart_ContentType">ContentType</a></td><td>
Gets the Content-Type of the body part.
 (Inherited from <a href="T_MailKit_BodyPart">BodyPart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_BodyPartMessage_Envelope">Envelope</a></td><td>
Gets the envelope of the message, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_BodyPartBasic_FileName">FileName</a></td><td>
Get the name of the file.
 (Inherited from <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_BodyPartBasic_IsAttachment">IsAttachment</a></td><td>
Determines whether or not the body part is an attachment.
 (Inherited from <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_BodyPartMessage_Lines">Lines</a></td><td>
Gets the length of the message, in lines.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_BodyPartBasic_Octets">Octets</a></td><td>
Gets the size of the body part, in bytes.
 (Inherited from <a href="T_MailKit_BodyPartBasic">BodyPartBasic</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_BodyPart_PartSpecifier">PartSpecifier</a></td><td>
Gets the part specifier.
 (Inherited from <a href="T_MailKit_BodyPart">BodyPart</a>.)</td></tr></table>&nbsp;
<a href="#bodypartmessage-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_BodyPartMessage_Accept">Accept</a></td><td>
Dispatches to the specific visit method for this MIME body part.
 (Overrides <a href="M_MailKit_BodyPartBasic_Accept">BodyPartBasic.Accept(BodyPartVisitor)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_BodyPartMessage_Encode">Encode</a></td><td>
Encodes the <a href="T_MailKit_BodyPart">BodyPart</a> into the <a href="http://msdn2.microsoft.com/en-us/library/y9sxk6fy" target="_blank">StringBuilder</a>.
 (Overrides <a href="M_MailKit_BodyPartBasic_Encode">BodyPartBasic.Encode(StringBuilder)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_BodyPart_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current <a href="T_MailKit_BodyPart">BodyPart</a>.
 (Inherited from <a href="T_MailKit_BodyPart">BodyPart</a>.)</td></tr></table>&nbsp;
<a href="#bodypartmessage-class">Back to Top</a>

## Remarks
Represents a message/rfc822 body part.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />