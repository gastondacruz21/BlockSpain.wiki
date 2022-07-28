<html>
<body>
<!--StartFragment--><p data-sourcepos="10:1-11:37" dir="auto">With the Container Registry integrated into GitLab, every project can have its
own space to store its Docker images.</p>
<p data-sourcepos="13:1-14:49" dir="auto">You can read more about the Container Registry at
<a href="https://docs.docker.com/registry/introduction/" rel="nofollow noreferrer noopener" target="_blank">https://docs.docker.com/registry/introduction/</a>.</p>
<h2 data-sourcepos="16:1-16:32" dir="auto">
<a id="user-content-enable-the-container-registry" class="anchor" href="#enable-the-container-registry" aria-hidden="true"></a>Enable the Container Registry</h2>
<p data-sourcepos="18:1-18:32" dir="auto"><strong>Omnibus GitLab installations</strong></p>
<p data-sourcepos="20:1-23:52" dir="auto">All you have to do is configure the domain name under which the Container
Registry will listen to. Read
<a href="#container-registry-domain-configuration">#container-registry-domain-configuration</a>
and pick one of the two options that fits your case.</p>
<blockquote data-sourcepos="25:1-29:15" dir="auto">
<p data-sourcepos="25:2-29:15"><strong>Note:</strong>
The container registry works under HTTPS by default. Using HTTP is possible
but not recommended and out of the scope of this document.
Read the <a href="https://docs.docker.com/registry/insecure/" rel="nofollow noreferrer noopener" target="_blank">insecure Registry documentation</a> if you want to
implement this.</p>
</blockquote>
<hr data-sourcepos="31:1-32:0">
<p data-sourcepos="33:1-33:29" dir="auto"><strong>Installations from source</strong></p>
<p data-sourcepos="35:1-35:41" dir="auto">If you have installed GitLab from source:</p>
<ol data-sourcepos="37:1-43:0" dir="auto">
<li data-sourcepos="37:1-37:68">You will have to <a href="https://docs.docker.com/registry/deploying/" rel="nofollow noreferrer noopener" target="_blank">install Registry</a> by yourself.</li>
<li data-sourcepos="38:1-39:50">After the installation is complete, you will have to configure the Registry's
settings in <code>gitlab.yml</code> in order to enable it.</li>
<li data-sourcepos="40:1-43:0">Use the sample NGINX configuration file that is found under
<a href="https://gitlab.com/gitlab-org/gitlab-ce/blob/master/lib/support/nginx/registry-ssl" rel="nofollow noreferrer noopener" target="_blank"><code>lib/support/nginx/registry-ssl</code></a> and edit it to match the
<code>host</code>, <code>port</code> and TLS certs paths.</li>
</ol>
<p data-sourcepos="44:1-44:33" dir="auto">The contents of <code>gitlab.yml</code> are:</p>
<pre class="code highlight js-syntax-highlight plaintext white" lang="plaintext" v-pre="true"><code><span id="LC1" class="line" lang="plaintext">registry:</span>
<span id="LC2" class="line" lang="plaintext">  enabled: true</span>
<span id="LC3" class="line" lang="plaintext">  host: registry.gitlab.example.com</span>
<span id="LC4" class="line" lang="plaintext">  port: 5005</span>
<span id="LC5" class="line" lang="plaintext">  api_url: http://localhost:5000/</span>
<span id="LC6" class="line" lang="plaintext">  key: config/registry.key</span>
<span id="LC7" class="line" lang="plaintext">  path: shared/registry</span>
<span id="LC8" class="line" lang="plaintext">  issuer: gitlab-issuer</span></code></pre>
<p data-sourcepos="57:1-57:6" dir="auto">where:</p>


Parameter | Description
-- | --
enabled | true or false. Enables the Registry in GitLab. By default this is false.
host | The host URL under which the Registry will run and the users will be able to use.
port | The port under which the external Registry domain will listen on.
api_url | The internal API URL under which the Registry is exposed to. It defaults to http://localhost:5000.
key | The private key location that is a pair of Registry's rootcertbundle. Read the token auth configuration documentation.
path | This should be the same directory like specified in Registry's rootdirectory. Read the storage configuration documentation. This path needs to be readable by the GitLab user, the web-server user and the Registry user. Read more in #container-registry-storage-path.
issuer | This should be the same value as configured in Registry's issuer. Read the token auth configuration documentation.


