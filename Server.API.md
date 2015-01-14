<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Server</h1>
<section>
<header>
<h2>
Server
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Server"><span class="type-signature"></span>new Server<span class="signature">(conf)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Constructor of server</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>conf</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>configuration (console options)</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/beevelop/corci-master/blob/master/Server.js">Server.js</a>
<span>, </span>
<a href="https://github.com/beevelop/corci-master/blob/master/Server.js#L25">lineno 25</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="getSocket"><span class="type-signature"></span>getSocket<span class="signature">()</span><span class="type-signature"> &rarr; {Socket}</span></h4>
</dt>
<dd>
<div class="description">
<p>Initiates socket</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/beevelop/corci-master/blob/master/Server.js">Server.js</a>
<span>, </span>
<a href="https://github.com/beevelop/corci-master/blob/master/Server.js#L143">lineno 143</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<ul>
<li>new socket object</li>
</ul>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Socket</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="init"><span class="type-signature"></span>init<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Initialise the Server
and bind the sockets (Agent, Client, WWW)
and begin reading the previous builds afterwards</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/beevelop/corci-master/blob/master/Server.js">Server.js</a>
<span>, </span>
<a href="https://github.com/beevelop/corci-master/blob/master/Server.js#L97">lineno 97</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="readPreviousBuilds"><span class="type-signature"></span>readPreviousBuilds<span class="signature">(<span class="optional">err</span>, builds)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Reads + parses the found builds and stores the generated <code>Build</code> objects</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Argument</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>err</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>error object (globbing failed) or null</p></td>
</tr>
<tr>
<td class="name"><code>builds</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>array of found build.json files</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/beevelop/corci-master/blob/master/Server.js">Server.js</a>
<span>, </span>
<a href="https://github.com/beevelop/corci-master/blob/master/Server.js#L46">lineno 46</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="start"><span class="type-signature"></span>start<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Initiates the http server with express</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/beevelop/corci-master/blob/master/Server.js">Server.js</a>
<span>, </span>
<a href="https://github.com/beevelop/corci-master/blob/master/Server.js#L125">lineno 125</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="stop"><span class="type-signature"></span>stop<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Clear the processQueue interval,
close the socket and exit the process</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/beevelop/corci-master/blob/master/Server.js">Server.js</a>
<span>, </span>
<a href="https://github.com/beevelop/corci-master/blob/master/Server.js#L153">lineno 153</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>