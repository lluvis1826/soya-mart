<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Soya Mart - Tienda</title>

<style>
body {
    font-family: Arial;
    margin: 0;
    background: #f0fdf4;
}

header {
    background: #4CAF50;
    color: white;
    text-align: center;
    padding: 20px;
}

.section {
    padding: 20px;
    margin: 15px;
    background: white;
    border-radius: 10px;
}

.products {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 15px;
}

.product {
    background: #e8f5e9;
    padding: 15px;
    border-radius: 10px;
    text-align: center;
}

button {
    background: #25D366;
    color: white;
    border: none;
    padding: 10px;
    border-radius: 8px;
    cursor: pointer;
}

.whatsapp-float {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: #25D366;
    color: white;
    padding: 15px;
    border-radius: 50%;
    font-size: 20px;
    text-decoration: none;
}
</style>
</head>

<body>

<header>
    <h1>Soya Mart</h1>
    <p>Lluvia Aguirre</p>
</header>

<div class="section">
    <h2>🍪 Productos</h2>

    <div class="products">

        <div class="product">
            <h3>Galletas de coco</h3>
            <p>$30</p>
            <button onclick="ordenar('Galletas de coco')">Pedir</button>
        </div>

        <div class="product">
            <h3>Galletas de avena</h3>
            <p>$30</p>
            <button onclick="ordenar('Galletas de avena')">Pedir</button>
        </div>

        <div class="product">
            <h3>Galletas de ajonjolí</h3>
            <p>$30</p>
            <button onclick="ordenar('Galletas de ajonjolí')">Pedir</button>
        </div>

        <div class="product">
            <h3>Leche de soya en polvo</h3>
            <p>$80</p>
            <button onclick="ordenar('Leche de soya en polvo')">Pedir</button>
        </div>

        <div class="product">
            <h3>Cereal de almohaditas</h3>
            <p>$50</p>
            <button onclick="ordenar('Cereal de almohaditas')">Pedir</button>
        </div>

    </div>
</div>

<div class="section">
    <h2>⏰ Horarios</h2>
    <p>Domingo a Viernes</p>
    <p>8:00 AM - 6:00 PM</p>
</div>

<script>
function ordenar(producto) {
    let numero = "527461173463";
    let mensaje = "Hola, quiero pedir: " + producto;
    let url = "https://wa.me/" + numero + "?text=" + encodeURIComponent(mensaje);
    window.open(url, '_blank');
}
</script>

<a class="whatsapp-float" href="https://wa.me/527461173463" target="_blank">💬</a>

</body>
</html>
