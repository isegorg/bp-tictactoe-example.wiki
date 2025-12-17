<h1>📘 Behavior: Draw</h1>

<h2>1. Description</h2>

<p>This <em>behavior</em> indicates the draw condition of the game and declares the end of the game when all possible moves have been made without a victory.</p>

<p>Once 9 <em>moveAccepted</em> events in different positions are generated, the system will emit a gameOver event, with no information in its data, as follows:/p>

<blockquote>
  <p><code">{"name":"gameOver","type":"eventFired"}</code></p>
</blockquote>

<h2>2. Examples</h2>

<p>The following examples have been developed:</p>

<h3>Combination 1</h3>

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
      <td><code>{"name":"move","data":{"row":2,"col":2}}</code></td>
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
      <td><code>{"name":"move","data":{"row":2,"col":1}}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":2,"col":1},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":2,"col":1,"player":"X"},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Input</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":3,"col":1}}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":3,"col":1},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":3,"col":1,"player":"O"},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Input</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":1,"col":3}}</code></td>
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
    <tr>
      <td colspan="2" align="center"><strong>Input</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":1,"col":2}}</code></td>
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
      <td><code>{"name":"move","data":{"row":3,"col":2}}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":3,"col":2},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":3,"col":2,"player":"X"},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Input</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":2,"col":3}}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":2,"col":3},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":2,"col":3,"player":"O"},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Input</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":3,"col":3}}</code></td>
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
    <tr>
      <td><code>{"name":"gameOver","type":"eventFired"}</code></td>
    </tr>
  </tbody>
</table>

