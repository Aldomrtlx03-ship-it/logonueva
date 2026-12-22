Kit branding



<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Canvas Martel · Kit de Marca y Manual de Identidad</title>
<link href="https://fonts.googleapis.com/css2?family=Arimo:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --negro:#050505; --blanco:#FAFAF8; --gris:#A5A7AB;
  --rojo:#E30613; --naranja:#F57C00; --amarillo:#FFD500;
  --cian:#00BCEB; --azul:#0047D6;
  --grad:linear-gradient(90deg,#E30613,#F57C00 30%,#FFD500 52%,#F8F8F8 72%,#00BCEB 86%,#0047D6);
}
*{box-sizing:border-box;margin:0;padding:0;-webkit-print-color-adjust:exact;print-color-adjust:exact}
body{font-family:Arimo,Arial,sans-serif;background:#E7E7E4;color:var(--negro);padding-top:74px;line-height:1.55}
.toolbar{position:fixed;top:12px;left:50%;transform:translateX(-50%);z-index:999;background:#050505;color:#fff;padding:10px 14px;border-radius:999px;display:flex;gap:10px;align-items:center;box-shadow:0 10px 30px rgba(0,0,0,.3);white-space:nowrap}
.toolbar b{font-size:13px;letter-spacing:.08em}
.toolbar button{border:0;border-radius:999px;padding:9px 16px;font-weight:700;font-family:inherit;cursor:pointer}
#btnPDF{background:var(--grad);color:#050505}
#btnPrint{background:#fff;color:#050505}
#estado{font-size:12px;opacity:.8}
.page{width:210mm;min-height:297mm;margin:22px auto;background:#fff;box-shadow:0 12px 35px rgba(0,0,0,.18);padding:13mm 12mm;position:relative;overflow:hidden;page-break-after:always}
.dark{background:#050505;color:#FAFAF8}
h1{font-size:48px;line-height:.95;text-transform:uppercase}
h2{font-size:32px;line-height:1.05;text-transform:uppercase;margin-bottom:10px}
h3{font-size:14px;text-transform:uppercase;letter-spacing:.08em}
p{font-size:13.5px}
.small{font-size:11px;color:#666}
.bar{height:12px;border-radius:8px;background:var(--grad);margin:14px 0}
.eyebrow{font-size:11px;font-weight:700;letter-spacing:.18em;text-transform:uppercase;color:var(--azul)}
.dark .eyebrow{color:var(--cian)}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
.grid4{display:grid;grid-template-columns:repeat(4,1fr);gap:14px}
.card{border:1px solid #E2E2DE;border-radius:14px;padding:16px;background:#fff;break-inside:avoid}
.dark .card{background:#111;color:#FAFAF8;border-color:#2a2a2a}
.stage{min-height:145px;border-radius:10px;border:1px solid #E5E5E0;display:flex;align-items:center;justify-content:center;padding:16px;margin-bottom:12px}
.stage svg{width:100%;height:auto;max-height:165px}
button.dl{background:#050505;color:#fff;border:0;border-radius:999px;padding:8px 13px;font-weight:700;font-family:inherit;font-size:12px;cursor:pointer;margin:2px}
.post{aspect-ratio:1/1;border-radius:16px;padding:24px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden}
pre{white-space:pre-wrap;font:12.5px/1.65 Arimo,Arial,sans-serif}
.row{display:flex;gap:14px;align-items:center}
.footer-page{position:absolute;bottom:7mm;left:12mm;right:12mm;display:flex;justify-content:space-between;font-size:10px;letter-spacing:.12em;text-transform:uppercase;opacity:.55}
.prop{display:flex;height:38px;border-radius:999px;overflow:hidden;border:1px solid #ddd;margin:14px 0}
.swatch{height:88px;border-radius:10px;border:1px solid #ddd;margin-bottom:10px}
.icon{width:48px;height:48px;color:var(--azul)}
/* PORTADA */
.page.cover{padding:0;display:flex}
.cover-left{flex:1.15;background:#050505;color:#fff;padding:14mm 12mm;display:flex;flex-direction:column;justify-content:space-between;min-height:297mm}
.cover-right{flex:1;background:var(--grad);display:flex;align-items:center;justify-content:center;padding:30px}
.cover-right svg{width:88%;max-width:380px}
@media print{
  @page{size:A4;margin:0}
  body{background:#fff;padding:0}
  .toolbar{display:none!important}
  .page{margin:0;box-shadow:none;width:210mm;min-height:297mm}
  button.dl{display:none!important}
}
</style>
</head>
<body>

<div class="toolbar">
  <b>CANVAS MARTEL · KIT DE MARCA</b>
  <button id="btnPDF">⬇ Descargar PDF</button>
  <button id="btnPrint">🖨 Imprimir</button>
  <span id="estado">10 páginas A4</span>
</div>

<main id="documento">

<!-- 1 PORTADA -->
<section class="page cover">
  <div class="cover-left">
    <div>
      <p class="eyebrow">Kit de Marca · Manual de Identidad · v1.0</p>
      <p style="color:var(--gris);letter-spacing:.35em;font-weight:700;margin-top:28px">CANVAS</p>
      <h1 style="font-size:92px">MARTEL<span style="color:#fff">.</span></h1>
      <div class="bar"></div>
      <p style="font-size:22px;font-weight:700">Tu imagen, lista para colgar.</p>
      <p style="color:#D8D8D8;margin-top:14px">Marco con vidrio · Canvas<br>Bastidor cuadrado · Impresión de fotos</p>
    </div>
    <div>
      <p style="font-weight:700">¿Ya tienes tu foto? Mándanosla.</p>
      <p style="color:#D8D8D8">¿No sabes qué poner? Te ayudamos a elegir.</p>
      <p style="margin-top:18px;color:#8f9194;font-size:11px;letter-spacing:.12em;text-transform:uppercase">Venta de cuadros decorativos · 2026</p>
    </div>
  </div>
  <div class="cover-right">
    <svg viewBox="100 355 470 340" xmlns="http://www.w3.org/2000/svg">
      <path fill="#050505" d="M108 686V363H199L257 543L273 604L287 553L347 363H437V686H377V485L379 420L358 494L297 686H248L187 494L166 420L169 485V686Z"/>
      <circle cx="535.5" cy="648.5" r="30.5" fill="#050505"/>
    </svg>
  </div>
</section>

<!-- 2 LOGOS -->
<section class="page">
  <p class="eyebrow">01 / Sistema de logotipos</p>
  <h2>Logos listos para usar</h2>
  <p>La “M.” es el monograma de la marca. La barra con degradado representa el espectro de color de Canvas Martel.</p>
  <div class="bar"></div>
  <div class="grid2" id="logosGrid"></div>
  <p class="small" style="margin-top:14px"><b>Tamaño mínimo:</b> logo completo 120 px digital / 30 mm impreso · Isotipo 32 px digital. Avatar oficial: 1080 × 1080 px.</p>
  <div class="footer-page"><span>Canvas Martel</span><span>01 · Logotipos</span></div>
</section>

<!-- 3 SEGURIDAD E INCORRECTOS -->
<section class="page">
  <p class="eyebrow">01 / Uso correcto</p>
  <h2>Área de seguridad</h2>
  <div class="grid2">
    <div class="card" style="border:2px dashed #c7c7c2;padding:34px">
      <div data-logo="principal" data-fg="#050505"></div>
      <p class="small" style="text-align:center;margin-top:14px">Deja libre un margen <b>1x</b> alrededor de todo el logo, donde x = altura de la barra degradada.</p>
    </div>
    <div class="card">
      <h3>Reglas</h3>
      <p style="margin-top:10px">✓ Úsalo siempre en horizontal o principal.<br>✓ Mantén el degradado en el mismo orden.<br>✓ Blanco sobre negro o negro sobre blanco.<br>✓ Isotipo solo para avatar, favicon y stickers.<br><br><b>Canvas Martel es una marca nueva:</b> verifica disponibilidad de nombre, redes y dominio antes de imprimir.</p>
    </div>
  </div>
  <h2 style="margin-top:28px">Usos incorrectos</h2>
  <div class="grid4">
    <div class="card"><div class="stage" style="min-height:90px"><div data-logo="principal" data-fg="#050505" style="transform:scaleX(1.35)"></div></div><b>✕ No estirar</b></div>
    <div class="card"><div class="stage" style="min-height:90px"><div data-logo="principal" data-fg="#050505" style="transform:rotate(-8deg)"></div></div><b>✕ No inclinar</b></div>
    <div class="card"><div class="stage" style="min-height:90px;background:#fff"><div data-logo="principal" data-fg="#FFD500"></div></div><b>✕ Amarillo sobre blanco</b></div>
    <div class="card"><div class="stage" style="min-height:90px"><div data-logo="principal" data-fg="#050505" style="filter:drop-shadow(6px 6px 0 #0047D6)"></div></div><b>✕ No sombras extra</b></div>
  </div>
  <div class="footer-page"><span>Canvas Martel</span><span>01 · Seguridad</span></div>
</section>

<!-- 4 COLOR -->
<section class="page dark">
  <p class="eyebrow">02 / Paleta de colores</p>
  <h2>Negro, blanco y color</h2>
  <p>El degradado es un acento de la marca, no un fondo para texto. El negro y el blanco dominan la identidad.</p>
  <div class="prop">
    <div style="width:60%;background:#050505;border-right:1px solid #333"></div>
    <div style="width:30%;background:#FAFAF8"></div>
    <div style="width:10%;background:var(--grad)"></div>
  </div>
  <p><b>60%</b> Negro · <b>30%</b> Blanco / Gris · <b>10%</b> Color</p>
  <div class="bar" style="height:36px;border-radius:18px"></div>
  <div class="grid4" id="colores" style="margin-top:16px"></div>
  <h3 style="margin-top:24px">Combinaciones aprobadas</h3>
  <div class="grid3" style="margin-top:12px">
    <div class="card" style="background:#FFD500;color:#050505"><b>Negro sobre Amarillo</b><br>Botones y acentos</div>
    <div class="card" style="background:#0047D6;color:#fff"><b>Blanco sobre Azul</b><br>Enlaces y destacados</div>
    <div class="card" style="background:#FAFAF8;color:#050505"><b>Negro sobre Blanco</b><br>Texto y cotizaciones</div>
  </div>
  <div class="footer-page"><span>Canvas Martel</span><span>02 · Color</span></div>
</section>

<!-- 5 TIPOGRAFÍA -->
<section class="page">
  <p class="eyebrow">03 / Sistema tipográfico</p>
  <h2>Arimo: clara y directa</h2>
  <p>Usa Arimo en Canva, Word, CorelDRAW e Illustrator. Títulos siempre en MAYÚSCULAS.</p>
  <div class="bar"></div>
  <div class="grid3">
    <div class="card"><h1>Aa 123</h1><b>Arimo Bold 700</b><p class="small">Títulos y portadas. 36–64 px.</p></div>
    <div class="card"><h1 style="font-weight:600">Aa 123</h1><b>Arimo SemiBold 600</b><p class="small">Subtítulos y botones. 18–24 px.</p></div>
    <div class="card"><h1 style="font-weight:400">Aa 123</h1><b>Arimo Regular 400</b><p class="small">Texto y cotizaciones. 13–16 px.</p></div>
  </div>
  <div class="card" style="margin-top:16px">
    <p class="small" style="letter-spacing:.16em;font-weight:700">H1 · BOLD · MAYÚSCULAS</p>
    <h1 style="font-size:48px;margin:8px 0 18px">TU IMAGEN, LISTA PARA COLGAR.</h1>
    <p class="small" style="letter-spacing:.16em;font-weight:700">H2 · BOLD · MAYÚSCULAS</p>
    <h2 style="font-size:34px;margin:8px 0 18px">HECHO A TU MEDIDA</h2>
    <p class="small" style="letter-spacing:.16em;font-weight:700">H3 · PRODUCTO</p>
    <h3 style="font-size:20px;margin:8px 0 12px">Marco con vidrio · Bastidor cuadrado</h3>
    <p>Transformamos tu foto en un cuadro decorativo listo para tu espacio. Mándanos tu imagen y te asesoramos con medida, bastidor y acabado.</p>
  </div>
  <div class="footer-page"><span>Canvas Martel</span><span>03 · Tipografía</span></div>
</section>

<!-- 6 ICONOS -->
<section class="page dark">
  <p class="eyebrow">04 / Iconografía</p>
  <h2>Iconos de Canvas Martel</h2>
  <p>Trazo uniforme, esquinas precisas y símbolos propios de la venta de cuadros decorativos.</p>
  <div class="grid4" style="margin-top:18px">
    <div class="card"><svg class="icon" viewBox="0 0 48 48" fill="none" stroke="#00BCEB" stroke-width="2.6"><rect x="8" y="6" width="32" height="36"/><rect x="15" y="13" width="18" height="22"/></svg><br><b>Marco con vidrio</b><p class="small">Listo para colgar</p></div>
    <div class="card"><svg class="icon" viewBox="0 0 48 48" fill="none" stroke="#00BCEB" stroke-width="2.6"><path d="M8 10H36V40H8ZM36 10L42 6V36L36 40M8 10L14 6H42"/></svg><br><b>Canvas</b><p class="small">Tu imagen en lienzo</p></div>
    <div class="card"><svg class="icon" viewBox="0 0 48 48" fill="none" stroke="#00BCEB" stroke-width="2.6"><path d="M6 6H42V42H6ZM14 14H34V34H14ZM6 6L14 14M42 6L34 14M6 42L14 34M42 42L34 34"/></svg><br><b>Bastidor cuadrado</b><p class="small">Formato cuadrado</p></div>
    <div class="card"><svg class="icon" viewBox="0 0 48 48" fill="none" stroke="#00BCEB" stroke-width="2.6"><rect x="6" y="10" width="36" height="28"/><path d="M8 36L19 24L26 31L32 26L41 35"/><circle cx="32" cy="18" r="3"/></svg><br><b>Impresión de fotos</b><p class="small">Tus recuerdos en papel</p></div>
    <div class="card"><svg class="icon" viewBox="0 0 48 48" fill="none" stroke="#FFD500" stroke-width="2.6"><path d="M6 32L32 6L42 16L16 42ZM14 28L18 32M21 21L25 25M28 14L32 18"/></svg><br><b>Hecho a tu medida</b><p class="small">Tú eliges el tamaño</p></div>
    <div class="card"><svg class="icon" viewBox="0 0 48 48" fill="none" stroke="#FFD500" stroke-width="2.6"><path d="M6 8H42V34H20L10 42V34H6ZM14 17H34M14 25H28"/></svg><br><b>Cotiza por chat</b><p class="small">Atención personalizada</p></div>
    <div class="card"><svg class="icon" viewBox="0 0 48 48" fill="none" stroke="#FFD500" stroke-width="2.6"><path d="M24 4L40 10V22C40 34 32 41 24 44C16 41 8 34 8 22V10Z"/><path d="M17 24L22 29L32 19"/></svg><br><b>Calidad verificada</b><p class="small">Revisión antes de entregar</p></div>
    <div class="card"><svg class="icon" viewBox="0 0 48 48" fill="none" stroke="#FFD500" stroke-width="2.6"><rect x="6" y="10" width="36" height="28"/><path d="M12 30L20 22L27 29L32 24L39 31"/><circle cx="31" cy="18" r="3"/></svg><br><b>Manda tu foto</b><p class="small">La convertimos en arte</p></div>
  </div>
  <h3 style="margin-top:22px">Stickers y elementos</h3>
  <p style="margin-top:8px">HECHO A TU MEDIDA · MANDA TU FOTO · LISTO PARA COLGAR · CANVAS MARTEL</p>
  <div class="footer-page"><span>Canvas Martel</span><span>04 · Iconos</span></div>
</section>

<!-- 7 APLICACIONES -->
<section class="page">
  <p class="eyebrow">05 / Aplicaciones</p>
  <h2>Listo para redes y clientes</h2>
  <div class="grid2" style="margin-top:16px">
    <div class="post dark"><div data-logo="avatar"></div><div><b>PERFIL · 1080 × 1080</b><p class="small" style="color:#ccc">WhatsApp Business, Instagram y TikTok</p></div></div>
    <div class="post dark"><div data-logo="principal"></div><div><h2 style="font-size:28px">¿Ya tienes tu foto?<br>La transformamos en arte.</h2><div class="bar"></div></div></div>
    <div class="card" style="background:#050505;color:#fff;padding:22px;display:flex;flex-direction:column;justify-content:space-between;min-height:150px"><div data-logo="principal"></div><p class="small" style="color:#ccc">Tarjeta de presentación · Frente · 9 × 5 cm</p></div>
    <div class="card" style="padding:22px;display:flex;flex-direction:column;justify-content:space-between;min-height:150px"><b>CANVAS MARTEL</b><p>Cuadros personalizados<br><br>WhatsApp: [tu número]<br>Redes: @canvasmartel<br>Web: www.canvasmartel.com</p><div class="bar"></div></div>
  </div>
  <p class="small" style="margin-top:14px">Edita en el código: busca <b>[tu número]</b>, <b>@canvasmartel</b> y <b>www.canvasmartel.com</b> para poner tus datos reales.</p>
  <div class="footer-page"><span>Canvas Martel</span><span>05 · Aplicaciones</span></div>
</section>

<!-- 8 PLANTILLA / ETIQUETA -->
<section class="page">
  <p class="eyebrow">05 / Plantillas</p>
  <h2>Publicación y etiqueta</h2>
  <div class="grid2" style="margin-top:16px">
    <div class="post dark">
      <div data-logo="principal"></div>
      <div style="border:2px dashed #555;border-radius:12px;padding:28px;text-align:center"><b>TU FOTO AQUÍ</b><p class="small" style="color:#ccc">Ej. 60 × 60 cm · Bastidor negro</p></div>
      <div><b>HECHO A TU MEDIDA</b><div class="bar"></div></div>
    </div>
    <div>
      <div class="card" style="border:3px solid #050505">
        <b>M. CANVAS MARTEL</b><div class="bar"></div>
        Cliente: ____________________<br>
        Medida: ______ × ______ cm<br>
        Acabado: ____________________<br>
        Fecha: ______________________<br><br>
        <b>Hecho a tu medida.</b>
      </div>
      <div class="card" style="margin-top:14px">
        <h3>Checklist de entrega</h3>
        <p style="margin-top:8px">☑ Foto recibida<br>☑ Medida confirmada<br>☑ Bastidor elegido<br>☑ Revisión de impresión<br>☑ Listo para colgar</p>
      </div>
    </div>
  </div>
  <div class="footer-page"><span>Canvas Martel</span><span>05 · Plantillas</span></div>
</section>

<!-- 9 VOZ -->
<section class="page">
  <p class="eyebrow">06 / Voz y plantillas de venta</p>
  <h2>Cómo habla Canvas Martel</h2>
  <div class="grid2" style="margin-top:16px">
    <div class="card"><h3>Misión</h3><p style="margin-top:8px">Fabricamos cuadros decorativos personalizados de alta calidad para embellecer tu espacio.</p></div>
    <div class="card"><h3>Valores</h3><p style="margin-top:8px">Personalizado · Artesanal · Moderno · De confianza</p></div>
    <div class="card"><h3>Así sí hablamos</h3><p style="margin-top:8px">“Mándanos tu foto y la convertimos en cuadro.”<br>“¿No sabes qué poner? Te ayudamos a elegir.”</p></div>
    <div class="card"><h3>Evitamos</h3><p style="margin-top:8px">“Ofrecemos soluciones integrales de decoración.”<br>“Complete el formulario de solicitud.”</p></div>
    <div class="card"><h3>Biografía de Instagram</h3><pre style="margin-top:8px">M. Cuadros personalizados
🖼️ Marco con vidrio · Canvas
📐 Bastidor cuadrado · Impresión de fotos
👇 ¿Ya tienes tu foto? Mándanosla</pre></div>
    <div class="card"><h3>Bienvenida WhatsApp</h3><pre style="margin-top:8px">¡Hola! 👋 Bienvenido a Canvas Martel.
Para cotizar, compártenos:
1. Tu foto o idea
2. Medida aproximada
3. Con marco y vidrio o solo canvas
¿No sabes qué poner? Te ayudamos.</pre></div>
    <div class="card" style="grid-column:1 / -1"><h3>Plantilla de cotización</h3><pre style="margin-top:8px">COTIZACIÓN CANVAS MARTEL
Producto: [Marco con vidrio / Canvas / Bastidor cuadrado / Impresión de fotos]
Medida: [ ] cm
Acabado: [ ]
Precio: $[ ] MXN
Entrega: [ ] días hábiles
Anticipo: [ ]%</pre></div>
  </div>
  <div class="footer-page"><span>Canvas Martel</span><span>06 · Voz</span></div>
</section>

<!-- 10 CIERRE -->
<section class="page dark" style="display:flex;align-items:center;justify-content:center;text-align:center">
  <div>
    <p class="eyebrow">Canvas Martel</p>
    <div style="max-width:420px;margin:24px auto" data-logo="principal"></div>
    <div class="bar" style="max-width:420px;margin:24px auto"></div>
    <h1 style="font-size:56px">¿Tienes una idea?</h1>
    <p style="font-size:20px;margin-top:16px">Hagamos que todos la vean.</p>
    <p style="margin-top:22px;color:#ccc">WhatsApp: [tu número] · @canvasmartel<br>www.canvasmartel.com</p>
    <p style="margin-top:34px;font-size:11px;letter-spacing:.14em;text-transform:uppercase;color:#777">© 2026 Canvas Martel · Kit de Marca v1.0<br>Diseño + Fabricación + Hecho a tu medida</p>
  </div>
</section>

</main>

<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script>
const MP='M108 686V363H199L257 543L273 604L287 553L347 363H437V686H377V485L379 420L358 494L297 686H248L187 494L166 420L169 485V686Z';
const STOPS=[[0,'#E30613'],[.3,'#F57C00'],[.52,'#FFD500'],[.72,'#F8F8F8'],[.86,'#00BCEB'],[1,'#0047D6']];
let gid=0, lista=[];
function logoSVG(tipo, fg='#FAFAF8', grad=true){
  const id='g'+(++gid);
  const defs=`<defs><linearGradient id="${id}" x1="0" y1="0" x2="1" y2="0">${STOPS.map(s=>`<stop offset="${s[0]}" stop-color="${s[1]}"/>`).join('')}</linearGradient></defs>`;
  const barFill=grad?`url(#${id})`:fg;
  const base=`<path d="${MP}" fill="${fg}"/><circle cx="535.5" cy="648.5" r="30.5" fill="${fg}"/>`;
  const bar=`<rect x="590" y="618" width="320" height="60" rx="30" fill="${barFill}"/>`;
  const txt=(x,y)=>`<text x="${x}" y="${y}" font-family="Arimo,Arial,sans-serif" font-size="73" font-weight="700" letter-spacing="8" textLength="746" lengthAdjust="spacingAndGlyphs" fill="${fg}">CANVAS MARTEL</text>`;
  let vb, content;
  if(tipo==='horizontal'){vb='68 323 1690 403'; content=base+bar+txt(970,673);}
  else if(tipo==='isotipo'){vb='50 320 540 420'; content=base;}
  else if(tipo==='avatar'){vb='0 0 1080 1080'; content=`<rect width="1080" height="1080" fill="#050505"/><g transform="translate(90,-215) scale(1.35)">${base}</g>`;}
  else {vb='68 323 882 560'; content=base+bar+txt(169,833);}
  return `<svg xmlns="http://www.w3.org/2000/svg" viewBox="${vb}" width="100%" height="auto">${defs}${content}</svg>`;
}
const versiones=[
  ['Logo principal · Sobre oscuro','principal','#FAFAF8',true,'#050505'],
  ['Logo principal · Sobre claro','principal','#050505',true,'#FFFFFF'],
  ['Logo horizontal','horizontal','#FAFAF8',true,'#050505'],
  ['Isotipo M','isotipo','#FAFAF8',true,'#050505'],
  ['Monocromo negro','principal','#050505',false,'#FFFFFF'],
  ['Monocromo blanco','principal','#FAFAF8',false,'#050505'],
  ['Avatar oficial','avatar','#FAFAF8',true,'#050505']
];
const grid=document.getElementById('logosGrid');
versiones.forEach(([nombre,tipo,fg,grad,bg],i)=>{
  const svg=logoSVG(tipo,fg,grad); lista.push([nombre,svg]);
  grid.innerHTML+=`<div class="card"><div class="stage" style="background:${bg}">${svg}</div><h3 style="margin-bottom:10px">${nombre}</h3><button class="dl" onclick="bajar(${i},'svg')">⬇ SVG</button> <button class="dl" onclick="bajar(${i},'png')">⬇ PNG</button></div>`;
});
document.querySelectorAll('[data-logo]').forEach(el=>{
  el.innerHTML=logoSVG(el.dataset.logo, el.dataset.fg||'#FAFAF8', el.dataset.grad!=='false');
});
const colores=[
 ['Negro Lienzo','#050505','5, 5, 5','0, 0, 0, 98','Black 6 C'],
 ['Blanco Canvas','#FAFAF8','250, 250, 248','0, 0, 2, 2','Cool Gray 1 C'],
 ['Gris Galería','#A5A7AB','165, 167, 171','3, 2, 0, 33','Cool Gray 10 C'],
 ['Rojo Martel','#E30613','227, 6, 19','0, 97, 92, 11','186 C'],
 ['Naranja Atardecer','#F57C00','245, 124, 0','0, 49, 100, 4','151 C'],
 ['Amarillo Horizonte','#FFD500','255, 213, 0','0, 16, 100, 0','116 C'],
 ['Cian Cielo','#00BCEB','0, 188, 235','100, 20, 0, 8','299 C'],
 ['Azul Profundo','#0047D6','0, 71, 214','100, 67, 0, 16','293 C']
];
document.getElementById('colores').innerHTML=colores.map(c=>
 `<div class="card"><div class="swatch" style="background:${c[1]}"></div><b>${c[0]}</b><p class="small" style="margin-top:6px">HEX ${c[1]}<br>RGB ${c[2]}<br>CMYK ${c[3]}<br>PANTONE ${c[4]}</p></div>`).join('');

function bajar(i,fmt){
  const [nombre,svg]=lista[i];
  const vb=svg.match(/viewBox="([\d.\- ]+)"/)[1].split(' ').map(Number);
  const W=1600, H=Math.round(W*vb[3]/vb[2]);
  const exp=svg.replace('width="100%" height="auto"',`width="${W}" height="${H}"`);
  const file='canvas-martel-'+nombre.replace(/[ \/·]+/g,'-').toLowerCase()+'.'+fmt;
  const blob=new Blob([exp],{type:'image/svg+xml;charset=utf-8'});
  const url=URL.createObjectURL(blob);
  if(fmt==='svg'){const a=document.createElement('a');a.href=url;a.download=file;a.click();return;}
  const img=new Image();
  img.onload=()=>{const c=document.createElement('canvas');c.width=W;c.height=H;c.getContext('2d').drawImage(img,0,0,W,H);const a=document.createElement('a');a.href=c.toDataURL('image/png');a.download=file;a.click();URL.revokeObjectURL(url);};
  img.src=url;
}

async function descargarPDF(){
  const btn=document.getElementById('btnPDF'), estado=document.getElementById('estado');
  if(typeof html2canvas==='undefined'||!window.jspdf){alert('No se cargaron las librerías del PDF. Revisa tu conexión y vuelve a intentar.');return;}
  btn.disabled=true; estado.textContent='Generando PDF…';
  try{
    await document.fonts.ready;
    const {jsPDF}=window.jspdf;
    const pdf=new jsPDF({unit:'mm',format:'a4',orientation:'portrait'});
    const pages=document.querySelectorAll('.page');
    for(let i=0;i<pages.length;i++){
      estado.textContent=`Generando página ${i+1} de ${pages.length}…`;
      const canvas=await html2canvas(pages[i],{scale:2,useCORS:true,backgroundColor:'#ffffff',logging:false});
      const img=canvas.toDataURL('image/jpeg',0.98);
      let w=210, h=210*canvas.height/canvas.width, x=0;
      if(h>297){h=297; w=297*canvas.width/canvas.height; x=(210-w)/2;}
      if(i>0) pdf.addPage();
      pdf.addImage(img,'JPEG',x,0,w,h);
    }
    pdf.save('Canvas-Martel_Kit-de-Marca.pdf');
    estado.textContent='PDF descargado ✓';
  }catch(e){ console.error(e); estado.textContent='Error al generar. Usa Imprimir.'; alert('No se pudo generar el PDF automáticamente. Pulsa Imprimir y elige “Guardar como PDF”.'); }
  btn.disabled=false; setTimeout(()=>estado.textContent='10 páginas A4',3500);
}
document.getElementById('btnPDF').onclick=descargarPDF;
document.getElementById('btnPrint').onclick=()=>window.print();
</script>
</body>
</html>
