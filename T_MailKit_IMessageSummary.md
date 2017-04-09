# IMessageSummary Interface
 

A summary of a message.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public interface IMessageSummary
```

The IMessageSummary type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_IMessageSummary_Attachments">Attachments</a></td><td>
Gets the attachments.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_Body">Body</a></td><td>
Gets the body structure of the message, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_BodyParts">BodyParts</a></td><td>
Gets the body parts of the message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_Date">Date</a></td><td>
Gets the Date header value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_Envelope">Envelope</a></td><td>
Gets the envelope of the message, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_Fields">Fields</a></td><td>
Get a bitmask of fields that have been populated.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_Flags">Flags</a></td><td>
Gets the message flags, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_GMailLabels">GMailLabels</a></td><td>
Gets the list of GMail labels, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_GMailMessageId">GMailMessageId</a></td><td>
Gets the GMail message identifier, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_GMailThreadId">GMailThreadId</a></td><td>
Gets the GMail thread identifier, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_Headers">Headers</a></td><td>
Gets the list of headers, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_HtmlBody">HtmlBody</a></td><td>
Gets the html body part of the message if it exists.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_Index">Index</a></td><td>
Gets the index of the message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_InternalDate">InternalDate</a></td><td>
Gets the internal date of the message, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_IsReply">IsReply</a></td><td>
Gets whether or not the message is a reply.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_ModSeq">ModSeq</a></td><td>
Gets the mod-sequence value for the message, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_NormalizedSubject">NormalizedSubject</a></td><td>
Gets the normalized subject.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_References">References</a></td><td>
Gets the message-ids that the message references, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_Size">Size</a></td><td>
Gets the size of the message, in bytes, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MailKit_IMessageSummary_TextBody">TextBody</a></td><td>
Gets the text body part of the message if it exists.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_UniqueId">UniqueId</a></td><td>
Gets the unique identifier of the message, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_IMessageSummary_UserFlags">UserFlags</a></td><td>
Gets the user-defined message flags, if available.</td></tr></table>&nbsp;
<a href="#imessagesummary-interface">Back to Top</a>

## Remarks
A IMessageSummary is returned by <a href="M_MailKit_IMailFolder_Fetch_2">Fetch(IList(UniqueId), MessageSummaryItems, CancellationToken)</a>. The properties of the IMessageSummary that will be available depend on the <a href="T_MailKit_MessageSummaryItems">MessageSummaryItems</a> passed to the aformentioned method.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />