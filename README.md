# Kevin-Tour-Solution-
Una experiencia inolvidable 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kevin Tour Solution | Excursiones Punta Cana</title>

<style>
:root{
  --azul:#0b5ed7;
  --gris:#f4f6f9;
  --oscuro:#1f2937;
  --verde:#25d366;
}

*{box-sizing:border-box}

body{
  margin:0;
  font-family: "Segoe UI", Arial, sans-serif;
  background:var(--gris);
  color:var(--oscuro);
}

header{
  background:#ffffff;
  border-bottom:1px solid #e5e7eb;
  padding:30px 20px;
  text-align:center;
}

header h1{
  margin:0;
  font-size:2.2em;
  letter-spacing:1px;
}

header p{
  margin:8px 0 0;
  color:#555;
}

.hero{
  background:linear-gradient(120deg,#0b5ed7,#1d4ed8);
  color:#fff;
  text-align:center;
  padding:60px 20px;
}

.hero p{
  max-width:800px;
  margin:auto;
  font-size:1.1em;
}

.btn{
  display:inline-block;
  margin:15px 8px 0;
  padding:14px 26px;
  border-radius:6px;
  text-decoration:none;
  font-weight:600;
}

.btn-whatsapp{background:var(--verde);color:#fff}
.btn-pay{background:#ffffff;color:#0b5ed7}

section{
  max-width:1200px;
  margin:auto;
  padding:60px 20px;
}

h2{
  text-align:center;
  margin-bottom:10px;
}

.subtitle{
  text-align:center;
  color:#666;
  margin-bottom:40px;
}

.excursion{
  background:#fff;
  border-radius:8px;
  margin-bottom:50px;
  overflow:hidden;
  box-shadow:0 6px 18px rgba(0,0,0,.06);
}

.excursion-header{
  padding:25px;
  border-bottom:1px solid #e5e7eb;
}

.excursion-header h3{
  margin:0;
}

.excursion-header p{
  margin:8px 0 0;
  color:#555;
}

.excursion-content{
  padding:25px;
}

.badge{
  display:inline-block;
  background:#e0ecff;
  color:#0b5ed7;
  padding:6px 12px;
  border-radius:4px;
  font-size:.9em;
  margin-bottom:15px;
}

.gallery, .videos{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
  gap:12px;
  margin-top:20px;
}

.placeholder{
  background:#e5e7eb;
  border:2px dashed #cbd5e1;
  height:150px;
  display:flex;
  align-items:center;
  justify-content:center;
  color:#64748b;
  font-size:.9em;
  border-radius:6px;
}

.actions{
  text-align:center;
  margin-top:30px;
}

footer{
  background:#111827;
  color:#d1d5db;
  text-align:center;
  padding:30px 20px;
}

footer p{margin:6px 0}

.whatsapp-float{
  position:fixed;
  right:20px;
  bottom:20px;
  background:var(--verde);
  color:#fff;
  padding:16px;
  border-radius:50%;
  text-decoration:none;
  font-size:20px;
  box-shadow:0 6px 16px rgba(0,0,0,.3);
}
</style>
</head>

<body>

<header>
  <h1>Kevin Tour Solution</h1>
  <p>Excursiones y experiencias en Bávaro – Punta Cana</p>
</header>

<div class="hero">
  <p>
    Operador local especializado en excursiones en Punta Cana.  
    Todas nuestras experiencias incluyen <b>transporte desde y hacia tu hotel</b>,  
    atención personalizada y soporte directo por WhatsApp.
  </p>

  <a class="btn btn-whatsapp" href="https://wa.me/18091234567">Atención por WhatsApp</a>
  <a class="btn btn-pay" href="#">Pago con tarjeta</a>
</div>

<section>
  <h2>Catálogo de Excursiones</h2>
  <p class="subtitle">Selecciona tu experiencia y contáctanos para disponibilidad</p>

  <!-- ISLA SAONA -->
  <div class="excursion">
    <div class="excursion-header">
      <h3>Isla Saona</h3>
      <p>Excursión de día completo en catamarán</p>
    </div>

    <div class="excursion-content">
      <span class="badge">🚐 Transporte incluido</span>
      <p>
        Salida desde tu hotel en Bávaro o Punta Cana.  
        Incluye catamarán, piscina natural, almuerzo y tiempo libre en la isla.
      </p>

      <b>Galería de fotos</b>
      <div class="gallery">
        <div class="placeholder">Foto real de Isla Saona</div>
        <div class="placeholder">Foto real de catamarán</div>
        <div class="placeholder">Foto real de piscina natural</div>
        <div class="placeholder">Foto real de playa</div>
        <div class="placeholder">Foto real de grupo</div>
      </div>

      <b style="display:block;margin-top:20px">Videos reales</b>
      <div class="videos">
        <div class="placeholder">Video real grabado por la empresa</div>
        <div class="placeholder">Video real de la excursión</div>
      </div>

      <div class="actions">
        <p><b>Precio:</b> USD 80 por persona</p>
        <a class="btn btn-whatsapp" href="https://wa.me/18091234567">Solicitar información</a>
        <a class="btn btn-pay" href="#">Pagar con tarjeta</a>
      </div>
    </div>
  </div>

  <!-- DUPLICAR BLOQUE PARA OTRAS EXCURSIONES -->
  <!-- Buggies, Catalina, Dolphin, Coco Bongo, Safari, Monkeyland, Zipline, etc -->

</section>

<footer>
  <p>Kevin Tour Solution</p>
  <p>Bávaro – Punta Cana, República Dominicana</p>
  <p>Transporte incluido en todas las excursiones</p>
  <p>© 2026</p>
</footer>

<a class="whatsapp-float" href="https://wa.me/18091234567">💬</a>

</body>
</html>
