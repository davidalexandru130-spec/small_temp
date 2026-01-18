<!DOCTYPE html>
<html lang="ro">
<head>
  <meta charset="UTF-8">
  <title>Calculator Temperatura</title>
</head>
<body>

<h2>🌡️ Conversie Celsius ↔ Fahrenheit</h2>

<p>Introduceți temperatura în Celsius:</p>
<input type="number" id="celsius" placeholder="Ex: 25">

<button onclick="converteste()">Converteste</button>

<p id="rezultat"></p>

<script>
function converteste() {
    const c = document.getElementById("celsius").value;
    if(c === "") {
        alert("Introdu o valoare!");
        return;
    }
    const f = (c * 9/5) + 32;
    document.getElementById("rezultat").innerText = `${c}°C = ${f.toFixed(1)}°F`;
}
</script>

</body>
</html>
