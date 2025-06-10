<h1>DevTest Lab Security</h1>
<h2>Secure VM Provisioning</h2>
<ul>
<li>
<p><strong>Artifacts</strong>: Custom ARM templates and scripts installed at provisioning time</p>
</li>
<li>
<p><strong>Auto-shutdown</strong>: Enforce nightly shutdown (e.g., 7 PM)</p>
</li>
<li>
<p><strong>JIT Access</strong>: Just-In-Time port opening via Azure Security Center</p>
</li>
</ul>
<h2>Networking</h2>
<ul>
<li>
<p>Isolated resource group</p>
</li>
<li>
<p>NSGs controlling inbound/outbound traffic</p>
</li>
</ul>
<h2>Monitoring &amp; Diagnostics</h2>
<ul>
<li>
<p>Install Azure Monitor agent via artifact</p>
</li>
<li>
<p>Log VM boot and SSH/RDP events</p>
</li>
</ul>
<hr>
