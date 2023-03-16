<h2>Componentes básicos de Compose en Kotlin</h2>
<p>Compose es una biblioteca de IU para Android que utiliza la sintaxis declarativa de Kotlin para crear interfaces de usuario flexibles y dinámicas. Algunos de los componentes básicos de Compose son:</p>
<ol>
  <li><b>Text:</b> El componente Text se utiliza para mostrar texto en la pantalla. Por ejemplo, el siguiente código muestra un Text con el mensaje "Hola, mundo!":</li>
</ol>
<pre><code class="language-kotlin">Text("Hola, mundo!")
</code></pre>
<ol start="2">
  <li><b>Image:</b> El componente Image se utiliza para mostrar imágenes en la pantalla. Por ejemplo, el siguiente código muestra una imagen desde una URL:</li>
</ol>
<pre><code class="language-kotlin">Image(
    painter = rememberCoilPainter(request = "https://mi-imagen.com/imagen.jpg"),
    contentDescription = "Mi imagen"
)
</code></pre>
<ol start="3">
  <li><b>Button:</b> El componente Button se utiliza para crear botones en la pantalla. Por ejemplo, el siguiente código crea un botón con el texto "Clickeame":</li>
</ol>
<pre><code class="language-kotlin">Button(onClick = { /* Lógica al clickear */ }) {
    Text("Clickeame")
}
</code></pre>
<ol start="4">
  <li><b>Scaffold:</b> El componente Scaffold se utiliza para crear una pantalla con una barra de herramientas y un contenido principal. Por ejemplo, el siguiente código crea un Scaffold con una barra de herramientas y un Text como contenido principal:</li>
</ol>
<pre><code class="language-kotlin">Scaffold(
    topBar = {
        TopAppBar(
            title = { Text("Mi pantalla") }
        )
    }
) {
    Text("Contenido principal")
}
</code></pre>
<ol start="5">
  <li><b>Column:</b> El componente Column se utiliza para colocar varios componentes en una columna vertical. Por ejemplo, el siguiente código coloca un Text y un Button en una columna:</li>
</ol>
<pre><code class="language-kotlin">Column {
    Text("Este es un texto")
    Button(onClick = { /* Lógica al clickear */ }) {
        Text("Clickeame")
    }
}
</code></pre>
<p>Estos son solo algunos ejemplos de los componentes básicos de Compose. Con Compose, puedes crear interfaces de usuario altamente personalizables y dinámicas utilizando la sintaxis declarativa de Kotlin.</p>
