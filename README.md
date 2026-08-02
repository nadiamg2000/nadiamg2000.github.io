<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Nadia Monge · Portafolio de Educación Infantil</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;500;600;700&family=Nunito:ital,wght@0,400;0,500;0,600;0,700;1,400&family=Caveat:wght@500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#FBF3EA; --bg2:#F6EADB; --surface:#FFFFFF; --ink:#413429; --muted:#8C7C6C;
    --line:#EADBC9; --coral:#EC8763; --coral2:#DD6B44; --honey:#F2B33D; --sage:#77B197;
    --sky:#7FB0D6; --lav:#B199D8; --cream-card:#FFFDFA;
  }
  *{box-sizing:border-box}
  html{scroll-behavior:smooth;scroll-padding-top:90px}
  body{margin:0;background:var(--bg);color:var(--ink);font-family:'Nunito',system-ui,sans-serif;-webkit-font-smoothing:antialiased;line-height:1.6}
  a{color:var(--coral2);text-decoration:none}
  a:hover{color:var(--coral)}
  ::selection{background:var(--honey);color:var(--ink)}
  @keyframes floaty{0%,100%{transform:translateY(0)}50%{transform:translateY(-14px)}}
  @keyframes fadeUp{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}
  @keyframes popIn{from{opacity:0;transform:scale(.96)}to{opacity:1;transform:scale(1)}}
  .img-slot{position:absolute;inset:0;z-index:1;display:grid;place-items:center;gap:8px;text-align:center;
    color:var(--muted);font-family:'Quicksand';font-weight:600;font-size:13px;padding:14px;
    background:repeating-linear-gradient(45deg,rgba(140,124,108,.05) 0 10px,transparent 10px 20px)}
  .img-slot.circle{border-radius:50%}
  .img-slot .cam{font-size:26px;opacity:.55}
  .card-btn:hover{transform:translateY(-4px);box-shadow:0 12px 26px rgba(65,52,41,.12)!important}
  nav a.navlink:hover{opacity:1!important}
  .nav-burger{display:none}
  .contact-grid{grid-template-columns:1fr 1fr}
  .contact-grid>.contact-email{grid-column:1/-1}
  @media(max-width:720px){
    .contact-grid{grid-template-columns:1fr !important}
  }
  @media(max-width:780px){
    .nav-burger{display:grid !important}
    .nav-links{
      position:absolute;top:100%;left:0;right:0;margin-left:0 !important;
      flex-direction:column;align-items:stretch !important;gap:4px !important;
      background:rgba(251,243,234,.98);backdrop-filter:blur(10px);
      border-bottom:1px solid var(--line);padding:10px clamp(16px,4vw,40px) 18px;
      box-shadow:0 14px 26px rgba(65,52,41,.10)}
    .nav-links.closed{display:none !important}
    .nav-links a.navlink{opacity:1 !important;padding:11px 6px;border-bottom:1px solid var(--line)}
    .nav-links>button,.nav-links>a[href="#contacto"]{margin-top:8px;justify-content:center}
  }
</style>
</head>
<body>
<div id="app" style="position:relative;overflow:hidden"></div>

<script>
/* ================= DATA (ported from Claude Design source) ================= */
const CATMETA = {
  cuentos:     { color:'#B199D8', tint:'rgba(177,153,216,.16)' },
  actividades: { color:'#EC8763', tint:'rgba(236,135,99,.16)' },
  materiales:  { color:'#F2B33D', tint:'rgba(242,179,61,.18)' },
  aula:        { color:'#77B197', tint:'rgba(119,177,151,.18)' },
};

/* Tipos de formación: título/máster, curso y otros (carnets). Icono + color por tipo. */
const EDUMETA = {
  titulo: { color:'#DD6B44', tint:'var(--bg2)',
    icon:'<path d="M22 10 12 5 2 10l10 5 10-5Z"/><path d="M6 12v5c0 1 2.7 2.5 6 2.5s6-1.5 6-2.5v-5"/>' },
  curso:  { color:'#3E7FB0', tint:'rgba(127,176,214,.16)',
    icon:'<circle cx="12" cy="8" r="6"/><path d="M8.21 13.89 7 23l5-3 5 3-1.21-9.12"/>' },
  otro:   { color:'#4F9877', tint:'rgba(119,177,151,.16)',
    icon:'<rect width="20" height="14" x="2" y="5" rx="2"/><line x1="2" x2="22" y1="10" y2="10"/>' },
};

const CONTENT = {
  nav:{ about:'Sobre mí', experience:'Experiencia', education:'Formación', portfolio:'Portafolio', skills:'Habilidades', contact:'Contacto' },
  hero:{ eyebrow:'¡Hola! Soy', title:'Maestra de Educación Infantil', badge:'Disponible para el aula',
    tagline:'',
    ctaContact:'Contáctame', ctaCv:'Descargar CV', ctaProjects:'Mis proyectos' },
  about:{ kicker:'un poco de mí', heading:'Sobre mí',
    p1:'Graduada en Educacion Infantil por la UAM.',
    p2:'Durante los últimos años he acompañado a niñas y niños en diferentes contextos.',
    p3:'Actualmente sigo formandome en el campo de la educacion y busco llevar al aula todo lo aprendido: la neuroeducación, la metacognición, las metodologías activas y la atención a las diferencias individuales.',
    quote:'Solo se puede aprender aquello que se ama', quoteAuthor:'F. Mora',
    v1t:'Juego con propósito', v1d:'El juego como motor del aprendizaje real.',
    v2t:'Cuidado y vínculo', v2d:'Seguridad emocional como base de todo.',
    v3t:'Curiosidad viva', v3d:'Preguntas abiertas antes que respuestas cerradas.' },
  exp:{ kicker:'mi recorrido', heading:'Experiencia profesional' },
  edu:{ kicker:'lo que he aprendido', heading:'Formación y certificaciones' },
  port:{ kicker:'lo que he creado', heading:'Portafolio de proyectos', more:'Ver más',
    sub:'Proyectos, materiales y actividades diseñados por mí. Filtra por categoría y abre cada tarjeta para ver el detalle.' },
  skills:{ kicker:'mis herramientas', heading:'Habilidades',
    methTitle:'Metodologías', toolsTitle:'Herramientas',
    methods:[
      { icon:'🧩', name:'Aprendizaje por proyectos' },
      { icon:'🤝', name:'Aprendizaje cooperativo' },
      { icon:'💛', name:'Aprendizaje Servicio' },
      { icon:'🧠', name:'Neuroeducación', detail:'metacognición, curiosidad y emoción' },
      { icon:'💡', name:'Pensamiento creativo', detail:'Design Thinking, SCAMPER y Pensamiento Lateral' },
      { icon:'🔄', name:'Flipped Classroom' } ],
    tools:['Canva','ClassDojo','Kahoot!'] },
  contact:{ kicker:'hablemos', heading:'¿Trabajamos juntos?',
    sub:'Estoy abierta a incorporarme a un proyecto educativo con alma. Escríbeme y te respondo encantada.',
    phone:'Teléfono', location:'Ubicación', city:'Pinto, Madrid, España' },
  modal:{ ages:'Edades', duration:'Duración', method:'Metodología', highlights:'Aspectos destacados' },
  footer:'Portafolio de Educación Infantil',
  cats:{ all:'Todo', cuentos:'Cuentos', actividades:'Actividades', materiales:'Materiales didácticos', aula:'Proyectos de aula' },
  slotHint:'Añade una imagen', dropPhoto:'Arrastra tu foto',
};

