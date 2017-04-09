# MimeEntity.OnHeadersChanged Method 
 

Called when the headers change in some way.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected virtual void OnHeadersChanged(
	HeaderListChangedAction action,
	Header header
)
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="T_MimeKit_HeaderListChangedAction">MimeKit.HeaderListChangedAction</a><br />The type of change.</dd><dt>header</dt><dd>Type: <a href="T_MimeKit_Header">MimeKit.Header</a><br />The header being added, changed or removed.</dd></dl>

## Remarks

Whenever a header is added, changed, or removed, this method will be called in order to allow custom <a href="T_MimeKit_MimeEntity">MimeEntity</a> subclasses to update their state.

Overrides of this method should call the base method so that their superclass may also update its own state.


## See Also


#### Reference
<a href="T_MimeKit_MimeEntity">MimeEntity Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />