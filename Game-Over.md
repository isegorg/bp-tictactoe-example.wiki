<h1>📘 Behavior: Game Over</h1>

<h2>1. Description</h2>

<p>This <em>behavior</em> indicates that no event can be emitted after the <em>gameOver</em> event</p>

<h2>2. Examples</h2>

<p>The following examples have been developed from the player wins examples:</p>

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
      <td><code>{"name":"move","data":{"row":2,"col":1}}</code></td>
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
      <td><code>{"name":"move","data":{"row":1,"col":2}}</code></td>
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
      <td><code>{"name":"gameOver","data":{"winner":"X"},"type":"eventFired"}</code></td>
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
      <td><code>NONE</code></td>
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
      <td><code>{"name":"move","data":{"row":3,"col":1}}</code></td>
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
    <tr>
      <td><code>{"name":"gameOver","data":{"winner":"X"},"type":"eventFired"}</code></td>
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
      <td><code>NONE</code></td>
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
      <td><code>{"name":"move","data":{"row":3,"col":2}}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":3,"col":2},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"moveAccepted","data":{"row":3,"player":"X","col":2},"type":"eventFired"}</code></td>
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
      <td><code> {"name":"moveAccepted","data":{"col":1,"player":"O","row":3},"type":"eventFired"}</code></td>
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
      <td><code>{"name":"moveAccepted","data":{"row":1,"col":3,"player":"O"},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td><code>{"name":"gameOver","data":{"winner":"O"},"type":"eventFired"}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Input</strong></td>
    </tr>
    <tr>
      <td><code>{"name":"move","data":{"row":1,"col":1}}</code></td>
    </tr>
    <tr>
      <td colspan="2" align="center"><strong>Output</strong></td>
    </tr>
    <tr>
      <td><code>NONE</code></td>
    </tr>
  </tbody>
</table>