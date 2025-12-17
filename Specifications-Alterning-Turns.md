<h1>📘 Behavior: Alternig Turns</h1>

<h2>1. Description</h2>

<p>This <em>behavior</em> enforces a strict alternation of turns between players X and O. It listens for <em>move</em> events and, for each one it receives, generates a <em>moveAccepted</em> event indicating which player that move belongs to..</p>

<p>By introducing an event into the system in the following way:</p>

<blockquote>
  <p><code>{"name":"move","data":{"row":&lt;row&gt;, "col":&lt;col&gt;}}</code></p>
</blockquote>

<p>The system will fire events as follows:</p>

<blockquote>
  <p><code>{"name":"move","data":{"row":&lt;row&gt;,"col":&lt;col&gt;},"type":"eventFired"}</code></p>
  <p><code">{"name":"moveAccepted","data":{"player":"&lt;player&gt;","row":&lt;row&gt;,"col":&lt;col&gt;},"type":"eventFired"}</code></p>
</blockquote>

<p>The first <em>move</em> event will generate a <em>moveAccepted</em> with player <em>X</em>, and from there it will alternate between player <em>O</em> and <em>X</em>.</p>

<h2>2. Examples</h2>

<p>The following examples have been developed:</p>

<h3>Horizontal</h3>
<table>
  <thead>
    <tr>
      <th>Input</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>{"name":"move","data":{"row":1, "col":1}}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":1,"col":1},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":1,"col":1,"player":"X"},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Input</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":1,"col":2},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":1,"col":2},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":1,"col":2,"player":"O"},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Input</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":1,"col":3},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":1,"col":3},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":1,"col":3,"player":"X"},"type":"eventFired"}</code></td>
    </tr>
  </tbody>
</table>

<h3>Vertical</h3>
<table>
  <thead>
    <tr>
      <th>Input</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>{"name":"move","data":{"row":1, "col":1}}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":1,"col":1},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":1,"col":1,"player":"X"},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Input</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":2,"col":1},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":2,"col":1},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":2,"col":1,"player":"O"},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Input</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":3,"col":1},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":3,"col":1},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":3,"col":1,"player":"X"},"type":"eventFired"}</code></td>
    </tr>
  </tbody>
</table>

<h3>Diagonal</h3>
<table>
  <thead>
    <tr>
      <th>Input</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>{"name":"move","data":{"row":1, "col":1}}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":1,"col":1},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":1,"col":1,"player":"X"},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Input</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":2,"col":2},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":2,"col":2},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":2,"col":2,"player":"O"},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Input</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":3,"col":3},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":3,"col":3},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":3,"col":3,"player":"X"},"type":"eventFired"}</code></td>
    </tr>
  </tbody>
</table>