<p data-sourcepos="375:1-376:39" dir="auto">Read more about the individual driver's config options in the
<a href="https://docs.docker.com/registry/configuration/#storage" rel="nofollow noreferrer noopener" target="_blank">Docker Registry docs</a>.</p>
<blockquote data-sourcepos="378:1-384:81" dir="auto">
<p data-sourcepos="378:3-380:8"><strong>Warning</strong> GitLab will not backup Docker images that are not stored on the
filesystem. Remember to enable backups with your object storage provider if
desired.</p>
<p data-sourcepos="382:3-384:81"><strong>Important</strong> Enabling storage driver other than <code>filesystem</code> would mean
that your Docker client needs to be able to access the storage backend directly.
So you must use an address that resolves and is accessible outside GitLab server.</p>
</blockquote>
<hr data-sourcepos="386:1-387:0">
<p data-sourcepos="388:1-388:32" dir="auto"><strong>Omnibus GitLab installations</strong></p>
<p data-sourcepos="390:1-390:43" dir="auto">To configure the storage driver in Omnibus:</p>
<ol data-sourcepos="392:1-406:0" dir="auto">
<li data-sourcepos="392:1-404:0">
<p data-sourcepos="392:4-392:32">Edit <code>/etc/gitlab/gitlab.rb</code>:</p>
<pre class="code highlight js-syntax-highlight ruby white" lang="ruby" v-pre="true"><code><span id="LC1" class="line" lang="ruby"><span class="n">registry</span><span class="p">[</span><span class="s1">'storage'</span><span class="p">]</span> <span class="o">=</span> <span class="p">{</span></span>
<span id="LC2" class="line" lang="ruby">  <span class="s1">'s3'</span> <span class="o">=&gt;</span> <span class="p">{</span></span>
<span id="LC3" class="line" lang="ruby">    <span class="s1">'accesskey'</span> <span class="o">=&gt;</span> <span class="s1">'s3-access-key'</span><span class="p">,</span></span>
<span id="LC4" class="line" lang="ruby">    <span class="s1">'secretkey'</span> <span class="o">=&gt;</span> <span class="s1">'s3-secret-key-for-access-key'</span><span class="p">,</span></span>
<span id="LC5" class="line" lang="ruby">    <span class="s1">'bucket'</span> <span class="o">=&gt;</span> <span class="s1">'your-s3-bucket'</span><span class="p">,</span></span>
<span id="LC6" class="line" lang="ruby">    <span class="s1">'region'</span> <span class="o">=&gt;</span> <span class="s1">'your-s3-region'</span></span>
<span id="LC7" class="line" lang="ruby">  <span class="p">}</span></span>
<span id="LC8" class="line" lang="ruby"><span class="p">}</span></span></code></pre>
</li>
<li data-sourcepos="405:1-406:0">
<p data-sourcepos="405:4-405:75">Save the file and <a href="restart_gitlab.md#omnibus-gitlab-reconfigure">reconfigure GitLab</a> for the changes to take effect.</p>
</li>
</ol>
<hr data-sourcepos="407:1-408:0">
<p data-sourcepos="409:1-409:29" dir="auto"><strong>Installations from source</strong></p>
<p data-sourcepos="411:1-412:58" dir="auto">Configuring the storage driver is done in your registry config YML file created
when you <a href="https://docs.docker.com/registry/deploying/" rel="nofollow noreferrer noopener" target="_blank">deployed your docker registry</a>.</p>
<p data-sourcepos="414:1-414:8" dir="auto">Example:</p>
<pre class="code highlight js-syntax-highlight plaintext white" lang="plaintext" v-pre="true"><code><span id="LC1" class="line" lang="plaintext">storage:</span>
<span id="LC2" class="line" lang="plaintext">  s3:</span>
<span id="LC3" class="line" lang="plaintext">    accesskey: 'AKIAKIAKI'</span>
<span id="LC4" class="line" lang="plaintext">    secretkey: 'secret123'</span>
<span id="LC5" class="line" lang="plaintext">    bucket: 'gitlab-registry-bucket-AKIAKIAKI'</span>
<span id="LC6" class="line" lang="plaintext">    region: 'your-s3-region'</span>
<span id="LC7" class="line" lang="plaintext">  cache:</span>
<span id="LC8" class="line" lang="plaintext">    blobdescriptor: inmemory</span>
<span id="LC9" class="line" lang="plaintext">  delete:</span>
<span id="LC10" class="line" lang="plaintext">    enabled: true</span></code></pre>
<h2 data-sourcepos="429:1-429:38" dir="auto">
<a id="user-content-change-the-registrys-internal-port" class="anchor" href="#change-the-registrys-internal-port" aria-hidden="true"></a>Change the registry's internal port</h2>
<blockquote data-sourcepos="431:1-433:26" dir="auto">
<p data-sourcepos="431:3-433:26"><strong>Note:</strong>
This is not to be confused with the port that GitLab itself uses to expose
the Registry to the world.</p>
</blockquote>
<p data-sourcepos="435:1-437:59" dir="auto">The Registry server listens on localhost at port <code>5000</code> by default,
which is the address for which the Registry server should accept connections.
In the examples below we set the Registry's port to <code>5001</code>.</p>
<p data-sourcepos="439:1-439:18" dir="auto"><strong>Omnibus GitLab</strong></p>
<ol data-sourcepos="441:1-448:0" dir="auto">
<li data-sourcepos="441:1-446:0">
<p data-sourcepos="441:4-441:73">Open <code>/etc/gitlab/gitlab.rb</code> and set <code>registry['registry_http_addr']</code>:</p>
<pre class="code highlight js-syntax-highlight ruby white" lang="ruby" v-pre="true"><code><span id="LC1" class="line" lang="ruby"><span class="n">registry</span><span class="p">[</span><span class="s1">'registry_http_addr'</span><span class="p">]</span> <span class="o">=</span> <span class="s2">"localhost:5001"</span></span></code></pre>
</li>
<li data-sourcepos="447:1-448:0">
<p data-sourcepos="447:4-447:75">Save the file and <a href="restart_gitlab.md#omnibus-gitlab-reconfigure">reconfigure GitLab</a> for the changes to take effect.</p>
</li>
</ol>
<hr data-sourcepos="449:1-450:0">
<p data-sourcepos="451:1-451:29" dir="auto"><strong>Installations from source</strong></p>
<ol data-sourcepos="453:1-462:0" dir="auto">
<li data-sourcepos="453:1-460:0">
<p data-sourcepos="453:4-454:45">Open the configuration file of your Registry server and edit the
<a href="https://docs.docker.com/registry/configuration/#http" rel="nofollow noreferrer noopener" target="_blank"><code>http:addr</code></a> value:</p>
<pre class="code highlight js-syntax-highlight plaintext white" lang="plaintext" v-pre="true"><code><span id="LC1" class="line" lang="plaintext">http</span>
<span id="LC2" class="line" lang="plaintext">  addr: localhost:5001</span></code></pre>
</li>
<li data-sourcepos="461:1-462:0">
<p data-sourcepos="461:4-461:49">Save the file and restart the Registry server.</p>
</li>
</ol>
<h2 data-sourcepos="463:1-463:41" dir="auto">
<a id="user-content-disable-container-registry-per-project" class="anchor" href="#disable-container-registry-per-project" aria-hidden="true"></a>Disable Container Registry per project</h2>
<p data-sourcepos="465:1-467:23" dir="auto">If Registry is enabled in your GitLab instance, but you don't need it for your
project, you can disable it from your project's settings. Read the user guide
on how to achieve that.</p>
<h2 data-sourcepos="469:1-469:64" dir="auto">
<a id="user-content-disable-container-registry-but-use-gitlab-as-an-auth-endpoint" class="anchor" href="#disable-container-registry-but-use-gitlab-as-an-auth-endpoint" aria-hidden="true"></a>Disable Container Registry but use GitLab as an auth endpoint</h2>
<p data-sourcepos="471:1-471:18" dir="auto"><strong>Omnibus GitLab</strong></p>
<p data-sourcepos="473:1-473:80" dir="auto">You can use GitLab as an auth endpoint and use a non-bundled Container Registry.</p>
<ol data-sourcepos="475:1-508:0" dir="auto">
<li data-sourcepos="475:1-485:0">
<p data-sourcepos="475:4-475:65">Open <code>/etc/gitlab/gitlab.rb</code> and set necessary configurations:</p>
<pre class="code highlight js-syntax-highlight ruby white" lang="ruby" v-pre="true"><code><span id="LC1" class="line" lang="ruby"><span class="n">gitlab_rails</span><span class="p">[</span><span class="s1">'registry_enabled'</span><span class="p">]</span> <span class="o">=</span> <span class="kp">true</span></span>
<span id="LC2" class="line" lang="ruby"><span class="n">gitlab_rails</span><span class="p">[</span><span class="s1">'registry_host'</span><span class="p">]</span> <span class="o">=</span> <span class="s2">"registry.gitlab.example.com"</span></span>
<span id="LC3" class="line" lang="ruby"><span class="n">gitlab_rails</span><span class="p">[</span><span class="s1">'registry_port'</span><span class="p">]</span> <span class="o">=</span> <span class="s2">"5005"</span></span>
<span id="LC4" class="line" lang="ruby"><span class="n">gitlab_rails</span><span class="p">[</span><span class="s1">'registry_api_url'</span><span class="p">]</span> <span class="o">=</span> <span class="s2">"http://localhost:5000"</span></span>
<span id="LC5" class="line" lang="ruby"><span class="n">gitlab_rails</span><span class="p">[</span><span class="s1">'registry_path'</span><span class="p">]</span> <span class="o">=</span> <span class="s2">"/var/opt/gitlab/gitlab-rails/shared/registry"</span></span>
<span id="LC6" class="line" lang="ruby"><span class="n">gitlab_rails</span><span class="p">[</span><span class="s1">'registry_issuer'</span><span class="p">]</span> <span class="o">=</span> <span class="s2">"omnibus-gitlab-issuer"</span></span></code></pre>
</li>
<li data-sourcepos="486:1-506:0">
<p data-sourcepos="486:4-491:26">A certificate keypair is required for GitLab and the Container Registry to
communicate securely.  By default omnibus-gitlab will generate one keypair,
which is saved to <code>/var/opt/gitlab/gitlab-rails/etc/gitlab-registry.key</code>.
When using a non-bundled Container Registry, you will need to supply a
custom certificate key. To do that, add the following to
<code>/etc/gitlab/gitlab.rb</code></p>
<pre class="code highlight js-syntax-highlight ruby white" lang="ruby" v-pre="true"><code><span id="LC1" class="line" lang="ruby"><span class="n">gitlab_rails</span><span class="p">[</span><span class="s1">'registry_key_path'</span><span class="p">]</span> <span class="o">=</span> <span class="s2">"/custom/path/to/registry-key.key"</span></span>
<span id="LC2" class="line" lang="ruby"><span class="c1"># registry['internal_key'] should contain the contents of the custom key</span></span>
<span id="LC3" class="line" lang="ruby"><span class="c1"># file. Line breaks in the key file should be marked using `\n` character</span></span>
<span id="LC4" class="line" lang="ruby"><span class="c1"># Example:</span></span>
<span id="LC5" class="line" lang="ruby"><span class="n">registry</span><span class="p">[</span><span class="s1">'internal_key'</span><span class="p">]</span> <span class="o">=</span> <span class="s2">"---BEGIN RSA PRIVATE KEY---</span><span class="se">\n</span><span class="s2">MIIEpQIBAA</span><span class="se">\n</span><span class="s2">"</span></span></code></pre>
<p data-sourcepos="501:5-505:7"><strong>Note:</strong> The file specified at <code>registry_key_path</code> gets populated with the
content specified by <code>internal_key</code>, each time reconfigure is executed. If
no file is specified, omnibus-gitlab will default it to
<code>/var/opt/gitlab/gitlab-rails/etc/gitlab-registry.key</code> and will populate
it.</p>
</li>
<li data-sourcepos="507:1-508:0">
<p data-sourcepos="507:4-507:75">Save the file and <a href="restart_gitlab.md#omnibus-gitlab-reconfigure">reconfigure GitLab</a> for the changes to take effect.</p>
</li>
</ol>
<p data-sourcepos="509:1-509:29" dir="auto"><strong>Installations from source</strong></p>
<ol data-sourcepos="511:1-527:0" dir="auto">
<li data-sourcepos="511:1-525:0">
<p data-sourcepos="511:4-511:99">Open <code>/home/git/gitlab/config/gitlab.yml</code>, and edit the configuration settings under <code>registry</code>:</p>
<pre class="code highlight js-syntax-highlight plaintext white" lang="plaintext" v-pre="true"><code><span id="LC1" class="line" lang="plaintext">## Container Registry</span>
<span id="LC2" class="line" lang="plaintext"></span>
<span id="LC3" class="line" lang="plaintext">registry:</span>
<span id="LC4" class="line" lang="plaintext">  enabled: true</span>
<span id="LC5" class="line" lang="plaintext">  host: "registry.gitlab.example.com"</span>
<span id="LC6" class="line" lang="plaintext">  port: "5005"</span>
<span id="LC7" class="line" lang="plaintext">  api_url: "http://localhost:5000"</span>
<span id="LC8" class="line" lang="plaintext">  path: /var/opt/gitlab/gitlab-rails/shared/registry</span>
<span id="LC9" class="line" lang="plaintext">  key: /var/opt/gitlab/gitlab-rails/certificate.key</span>
<span id="LC10" class="line" lang="plaintext">  issuer: omnibus-gitlab-issuer</span></code></pre>
</li>
<li data-sourcepos="526:1-527:0">
<p data-sourcepos="526:4-526:71">Save the file and <a href="restart_gitlab.md#installations-from-source">restart GitLab</a> for the changes to take effect.</p>
</li>
</ol>
<h2 data-sourcepos="528:1-528:22" dir="auto">
<a id="user-content-storage-limitations" class="anchor" href="#storage-limitations" aria-hidden="true"></a>Storage limitations</h2>
<p data-sourcepos="530:1-532:32" dir="auto">Currently, there is no storage limitation, which means a user can upload an
infinite amount of Docker images with arbitrary sizes. This setting will be
configurable in future releases.</p>
<h2 data-sourcepos="534:1-534:45" dir="auto">
<a id="user-content-configure-container-registry-notifications" class="anchor" href="#configure-container-registry-notifications" aria-hidden="true"></a>Configure Container Registry notifications</h2>
<p data-sourcepos="536:1-537:49" dir="auto">You can configure the Container Registry to send webhook notifications in
response to events happening within the registry.</p>
<p data-sourcepos="539:1-540:68" dir="auto">Read more about the Container Registry notifications config options in the
<a href="https://docs.docker.com/registry/notifications/" rel="nofollow noreferrer noopener" target="_blank">Docker Registry notifications documentation</a>.</p>
<blockquote data-sourcepos="542:1-543:64" dir="auto">
<p data-sourcepos="542:2-543:64"><strong>Note:</strong>
Multiple endpoints can be configured for the Container Registry.</p>
</blockquote>
<p data-sourcepos="546:1-546:32" dir="auto"><strong>Omnibus GitLab installations</strong></p>
<p data-sourcepos="548:1-548:48" dir="auto">To configure a notification endpoint in Omnibus:</p>
<ol data-sourcepos="550:1-568:0" dir="auto">
<li data-sourcepos="550:1-566:0">
<p data-sourcepos="550:4-550:32">Edit <code>/etc/gitlab/gitlab.rb</code>:</p>
<pre class="code highlight js-syntax-highlight ruby white" lang="ruby" v-pre="true"><code><span id="LC1" class="line" lang="ruby"><span class="n">registry</span><span class="p">[</span><span class="s1">'notifications'</span><span class="p">]</span> <span class="o">=</span> <span class="p">[</span></span>
<span id="LC2" class="line" lang="ruby">  <span class="p">{</span></span>
<span id="LC3" class="line" lang="ruby">    <span class="s1">'name'</span> <span class="o">=&gt;</span> <span class="s1">'test_endpoint'</span><span class="p">,</span></span>
<span id="LC4" class="line" lang="ruby">    <span class="s1">'url'</span> <span class="o">=&gt;</span> <span class="s1">'https://gitlab.example.com/notify'</span><span class="p">,</span></span>
<span id="LC5" class="line" lang="ruby">    <span class="s1">'timeout'</span> <span class="o">=&gt;</span> <span class="s1">'500ms'</span><span class="p">,</span></span>
<span id="LC6" class="line" lang="ruby">    <span class="s1">'threshold'</span> <span class="o">=&gt;</span> <span class="mi">5</span><span class="p">,</span></span>
<span id="LC7" class="line" lang="ruby">    <span class="s1">'backoff'</span> <span class="o">=&gt;</span> <span class="s1">'1s'</span><span class="p">,</span></span>
<span id="LC8" class="line" lang="ruby">    <span class="s1">'headers'</span> <span class="o">=&gt;</span> <span class="p">{</span></span>
<span id="LC9" class="line" lang="ruby">      <span class="s2">"Authorization"</span> <span class="o">=&gt;</span> <span class="p">[</span><span class="s2">"AUTHORIZATION_EXAMPLE_TOKEN"</span><span class="p">]</span></span>
<span id="LC10" class="line" lang="ruby">    <span class="p">}</span></span>
<span id="LC11" class="line" lang="ruby">  <span class="p">}</span></span>
<span id="LC12" class="line" lang="ruby"><span class="p">]</span></span></code></pre>
</li>
<li data-sourcepos="567:1-568:0">
<p data-sourcepos="567:4-567:75">Save the file and <a href="restart_gitlab.md#omnibus-gitlab-reconfigure">reconfigure GitLab</a> for the changes to take effect.</p>
</li>
</ol>
<hr data-sourcepos="569:1-570:0">
<p data-sourcepos="571:1-571:29" dir="auto"><strong>Installations from source</strong></p>
<p data-sourcepos="573:1-574:58" dir="auto">Configuring the notification endpoint is done in your registry config YML file created
when you <a href="https://docs.docker.com/registry/deploying/" rel="nofollow noreferrer noopener" target="_blank">deployed your docker registry</a>.</p>
<p data-sourcepos="576:1-576:8" dir="auto">Example:</p>
<pre class="code highlight js-syntax-highlight plaintext white" lang="plaintext" v-pre="true"><code><span id="LC1" class="line" lang="plaintext">notifications:</span>
<span id="LC2" class="line" lang="plaintext">  endpoints:</span>
<span id="LC3" class="line" lang="plaintext">    - name: alistener</span>
<span id="LC4" class="line" lang="plaintext">      disabled: false</span>
<span id="LC5" class="line" lang="plaintext">      url: https://my.listener.com/event</span>
<span id="LC6" class="line" lang="plaintext">      headers: &lt;http.Header&gt;</span>
<span id="LC7" class="line" lang="plaintext">      timeout: 500</span>
<span id="LC8" class="line" lang="plaintext">      threshold: 5</span>
<span id="LC9" class="line" lang="plaintext">      backoff: 1000</span></code></pre>
<h2 data-sourcepos="590:1-590:57" dir="auto">
<a id="user-content-using-self-signed-certificates-with-container-registry" class="anchor" href="#using-self-signed-certificates-with-container-registry" aria-hidden="true"></a>Using self-signed certificates with Container Registry</h2>
<p data-sourcepos="592:1-593:61" dir="auto">If you're using a self-signed certificate with your Container Registry, you
might encounter issues during the CI jobs like the following:</p>
<pre class="code highlight js-syntax-highlight plaintext white" lang="plaintext" v-pre="true"><code><span id="LC1" class="line" lang="plaintext">Error response from daemon: Get registry.example.com/v1/users/: x509: certificate signed by unknown authority</span></code></pre>
<p data-sourcepos="599:1-600:21" dir="auto">The Docker daemon running the command expects a cert signed by a recognized CA,
thus the error above.</p>
<p data-sourcepos="602:1-605:39" dir="auto">While GitLab doesn't support using self-signed certificates with Container
Registry out of the box, it is possible to make it work if you follow
<a href="https://docs.docker.com/registry/insecure/#use-self-signed-certificates" rel="nofollow noreferrer noopener" target="_blank">Docker's documentation</a>. You may find some additional
information in <a href="https://gitlab.com/gitlab-org/gitlab-ce/issues/18239" rel="nofollow noreferrer noopener" target="_blank">issue 18239</a>.</p>
<h2 data-sourcepos="607:1-607:18" dir="auto">
<a id="user-content-troubleshooting" class="anchor" href="#troubleshooting" aria-hidden="true"></a>Troubleshooting</h2>
<p data-sourcepos="609:1-610:63" dir="auto">When using AWS S3 with the GitLab registry, an error may occur when pushing
large images. Look in the Registry log for the following error:</p>
<pre class="code highlight js-syntax-highlight plaintext white" lang="plaintext" v-pre="true"><code><span id="LC1" class="line" lang="plaintext">level=error msg="response completed with error" err.code=unknown err.detail="unexpected EOF" err.message="unknown error"</span></code></pre>
<p data-sourcepos="616:1-617:67" dir="auto">To resolve the error specify a <code>chunksize</code> value in the Registry configuration.
Start with a value between <code>25000000</code> (25MB) and <code>50000000</code> (50MB).</p>
<p data-sourcepos="619:1-619:29" dir="auto"><strong>For Omnibus installations</strong></p>
<ol data-sourcepos="621:1-635:0" dir="auto">
<li data-sourcepos="621:1-633:0">
<p data-sourcepos="621:4-621:32">Edit <code>/etc/gitlab/gitlab.rb</code>:</p>
<pre class="code highlight js-syntax-highlight ruby white" lang="ruby" v-pre="true"><code><span id="LC1" class="line" lang="ruby"><span class="n">registry</span><span class="p">[</span><span class="s1">'storage'</span><span class="p">]</span> <span class="o">=</span> <span class="p">{</span></span>
<span id="LC2" class="line" lang="ruby">  <span class="s1">'s3'</span> <span class="o">=&gt;</span> <span class="p">{</span></span>
<span id="LC3" class="line" lang="ruby">    <span class="s1">'accesskey'</span> <span class="o">=&gt;</span> <span class="s1">'AKIAKIAKI'</span><span class="p">,</span></span>
<span id="LC4" class="line" lang="ruby">    <span class="s1">'secretkey'</span> <span class="o">=&gt;</span> <span class="s1">'secret123'</span><span class="p">,</span></span>
<span id="LC5" class="line" lang="ruby">    <span class="s1">'bucket'</span>    <span class="o">=&gt;</span> <span class="s1">'gitlab-registry-bucket-AKIAKIAKI'</span><span class="p">,</span></span>
<span id="LC6" class="line" lang="ruby">    <span class="s1">'chunksize'</span> <span class="o">=&gt;</span> <span class="mi">25000000</span></span>
<span id="LC7" class="line" lang="ruby">  <span class="p">}</span></span>
<span id="LC8" class="line" lang="ruby"><span class="p">}</span></span></code></pre>
</li>
<li data-sourcepos="634:1-635:0">
<p data-sourcepos="634:4-634:75">Save the file and <a href="restart_gitlab.md#omnibus-gitlab-reconfigure">reconfigure GitLab</a> for the changes to take effect.</p>
</li>
</ol>
<hr data-sourcepos="636:1-637:0">
<p data-sourcepos="638:1-638:33" dir="auto"><strong>For installations from source</strong></p>
<ol data-sourcepos="640:1-652:0" dir="auto">
<li data-sourcepos="640:1-650:0">
<p data-sourcepos="640:4-640:28">Edit <code>config/gitlab.yml</code>:</p>
<pre class="code highlight js-syntax-highlight yaml white" lang="yaml" v-pre="true"><code><span id="LC1" class="line" lang="yaml"><span class="na">storage</span><span class="pi">:</span></span>
<span id="LC2" class="line" lang="yaml">  <span class="na">s3</span><span class="pi">:</span></span>
<span id="LC3" class="line" lang="yaml">    <span class="na">accesskey</span><span class="pi">:</span> <span class="s1">'</span><span class="s">AKIAKIAKI'</span></span>
<span id="LC4" class="line" lang="yaml">    <span class="na">secretkey</span><span class="pi">:</span> <span class="s1">'</span><span class="s">secret123'</span></span>
<span id="LC5" class="line" lang="yaml">    <span class="na">bucket</span><span class="pi">:</span>    <span class="s1">'</span><span class="s">gitlab-registry-bucket-AKIAKIAKI'</span></span>
<span id="LC6" class="line" lang="yaml">    <span class="na">chunksize</span><span class="pi">:</span> <span class="s">25000000</span></span></code></pre>
</li>
<li data-sourcepos="651:1-652:0">
<p data-sourcepos="651:4-651:71">Save the file and <a href="restart_gitlab.md#installations-from-source">restart GitLab</a> for the changes to take effect.</p></li></ol><!--EndFragment-->
</body>
</html>With the Container Registry integrated into GitLab, every project can have its own space to store its Docker images.

