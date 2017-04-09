# MimeKit.IO.Filters Namespace
 

The <b>MimeKit.IO.Filters</b> namespace provides filters for use with <a href="T_MimeKit_IO_FilteredStream.htm">MimeKit.IO.FilteredStream</a>.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_IO_Filters_ArmoredFromFilter">ArmoredFromFilter</a></td><td>
A filter that armors lines beginning with "From " by encoding the 'F' with the Quoted-Printable encoding.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_IO_Filters_BestEncodingFilter">BestEncodingFilter</a></td><td>
A filter that can be used to determine the most efficient Content-Transfer-Encoding.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_IO_Filters_CharsetFilter">CharsetFilter</a></td><td>
A charset filter for incrementally converting text streams from one charset encoding to another.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_IO_Filters_DecoderFilter">DecoderFilter</a></td><td>
A filter for decoding MIME content.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_IO_Filters_Dos2UnixFilter">Dos2UnixFilter</a></td><td>
A filter that will convert from Windows/DOS line endings to Unix line endings.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_IO_Filters_EncoderFilter">EncoderFilter</a></td><td>
A filter for encoding MIME content.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_IO_Filters_MimeFilterBase">MimeFilterBase</a></td><td>
A base implementation for MIME filters.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_IO_Filters_PassThroughFilter">PassThroughFilter</a></td><td>
A filter that simply passes data through without any processing.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_IO_Filters_TrailingWhitespaceFilter">TrailingWhitespaceFilter</a></td><td>
A filter for stripping trailing whitespace from lines in a textual stream.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MimeKit_IO_Filters_Unix2DosFilter">Unix2DosFilter</a></td><td>
A filter that will convert from Unix line endings to Windows/DOS line endings.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_MimeKit_IO_Filters_IMimeFilter">IMimeFilter</a></td><td>
An interface for incrementally filtering data.</td></tr></table>&nbsp;
