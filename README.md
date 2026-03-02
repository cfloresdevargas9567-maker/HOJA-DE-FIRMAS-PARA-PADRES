# HOJA-DE-FIRMAS-PARA-PADRES
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Signing Sheet</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
  body { font-family: Arial, sans-serif; background: #f5f5f5; padding: 20px; }
  h1 { text-align: center; }
  .box { background: white; padding: 15px; border-radius: 10px; max-width: 600px; margin: auto; }
  label { font-weight: bold; }
  canvas { border: 1px solid #000; width: 100%; height: 120px; margin-bottom: 10px; }
  button { margin-top: 10px; padding: 10px; width: 100%; font-size: 16px; }
  .child-section { margin-bottom: 20px; }
</style>
</head>
<body>
<div class="box">
  <h1>Signing Sheet</h1>
  <p><strong>Familia:</strong> <span id="familia">General</span></p>

  <div id="children-container"></div>

  <button onclick="agregarFirma()">Agregar niño/a</button>
  <button onclick="limpiarTodas()">Limpiar todas las firmas</button>
</div>

<script>
  // Leer apellido desde el link
  const params = new URLSearchParams(window.location.search);
  const familia = params.get("familia") || "General";
  document.getElementById("familia").textContent = familia;

  const container = document.getElementById("children-container");

  // Función para agregar sección de niño/a
  function agregarFirma() {
    const index = container.children.length + 1;
    const div = document.createElement("div");
    div.className = "child-section";
    div.innerHTML = `
      <label>Nombre del niño/a ${index}:</label><br>
      <input type="text" style="width:100%; margin-bottom:5px;"><br>
      <label>Firma:</label>
      <canvas></canvas>
      <button onclick="guardarFirma(this)">Guardar Firma</button>
      <button onclick="limpiarFirma(this)">Limpiar Firma</button>
    `;
    container.appendChild(div);
    const canvas = div.querySelector("canvas");
    iniciarFirma(canvas);
  }

  // Iniciar canvas para dibujar
  function iniciarFirma(canvas) {
    const ctx = canvas.getContext("2d");
    let dibujando = false;

    function resizeCanvas() {
      canvas.width = canvas.offsetWidth;
      canvas.height = canvas.offsetHeight;
    }
    resizeCanvas();

    canvas.addEventListener("mousedown", e => {
      dibujando = true;
      ctx.beginPath();
      ctx.moveTo(e.offsetX, e.offsetY);
    });
    canvas.addEventListener("mousemove", e => {
      if (!dibujando) return;
      ctx.lineTo(e.offsetX, e.offsetY);
      ctx.stroke();
    });
    canvas.addEventListener("mouseup", () => dibujando = false);

    canvas.addEventListener("touchstart", e => {
      dibujando = true;
      const t = e.touches[0];
      ctx.beginPath();
      ctx.moveTo(t.clientX - canvas.offsetLeft, t.clientY - canvas.offsetTop);
    });
    canvas.addEventListener("touchmove", e => {
      if (!dibujando) return;
      const t = e.touches[0];
      ctx.lineTo(t.clientX - canvas.offsetLeft, t.clientY - canvas.offsetTop);
      ctx.stroke();
    });
    canvas.addEventListener("touchend", () => dibujando = false);
  }

  // Guardar firma individual
  function guardarFirma(btn) {
    const div = btn.parentElement;
    const canvas = div.querySelector("canvas");
    const nombre = div.querySelector("input").value || "sin_nombre";
    const data = canvas.toDataURL();
    const a = document.createElement("a");
    const fecha = new Date();
    const fechaStr = fecha.toISOString().slice(0,16).replace("T","_");
    a.href = data;
    a.download = `firma_${familia}_${nombre}_${fechaStr}.png`;
    a.click();
  }

  // Limpiar firma individual
  function limpiarFirma(btn) {
    const div = btn.parentElement;
    const canvas = div.querySelector("canvas");
    const ctx = canvas.getContext("2d");
    ctx.clearRect(0, 0, canvas.width, canvas.height);
  }

  // Limpiar todas las firmas
  function limpiarTodas() {
    const canvases = container.querySelectorAll("canvas");
    canvases.forEach(c => {
      const ctx = c.getContext("2d");
      ctx.clearRect(0, 0, c.width, c.height);
    });
  }

  // Inicialmente agregar al menos 1 niño
  agregarFirma();
</script>
</body>
</html>
