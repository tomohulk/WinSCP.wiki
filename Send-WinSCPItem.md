<h1 style="text-align: center;"><strong>Send-WinSCPItem</strong></h1>
<h2><strong>Synopsis</strong></h2>
<p style="margin-left: 40px;">Send file(s) to an active WinSCP Session.</p>
<h2><strong>Syntax</strong></h2>
<pre style="margin-left: 40px;">Send-WinSCPItem [-WinSCPSession] &lt;Session&gt; [-Path] &lt;String[]&gt; [[-Destination] &lt;String&gt;] [-Remove] [[-TransferOptions] &lt;TransferOptions&gt;] [&lt;CommonParameters&gt;]
</pre>
<h2><strong>Description</strong></h2>
<p style="margin-left: 40px;">After creating a valid WinSCP Session, this function can be used to send file(s).</p>
<h2><strong>Parameters</strong></h2>
<h3><strong>-WinSCPSession</strong> <em style="font-weight: 100;">&lt;Session&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">A valid open WinSCP.Session, returned from New-WinSCPSession.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>true</td>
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
			<td>true (ByValue)</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>false</td>
		</tr>
	</tbody>
</table>
<h3><strong>-Path</strong> <em style="font-weight: 100;">&lt;String[]&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Full path to local file or directory to upload. Filename in the path can be replaced with Windows wildcard to select multiple files. When file name is omitted (path ends with backslash), all files and subdirectories in the local directory are uploaded.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>true</td>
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
			<td>true (ByPropertyName)</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>false</td>
		</tr>
	</tbody>
</table>
<h3><strong>-Destination</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Full path to upload the file to. When uploading multiple files, the filename in the path should be replaced with ConvertTo-WinSCPEscapedString or omitted (path ends with slash).</p>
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
			<td>/</td>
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
<h3><strong>-Remove</strong> <em style="font-weight: 100;">&lt;SwitchParameter&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">When present, deletes source file(s) after transfer.</p>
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
<h3><strong>-TransferOptions</strong> <em style="font-weight: 100;">&lt;TransferOptions&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Transfer options. Defaults to null, what is equivalent to New-TransferOptions.</p>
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
			<td>(New-Object -TypeName WinSCP.TransferOptions)</td>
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
<p style="margin-left: 40px;"><a href="http://winscp.net/eng/docs/library_session">WinSCP.Session</a></p>
<p style="margin-left: 80px;">
It represents a session and provides methods for manipulating remote files over SFTP, SCP or FTP session.</p>
<p style="margin-left: 40px;"><a href="https://msdn.microsoft.com/en-us/library/system.string(v=vs.110).aspx">System.String</a></p>
<p style="margin-left: 80px;">

Represents text as a series of Unicode characters.</p>
<h2><strong>Outputs</strong></h2>
<p style="margin-left: 40px;"><a href="http://winscp.net/eng/docs/library_transferoperationresult">WinSCP.TransferOperationResult</a></p>
<p style="margin-left: 80px;">
Represents results of transfer operation.</p>
<h2><strong>Notes</strong></h2>
<p style="margin-left: 40px;">If the WinSCPSession is piped into this command, the connection will be closed and the object will be disposed upon completion of the command.</p>
<h2><strong>Examples</strong></h2>
<h3>EXAMPLE 1</h3>
<pre style="margin-left: 40px;">PS C:\&gt; New-WinSCPSession -Credential (New-Object -TypeName System.Managemnet.Automation.PSCredential -ArgumentList $env:USERNAME, (New-Object -TypeName System.Security.SecureString)) -HostName $env:COMPUTERNAME -Protocol Ftp | Send-WinSCPItem -Path &apos;C:\lDir\lFile.txt&apos; -Destination &apos;/rDir/rFile.txt&apos;

Transfers           Failures IsSuccess
---------           -------- ---------
{C:\lDir\lFile.txt} {}       True</pre>
<h3>EXAMPLE 2</h3>
<pre style="margin-left: 40px;">PS C:\&gt; $credential = Get-Credential
PS C:\&gt; $session = New-WinSCPSession -Credential $credential -Hostname &apos;myftphost.org&apos; -SshHostKeyFingerprint &apos;ssh-rsa 1024 xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx&apos;
PS C:\&gt; Send-WinSCPItem -WinSCPSession $session -Path &apos;C:\lDir\lFile.txt&apos; -Destination &apos;/rDir/rFile.txt&apos; -Remove

Transfers           Failures IsSuccess
---------           -------- ---------
{C:\lDir\lFile.txt} {}       True</pre>
<h2><strong>Related links</strong></h2>
<p style="margin-left: 40px;">
	<a href="http://winscp.net/eng/docs/library_session_putfiles">PutFiles Method</a><br />
	<a href="http://dotps1.github.io/WinSCP">Project Home Page</a><br />
</p>