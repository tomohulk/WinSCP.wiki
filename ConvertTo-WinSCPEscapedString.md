<h1 style="text-align: center;"><strong>ConvertTo-WinSCPEscapedString</strong></h1>
<h2><strong>Synopsis</strong></h2>
<p style="margin-left: 40px;">Converts the special characters in string.</p>
<h2><strong>Syntax</strong></h2>
<pre style="margin-left: 40px;">ConvertTo-WinSCPEscapedString [-FileMask] &lt;String&gt; [-InformationAction &lt;ActionPreference&gt;] [-InformationVariable &lt;String&gt;] [&lt;CommonParameters&gt;]
</pre>
<h2><strong>Description</strong></h2>
<p style="margin-left: 40px;">Escapes special characters so they are not misinterpreted as wildcards or other special characters.</p>
<h2><strong>Parameters</strong></h2>
<h3><strong>-FileMask</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">File path to convert.</p>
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
<h3>&lt;CommonParameters&gt;</h3>
<p style="margin-left: 40px;">This cmdlet supports the common parameters: Verbose, Debug,<br />
ErrorAction, ErrorVariable, WarningAction, WarningVariable,<br />
OutBuffer, PipelineVariable, and OutVariable. For more information, see<br />
about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>).</p>
<h2><strong>Inputs</strong></h2>
<p style="margin-left: 40px;"><a href="https://msdn.microsoft.com/en-us/library/system.string(v=vs.110).aspx">System.String</a></p>
<p style="margin-left: 80px;">
Represents text as a series of Unicode characters.</p>
<h2><strong>Outputs</strong></h2>
<p style="margin-left: 40px;"><a href="https://msdn.microsoft.com/en-us/library/system.string(v=vs.110).aspx">System.String</a></p>
<p style="margin-left: 80px;">
Represents text as a series of Unicode characters.</p>
<h2><strong>Notes</strong></h2>
<p style="margin-left: 40px;">Useful with Send-WinSCPItem, Receive-WinSCPItem, Remove-WinSCPItem cmdlets.</p>
<h2><strong>Examples</strong></h2>
<h3>EXAMPLE 1</h3>
<pre style="margin-left: 40px;">PS C:\&gt; ConvertTo-WinSCPEscapedString -FileMask &apos;FileWithA*InName.txt&apos;

FileWithA[*]InName.txt</pre>
<h3>EXAMPLE 2</h3>
<pre style="margin-left: 40px;">PS C:\&gt; $session = New-WinSCPSession -Hostname &apos;myftphost.org&apos; -UserName &apos;ftpuser&apos; -Password &apos;FtpUserPword&apos; -SshHostKeyFingerprint &apos;ssh-rsa 1024 xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx&apos;
PS C:\&gt; $fileName = ConvertTo-WinSCPEscapedString -FileMask &apos;FileWithA*InName.txt&apos;
PS C:\&gt; Receive-WinSCPItem -WinSCPSession $session -RemoteItem &quot;/rDir/$fileName&quot; -LocalItem &apos;C:\lDir\&apos;

Transfers                    Failures IsSuccess
---------                    -------- ---------
{/rDir/FileWithA*InName.txt} {}       True</pre>
<h2><strong>Related links</strong></h2>
<p style="margin-left: 40px;">
	<a href="http://winscp.net/eng/docs/library_session_escapefilemask">EscapeFileMask Method</a><br />
	<a href="http://dotps1.github.io/WinSCP">Project Home Page</a><br />
</p>