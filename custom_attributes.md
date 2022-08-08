<html>
<body>
<!--StartFragment--><h1 data-sourcepos="1:1-1:23" dir="auto">Custom Attributes API</h1>
<p data-sourcepos="3:1-3:75" dir="auto">Every API call to custom attributes must be authenticated as administrator.</p>
<p data-sourcepos="5:1-6:62" dir="auto">Custom attributes are currently available on users, groups, and projects,
which will be referred to as "resource" in this documentation.</p>
<h2 data-sourcepos="8:1-8:25" dir="auto">
<a id="user-content-list-custom-attributes" class="anchor" href="#list-custom-attributes" aria-hidden="true"></a>List custom attributes</h2>
<p data-sourcepos="10:1-10:40" dir="auto">Get all custom attributes on a resource.</p>
<pre class="code highlight js-syntax-highlight plaintext white" lang="plaintext" v-pre="true"><code><span id="LC1" class="line" lang="plaintext">GET /users/:id/custom_attributes</span>
<span id="LC2" class="line" lang="plaintext">GET /groups/:id/custom_attributes</span>
<span id="LC3" class="line" lang="plaintext">GET /projects/:id/custom_attributes</span></code></pre>


Attribute | Type | Required | Description
-- | -- | -- | --
id | integer | yes | The ID of a resource


<pre class="code highlight js-syntax-highlight shell white" lang="shell" v-pre="true"><code><span id="LC1" class="line" lang="shell">curl <span class="nt">--request</span> DELETE <span class="nt">--header</span> <span class="s2">"PRIVATE-TOKEN: &lt;your_access_token&gt;"</span> https://gitlab.example.com/api/v4/users/42/custom_attributes/location</span></code></pre><!--EndFragment-->
</body>
</html>