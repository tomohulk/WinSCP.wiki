<h1 style="text-align: center;"><strong>Sync-WinSCPPath</strong></h1>
<h2><strong>Synopsis</strong></h2>
<p style="margin-left: 40px;">Synchronizes directories with an active WinSCP Session.</p>
<h2><strong>Syntax</strong></h2>
<pre style="margin-left: 40px;">Sync-WinSCPPath [-WinSCPSession] &lt;Session&gt; [[-Mode] &lt;SynchronizationMode&gt;] [[-LocalPath] &lt;String&gt;] [[-RemotePath] &lt;String&gt;] [-Remove] [-Mirror] [[-Criteria] &lt;SynchronizationCriteria&gt;] [[-TransferOptions] &lt;TransferOptions&gt;] [&lt;CommonParameters&gt;]
</pre>
<h2><strong>Description</strong></h2>
<p style="margin-left: 40px;">Synchronizes a local directory with a remote directory, or vise versa.</p>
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
<h3><strong>-Mode</strong> <em style="font-weight: 100;">&lt;SynchronizationMode&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Synchronization mode. Possible values are Local, Remote and Both.</p>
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
			<td>(New-Object -TypeName WinSCP.SyncronizationMode)</td>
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
<h3><strong>-LocalPath</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Full path to local directory.</p>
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
			<td>$pwd</td>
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
<h3><strong>-RemotePath</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Full path to remote directory.</p>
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
<p style="margin-left: 40px; text-align: left;">When used, deletes obsolete files. Cannot be used with -Mode Both.</p>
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
<h3><strong>-Mirror</strong> <em style="font-weight: 100;">&lt;SwitchParameter&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">When used, synchronizes in mirror mode (synchronizes also older files). Cannot be used for -Mode Both.</p>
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
<h3><strong>-Criteria</strong> <em style="font-weight: 100;">&lt;SynchronizationCriteria&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Comparison criteria. Possible values are None, Time (default), .Size and Either. For -Mode Both Time can be used only.</p>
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
			<td>(New-Object -TypeName WinSCP.SynchronizationCriteria)</td>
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
<p style="margin-left: 40px; text-align: left;">Transfer options. Defaults to null, what is equivalent to <a href="">New-WinSCPTransferOption</a>s.</p>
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
<h2><strong>Outputs</strong></h2>
<p style="margin-left: 40px;"><a href="http://winscp.net/eng/docs/library_synchronizationresult">WinSCP.SynchronizationResult</a></p>
<p style="margin-left: 80px;">
Represents results of synchronization.</p>
<h2><strong>Notes</strong></h2>
<p style="margin-left: 40px;">If the WinSCPSession is piped into this command, the connection will be closed and the object will be disposed upon completion of the command.</p>
<h2><strong>Examples</strong></h2>
<h3>EXAMPLE 1</h3>
<pre style="margin-left: 40px;">PS C:\&gt; New-WinSCPSession -Credential (New-Object -TypeName System.Managemnet.Automation.PSCredential -ArgumentList $env:USERNAME, (New-Object -TypeName System.Security.SecureString)) -HostName $env:COMPUTERNAME -Protocol Ftp | Sync-WinSCPDirectory -RemotePath &apos;/&apos; -LocalPath &apos;C:\lDir\&apos; -Mode Local

Uploads   : {}
Downloads : {/rDir/rSubDir/rFile.txt}
Removals  : {}
Failures  : {}
IsSuccess : True</pre>
<h3>EXAMPLE 2</h3>
<pre style="margin-left: 40px;">PS C:\&gt; $credential = Get-Credential
PS C:\&gt; $session = New-WinSCPSession -Credential $credential -Hostname &apos;myftphost.org&apos; -SshHostKeyFingerprint &apos;ssh-rsa 1024 xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx&apos;
PS C:\&gt; Sync-WinSCPDirectory -WinSCPSession $session -RemotePath &apos;/&apos; -LocalPath &apos;C:\lDir\&apos; -SyncMode Local

Uploads   : {}
Downloads : {/rDir/rSubDir/rFile.txt}
Removals  : {}
Failures  : {}
IsSuccess : True</pre>
<h2><strong>Related links</strong></h2>
<p style="margin-left: 40px;">
	<a href="http://winscp.net/eng/docs/library_session_synchronizedirectories">SynchronizeDirectories Method</a><br />
	<a href="http://dotps1.github.io/WinSCP">Project Home Page</a><br />
</p>