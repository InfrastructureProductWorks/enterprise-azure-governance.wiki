<hr>
<h1>Programmatic Deployment</h1>
<h2>Prerequisites</h2>
<ul>
<li>
<p>Azure CLI &amp; Bicep CLI installed</p>
</li>
<li>
<p>Service principal with Contributor rights</p>
</li>
</ul>
<h2>Deployment Steps</h2>
<ol>
<li>
<p>Authenticate and select subscription:</p>
<pre><code class="language-bash">az login
az account set --subscription &lt;SUBSCRIPTION_ID&gt;
</code></pre>
</li>
<li>
<p>Deploy at subscription scope:</p>
<pre><code class="language-bash">az deployment sub create \
  --location &lt;region&gt; \
  --template-file bicep/main.bicep \
  --parameters @bicep/params.json
</code></pre>
</li>
<li>
<p>Preview changes (what-if):</p>
<pre><code class="language-bash">az deployment sub what-if ...
</code></pre>
</li>
<li>
<p>Automate via GitHub Actions:</p>
<pre><code class="language-yaml">- uses: azure/CLI@v1
  with:
    inlineScript: |
      az deployment sub create \
        --template-file bicep/main.bicep \
        --parameters @bicep/params.json
</code></pre>
</li>
</ol>
<hr>