const JOBS = [
    { role:'Monitora horario ampliado', place:'Educare', dates:'2023 — Actualidad', color:'#EC8763',
      bullets:['Supervisión, cuidado y control de grupos de Educación Infantil y Primaria'] },
    { role:'Coordinadora de actividades extaescolares', place:'Alventus', dates:'2024 — Actualidad', color:'#F2B33D',
      bullets:['Diseño, planificación y coordinadción de las actividades extraescolares para el curso escolar.','Gestión y apoyo al equipo de monitores; comunicación directa con centro y familias.','Seguimiento y evaluación del desarrollo de las actividadaes y propuestas de mejoras.'] },
    { role:'Profesora particular de refuerzo - Educación Primaria', place:'PARTICULARES', dates:'2023 — Actualidad', color:'#77B197',
      bullets:['Apoyo educativo individualizado.','Mejora del rendimiento académico y de los hábitos de estudio de los alumnos.'] },
    { role:'Monitora de extraescolares', place:'Alventus', dates:'2022 — 2024', color:'#7FB0D6',
      bullets:['Dinamización de actividades lúdico-educativas adaptadas a distintas edades.','Fomento de la convivencia, autonomía y habitos saludables en un entorno seguro.'] },
      //  DESDE AQUI
    { role:'Monitora de comedores', place:'Comedores Blanco', dates:'2023 — 2024', color:'#EC8763',
      bullets:['Acompañamiento en rutinas de alimentación, higiene y autonomía personal.','Supervisión y dinamización del tiempo de ocio antes y despues de las comidas.'] },
    { role:'Monitora de campamentos', place:'MOMA', dates:'Verano 2023', color:'#F2B33D',
      bullets:['Diseño e implementación de programas y actividades recreativas deportivas yt culturales.'] },
    { role:'Maestra de Educación Infantil', place:'CEIP Isabel La Católica', dates:'01/2022 — 06/2022', color:'#77B197',
      bullets:['Centro prefetente TEA (CEA).'] },
];

const EDU = [
    { type:'titulo', title:'Grado en Maestro/a de Educación Infantil', org:'Universidad Autónoma de Madrid (UAM)', year:'2018 — 2022' },
    { type:'titulo', title:'Máster Universitario en Metodologías Activas de Enseñanza y Aprendizaje', org:'Universidad Internacional de La Rioja (UNIR)', year:'Cursando actualmente' },
    //  CURSOS
    { type:'curso', title:'La atención a la diversidad en infantil, primaria y secundaria', org:'Universidad Camilo José Cela (UCJC)', year:'2023' },
    { type:'curso', title:'El método Montessori', org:'Universidad Camilo José Cela (UCJC)', year:'2023' },
    { type:'curso', title:'La intervención con alumnos con trastorno del espectro autista en las distintas etapas educativas', org:'Universidad Francisco de Vitoria (UFV)', year:'2023' },
    { type:'curso', title:'Manejo del bullying en el ámbito educativo', org:'Universidad Francisco de Vitoria (UFV)', year:'2023' },
    //  OTROS (coche y manipulador de alimentos)
    { type:'otro', title:'Carnet de conducir', org:'Permiso tipo B', year:'' },
    { type:'otro', title:'Carnet de manipulador de alimentos', org:'', year:'' },
];

/* Proyectos del portafolio. Datos tomados de las carpetas de proyectos/<proyecto>/info.
   `images`: fotos del carrusel; la primera (…-portada.jpeg) se usa además como
   portada de la tarjeta en la página principal. Los archivos están en img/. */
const PROJECTS = [
  { id:'chavela', cat:'cuentos', title:'Chavela y la música',
    short:'Cuento propio para descubrir los sonidos y la música.',
    long:'Un cuento de elaboración propia en el que Chavela descubre los sonidos de su entorno, acercando a los niños al mundo de la música, favoreciendo el descubrimiento de sonidos y la expresión musical.',
    images:['chavela-y-la-musica-portada.jpeg','chavela-y-la-musica-2.jpeg','chavela-y-la-musica-3.jpeg','chavela-y-la-musica-4.jpeg','chavela-y-la-musica-5.jpeg'],
    highlights:['Ilustraciones originales hechas a mano.','Trabajo del lenguaje y la sensibilidad a través de la música.'] },
  { id:'kiwi', cat:'cuentos', title:'El viaje de Kiwi',
    short:'Cuento propio sobre la diversidad cultural por el mundo.',
    long:'Un cuento de elaboración propia en el que Kiwi visita diferentes países para conocer la diversidad cultural.',
    images:['el-viaje-de-kiwi-portada.jpeg','el-viaje-de-kiwi-2.jpeg','el-viaje-de-kiwi-3.jpeg','el-viaje-de-kiwi-4.jpeg','el-viaje-de-kiwi-5.jpeg','el-viaje-de-kiwi-6.jpeg'],
    highlights:['Ilustraciones originales hechas a mano.','Trabajo de la diversidad cultural.'] },
  { id:'arbol', cat:'cuentos', title:'Un árbol para mi familia',
    short:'Cuento propio sobre los distintos tipos de familias.',
    long:'Un cuento de elaboración propia en el que Rita se muda a un nuevo vecindario y conoce a sus nuevos vecinos, conociendo así los diferentes tipos de familias que existen.',
    images:['un-arbol-para-mi-familia-portada.jpeg','un-arbol-para-mi-familia-2.jpeg','un-arbol-para-mi-familia-3.jpeg','un-arbol-para-mi-familia-4.jpeg','un-arbol-para-mi-familia-5.jpeg','un-arbol-para-mi-familia-6.jpeg'],
    highlights:['Ilustraciones originales hechas a mano.','Trabajo de la diversidad familiar.'] },
  { id:'luna', cat:'cuentos', title:'Luna y el espejo del corazón', published:'Publicado',
    short:'Cuento ilustrado publicado para trabajar la autoestima.',
    long:'Cuento ilustrado publicado y destinado a trabajar la autoestima de los niños.',
    images:['luna-y-el-espejo-del-corazon-portada.jpeg','luna-y-el-espejo-del-corazon-2.jpeg','luna-y-el-espejo-del-corazon-3.jpeg','luna-y-el-espejo-del-corazon-4.jpeg','luna-y-el-espejo-del-corazon-5.jpeg','luna-y-el-espejo-del-corazon-6.jpeg'],
    highlights:['Ilustraciones propias.','Fomenta la autoestima y la aceptación de uno mismo.','Kit de herramientas con ejercicios para padres y educadores.'] },
  { id:'bosque', cat:'aula', title:'El bosque',
    short:'Proyecto de aula trimestral con centro de interés el bosque.',
    long:'Un proyecto de aula trimestral basado en metodologías activas con centro de interés "El Bosque".',
    images:['el-bosque-portada.jpeg','el-bosque-2.jpeg','el-bosque-3.jpeg','el-bosque-4.jpeg','el-bosque-5.jpeg'],
    highlights:['Aprendizaje significativo: el alumnado investiga y descubre el ecosistema del bosque.','Trabajo cooperativo.','Producto final: creación del mural del bosque y lapbook sobre el bosque.'] },
  { id:'prehistoria', cat:'aula', title:'La prehistoria',
    short:'ABP sobre la prehistoria con metodologías activas.',
    long:'Aprendizaje basado en proyectos (ABP) sobre la prehistoria.',
    images:['la-prehistoria-portada.jpeg','la-prehistoria-2.jpeg','la-prehistoria-3.jpeg','la-prehistoria-4.jpeg','la-prehistoria-5.jpeg','la-prehistoria-6.jpeg','la-prehistoria-7.jpeg','la-prehistoria-8.jpeg'],
    highlights:['Investigación sobre la prehistoria.','Metodologías activas.','Creación de un producto final acorde a la investigación.'] },
  { id:'bandeja', cat:'actividades', title:'Bandeja sensorial',
    short:'Recurso manipulativo para la exploración sensorial y el juego.',
    long:'Recurso manipulativo que favorece la exploración sensorial, la motricidad fina, la creatividad y el aprendizaje a través de la experimentación y el juego.',
    images:['bandeja-sensorial-portada.jpeg','bandeja-sensorial-2.jpeg','bandeja-sensorial-3.jpeg','bandeja-sensorial-4.jpeg','bandeja-sensorial-5.jpeg'],
    highlights:['Múltiples materiales.','Favorece la experimentación y el aprendizaje activo.','Contribuye a la autorregulación y la concentración.'] },
  { id:'teacch', cat:'materiales', title:'Cuaderno TEACCH',
    short:'Cuaderno con actividades manipulativas y estructura clara.',
    long:'Los cuadernos TEACCH cuentan con actividades manipulativas, piezas de velcro o tarjetas, y tienen una estructura muy clara de trabajo.',
    images:['cuaderno-teacch-portada.jpeg','cuaderno-teacch-2.jpeg','cuaderno-teacch-3.jpeg'],
    highlights:['Hechos a mano.','Autonomía.','Adaptables a cada alumno.'] },
  { id:'cuentacuentos', cat:'actividades', title:'Cuenta cuentos interactivo',
    short:'Narración con personajes de velcro y efectos de luz.',
    long:'Narración de un cuento mediante personajes y escenarios con piezas de velcro, incorporando efectos de luz y oscuridad para favorecer la participación activa del alumnado, la atención, la imaginación y la comprensión de la historia.',
    images:['cuenta-cuentos-interactivo-portada.jpeg','cuenta-cuentos-interactivo-2.jpeg'],
    highlights:['Fomenta la participación activa.','Potencia la atención y la memoria.'] },
  { id:'escape', cat:'actividades', title:'Juego de escape de la granja',
    short:'Escape room hecho a mano y adaptado a tres niveles.',
    long:'Juego de escape hecho a mano y adaptado a tres niveles (3, 4 y 5 años) en el que los alumnos tienen que superar diferentes pruebas para ir encontrando sobres por el aula y así encontrar el tesoro final.',
    images:['juego-de-escape-de-la-granja-portada.jpeg','juego-de-escape-de-la-granja-2.jpeg','juego-de-escape-de-la-granja-3.jpeg','juego-de-escape-de-la-granja-4.jpeg','juego-de-escape-de-la-granja-5.jpeg','juego-de-escape-de-la-granja-6.jpeg','juego-de-escape-de-la-granja-7.jpeg','juego-de-escape-de-la-granja-8.jpeg'],
    highlights:['Aprendizaje basado en el juego y la resolución de pequeños retos.','Fomenta la cooperación, la comunicación y la ayuda entre iguales.','Desarrolla la observación, la atención y el razonamiento de forma lúdica.'] },
  { id:'vocabulario', cat:'materiales', title:'Tarjetas de vocabulario',
    short:'Tarjetas de imagen y palabra para ampliar el vocabulario.',
    long:'Conjunto de tarjetas con imágenes y palabras que favorecen la adquisición de vocabulario, la expresión oral, la asociación imagen-palabra y el desarrollo de la lectoescritura de forma visual y manipulativa.',
    images:['tarjetas-de-vocabulario-portada.jpeg','tarjetas-de-vocabulario-2.jpeg'],
    highlights:['Potencian la expresión y comprensión oral.','Facilitan la asociación entre imagen y palabra.','Ofrecen un apoyo visual que favorece la inclusión y la atención a la diversidad.'] },
];

/* ================= STATE + RENDER ================= */
/* Formato de la portada en las TARJETAS de la rejilla.
   'cuadrada' = imagen 1:1  ·  'apaisada' = franja apaisada de altura fija (diseño original).
   ▶ Para REVERTIR: cambia 'cuadrada' por 'apaisada'. (No afecta a la cabecera del modal.) */
const CARD_PORTADA = 'cuadrada';
const cardMediaStyle = CARD_PORTADA === 'cuadrada' ? 'aspect-ratio:1/1' : 'height:150px';

const state = { filter:'all', open:null, menuOpen:false, slide:0, lightbox:false };
const esc = s => String(s).replace(/[&<>"]/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));

function imgSlot(hint, shape){
  return `<div class="img-slot ${shape==='circle'?'circle':''}"><span class="cam">🖼️</span><span>${esc(hint)}</span></div>`;
}

/* Ruta segura a una imagen de img/ (codifica espacios y paréntesis del nombre). */
const imgSrc = name => 'img/' + encodeURIComponent(name);

/* Flechas de navegación, reutilizadas por el carrusel y el visor ampliado. */
function navArrows(){
  const base = "position:absolute;top:50%;transform:translateY(-50%);z-index:4;width:38px;height:38px;border-radius:50%;border:none;background:rgba(255,255,255,.88);color:var(--ink);cursor:pointer;display:grid;place-items:center;box-shadow:0 2px 8px rgba(0,0,0,.28);font-family:'Quicksand';font-size:24px;line-height:1;padding:0 0 4px";
  return `<button data-cnav="prev" aria-label="Imagen anterior" style="${base};left:10px">‹</button>`
       + `<button data-cnav="next" aria-label="Imagen siguiente" style="${base};right:10px">›</button>`;
}

/* Carrusel de imágenes. La imagen activa es state.slide (compartido con el visor).
   opt: { zoom, fit, stop, speed, dotsBottom } */
function carousel(images, opt){
  opt = opt || {};
  const n = images.length;
  const cur = ((state.slide % n) + n) % n;
  const fit = opt.fit || 'cover';
  const slides = images.map((src,i)=>`<img class="cslide" data-idx="${i}"${opt.zoom?' data-zoom="1"':''} src="${imgSrc(src)}" alt="" loading="lazy" style="position:absolute;inset:0;width:100%;height:100%;object-fit:${fit};opacity:${i===cur?1:0};transition:opacity ${opt.speed||'.6s'} ease;${opt.zoom?'cursor:zoom-in':''}">`).join('');
  const dots = n>1 ? `<div style="position:absolute;bottom:${opt.dotsBottom||'12px'};left:0;right:0;z-index:4;display:flex;justify-content:center;gap:7px">${images.map((_,i)=>`<span class="cdot" data-cdot="1" data-idx="${i}" style="width:9px;height:9px;border-radius:50%;background:#fff;cursor:pointer;box-shadow:0 1px 3px rgba(0,0,0,.45);opacity:${i===cur?1:.5};transform:${i===cur?'scale(1.25)':'scale(1)'};transition:all .2s"></span>`).join('')}</div>` : '';
  const arrows = n>1 ? navArrows() : '';
  return `<div data-carousel="1"${opt.stop?' data-stop="1"':''} style="position:absolute;inset:0;overflow:hidden">${slides}${arrows}${dots}</div>`;
}

/* Imágenes del carrusel/visor del proyecto abierto (para el autoavance y la navegación
   por teclado). Excluye la portada (images[0]) igual que modalImgs, para que los índices
   coincidan con los slides realmente dibujados. */
function currentImages(){
  const p = state.open ? PROJECTS.find(x=>x.id===state.open) : null;
  return (p && p.images) ? p.images.slice(1) : [];
}

/* Cambia la imagen visible sin re-renderizar toda la página (transición suave).
   Actualiza a la vez el carrusel del modal y el visor ampliado si está abierto. */
function showSlide(i){
  const imgs = currentImages();
  if(!imgs.length) return;
  const n = imgs.length;
  state.slide = ((i % n) + n) % n;
  document.querySelectorAll('[data-carousel]').forEach(car=>{
    car.querySelectorAll('.cslide').forEach(el=>{ el.style.opacity = (+el.dataset.idx===state.slide) ? '1' : '0'; });
    car.querySelectorAll('.cdot').forEach(el=>{
      const on = (+el.dataset.idx===state.slide);
      el.style.opacity = on ? '1' : '.5';
      el.style.transform = on ? 'scale(1.25)' : 'scale(1)';
    });
  });
}

/* Autoavance del carrusel mientras haya un proyecto abierto con varias fotos. */
let slideTimer = null;
function stopAuto(){ if(slideTimer){ clearInterval(slideTimer); slideTimer=null; } }
function startAuto(){
  stopAuto();
  if(state.open && currentImages().length>1){
    slideTimer = setInterval(()=>showSlide(state.slide+1), 4000);
  }
}

function render(){
  const t = CONTENT;
  const jobs = JOBS, edu = EDU;
  // Solo mostramos filtros de categorías que tengan algún proyecto.
  const usedCats = new Set(PROJECTS.map(p=>p.cat));
  const catKeys = ['all', ...['cuentos','actividades','materiales','aula'].filter(k=>usedCats.has(k))];

  const cats = catKeys.map(k=>{
    const active = state.filter===k;
    const accent = k==='all' ? '#EC8763' : CATMETA[k].color;
    const style = active
      ? `background:${accent};color:#fff;border:1.5px solid ${accent};box-shadow:0 6px 16px ${accent}55`
      : 'background:var(--surface);color:var(--ink);border:1.5px solid var(--line)';
    return `<button data-filter="${k}" style="cursor:pointer;font-family:'Quicksand';font-weight:700;font-size:14px;padding:9px 16px;border-radius:999px;transition:all .18s ease;${style}">${esc(t.cats[k])}</button>`;
  }).join('');

  const buildProj = p => {
    const meta = CATMETA[p.cat];
    return { ...p, catColor:meta.color, tint:meta.tint, catLabel:t.cats[p.cat] };
  };
  const all = PROJECTS.map(buildProj);
  const shown = state.filter==='all' ? all : all.filter(p=>p.cat===state.filter);
  const openProj = state.open ? all.find(p=>p.id===state.open) : null;

  const projectCards = shown.map(p=>`
    <button class="card-btn" data-open="${p.id}" style="text-align:left;cursor:pointer;padding:0;border:1px solid var(--line);background:var(--cream-card);border-radius:16px;overflow:hidden;box-shadow:0 2px 10px rgba(65,52,41,.05);transition:transform .2s ease,box-shadow .2s ease">
      <div style="position:relative;${cardMediaStyle};background:${p.tint}">
        ${p.images && p.images.length ? `<img src="${imgSrc(p.images[0])}" alt="${esc(p.title)}" loading="lazy" style="position:absolute;inset:0;width:100%;height:100%;object-fit:cover">` : imgSlot(t.slotHint,'rect')}
        <span style="position:absolute;top:10px;left:10px;z-index:3;font-family:'Quicksand';font-weight:700;font-size:11px;letter-spacing:.06em;text-transform:uppercase;color:#fff;background:${p.catColor};padding:4px 10px;border-radius:999px;pointer-events:none">${esc(p.catLabel)}</span>
        ${p.published?`<span style="position:absolute;top:10px;right:10px;z-index:3;display:inline-flex;align-items:center;gap:4px;font-family:'Quicksand';font-weight:700;font-size:11px;letter-spacing:.04em;text-transform:uppercase;color:var(--ink);background:var(--honey);padding:4px 10px 4px 8px;border-radius:999px;box-shadow:0 2px 6px rgba(65,52,41,.18);pointer-events:none">📖 ${esc(p.published)}</span>`:''}
      </div>
      <div style="padding:16px 18px 18px">
        <h3 style="font-family:'Quicksand';font-weight:700;font-size:17px;margin:0 0 6px;line-height:1.2">${esc(p.title)}</h3>
        <p style="color:var(--muted);font-size:14px;margin:0;line-height:1.5">${esc(p.short)}</p>
        <span style="display:inline-flex;align-items:center;gap:5px;margin-top:12px;font-family:'Quicksand';font-weight:700;font-size:13px;color:var(--coral2)">${esc(t.port.more)} <span style="font-size:15px">→</span></span>
      </div>
    </button>`).join('');

  const jobsHtml = jobs.map(j=>`
    <div style="position:relative;margin-bottom:26px">
      <span style="position:absolute;left:-33px;top:4px;width:20px;height:20px;border-radius:50%;background:var(--surface);border:3px solid ${j.color};box-shadow:0 0 0 4px var(--bg)"></span>
      <div style="background:var(--cream-card);border:1px solid var(--line);border-radius:16px;padding:20px 22px;box-shadow:0 2px 10px rgba(65,52,41,.04)">
        <div style="display:flex;justify-content:space-between;gap:16px;flex-wrap:wrap;align-items:baseline">
          <h3 style="font-family:'Quicksand';font-weight:700;font-size:19px;margin:0">${esc(j.role)}</h3>
          <span style="font-family:'Quicksand';font-weight:600;font-size:13px;color:#fff;background:${j.color};padding:4px 11px;border-radius:999px;white-space:nowrap">${esc(j.dates)}</span>
        </div>
        <div style="color:var(--coral2);font-weight:700;font-size:15px;margin:3px 0 12px">${esc(j.place)}</div>
        <ul style="margin:0;padding-left:18px;color:var(--muted);font-size:15px;line-height:1.7">
          ${j.bullets.map(b=>`<li>${esc(b)}</li>`).join('')}
        </ul>
      </div>
    </div>`).join('');

  const eduCard = (e, grow) => {
    const m = EDUMETA[e.type] || EDUMETA.titulo;
    return `
    <div style="background:${m.tint};border-radius:14px;padding:18px 20px;display:flex;gap:14px;align-items:flex-start${grow?';flex:1':''}">
      <span style="width:40px;height:40px;border-radius:11px;background:var(--surface);border:1px solid var(--line);display:grid;place-items:center;flex:none;color:${m.color}">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">${m.icon}</svg>
      </span>
      <div>
        <div style="font-family:'Quicksand';font-weight:700;font-size:16px;line-height:1.25;margin-bottom:2px">${esc(e.title)}</div>
        ${e.org?`<div style="color:var(--muted);font-size:14px">${esc(e.org)}</div>`:''}
        ${e.year?`<div style="color:${m.color};font-family:'Quicksand';font-weight:600;font-size:12.5px;margin-top:6px">${esc(e.year)}</div>`:''}
      </div>
    </div>`;
  };
  // "otros" (carnets) se agrupan en una sola celda de la rejilla, apilados, para no dejar columnas medio vacías en escritorio.
  const eduOtros = edu.filter(e=>e.type==='otro');
  const eduHtml = edu.filter(e=>e.type!=='otro').map(eduCard).join('')
    + (eduOtros.length ? `<div style="display:flex;flex-direction:column;gap:16px;height:100%">${eduOtros.map(e=>eduCard(e,true)).join('')}</div>` : '');

  const methodsList = t.skills.methods.map((m,i)=>`<li style="display:flex;align-items:flex-start;gap:11px;padding:10px 0${i<t.skills.methods.length-1?';border-bottom:1px solid var(--line)':''}">
        <span style="flex:none;margin-top:1px;font-size:16px;line-height:1.35">${m.icon}</span>
        <span style="line-height:1.35"><span style="font-family:'Quicksand';font-weight:600;font-size:15px;color:var(--ink)">${esc(m.name)}</span>${m.detail?`<span style="display:block;font-family:'Nunito';font-size:13px;color:var(--ink);opacity:.6">${esc(m.detail)}</span>`:''}</span>
      </li>`).join('');
  const toolsChips = t.skills.tools.map(x=>`<span style="background:var(--surface);border:1px solid var(--line);border-radius:999px;padding:8px 14px;font-family:'Quicksand';font-weight:600;font-size:14px">${esc(x)}</span>`).join('');

  // El carrusel/visor NO muestra la portada (images[0]); solo las fotos numeradas. La portada se usa solo como imagen de la tarjeta.
  const modalImgs = openProj ? (openProj.images || []).slice(1) : [];
  const modal = openProj ? `
    <div data-bg="modal" style="position:fixed;inset:0;z-index:100;background:rgba(45,35,26,.55);backdrop-filter:blur(4px);display:grid;place-items:center;padding:20px;animation:popIn .2s ease both">
      <div data-stop="1" style="background:var(--surface);border-radius:20px;max-width:620px;width:100%;max-height:88vh;overflow:auto;box-shadow:0 30px 70px rgba(0,0,0,.4)">
        <div style="position:relative;height:240px;background:${openProj.tint}">
          ${modalImgs.length ? carousel(modalImgs,{zoom:true}) : imgSlot(t.slotHint,'rect')}
          <span style="position:absolute;top:14px;left:14px;z-index:5;font-family:'Quicksand';font-weight:700;font-size:11px;letter-spacing:.06em;text-transform:uppercase;color:#fff;background:${openProj.catColor};padding:5px 12px;border-radius:999px;pointer-events:none">${esc(openProj.catLabel)}</span>
          ${openProj.published?`<span style="position:absolute;top:48px;left:14px;z-index:5;display:inline-flex;align-items:center;gap:5px;font-family:'Quicksand';font-weight:700;font-size:11px;letter-spacing:.04em;text-transform:uppercase;color:var(--ink);background:var(--honey);padding:5px 12px 5px 10px;border-radius:999px;box-shadow:0 2px 8px rgba(65,52,41,.22);pointer-events:none">📖 ${esc(openProj.published)}</span>`:''}
          <button data-x="modal" aria-label="Cerrar" style="position:absolute;top:12px;right:12px;z-index:5;width:36px;height:36px;border-radius:50%;border:none;background:rgba(255,255,255,.92);cursor:pointer;display:grid;place-items:center;color:var(--ink)"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M18 6 6 18M6 6l12 12"/></svg></button>
        </div>
        <div style="padding:26px 28px 30px">
          <h3 style="font-family:'Quicksand';font-weight:700;font-size:26px;letter-spacing:-.02em;margin:0 0 10px;line-height:1.1">${esc(openProj.title)}</h3>
          <p style="color:var(--muted);font-size:16px;margin:0 0 22px;line-height:1.6">${esc(openProj.long)}</p>
          <div style="font-family:'Quicksand';font-weight:700;font-size:14px;margin-bottom:10px">${esc(t.modal.highlights)}</div>
          <ul style="margin:0;padding-left:18px;color:var(--muted);font-size:15px;line-height:1.7">
            ${openProj.highlights.map(h=>`<li>${esc(h)}</li>`).join('')}
          </ul>
        </div>
      </div>
    </div>` : '';

  const lightbox = (openProj && state.lightbox && modalImgs.length) ? `
    <div data-bg="light" style="position:fixed;inset:0;z-index:200;background:rgba(18,12,8,.94);display:grid;place-items:center;padding:20px;animation:popIn .2s ease both">
      <button data-x="light" aria-label="Cerrar" style="position:absolute;top:16px;right:18px;z-index:6;width:42px;height:42px;border-radius:50%;border:none;background:rgba(255,255,255,.9);cursor:pointer;display:grid;place-items:center;color:var(--ink)"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M18 6 6 18M6 6l12 12"/></svg></button>
      <div style="position:relative;width:min(1100px,94vw);height:min(84vh,820px)">
        ${carousel(modalImgs,{fit:'contain',stop:true,speed:'.35s',dotsBottom:'-4px'})}
      </div>
    </div>` : '';

  document.getElementById('app').innerHTML = `
<!-- ================= NAV ================= -->
<nav style="position:fixed;top:0;left:0;right:0;z-index:50;backdrop-filter:blur(10px);background:rgba(251,243,234,.82);border-bottom:1px solid var(--line)">
  <div style="max-width:1120px;margin:0 auto;padding:14px clamp(16px,4vw,40px);display:flex;align-items:center;gap:16px">
    <a href="#inicio" style="display:flex;align-items:center;gap:10px;color:var(--ink);font-family:'Quicksand';font-weight:700;font-size:18px;letter-spacing:-.01em">
      <span style="width:34px;height:34px;border-radius:50%;background:var(--coral);display:grid;place-items:center;color:#fff;font-family:'Caveat';font-size:22px;font-weight:700;flex:none">Nm</span>
      Nadia Monge
    </a>
    <button class="nav-burger" data-toggle-menu="1" aria-label="Menú" aria-expanded="${state.menuOpen}" style="margin-left:auto;place-items:center;cursor:pointer;width:42px;height:42px;border-radius:12px;border:1.5px solid var(--line);background:var(--surface);color:var(--ink)">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">${state.menuOpen?'<path d="M18 6 6 18M6 6l12 12"/>':'<path d="M4 7h16M4 12h16M4 17h16"/>'}</svg>
    </button>
    <div class="nav-links ${state.menuOpen?'open':'closed'}" style="display:flex;align-items:center;gap:clamp(6px,1.4vw,22px);margin-left:auto;flex-wrap:wrap;font-family:'Quicksand';font-weight:600;font-size:14.5px">
      <a class="navlink" href="#sobre-mi" style="color:var(--ink);opacity:.75">${esc(t.nav.about)}</a>
      <a class="navlink" href="#experiencia" style="color:var(--ink);opacity:.75">${esc(t.nav.experience)}</a>
      <a class="navlink" href="#formacion" style="color:var(--ink);opacity:.75">${esc(t.nav.education)}</a>
      <a class="navlink" href="#portafolio" style="color:var(--ink);opacity:.75">${esc(t.nav.portfolio)}</a>
      <a class="navlink" href="#habilidades" style="color:var(--ink);opacity:.75">${esc(t.nav.skills)}</a>
      <a href="#contacto" style="background:var(--coral);color:#fff;padding:9px 16px;border-radius:999px;font-weight:700;box-shadow:0 6px 16px rgba(236,135,99,.35)">${esc(t.nav.contact)}</a>
    </div>
  </div>
</nav>

<!-- ================= HERO ================= -->
<header id="inicio" style="position:relative;padding:clamp(120px,16vh,168px) clamp(16px,4vw,40px) clamp(56px,9vh,96px)">
  <svg viewBox="0 0 200 200" style="position:absolute;top:6%;right:-40px;width:min(46vw,430px);opacity:.5;z-index:0;animation:floaty 9s ease-in-out infinite" aria-hidden="true"><path fill="#F6D9A8" d="M44,-63C57,-54,67,-42,71,-28C75,-14,73,2,68,17C63,32,54,45,42,55C29,64,15,69,-1,71C-17,72,-34,70,-47,61C-60,52,-69,36,-73,19C-76,2,-74,-16,-66,-30C-58,-45,-44,-56,-30,-64C-15,-71,1,-74,16,-73C31,-72,31,-72,44,-63Z" transform="translate(100 100)"/></svg>
  <svg viewBox="0 0 200 200" style="position:absolute;bottom:-30px;left:-50px;width:min(38vw,340px);opacity:.45;z-index:0" aria-hidden="true"><path fill="#CDE3D6" d="M39,-57C52,-49,64,-40,70,-27C76,-14,76,3,70,17C64,31,53,42,40,52C27,62,14,71,-2,74C-18,77,-36,74,-49,64C-62,54,-70,37,-73,20C-76,3,-74,-15,-66,-29C-58,-43,-44,-53,-30,-61C-16,-69,-1,-75,13,-73C27,-71,27,-65,39,-57Z" transform="translate(100 100)"/></svg>
  <div style="max-width:1120px;margin:0 auto;position:relative;z-index:1;display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:clamp(32px,6vw,72px);align-items:center">
    <div style="animation:fadeUp .6s ease both">
      <div style="font-family:'Caveat';font-size:28px;color:var(--coral2);font-weight:700;transform:rotate(-2deg);margin-bottom:4px">${esc(t.hero.eyebrow)}</div>
      <h1 style="font-family:'Quicksand';font-weight:700;font-size:clamp(38px,6.4vw,62px);line-height:1.02;letter-spacing:-.02em;margin:0 0 14px">Nadia Monge</h1>
      <div style="display:inline-flex;align-items:center;gap:9px;background:var(--surface);border:1px solid var(--line);padding:8px 16px;border-radius:999px;font-family:'Quicksand';font-weight:600;font-size:16px;box-shadow:0 4px 14px rgba(65,52,41,.06)">
        <span style="width:9px;height:9px;border-radius:50%;background:var(--sage);flex:none"></span>${esc(t.hero.title)}
      </div>
      <p style="font-size:clamp(16px,1.8vw,19px);color:var(--muted);max-width:33ch;margin:22px 0 30px;line-height:1.65">${esc(t.hero.tagline)}</p>
      <div style="display:flex;gap:14px;flex-wrap:wrap">
        <a href="#contacto" style="background:var(--coral);color:#fff;font-family:'Quicksand';font-weight:700;font-size:16px;padding:14px 26px;border-radius:999px;box-shadow:0 10px 24px rgba(236,135,99,.38);display:inline-flex;align-items:center;gap:9px">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 6l-10 7L2 6"/><rect x="2" y="4" width="20" height="16" rx="2"/></svg>
          ${esc(t.hero.ctaContact)}
        </a>
        <a href="#portafolio" style="background:var(--surface);color:var(--ink);border:1.5px solid var(--line);font-family:'Quicksand';font-weight:700;font-size:16px;padding:14px 24px;border-radius:999px;display:inline-flex;align-items:center;gap:9px">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="7" height="7" rx="1.5"/><rect x="14" y="3" width="7" height="7" rx="1.5"/><rect x="3" y="14" width="7" height="7" rx="1.5"/><rect x="14" y="14" width="7" height="7" rx="1.5"/></svg>
          ${esc(t.hero.ctaProjects)}
        </a>
      </div>
    </div>
    <div style="position:relative;justify-self:center;animation:popIn .7s ease both">
      <svg viewBox="0 0 200 200" style="position:absolute;inset:-8% -6% -6% -8%;width:112%;height:112%;z-index:0" aria-hidden="true"><path fill="#EC8763" d="M45,-64C57,-55,64,-40,69,-25C74,-9,76,8,71,23C66,38,54,51,40,60C25,68,8,72,-9,72C-27,72,-44,68,-56,57C-68,46,-74,28,-75,10C-76,-8,-72,-27,-62,-41C-52,-55,-36,-64,-20,-69C-4,-74,13,-74,45,-64Z" transform="translate(100 100)"/></svg>
      <div style="position:relative;z-index:1;width:clamp(230px,32vw,320px);height:clamp(230px,32vw,320px)">
        <img src="img/avatar.jpeg" alt="Foto de Nadia Monge" style="width:100%;height:100%;object-fit:cover;border-radius:50%">
      </div>
    </div>
  </div>
</header>

<!-- ================= SOBRE MÍ ================= -->
<section id="sobre-mi" style="padding:clamp(48px,8vh,84px) clamp(16px,4vw,40px);background:var(--surface);border-top:1px solid var(--line);border-bottom:1px solid var(--line)">
  <div style="max-width:1120px;margin:0 auto">
    <div style="display:flex;align-items:center;gap:12px;margin-bottom:30px">
      <span style="font-family:'Caveat';font-size:24px;color:var(--sage);font-weight:700">${esc(t.about.kicker)}</span>
      <span style="height:1px;flex:1;background:var(--line)"></span>
    </div>
    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:clamp(28px,5vw,56px)">
      <div>
        <h2 style="font-family:'Quicksand';font-weight:700;font-size:clamp(28px,4vw,38px);letter-spacing:-.02em;margin:0 0 18px;line-height:1.1">${esc(t.about.heading)}</h2>
        <p style="color:var(--muted);font-size:17px;margin:0 0 16px">${esc(t.about.p1)}</p>
        <p style="color:var(--muted);font-size:17px;margin:0 0 16px">${esc(t.about.p2)}</p>
        <p style="color:var(--muted);font-size:17px;margin:0">${esc(t.about.p3)}</p>
      </div>
      <div>
        <div style="background:var(--bg2);border-radius:16px;padding:22px 24px 26px;font-family:'Quicksand';font-weight:600;font-size:19px;line-height:1.45;position:relative">
          <span style="position:absolute;top:-14px;left:18px;font-family:'Caveat';font-size:56px;color:var(--coral);line-height:1">“</span>
          <p style="margin:10px 0 0;font-style:italic">${esc(t.about.quote)}</p>
          <span style="position:absolute;bottom:-10px;right:20px;font-family:'Caveat';font-size:27px;color:var(--coral);line-height:1">${esc(t.about.quoteAuthor)}</span>
        </div>
        <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:14px;margin-top:18px">
          <div style="background:var(--cream-card);border:1px solid var(--line);border-radius:14px;padding:16px">
            <div style="width:38px;height:38px;border-radius:11px;background:rgba(177,153,216,.18);display:grid;place-items:center;margin-bottom:10px"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#8E6FCB" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2a7 7 0 0 0-4 12.7V17h8v-2.3A7 7 0 0 0 12 2Z"/><path d="M9 21h6"/></svg></div>
            <div style="font-family:'Quicksand';font-weight:700;font-size:15px;margin-bottom:3px">${esc(t.about.v1t)}</div>
            <div style="color:var(--muted);font-size:13.5px;line-height:1.45">${esc(t.about.v1d)}</div>
          </div>
          <div style="background:var(--cream-card);border:1px solid var(--line);border-radius:14px;padding:16px">
            <div style="width:38px;height:38px;border-radius:11px;background:rgba(119,177,151,.2);display:grid;place-items:center;margin-bottom:10px"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#4F9877" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4 8-11V5l-8-3-8 3v6c0 7 8 11 8 11Z"/></svg></div>
            <div style="font-family:'Quicksand';font-weight:700;font-size:15px;margin-bottom:3px">${esc(t.about.v2t)}</div>
            <div style="color:var(--muted);font-size:13.5px;line-height:1.45">${esc(t.about.v2d)}</div>
          </div>
          <div style="background:var(--cream-card);border:1px solid var(--line);border-radius:14px;padding:16px">
            <div style="width:38px;height:38px;border-radius:11px;background:rgba(242,179,61,.22);display:grid;place-items:center;margin-bottom:10px"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#C98A12" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M2 12h2M20 12h2M5 5l1.5 1.5M17.5 17.5 19 19M19 5l-1.5 1.5M6.5 17.5 5 19"/></svg></div>
            <div style="font-family:'Quicksand';font-weight:700;font-size:15px;margin-bottom:3px">${esc(t.about.v3t)}</div>
            <div style="color:var(--muted);font-size:13.5px;line-height:1.45">${esc(t.about.v3d)}</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ================= EXPERIENCIA ================= -->
<section id="experiencia" style="padding:clamp(48px,8vh,84px) clamp(16px,4vw,40px)">
  <div style="max-width:1120px;margin:0 auto">
    <div style="display:flex;align-items:center;gap:12px;margin-bottom:12px">
      <span style="font-family:'Caveat';font-size:24px;color:var(--coral2);font-weight:700">${esc(t.exp.kicker)}</span>
      <span style="height:1px;flex:1;background:var(--line)"></span>
    </div>
    <h2 style="font-family:'Quicksand';font-weight:700;font-size:clamp(28px,4vw,38px);letter-spacing:-.02em;margin:0 0 36px;line-height:1.1">${esc(t.exp.heading)}</h2>
    <div style="position:relative;padding-left:34px">
      <span style="position:absolute;left:9px;top:6px;bottom:6px;width:2px;background:linear-gradient(${jobs.map(j=>j.color).join(',')})"></span>
      ${jobsHtml}
    </div>
  </div>
</section>

<!-- ================= FORMACIÓN ================= -->
<section id="formacion" style="padding:clamp(48px,8vh,84px) clamp(16px,4vw,40px);background:var(--surface);border-top:1px solid var(--line);border-bottom:1px solid var(--line)">
  <div style="max-width:1120px;margin:0 auto">
    <div style="display:flex;align-items:center;gap:12px;margin-bottom:12px">
      <span style="font-family:'Caveat';font-size:24px;color:var(--sky)">${esc(t.edu.kicker)}</span>
      <span style="height:1px;flex:1;background:var(--line)"></span>
    </div>
    <h2 style="font-family:'Quicksand';font-weight:700;font-size:clamp(28px,4vw,38px);letter-spacing:-.02em;margin:0 0 30px;line-height:1.1">${esc(t.edu.heading)}</h2>
    <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:16px">
      ${eduHtml}
    </div>
  </div>
</section>

<!-- ================= PORTAFOLIO ================= -->
<section id="portafolio" style="padding:clamp(48px,8vh,84px) clamp(16px,4vw,40px)">
  <div style="max-width:1120px;margin:0 auto">
    <div style="display:flex;align-items:center;gap:12px;margin-bottom:12px">
      <span style="font-family:'Caveat';font-size:24px;color:var(--lav)">${esc(t.port.kicker)}</span>
      <span style="height:1px;flex:1;background:var(--line)"></span>
    </div>
    <h2 style="font-family:'Quicksand';font-weight:700;font-size:clamp(28px,4vw,38px);letter-spacing:-.02em;margin:0 0 8px;line-height:1.1">${esc(t.port.heading)}</h2>
    <p style="color:var(--muted);font-size:16px;margin:0 0 24px;max-width:52ch">${esc(t.port.sub)}</p>
    <div style="display:flex;gap:10px;flex-wrap:wrap;margin-bottom:26px">${cats}</div>
    <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:20px">
      ${projectCards}
    </div>
  </div>
</section>

<!-- ================= HABILIDADES ================= -->
<section id="habilidades" style="padding:clamp(48px,8vh,84px) clamp(16px,4vw,40px);background:var(--surface);border-top:1px solid var(--line);border-bottom:1px solid var(--line)">
  <div style="max-width:1120px;margin:0 auto">
    <div style="display:flex;align-items:center;gap:12px;margin-bottom:12px">
      <span style="font-family:'Caveat';font-size:24px;color:var(--sage)">${esc(t.skills.kicker)}</span>
      <span style="height:1px;flex:1;background:var(--line)"></span>
    </div>
    <h2 style="font-family:'Quicksand';font-weight:700;font-size:clamp(28px,4vw,38px);letter-spacing:-.02em;margin:0 0 30px;line-height:1.1">${esc(t.skills.heading)}</h2>
    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px">
      <div style="background:var(--bg2);border-radius:16px;padding:22px 24px">
        <h3 style="font-family:'Quicksand';font-weight:700;font-size:17px;margin:0 0 8px;display:flex;align-items:center;gap:9px"><span style="width:10px;height:10px;border-radius:50%;background:var(--coral)"></span>${esc(t.skills.methTitle)}</h3>
        <ul style="list-style:none;margin:0;padding:0">${methodsList}</ul>
      </div>
      <div style="background:var(--bg2);border-radius:16px;padding:22px 24px">
        <h3 style="font-family:'Quicksand';font-weight:700;font-size:17px;margin:0 0 16px;display:flex;align-items:center;gap:9px"><span style="width:10px;height:10px;border-radius:50%;background:var(--honey)"></span>${esc(t.skills.toolsTitle)}</h3>
        <div style="display:flex;flex-wrap:wrap;gap:9px">${toolsChips}</div>
      </div>
    </div>
  </div>
</section>

<!-- ================= CONTACTO ================= -->
<section id="contacto" style="padding:clamp(52px,9vh,96px) clamp(16px,4vw,40px);position:relative;overflow:hidden">
  <svg viewBox="0 0 200 200" style="position:absolute;top:-40px;right:-30px;width:min(40vw,360px);opacity:.4;z-index:0" aria-hidden="true"><path fill="#F6D9A8" d="M42,-60C54,-51,62,-38,67,-24C72,-9,74,7,69,22C64,37,52,49,38,58C24,67,8,72,-8,72C-24,72,-40,66,-52,55C-63,44,-70,28,-72,11C-74,-6,-70,-24,-61,-38C-52,-52,-38,-62,-23,-67C-8,-72,8,-72,42,-60Z" transform="translate(100 100)"/></svg>
  <div style="max-width:760px;margin:0 auto;position:relative;z-index:1;text-align:center">
    <div style="font-family:'Caveat';font-size:26px;color:var(--coral2);font-weight:700">${esc(t.contact.kicker)}</div>
    <h2 style="font-family:'Quicksand';font-weight:700;font-size:clamp(30px,4.6vw,44px);letter-spacing:-.02em;margin:4px 0 14px;line-height:1.08">${esc(t.contact.heading)}</h2>
    <p style="color:var(--muted);font-size:17px;margin:0 auto 30px;max-width:44ch">${esc(t.contact.sub)}</p>
    <div class="contact-grid" style="display:grid;gap:14px;text-align:left">
      <a href="mailto:nadia.mg2000@gmail.com" class="contact-email" style="background:var(--cream-card);border:1px solid var(--line);border-radius:14px;padding:16px 18px;display:flex;align-items:center;gap:13px;color:var(--ink)">
        <span style="width:40px;height:40px;border-radius:11px;background:rgba(236,135,99,.15);display:grid;place-items:center;flex:none;color:var(--coral2)"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="M22 6l-10 7L2 6"/></svg></span>
        <span style="min-width:0"><span style="display:block;font-size:12px;color:var(--muted)">Email</span><span style="font-family:'Quicksand';font-weight:700;font-size:14.5px;word-break:break-all">nadia.mg2000@gmail.com</span></span>
      </a>
      <a href="https://www.linkedin.com/in/nadiamonge" target="_blank" rel="noopener" style="background:var(--cream-card);border:1px solid var(--line);border-radius:14px;padding:16px 18px;display:flex;align-items:center;gap:13px;color:var(--ink)">
        <span style="width:40px;height:40px;border-radius:11px;background:rgba(127,176,214,.2);display:grid;place-items:center;flex:none;color:#3E7FB0"><svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M4.98 3.5a2.5 2.5 0 1 0 0 5 2.5 2.5 0 0 0 0-5ZM3 9h4v12H3zM9 9h3.8v1.7h.1c.5-1 1.8-2 3.7-2 4 0 4.7 2.6 4.7 6V21h-4v-5.3c0-1.3 0-2.9-1.8-2.9s-2 1.4-2 2.8V21H9z"/></svg></span>
        <span><span style="display:block;font-size:12px;color:var(--muted)">LinkedIn</span><span style="font-family:'Quicksand';font-weight:700;font-size:14.5px">/in/nadiamonge</span></span>
      </a>
      <div style="background:var(--cream-card);border:1px solid var(--line);border-radius:14px;padding:16px 18px;display:flex;align-items:center;gap:13px">
        <span style="width:40px;height:40px;border-radius:11px;background:rgba(177,153,216,.2);display:grid;place-items:center;flex:none;color:#8E6FCB"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M20 10c0 6-8 12-8 12s-8-6-8-12a8 8 0 0 1 16 0Z"/><circle cx="12" cy="10" r="3"/></svg></span>
        <span><span style="display:block;font-size:12px;color:var(--muted)">${esc(t.contact.location)}</span><span style="font-family:'Quicksand';font-weight:700;font-size:14.5px">${esc(t.contact.city)}</span></span>
      </div>
    </div>
  </div>
  <footer style="max-width:1120px;margin:56px auto 0;padding-top:24px;border-top:1px solid var(--line);text-align:center;color:var(--muted);font-size:13.5px;position:relative;z-index:1">
    © 2026 Nadia Monge · ${esc(t.footer)}
  </footer>
</section>

${modal}
${lightbox}`;
  startAuto();
}

/* ================= EVENTS (delegated) ================= */
document.getElementById('app').addEventListener('click', e=>{
  // --- Carrusel / visor (no re-renderizan: transición suave) ---
  const nav = e.target.closest('[data-cnav]');
  if(nav){ showSlide(state.slide + (nav.getAttribute('data-cnav')==='next'?1:-1)); startAuto(); return; }
  const dot = e.target.closest('[data-cdot]');
  if(dot){ showSlide(+dot.getAttribute('data-idx')); startAuto(); return; }
  const zoom = e.target.closest('[data-zoom]');
  if(zoom){ state.lightbox = true; render(); return; }
  const xl = e.target.closest('[data-x="light"]');
  if(xl){ state.lightbox = false; render(); return; }
  const xm = e.target.closest('[data-x="modal"]');
  if(xm){ state.open = null; state.lightbox = false; render(); return; }
  // Clic dentro del contenido del modal/visor que no es una acción: no cerrar.
  if(e.target.closest('[data-stop]')) return;
  const bgl = e.target.closest('[data-bg="light"]');
  if(bgl){ state.lightbox = false; render(); return; }
  // --- Resto de la interfaz ---
  const menu = e.target.closest('[data-toggle-menu]');
  if(menu){ state.menuOpen = !state.menuOpen; render(); return; }
  const navlink = e.target.closest('.nav-links a[href^="#"]');
  if(navlink){ state.menuOpen = false; render(); return; }
  const fil = e.target.closest('[data-filter]');
  if(fil){ state.filter = fil.getAttribute('data-filter'); render(); return; }
  const open = e.target.closest('[data-open]');
  if(open){ state.open = open.getAttribute('data-open'); state.slide = 0; state.lightbox = false; render(); return; }
  const bgm = e.target.closest('[data-bg="modal"]');
  if(bgm){ state.open = null; state.lightbox = false; render(); return; }
});
window.addEventListener('keydown', e=>{
  if(e.key==='Escape'){
    if(state.lightbox){ state.lightbox=false; render(); }
    else if(state.open){ state.open=null; render(); }
    return;
  }
  if(state.open && (e.key==='ArrowRight' || e.key==='ArrowLeft')){
    showSlide(state.slide + (e.key==='ArrowRight'?1:-1)); startAuto();
  }
});

render();
</script>
</body>
</html>
