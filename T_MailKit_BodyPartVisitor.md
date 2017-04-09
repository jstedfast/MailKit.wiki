# BodyPartVisitor Class
 

Represents a visitor for a tree of MIME body parts.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MailKit.BodyPartVisitor<br />
**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public abstract class BodyPartVisitor
```

The BodyPartVisitor type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_BodyPartVisitor__ctor">BodyPartVisitor</a></td><td>
Initializes a new instance of the BodyPartVisitor class</td></tr></table>&nbsp;
<a href="#bodypartvisitor-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_BodyPartVisitor_Visit">Visit</a></td><td>
Dispatches the entity to one of the more specialized visit methods in this class.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_BodyPartVisitor_VisitBodyPart">VisitBodyPart</a></td><td>
Visit the abstract MIME body part.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_BodyPartVisitor_VisitBodyPartBasic">VisitBodyPartBasic</a></td><td>
Visit the basic MIME body part.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_BodyPartVisitor_VisitBodyPartMessage">VisitBodyPartMessage</a></td><td>
Visit the message/rfc822 or message/news MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_BodyPartVisitor_VisitBodyPartMultipart">VisitBodyPartMultipart</a></td><td>
Visit the abstract multipart MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_BodyPartVisitor_VisitBodyPartText">VisitBodyPartText</a></td><td>
Visit the text-based MIME part entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_BodyPartVisitor_VisitChildren">VisitChildren</a></td><td>
Visit the children of a <a href="T_MailKit_BodyPartMultipart">BodyPartMultipart</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_BodyPartVisitor_VisitMessage">VisitMessage</a></td><td>
Visit the message contained within a message/rfc822 or message/news MIME entity.</td></tr></table>&nbsp;
<a href="#bodypartvisitor-class">Back to Top</a>

## Remarks
This class is designed to be inherited to create more specialized classes whose functionality requires traversing, examining or copying a tree of MIME body parts.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />