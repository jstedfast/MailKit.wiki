# MimeParser.GetEnumerator Method 
 

Enumerates the messages in the stream.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public IEnumerator<MimeMessage> GetEnumerator()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_blank">IEnumerator</a>(<a href="T_MimeKit_MimeMessage">MimeMessage</a>)<br />The enumerator.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/s793z9y2" target="_blank">IEnumerable(T).GetEnumerator()</a><br />

## Remarks
This is mostly useful when parsing mbox-formatted streams.

## See Also


#### Reference
<a href="T_MimeKit_MimeParser">MimeParser Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />