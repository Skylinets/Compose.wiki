<!DOCTYPE html>
<html>
<body>
<h2>Column en Compose con Kotlin</h2>
<p>El componente <code>Column</code> en Compose permite agrupar otros componentes en una columna vertical. Es útil para crear diseños de pantalla que muestran información de manera secuencial, como una lista de elementos o un formulario de registro. </p>
<p>Aquí te mostramos un ejemplo de cómo usar <code>Column</code> en Compose en Kotlin:</p>
<pre><code class="language-kotlin">
Column(
    Modifier.fillMaxSize()
) {
    Text(text = "Primer elemento")
    Text(text = "Segundo elemento")
    Text(text = "Tercer elemento")
}
</code></pre>
<p>En este ejemplo, estamos creando una columna vertical que ocupa todo el tamaño disponible de su contenedor padre (<code>Modifier.fillMaxSize()</code>). Dentro de la columna, hemos añadido tres componentes <code>Text</code> que muestran tres elementos de una lista.</p>
<p>Como puedes ver, el componente <code>Column</code> es muy útil para agrupar componentes de manera vertical y crear diseños de pantalla claros y organizados. Puedes añadir tantos componentes como quieras a una columna y aplicarles estilos y propiedades individualmente para crear diseños complejos y personalizados en Compose.</p>
</body>
</html>