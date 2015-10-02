<h1 style="text-align: center;"><strong>Get-WinSCPItemChecksum</strong></h1>
<h2><strong>Synopsis</strong></h2>
<p style="margin-left: 40px;">Calculates a checksum of a remote file.</p>
<h2><strong>Syntax</strong></h2>
<pre style="margin-left: 40px;">Get-WinSCPItemChecksum [-WinSCPSession] &lt;Session&gt; [-Algorithm] &lt;String&gt; [-Path] &lt;String[]&gt; [&lt;CommonParameters&gt;]
</pre>
<h2><strong>Description</strong></h2>
<p style="margin-left: 40px;">Use IANA Algorithm to retrieve the checksum of a remote file.</p>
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
<h3><strong>-Algorithm</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">A name of a checksum algorithm to use. Use IANA name of algorithm or use a name of any proprietary algorithm the server supports (with SFTP protocol only). Commonly supported algorithms are sha-1 and md5.</p>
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
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>false</td>
		</tr>
	</tbody>
</table>
<h3><strong>-Path</strong> <em style="font-weight: 100;">&lt;String[]&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">A full path to a remote file to calculate a checksum for.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>true</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>2</td>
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
<p style="margin-left: 40px;"><a href="https://msdn.microsoft.com/en-us/library/system.array(v=vs.110).aspx">System.Array</a></p>
<p style="margin-left: 80px;">
Provides methods for creating, manipulating, searching, and sorting arrays, thereby serving as the base class for all arrays in the common language runtime.</p>
<h2><strong>Notes</strong></h2>
<p style="margin-left: 40px;">If the WinSCPSession is piped into this command, the connection will be closed and the object will be disposed upon completion of the command.</p>
<h2><strong>Examples</strong></h2>
<h3>EXAMPLE 1</h3>
<pre style="margin-left: 40px;">PS C:\&gt; New-WinSCPSession -Credential (New-Object -TypeName System.Managemnet.Automation.PSCredential -ArgumentList $env:USERNAME, (New-Object -TypeName System.Security.SecureString)) -Hostname &apos;myftphost.org&apos; -Protocol Ftp | Get-WinSCPItemChecksum -Algorithm &apos;sha-1&apos; -Path &apos;/rDir/file.txt&apos;</pre>
<h2><strong>Related links</strong></h2>
<p style="margin-left: 40px;">
	<a href="http://winscp.net/eng/docs/library_session_calculatefilechecksum">CalculateFileChecksum Method</a><br />
	<a href="http://dotps1.github.io/WinSCP">Project Home Page</a><br />
</p>