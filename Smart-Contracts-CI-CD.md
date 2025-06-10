<h1>Smart Contracts CI/CD</h1>
<h2>Repository Structure</h2>
<pre><code>smart-contracts/
├── contracts/      # Solidity source files
├── scripts/        # Deployment &amp; migration scripts
├── test/           # Mocha/Chai test cases
├── hardhat.config.js
└── package.json
</code></pre>
<h2>Local Development</h2>
<pre><code class="language-bash">npm install
npx hardhat compile
npx hardhat test
</code></pre>
<h2>CI Workflow</h2>
<ol>
<li>
<p><strong>Lint &amp; Compile</strong></p>
</li>
<li>
<p><strong>Test &amp; Coverage</strong></p>
</li>
<li>
<p><strong>Security Scan</strong> (e.g., MythX, Slither)</p>
</li>
<li>
<p><strong>Publish</strong> to Etherscan via API key</p>
</li>
</ol>
<hr>
<h1>CI/CD Overview</h1>
<h2>Infra Pipeline (<code inline="">landing-zone-ci.yml</code>)</h2>
<ul>
<li>
<p><strong>Trigger</strong>: Push to <code inline="">main</code> or PR</p>
</li>
<li>
<p><strong>Jobs</strong>:</p>
<ol>
<li>
<p>Validate Bicep templates</p>
</li>
<li>
<p>Deploy to Dev/Sandbox</p>
</li>
<li>
<p>Promote to Prod</p>
</li>
</ol>
</li>
</ul>
<h2>Blockchain Pipeline (<code inline="">hardhat-ci.yml</code>)</h2>
<ul>
<li>
<p><strong>Trigger</strong>: PR merge or tag</p>
</li>
<li>
<p><strong>Jobs</strong>:</p>
<ol>
<li>
<p>Setup Node environment</p>
</li>
<li>
<p>Compile contracts</p>
</li>
<li>
<p>Run tests &amp; coverage</p>
</li>
<li>
<p>Deploy to Testnet</p>
</li>
</ol>
</li>
</ul>
<h2>Secrets &amp; Variables</h2>
<p>In GitHub Actions, define these <strong>repository secrets</strong>:</p>
<ul>
<li>
<p><code inline="">AZURE_CLIENT_ID</code></p>
</li>
<li>
<p><code inline="">AZURE_OIDC_CLIENT_ID</code></p>
</li>
<li>
<p><code inline="">AZURE_SUBSCRIPTION_ID</code></p>
</li>
<li>
<p><code inline="">AZURE_TENANT_ID</code></p>
</li>
<li>
<p><code inline="">AZURE_BILLING_ACCOUNT_ID</code></p>
</li>
<li>
<p><code inline="">AZURE_BILLING_PROFILE_ID</code></p>
</li>
<li>
<p><code inline="">AZURE_INVOICE_SECTION_ID</code></p>
</li>
<li>
<p><code inline="">CONNECTIVITY_SUBSCRIPTION_ID</code></p>
</li>
<li>
<p><code inline="">IDENTITY_SUBSCRIPTION_ID</code></p>
</li>
<li>
<p><code inline="">LANDINGZONE_A2_SUBSCRIPTION_ID</code></p>
</li>
<li>
<p><code inline="">LANDINGZONE_P1_SUBSCRIPTION_ID</code></p>
</li>
<li>
<p><code inline="">MANAGEMENT_SUBSCRIPTION_ID</code></p>
</li>
<li>
<p><code inline="">SSH_PUBLIC_KEY</code></p>
</li>
<li>
<p><code inline="">ETHERSCAN_API_KEY</code></p>
</li>
<li>
<p><code inline="">NETWORK_URL</code></p>
</li>
<li>
<p><code inline="">PRIVATE_KEY</code></p>
</li>
</ul>
<hr>
<h1>Troubleshooting</h1>
<h2>Common Errors &amp; Solutions</h2>
<ul>
<li>
<p><strong>Bicep Build Failure</strong>: Ensure Bicep CLI ≥ v0.10</p>
</li>
<li>
<p><strong>Permission Denied</strong>: Verify service principal scopes</p>
</li>
<li>
<p><strong>VM Provision Timeout</strong>: Increase artifact install timeout</p>
</li>
<li>
<p><strong>Hardhat Timeout</strong>: Adjust Mocha <code inline="">timeout</code> in config</p>
</li>
</ul>
<h2>Debug Tips</h2>
<ul>
<li>
<p>Run <code inline="">az deployment what-if</code> for infra previews</p>
</li>
<li>
<p>Add <code inline="">console.log()</code> in scripts for visibility</p>
</li>
<li>
<p>Inspect GitHub Actions logs in the <strong>Actions</strong> tab</p>
</li>
</ul>
<hr>
