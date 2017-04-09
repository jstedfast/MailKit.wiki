# ITransferProgress.Report Method (Int64, Int64)
 

Report the progress of the transfer operation.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
void Report(
	long bytesTransferred,
	long totalSize
)
```


#### Parameters
&nbsp;<dl><dt>bytesTransferred</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The number of bytes transferred.</dd><dt>totalSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The total size, in bytes, of the message, part, or stream being transferred.</dd></dl>

## Remarks

Reports the progress of the transfer operation.

This method is only used if the operation knows the size of the message, part, or stream being transferred without doing extra work to calculate it.


## See Also


#### Reference
<a href="T_MailKit_ITransferProgress">ITransferProgress Interface</a><br /><a href="Overload_MailKit_ITransferProgress_Report">Report Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />