<h1 style="text-align: center;"><strong>New-WinSCPTransferOption</strong></h1>
<h2><strong>Synopsis</strong></h2>
<p style="margin-left: 40px;">Sets options for file transfers.</p>
<h2><strong>Syntax</strong></h2>
<pre style="margin-left: 40px;">New-WinSCPTransferOption [[-FileMask] &lt;String&gt;] [[-FilePermissions] &lt;FilePermissions&gt;] [-PreserveTimeStamp] [[-State] &lt;TransferResumeSupportState&gt;] [[-Threshold] &lt;Int32&gt;] [[-SpeedLimit] &lt;Int32&gt;] [[-TransferMode] &lt;TransferMode&gt;] [-WhatIf] [-Confirm] [&lt;CommonParameters&gt;]
</pre>
<h2><strong>Description</strong></h2>
<p style="margin-left: 40px;">Sets available options for file transfers between the client and server.</p>
<h2><strong>Parameters</strong></h2>
<h3><strong>-FileMask</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">http://winscp.net/eng/docs/file_mask</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>0</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>false</td>
		</tr>
	</tbody>
</table>
<h3><strong>-FilePermissions</strong> <em style="font-weight: 100;">&lt;FilePermissions&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Permissions to applied to a remote file (used for uploads only).</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>1</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>false</td>
		</tr>
	</tbody>
</table>
<h3><strong>-PreserveTimeStamp</strong> <em style="font-weight: 100;">&lt;SwitchParameter&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Preserve timestamp (set last write time of destination file to that of source file). Defaults to true.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>named</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>false</td>
		</tr>
	</tbody>
</table>
<h3><strong>-State</strong> <em style="font-weight: 100;">&lt;TransferResumeSupportState&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Sets what files will be transferred with resume support/to temporary filename. Use TransferResumeSupportState.Default for built-in default (currently all files above 100 KB), TransferResumeSupportState.On for all files, TransferResumeSupportState.Off for no file (turn off) or TransferResumeSupportState.Smart for all files above threshold (see Threshold).</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>2</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>(New-Object -TypeName WinSCP.TransferResumeSupportState)</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>false</td>
		</tr>
	</tbody>
</table>
<h3><strong>-Threshold</strong> <em style="font-weight: 100;">&lt;Int32&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Threshold (in KB) for State.Smart mode.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>3</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>100</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>false</td>
		</tr>
	</tbody>
</table>
<h3><strong>-SpeedLimit</strong> <em style="font-weight: 100;">&lt;Int32&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Limit transfer speed (in KB/s).</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>4</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>0</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>false</td>
		</tr>
	</tbody>
</table>
<h3><strong>-TransferMode</strong> <em style="font-weight: 100;">&lt;TransferMode&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Possible values are TransferMode.Binary (default), TransferMode.Ascii and TransferMode.Automatic (based on file extension).</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>5</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>(New-Object -TypeName WinSCP.TransferMode)</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>false</td>
		</tr>
	</tbody>
</table>
<h3><strong>-WhatIf</strong> <em style="font-weight: 100;">&lt;SwitchParameter&gt;</em></h3>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>named</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>false</td>
		</tr>
	</tbody>
</table>
<h3><strong>-Confirm</strong> <em style="font-weight: 100;">&lt;SwitchParameter&gt;</em></h3>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>named</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>false</td>
		</tr>
	</tbody>
</table>
<h3>&lt;CommonParameters&gt;</h3>
<p style="margin-left: 40px;">This cmdlet supports the common parameters: Verbose, Debug,<br />
ErrorAction, ErrorVariable, WarningAction, WarningVariable,<br />
OutBuffer, PipelineVariable, and OutVariable. For more information, see<br />
about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>).</p>
<h2><strong>Inputs</strong></h2>
<p style="margin-left: 40px;">None</p>
<p style="margin-left: 80px;"></p>
<h2><strong>Outputs</strong></h2>
<p style="margin-left: 40px;"><a href="http://winscp.net/eng/docs/library_transferoptions">WinSCP.TransferOptions</a></p>
<p style="margin-left: 80px;">
Defines options for file transfers.</p>
<h2><strong>Notes</strong></h2>
<p style="margin-left: 40px;">New-WinSCPTransferOption is equivalent to New-Object -TypeName WinSCP.TransferOptions.</p>
<h2><strong>Examples</strong></h2>
<h3>EXAMPLE 1</h3>
<pre style="margin-left: 40px;">PS C:\&gt; New-WinSCPTransferOption -PreserveTimeStamp:$false -TransferMode Binary

PreserveTimestamp : False
FilePermissions   : 
TransferMode      : Binary
FileMask          : 
ResumeSupport     : default
SpeedLimit        : 0</pre>
<h3>EXAMPLE 2</h3>
<pre style="margin-left: 40px;">PS C:\&gt; New-WinSCPTransferOption -FilePermissions (New-WinSCPItemPermission -GroupExecute -OtherRead)

PreserveTimestamp : True
FilePermissions   : -----xr--
TransferMode      : Binary
FileMask          :
ResumeSupport     : default
SpeedLimit        : 0</pre>
<h2><strong>Related links</strong></h2>
<p style="margin-left: 40px;">
	<a href="http://winscp.net/eng/docs/library_transferoptions">TransferOption Class</a><br />
	<a href="http://dotps1.github.io/WinSCP">Project Home Page</a><br />
</p>