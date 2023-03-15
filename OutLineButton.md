<!DOCTYPE html>
<html>
<body>
<h2>OutlinedButton en Compose con Kotlin</h2>
<p>El componente <code>OutlinedButton</code> en Compose es similar a <code>Button</code>, pero con un estilo de bordeado y de fondo en lugar de un color de fondo sólido. Es útil para resaltar la acción de un botón sin distraer al usuario de otros elementos de la interfaz de usuario. </p>
<p>Aquí te mostramos un ejemplo de cómo usar <code>OutlinedButton</code> en Compose en Kotlin:</p>
<pre><code class="language-kotlin">
OutlinedButton(onClick = { /* Lógica de acción */ }) {
    Text("Pulsa aquí")
}
</code></pre>
<p>En este ejemplo, estamos creando un componente <code>OutlinedButton</code> que muestra el texto "Pulsa aquí". Cuando el usuario pulsa el botón, se ejecuta la lógica de acción especificada dentro de las llaves {}. </p>
<p>También puedes añadir otras propiedades a <code>OutlinedButton</code> para personalizar su apariencia y comportamiento, como un color de borde, un estado de activación o un icono. </p>
<p>En resumen, <code>OutlinedButton</code> es un componente básico en Compose que permite resaltar la acción de un botón sin distraer al usuario de otros elementos de la interfaz de usuario. Puedes personalizar su apariencia y comportamiento para adaptarlo a las necesidades de tu aplicación.</p>


<p>Ejemplo de <code>OutlinedButton</code></p>

<pre><code class="language-kotlin">
Column(Modifier.fillMaxWidth(), Arrangement.Center, Alignment.CenterHorizontally) {
        OutlinedButton(
            onClick = { /* Acción del botón */ },
            border = BorderStroke(2.dp, Color.Blue), // personaliza el color del borde y el ancho
            shape = RoundedCornerShape(10.dp) // personaliza la forma del botón
        ) {
            Row(verticalAlignment = Alignment.CenterVertically) {
                Icon(Icons.Filled.AccountBox, contentDescription = null) // agrega un icono al botón
                Spacer(modifier = Modifier.width(8.dp))
                Text(text = "Botón de contorno") // agrega un texto al botón
            }
        }
    }
</code></pre>
<p> Visualización de  <code>OutlinedButton</code> :</p>
![outlinebutton](https://user-images.githubusercontent.com/90219206/225450693-eb9afd7f-4a1a-4868-abc6-eb9b59193ff4.JPG)

</body>
</html>
![outlinebutton](https://user-images.githubusercontent.com/90219206/225450693-eb9afd7f-4a1a-4868-abc6-eb9b59193ff4.JPG)
