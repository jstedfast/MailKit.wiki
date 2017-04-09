# Parsing Messages

One of the more common operations that MimeKit is meant for is parsing email messages from arbitrary streams. There are two ways of accomplishing this task.


This topic contains the following sections:
&nbsp;<ul><li><a href="#using-the-load-methods">Using the Load methods</a></li>&nbsp;
<li><a href="#using-mimeparser-directly">Using MimeParser directly</a></li>&nbsp;
<li><a href="#see-also">See Also</a></li></ul>

## Using the Load methods

The easiest way is to use one of the Load methods on <a href="T_MimeKit_MimeMessage">MimeMessage</a>.


**C#**<br />
``` C#
// Load a MimeMessage from a stream
var message = MimeMessage.Load (stream);
```


## Using MimeParser directly

The second way is to use the <a href="T_MimeKit_MimeParser">MimeParser</a> class. For the most part, using the MimeParser directly is not necessary unless you wish to parse a Unix mbox file stream. However, this is how you would do it:


**C#**<br />
``` C#
// Load a MimeMessage from a stream
var parser = new MimeParser (stream, MimeFormat.Entity);
var message = parser.ParseMessage ();
```

For Unix mbox file streams, you would use the parser like this:


**C#**<br />
``` C#
// Load every message from a Unix mbox
var parser = new MimeParser (stream, MimeFormat.Mbox);
while (!parser.IsEndOfStream) {
    var message = parser.ParseMessage ();

    // do something with the message
}
```


## See Also


#### Other Resources
<a href="Creating Messages">Creating Messages</a><br /><a href="Working With Messages">Working with Messages</a><br />