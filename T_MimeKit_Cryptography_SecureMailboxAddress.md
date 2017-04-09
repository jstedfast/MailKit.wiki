# SecureMailboxAddress Class
 

A secure mailbox address which includes a fingerprint for a certificate.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_InternetAddress">MimeKit.InternetAddress</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_MailboxAddress">MimeKit.MailboxAddress</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.Cryptography.SecureMailboxAddress<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class SecureMailboxAddress : MailboxAddress
```

The SecureMailboxAddress type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMailboxAddress__ctor_2">SecureMailboxAddress(String, String)</a></td><td>
Initializes a new instance of the SecureMailboxAddress class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMailboxAddress__ctor">SecureMailboxAddress(IEnumerable(String), String, String)</a></td><td>
Initializes a new instance of the SecureMailboxAddress class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMailboxAddress__ctor_3">SecureMailboxAddress(String, String, String)</a></td><td>
Initializes a new instance of the SecureMailboxAddress class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMailboxAddress__ctor_1">SecureMailboxAddress(String, IEnumerable(String), String, String)</a></td><td>
Initializes a new instance of the SecureMailboxAddress class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMailboxAddress__ctor_5">SecureMailboxAddress(Encoding, String, String, String)</a></td><td>
Initializes a new instance of the SecureMailboxAddress class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Cryptography_SecureMailboxAddress__ctor_4">SecureMailboxAddress(Encoding, String, IEnumerable(String), String, String)</a></td><td>
Initializes a new instance of the SecureMailboxAddress class.</td></tr></table>&nbsp;
<a href="#securemailboxaddress-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MailboxAddress_Address">Address</a></td><td>
Gets or sets the mailbox address.
 (Inherited from <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_InternetAddress_Encoding">Encoding</a></td><td>
Gets or sets the character encoding to use when encoding the name of the address.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Cryptography_SecureMailboxAddress_Fingerprint">Fingerprint</a></td><td>
Gets the fingerprint of the certificate and/or key to use for signing or encrypting.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MailboxAddress_IsInternational">IsInternational</a></td><td>
Gets whether or not the address is an international address.
 (Inherited from <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_InternetAddress_Name">Name</a></td><td>
Gets or sets the display name of the address.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MailboxAddress_Route">Route</a></td><td>
Gets the mailbox route.
 (Inherited from <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.)</td></tr></table>&nbsp;
<a href="#securemailboxaddress-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MailboxAddress_Clone">Clone</a></td><td>
Clone the mailbox address.
 (Inherited from <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_CompareTo">CompareTo</a></td><td>
Compares two internet addresses.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals(Object)</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MailboxAddress_Equals">Equals(InternetAddress)</a></td><td>
Determines whether the specified <a href="T_MimeKit_MailboxAddress">MailboxAddress</a> is equal to the current <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.
 (Inherited from <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_InternetAddress_OnChanged">OnChanged</a></td><td>
Raises the internal changed event used by <a href="T_MimeKit_MimeMessage">MimeMessage</a> to keep headers in sync.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_ToString">ToString()</a></td><td>
Returns a string representation of a <a href="T_MimeKit_InternetAddress">InternetAddress</a> suitable for display.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_ToString_2">ToString(Boolean)</a></td><td>
Returns a string representation of the <a href="T_MimeKit_InternetAddress">InternetAddress</a>, optionally encoding it for transport.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MailboxAddress_ToString">ToString(FormatOptions, Boolean)</a></td><td>
Returns a string representation of the <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>, optionally encoding it for transport.
 (Inherited from <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.)</td></tr></table>&nbsp;
<a href="#securemailboxaddress-class">Back to Top</a>

## Remarks

When signing or encrypting a message, it is necessary to look up the X.509 certificate in order to do the actual sign or encrypt operation. One way of accomplishing this is to use the email address of sender or recipient as a unique identifier. However, a better approach is to use the fingerprint (or 'thumbprint' in Microsoft parlance) of the user's certificate.


## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />