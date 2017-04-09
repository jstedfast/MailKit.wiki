# MimeMessage.MimeVersion Property 
 

Gets or sets the MIME-Version.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Version MimeVersion { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/hdxyt63s" target="_blank">Version</a><br />The MIME version.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*value* is `null`.</td></tr></table>

## Remarks
The MIME-Version header specifies the version of the MIME specification that the message was created for.

## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />