<h1>📘 Behavior: Square Taken</h1>

<h2>1. Description</h2>

<p>This <em>behavior</em> indicates that a position can only be occupied once.</p>

<p>Once a <em>moveAccepted</em> event is generated for a position <em>row</em> and <em>col</em>, no more such events will be generated for that position, regardless of the <em>player</em>.</p>

<blockquote>
  <p><code">{"name":"moveAccepted","data":{"player":&lt;player&gt;,"row":&lt;row&gt;,"col":&lt;col&gt;},"type":"eventFired"}</code></p>
</blockquote>

<h2>2. Examples</h2>

<p>The following examples have been developed:</p>

<h3>Corner</h3>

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
      <td><code>{"name":"move","data":{"row":1,"col":1},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>NONE</code></td>
    </tr>
  </tbody>
</table>

<h3>Center</h3>

<table>
  <thead>
    <tr>
      <th>Input</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>{"name":"move","data":{"row":2, "col":2}}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":2,"col":2},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":2,"col":2,"player":"X"},"type":"eventFired"}</code></td>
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
      <td><code>NONE</code></td>
    </tr>
  </tbody>
</table>

<h3>Edges</h3>

<table>
  <thead>
    <tr>
      <th>Input</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>{"name":"move","data":{"row":1, "col":2}}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":1,"col":2},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":1,"col":2,"player":"X"},"type":"eventFired"}</code></td>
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
      <td><code>NONE</code></td>
    </tr>
  </tbody>
</table>

<h3>Non-consecutive movements</h3>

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
      <td><code>{"name":"move","data":{"row":1,"col":1},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>NONE</code></td>
    </tr>
  </tbody>
</table>