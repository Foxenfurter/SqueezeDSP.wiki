<html>
<body>
<!--StartFragment--><html><head></head><body><h1>LMS Plugin Development: JS/CSS Cache Busting</h1>
<h2>The Problem</h2>
<p>When developing LMS plugins, browsers cache JS and CSS files aggressively. Editing a script file does not guarantee the browser will fetch the updated version. The conventional workaround in the LMS plugin community has been to embed a version string in the filename itself (e.g. <code>sqdsp_core_v00_03a.js</code>), incrementing it with every change. This is a significant development friction point and clutters the codebase.</p>
<p>A hard refresh (Ctrl+Shift+R) does <strong>not</strong> reliably fix this — browsers only send <code>Cache-Control: no-cache</code> on the top-level document request on a hard refresh; sub-resources (JS, CSS) are still served from the disk cache. To force a clean fetch during development, open DevTools and enable <strong>"Disable cache"</strong> in the Network tab, which applies to all requests while DevTools is open.</p>
<hr>
<h2>The Proper Solution: Query String Cache Busting via <code>$params</code></h2>
<p>LMS uses <strong>Template Toolkit (TT)</strong> for plugin page rendering. Page handler functions receive a <code>$params</code> hashref which is passed directly to the TT renderer — any key added to <code>$params</code> becomes available in the template as <code>[% keyname %]</code>. This is the same substitution model as ASP, PHP, JSP etc.; by the time the browser receives the page all <code>[% %]</code> markers are gone and it sees plain values baked into the HTML.</p>
<p>This mechanism can be used to inject a cache-busting token into every JS and CSS URL as a query string parameter, so filenames never need to change.</p>
<hr>
<h2>Implementation</h2>
<h3>Plugin.pm</h3>
<p>Declare the token as a package variable:</p>
<pre><code class="language-perl">our (
    # ... existing variables ...
    $cacheBust,
);
</code></pre>
<p>Generate it once at plugin load time in <code>initPlugin</code>:</p>
<pre><code class="language-perl">sub initPlugin {
    my $class = shift;
    # ... existing init code ...
    $cacheBust = int(rand(99999));
}
</code></pre>
<p>Inject it into <code>$params</code> in the page handler:</p>
<pre><code class="language-perl">sub handleWebIndex {
    my ($client, $params) = @_;
    $params-&gt;{cacheBust}     = $cacheBust;
    $params-&gt;{pluginVersion} = $revision;  # optional, see below
    return Slim::Web::HTTP::filltemplatefile('plugins/SqueezeDSP/index.html', $params) if $client;
}
</code></pre>
<h3>index.html</h3>
<p>Append <code>?v=[% cacheBust %]</code> to every JS and CSS URL:</p>
<pre><code class="language-html">&lt;link rel="stylesheet" type="text/css" href="css/myplugin.css?v=[% cacheBust %]"&gt;
&lt;script type="text/javascript" src="[% webroot %]plugins/MyPlugin/js/mylib.js?v=[% cacheBust %]"&gt;&lt;/script&gt;
</code></pre>
<p>The browser treats <code>mylib.js?v=12345</code> and <code>mylib.js?v=67890</code> as distinct resources, so a new token on LMS restart forces a fresh fetch of all assets. Filenames are now stable and can be named semantically without version suffixes.</p>
<hr>
<h2>Passing Other Data from Perl to the Template</h2>
<p>The same <code>$params</code> mechanism works for any data you want to pass to the page. For example, rather than using a <code>[% PERL %]</code> block in the template to call back into Perl for the plugin version, pass it directly from the handler:</p>
<pre><code class="language-perl">$params-&gt;{pluginVersion} = $revision;
</code></pre>
<p>Then in the template:</p>
<pre><code class="language-html">&lt;span id="version"&gt;[% pluginVersion %]&lt;/span&gt;
</code></pre>
<p>To make values available in JS, emit them into a script block before your other script tags:</p>
<pre><code class="language-html">&lt;script type="text/javascript"&gt;
    var MyPlugin = {
        version:   "[% pluginVersion %]",
        cacheBust: [% cacheBust %],
        webroot:   "[% webroot %]"
    };
&lt;/script&gt;
</code></pre>
<p>This avoids polluting the global namespace and gives JS a single well-defined object for all server-provided values.</p>
<hr>
<h2>Cache Busting Strategies</h2>

Strategy | How it works | Best for
-- | -- | --
Startup token (above) | Random int generated at plugin load | Production and normal development — one fresh fetch per LMS restart
File mtime | (stat($path))[9] read per-request | Active JS-only development without restarting LMS
Plugin version | Tied to $revision in Plugin.pm | Releases — invalidates on every version bump


<p>For most purposes the startup token is the right choice: it's trivially simple, has zero per-request overhead, and aligns with the natural development cycle of restarting LMS after changes.</p>
<hr>
<h2>Why This Isn't Widely Known</h2>
<p>This approach is idiomatic LMS — the core LMS source uses <code>$params</code> injection extensively for its own pages — but it is not documented in plugin development guides. Plugin developers typically encounter the caching problem independently and adopt the filename versioning workaround because it is immediately obvious why it works. The <code>$params</code> pattern requires understanding how the page handler and TT renderer connect, which is not covered in available plugin documentation.</p>
<p>The filename versioning convention also predates query-string cache busting as common practice (it originates from the mid-2000s Squeezebox era), so it became the received community wisdom and has been handed down ever since.</p></body></html><!--EndFragment-->
</body>
</html>