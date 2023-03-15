<!DOCTYPE html>
<html>
<body>
<h2>Ejemplo y explicación de Kotlin de Box en Compose</h2>
<p>El componente <code>Box</code> en Compose es un contenedor que permite agrupar otros componentes en una caja rectangular. A diferencia de otros contenedores como <code>Column</code> y <code>Row</code>, <code>Box</code> no impone ninguna restricción en la disposición de sus hijos y los coloca en el centro de la caja por defecto.</p>
<p>Aquí te dejo un ejemplo de cómo usar <code>Box</code> en Compose en Kotlin:</p>
<pre><code class="language-kotlin">
Box(
    Modifier
        .fillMaxSize()
        .background(Color.Blue)
) {
    Text(
        text = "Hello, world!",
        color = Color.White,
        fontSize = 24.sp,
        fontWeight = FontWeight.Bold,
        modifier = Modifier.align(Alignment.Center)
    )
}
</code></pre>
<p>En este ejemplo, estamos creando una caja (<code>Box</code>) que ocupa todo el tamaño disponible de su contenedor padre (<code>Modifier.fillMaxSize()</code>). Además, le hemos asignado un color de fondo azul (<code>Modifier.background(Color.Blue)</code>).</p>
<p>Dentro de la caja, hemos añadido un componente <code>Text</code> con el mensaje "Hello, world!" en color blanco (<code>Color.White</code>), con un tamaño de fuente grande (<code>24.sp</code>) y negrita (<code>FontWeight.Bold</code>). Hemos utilizado <code>Modifier.align(Alignment.Center)</code> para alinear el componente <code>Text</code> en el centro de la caja.</p>
<p>Como puedes ver, el componente <code>Box</code> es muy útil para agrupar otros componentes y aplicarles estilos o alineaciones de manera sencilla. Puedes experimentar con diferentes disposiciones y estilos dentro de una caja <code>Box</code> para crear diseños complejos y personalizados en Compose.</p>
</body>
</html>