You can read more about the Container Registry at https://docs.docker.com/registry/introduction/.

## Enable the Container Registry

**Omnibus GitLab installations**

All you have to do is configure the domain name under which the Container Registry will listen to. Read #container-registry-domain-configuration and pick one of the two options that fits your case.

> **Note:** The container registry works under HTTPS by default. Using HTTP is possible but not recommended and out of the scope of this document. Read the [insecure Registry documentation](https://docs.docker.com/registry/insecure/) if you want to implement this.

---

**Installations from source**

If you have installed GitLab from source:

1. You will have to [install Registry](https://docs.docker.com/registry/deploying/) by yourself.

1. After the installation is complete, you will have to configure the Registry's settings in `gitlab.yml` in order to enable it.

1. Use the sample NGINX configuration file that is found under [`lib/support/nginx/registry-ssl`](https://gitlab.com/gitlab-org/gitlab-ce/blob/master/lib/support/nginx/registry-ssl) and edit it to match the `host`, `port` and TLS certs paths.

The contents of `gitlab.yml` are:

```
registry:
  enabled: true
  host: registry.gitlab.example.com
  port: 5005
  api_url: http://localhost:5000/
  key: config/registry.key
  path: shared/registry
  issuer: gitlab-issuer
```

where:
| Parameter | Description |
|-----------|-------------|
| `enabled` | `true` or `false`. Enables the Registry in GitLab. By default this is `false`. |
| `host` | The host URL under which the Registry will run and the users will be able to use. |
| `port` | The port under which the external Registry domain will listen on. |
| `api_url` | The internal API URL under which the Registry is exposed to. It defaults to `http://localhost:5000`. |
| `key` | The private key location that is a pair of Registry's `rootcertbundle`. Read the [token auth configuration documentation](https://docs.docker.com/registry/configuration/#token). |
| `path` | This should be the same directory like specified in Registry's `rootdirectory`. Read the [storage configuration documentation](https://docs.docker.com/registry/configuration/#storage). This path needs to be readable by the GitLab user, the web-server user and the Registry user. Read more in #container-registry-storage-path. |
| `issuer` | This should be the same value as configured in Registry's `issuer`. Read the [token auth configuration documentation](https://docs.docker.com/registry/configuration/#token). |

> **Note:** A Registry init file is not shipped with GitLab if you install it from source. Hence, [restarting GitLab](restart_gitlab.md#installations-from-source) will not restart the Registry should you modify its settings. Read the upstream documentation on how to achieve that.

At the **absolute** minimum, make sure your [Registry configuration](https://docs.docker.com/registry/configuration/#auth) has `container_registry` as the service and `https://gitlab.example.com/jwt/auth` as the realm:

```
auth:
  token:
    realm: https://gitlab.example.com/jwt/auth
    service: container_registry
    issuer: gitlab-issuer
    rootcertbundle: /root/certs/certbundle
```

CAUTION: **Caution:** If `auth` is not set up, users will be able to pull docker images without authentication.

## Container Registry domain configuration

There are two ways you can configure the Registry's external domain.

* Either [use the existing GitLab domain](#configure-container-registry-under-an-existing-gitlab-domain) where in that case the Registry will have to listen on a port and reuse GitLab's TLS certificate,

* or [use a completely separate domain](#configure-container-registry-under-its-own-domain) with a new TLS certificate for that domain.

Since the container Registry requires a TLS certificate, in the end it all boils down to how easy or pricey is to get a new one.

Please take this into consideration before configuring the Container Registry for the first time.

### Configure Container Registry under an existing GitLab domain

If the Registry is configured to use the existing GitLab domain, you can expose the Registry on a port so that you can reuse the existing GitLab TLS certificate.

Assuming that the GitLab domain is `https://gitlab.example.com` and the port the Registry is exposed to the outside world is `4567`, here is what you need to set in `gitlab.rb` or `gitlab.yml` if you are using Omnibus GitLab or installed GitLab from source respectively.

> **Note:** Be careful to choose a port different than the one that Registry listens to (`5000` by default), otherwise you will run into conflicts.

---

**Omnibus GitLab installations**

1. Your `/etc/gitlab/gitlab.rb` should contain the Registry URL as well as the path to the existing TLS certificate and key used by GitLab:

   ```ruby
   registry_external_url 'https://gitlab.example.com:4567'
   ```

   Note how the `registry_external_url` is listening on HTTPS under the existing GitLab URL, but on a different port.

   If your TLS certificate is not in `/etc/gitlab/ssl/gitlab.example.com.crt` and key not in `/etc/gitlab/ssl/gitlab.example.com.key` uncomment the lines below:

   ```ruby
   registry_nginx['ssl_certificate'] = "/path/to/certificate.pem"
   registry_nginx['ssl_certificate_key'] = "/path/to/certificate.key"
   ```

1. Save the file and [reconfigure GitLab](restart_gitlab.md#omnibus-gitlab-reconfigure) for the changes to take effect.

---

**Installations from source**

1. Open `/home/git/gitlab/config/gitlab.yml`, find the `registry` entry and configure it with the following settings:

   ```
   registry:
     enabled: true
     host: gitlab.example.com
     port: 4567
   ```

1. Save the file and [restart GitLab](restart_gitlab.md#installations-from-source) for the changes to take effect.

1. Make the relevant changes in NGINX as well (domain, port, TLS certificates path).

---

Users should now be able to login to the Container Registry with their GitLab credentials using:

```shell
docker login gitlab.example.com:4567
```

### Configure Container Registry under its own domain

If the Registry is configured to use its own domain, you will need a TLS certificate for that specific domain (e.g., `registry.example.com`) or maybe a wildcard certificate if hosted under a subdomain of your existing GitLab domain (e.g., `registry.gitlab.example.com`).

Let's assume that you want the container Registry to be accessible at `https://registry.gitlab.example.com`.

---

**Omnibus GitLab installations**

1. Place your TLS certificate and key in `/etc/gitlab/ssl/registry.gitlab.example.com.crt` and `/etc/gitlab/ssl/registry.gitlab.example.com.key` and make sure they have correct permissions:

   ```shell
   chmod 600 /etc/gitlab/ssl/registry.gitlab.example.com.*
   ```

1. Once the TLS certificate is in place, edit `/etc/gitlab/gitlab.rb` with:

   ```ruby
   registry_external_url 'https://registry.gitlab.example.com'
   ```

   Note how the `registry_external_url` is listening on HTTPS.

1. Save the file and [reconfigure GitLab](restart_gitlab.md#omnibus-gitlab-reconfigure) for the changes to take effect.

> **Note:** If you have a [wildcard certificate](https://en.wikipedia.org/wiki/Wildcard_certificate), you need to specify the path to the certificate in addition to the URL, in this case `/etc/gitlab/gitlab.rb` will look like:
>
> ```ruby
> registry_nginx['ssl_certificate'] = "/etc/gitlab/ssl/certificate.pem"
> registry_nginx['ssl_certificate_key'] = "/etc/gitlab/ssl/certificate.key"
> ```

---

**Installations from source**

1. Open `/home/git/gitlab/config/gitlab.yml`, find the `registry` entry and configure it with the following settings:

   ```
   registry:
     enabled: true
     host: registry.gitlab.example.com
   ```

1. Save the file and [restart GitLab](restart_gitlab.md#installations-from-source) for the changes to take effect.

1. Make the relevant changes in NGINX as well (domain, port, TLS certificates path).

---

Users should now be able to login to the Container Registry using their GitLab credentials:

```shell
docker login registry.gitlab.example.com
```

## Disable Container Registry site-wide

> **Note:** Disabling the Registry in the Rails GitLab application as set by the following steps, will not remove any existing Docker images. This is handled by the Registry application itself.

**Omnibus GitLab**

1. Open `/etc/gitlab/gitlab.rb` and set `registry['enable']` to `false`:

   ```ruby
   registry['enable'] = false
   ```

1. Save the file and [reconfigure GitLab](restart_gitlab.md#omnibus-gitlab-reconfigure) for the changes to take effect.

---

**Installations from source**

1. Open `/home/git/gitlab/config/gitlab.yml`, find the `registry` entry and set `enabled` to `false`:

   ```
   registry:
     enabled: false
   ```

1. Save the file and [restart GitLab](restart_gitlab.md#installations-from-source) for the changes to take effect.

## Disable Container Registry for new projects site-wide

If the Container Registry is enabled, then it will be available on all new projects. To disable this function and let the owners of a project to enable the Container Registry by themselves, follow the steps below.

---

**Omnibus GitLab installations**

1. Edit `/etc/gitlab/gitlab.rb` and add the following line:

   ```ruby
   gitlab_rails['gitlab_default_projects_features_container_registry'] = false
   ```

1. Save the file and [reconfigure GitLab](restart_gitlab.md#omnibus-gitlab-reconfigure) for the changes to take effect.

---

**Installations from source**

1. Open `/home/git/gitlab/config/gitlab.yml`, find the `default_projects_features` entry and configure it so that `container_registry` is set to `false`:

   ```
   ## Default project features settings
   default_projects_features:
     issues: true
     merge_requests: true
     wiki: true
     snippets: false
     builds: true
     container_registry: false
   ```

1. Save the file and [restart GitLab](restart_gitlab.md#installations-from-source) for the changes to take effect.

## Container Registry storage path

> **Note:** For configuring storage in the cloud instead of the filesystem, see the [storage driver configuration](#container-registry-storage-driver).

If you want to store your images on the filesystem, you can change the storage path for the Container Registry, follow the steps below.

This path is accessible to:

* the user running the Container Registry daemon,

* the user running GitLab

> **Warning** You should confirm that all GitLab, Registry and web server users have access to this directory.

---

**Omnibus GitLab installations**

The default location where images are stored in Omnibus, is `/var/opt/gitlab/gitlab-rails/shared/registry`. To change it:

1. Edit `/etc/gitlab/gitlab.rb`:

   ```ruby
   gitlab_rails['registry_path'] = "/path/to/registry/storage"
   ```

1. Save the file and [reconfigure GitLab](restart_gitlab.md#omnibus-gitlab-reconfigure) for the changes to take effect.

---

**Installations from source**

The default location where images are stored in source installations, is `/home/git/gitlab/shared/registry`. To change it:

1. Open `/home/git/gitlab/config/gitlab.yml`, find the `registry` entry and change the `path` setting:

   ```
   registry:
     path: shared/registry
   ```

1. Save the file and [restart GitLab](restart_gitlab.md#installations-from-source) for the changes to take effect.

## Container Registry storage driver

You can configure the Container Registry to use a different storage backend by configuring a different storage driver. By default the GitLab Container Registry is configured to use the filesystem driver, which makes use of [storage path](#container-registry-storage-path) configuration.

The different supported drivers are:
| Driver | Description |
|--------|-------------|
| filesystem | Uses a path on the local filesystem |
| azure | Microsoft Azure Blob Storage |
| gcs | Google Cloud Storage |
| s3 | Amazon Simple Storage Service |
| swift | OpenStack Swift Object Storage |
| oss | Aliyun OSS |

Read more about the individual driver's config options in the [Docker Registry docs](https://docs.docker.com/registry/configuration/#storage).

> **Warning** GitLab will not backup Docker images that are not stored on the filesystem. Remember to enable backups with your object storage provider if desired.
>
> **Important** Enabling storage driver other than `filesystem` would mean that your Docker client needs to be able to access the storage backend directly. So you must use an address that resolves and is accessible outside GitLab server.

---

**Omnibus GitLab installations**

To configure the storage driver in Omnibus:

1. Edit `/etc/gitlab/gitlab.rb`:

   ```ruby
   registry['storage'] = {
     's3' => {
       'accesskey' => 's3-access-key',
       'secretkey' => 's3-secret-key-for-access-key',
       'bucket' => 'your-s3-bucket',
       'region' => 'your-s3-region'
     }
   }
   ```

1. Save the file and [reconfigure GitLab](restart_gitlab.md#omnibus-gitlab-reconfigure) for the changes to take effect.

---

**Installations from source**

Configuring the storage driver is done in your registry config YML file created when you [deployed your docker registry](https://docs.docker.com/registry/deploying/).

Example:

```
storage:
  s3:
    accesskey: 'AKIAKIAKI'
    secretkey: 'secret123'
    bucket: 'gitlab-registry-bucket-AKIAKIAKI'
    region: 'your-s3-region'
  cache:
    blobdescriptor: inmemory
  delete:
    enabled: true
```

## Change the registry's internal port

> **Note:** This is not to be confused with the port that GitLab itself uses to expose the Registry to the world.

The Registry server listens on localhost at port `5000` by default, which is the address for which the Registry server should accept connections. In the examples below we set the Registry's port to `5001`.

**Omnibus GitLab**

1. Open `/etc/gitlab/gitlab.rb` and set `registry['registry_http_addr']`:

   ```ruby
   registry['registry_http_addr'] = "localhost:5001"
   ```

1. Save the file and [reconfigure GitLab](restart_gitlab.md#omnibus-gitlab-reconfigure) for the changes to take effect.

---

**Installations from source**

1. Open the configuration file of your Registry server and edit the [`http:addr`](https://docs.docker.com/registry/configuration/#http) value:

   ```
   http
     addr: localhost:5001
   ```

1. Save the file and restart the Registry server.

## Disable Container Registry per project

If Registry is enabled in your GitLab instance, but you don't need it for your project, you can disable it from your project's settings. Read the user guide on how to achieve that.

## Disable Container Registry but use GitLab as an auth endpoint

**Omnibus GitLab**

You can use GitLab as an auth endpoint and use a non-bundled Container Registry.

1. Open `/etc/gitlab/gitlab.rb` and set necessary configurations:

   ```ruby
   gitlab_rails['registry_enabled'] = true
   gitlab_rails['registry_host'] = "registry.gitlab.example.com"
   gitlab_rails['registry_port'] = "5005"
   gitlab_rails['registry_api_url'] = "http://localhost:5000"
   gitlab_rails['registry_path'] = "/var/opt/gitlab/gitlab-rails/shared/registry"
   gitlab_rails['registry_issuer'] = "omnibus-gitlab-issuer"
   ```

1. A certificate keypair is required for GitLab and the Container Registry to communicate securely. By default omnibus-gitlab will generate one keypair, which is saved to `/var/opt/gitlab/gitlab-rails/etc/gitlab-registry.key`. When using a non-bundled Container Registry, you will need to supply a custom certificate key. To do that, add the following to `/etc/gitlab/gitlab.rb`

   ```ruby
   gitlab_rails['registry_key_path'] = "/custom/path/to/registry-key.key"
   # registry['internal_key'] should contain the contents of the custom key
   # file. Line breaks in the key file should be marked using `\n` character
   # Example:
   registry['internal_key'] = "---BEGIN RSA PRIVATE KEY---\nMIIEpQIBAA\n"
   ```

   **Note:** The file specified at `registry_key_path` gets populated with the content specified by `internal_key`, each time reconfigure is executed. If no file is specified, omnibus-gitlab will default it to `/var/opt/gitlab/gitlab-rails/etc/gitlab-registry.key` and will populate it.

1. Save the file and [reconfigure GitLab](restart_gitlab.md#omnibus-gitlab-reconfigure) for the changes to take effect.

**Installations from source**

1. Open `/home/git/gitlab/config/gitlab.yml`, and edit the configuration settings under `registry`:

   ```
   ## Container Registry
   
   registry:
     enabled: true
     host: "registry.gitlab.example.com"
     port: "5005"
     api_url: "http://localhost:5000"
     path: /var/opt/gitlab/gitlab-rails/shared/registry
     key: /var/opt/gitlab/gitlab-rails/certificate.key
     issuer: omnibus-gitlab-issuer
   ```

1. Save the file and [restart GitLab](restart_gitlab.md#installations-from-source) for the changes to take effect.

## Storage limitations

Currently, there is no storage limitation, which means a user can upload an infinite amount of Docker images with arbitrary sizes. This setting will be configurable in future releases.

## Configure Container Registry notifications

You can configure the Container Registry to send webhook notifications in response to events happening within the registry.

Read more about the Container Registry notifications config options in the [Docker Registry notifications documentation](https://docs.docker.com/registry/notifications/).

> **Note:** Multiple endpoints can be configured for the Container Registry.

**Omnibus GitLab installations**

To configure a notification endpoint in Omnibus:

1. Edit `/etc/gitlab/gitlab.rb`:

   ```ruby
   registry['notifications'] = [
     {
       'name' => 'test_endpoint',
       'url' => 'https://gitlab.example.com/notify',
       'timeout' => '500ms',
       'threshold' => 5,
       'backoff' => '1s',
       'headers' => {
         "Authorization" => ["AUTHORIZATION_EXAMPLE_TOKEN"]
       }
     }
   ]
   ```

1. Save the file and [reconfigure GitLab](restart_gitlab.md#omnibus-gitlab-reconfigure) for the changes to take effect.

---

**Installations from source**

Configuring the notification endpoint is done in your registry config YML file created when you [deployed your docker registry](https://docs.docker.com/registry/deploying/).

Example:

```
notifications:
  endpoints:
    - name: alistener
      disabled: false
      url: https://my.listener.com/event
      headers: <http.Header>
      timeout: 500
      threshold: 5
      backoff: 1000
```

## Using self-signed certificates with Container Registry

If you're using a self-signed certificate with your Container Registry, you might encounter issues during the CI jobs like the following:

```
Error response from daemon: Get registry.example.com/v1/users/: x509: certificate signed by unknown authority
```

The Docker daemon running the command expects a cert signed by a recognized CA, thus the error above.

While GitLab doesn't support using self-signed certificates with Container Registry out of the box, it is possible to make it work if you follow [Docker's documentation](https://docs.docker.com/registry/insecure/#use-self-signed-certificates). You may find some additional information in [issue 18239](https://gitlab.com/gitlab-org/gitlab-ce/issues/18239).

## Troubleshooting

When using AWS S3 with the GitLab registry, an error may occur when pushing large images. Look in the Registry log for the following error:

```
level=error msg="response completed with error" err.code=unknown err.detail="unexpected EOF" err.message="unknown error"
```

To resolve the error specify a `chunksize` value in the Registry configuration. Start with a value between `25000000` (25MB) and `50000000` (50MB).

**For Omnibus installations**

1. Edit `/etc/gitlab/gitlab.rb`:

   ```ruby
   registry['storage'] = {
     's3' => {
       'accesskey' => 'AKIAKIAKI',
       'secretkey' => 'secret123',
       'bucket'    => 'gitlab-registry-bucket-AKIAKIAKI',
       'chunksize' => 25000000
     }
   }
   ```

1. Save the file and [reconfigure GitLab](restart_gitlab.md#omnibus-gitlab-reconfigure) for the changes to take effect.

---

**For installations from source**

1. Edit `config/gitlab.yml`:

   ```yaml
   storage:
     s3:
       accesskey: 'AKIAKIAKI'
       secretkey: 'secret123'
       bucket:    'gitlab-registry-bucket-AKIAKIAKI'
       chunksize: 25000000
   ```

1. Save the file and [restart GitLab](restart_gitlab.md#installations-from-source) for the changes to take effect.