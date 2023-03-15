<!DOCTYPE html>
<html>
<body>
<h2>TextButton en Compose con Kotlin</h2>
<p>El componente <code>TextButton</code> en Compose es similar a <code>Button</code>, pero con un estilo de botón de texto sin bordes. Es útil para integrarse sin problemas en una interfaz de usuario sin destacar demasiado.</p>
<p>Aquí te mostramos un ejemplo de cómo usar <code>TextButton</code> en Compose en Kotlin:</p>
<pre><code class="language-kotlin">
TextButton(onClick = { /* Lógica de acción */ }) {
    Text("Pulsa aquí")
}
</code></pre>
<p>En este ejemplo, estamos creando un componente <code>TextButton</code> que muestra el texto "Pulsa aquí". Cuando el usuario pulsa el botón, se ejecuta la lógica de acción especificada dentro de las llaves {}. </p>
<p>También puedes añadir otras propiedades a <code>TextButton</code> para personalizar su apariencia y comportamiento, como un color de texto, un estado de activación o un icono. </p>
<p>En resumen, <code>TextButton</code> es un componente básico en Compose que permite integrarse sin problemas en una interfaz de usuario sin destacar demasiado. Puedes personalizar su apariencia y comportamiento para adaptarlo a las necesidades de tu aplicación.</p>
</body>
</html>
