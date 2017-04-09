# MimeVisitor Methods
 

The <a href="T_MimeKit_MimeVisitor">MimeVisitor</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeVisitor_Visit">Visit(MimeEntity)</a></td><td>
Dispatches the entity to one of the more specialized visit methods in this class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeVisitor_Visit_1">Visit(MimeMessage)</a></td><td>
Dispatches the message to one of the more specialized visit methods in this class.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitApplicationPgpEncrypted">VisitApplicationPgpEncrypted</a></td><td>
Visit the application/pgp-encrypted MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitApplicationPgpSignature">VisitApplicationPgpSignature</a></td><td>
Visit the application/pgp-signature MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitApplicationPkcs7Mime">VisitApplicationPkcs7Mime</a></td><td>
Visit the application/pkcs7-mime MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitApplicationPkcs7Signature">VisitApplicationPkcs7Signature</a></td><td>
Visit the application/pkcs7-signature MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitBody">VisitBody</a></td><td>
Visit the body of the message.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitChildren">VisitChildren</a></td><td>
Visit the children of a <a href="T_MimeKit_Multipart">Multipart</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMessage">VisitMessage</a></td><td>
Visit the message contained within a message/rfc822 or message/news MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMessageDeliveryStatus">VisitMessageDeliveryStatus</a></td><td>
Visit the message/delivery-status MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMessageDispositionNotification">VisitMessageDispositionNotification</a></td><td>
Visit the message/disposition-notification MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeVisitor_VisitMessagePart">VisitMessagePart</a></td><td>
Visit the message/rfc822 or message/news MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMessagePartial">VisitMessagePartial</a></td><td>
Visit the message/partial MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMimeEntity">VisitMimeEntity</a></td><td>
Visit the abstract MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMimeMessage">VisitMimeMessage</a></td><td>
Visit the MIME message.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeVisitor_VisitMimePart">VisitMimePart</a></td><td>
Visit the abstract MIME part entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMultipart">VisitMultipart</a></td><td>
Visit the abstract multipart MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeVisitor_VisitMultipartAlternative">VisitMultipartAlternative</a></td><td>
Visit the multipart/alternative MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMultipartEncrypted">VisitMultipartEncrypted</a></td><td>
Visit the multipart/encrypted MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeVisitor_VisitMultipartRelated">VisitMultipartRelated</a></td><td>
Visit the multipart/related MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeVisitor_VisitMultipartReport">VisitMultipartReport</a></td><td>
Visit the multipart/report MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMultipartSigned">VisitMultipartSigned</a></td><td>
Visit the multipart/signed MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeVisitor_VisitTextPart">VisitTextPart</a></td><td>
Visit the text-based MIME part entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeVisitor_VisitTnefPart">VisitTnefPart</a></td><td>
Visit the Microsoft TNEF MIME part entity.</td></tr></table>&nbsp;
<a href="#mimevisitor-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_MimeKit_MimeVisitor">MimeVisitor Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />