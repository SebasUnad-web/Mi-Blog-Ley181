# Mi-Blog-Ley181
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Ley 181 de 1995 — Ley del Deporte</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,700&family=Source+Serif+4:wght@300;400;600&display=swap" rel="stylesheet"/>
  <style>
    :root {
      --gold: #C9A84C;
      --gold-light: #E8C96A;
      --dark: #0E1117;
      --dark2: #161B25;
      --dark3: #1E2535;
      --text: #D8DEEA;
      --text-muted: #8A94A8;
      --accent: #3A6FD8;
      --accent2: #E05A2B;
      --border: rgba(201,168,76,0.2);
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    html { scroll-behavior: smooth; }

    body {
      background: var(--dark);
      color: var(--text);
      font-family: 'Source Serif 4', Georgia, serif;
      font-weight: 300;
      line-height: 1.8;
    }

    /* ── NAV ── */
    nav {
      position: fixed; top: 0; width: 100%; z-index: 100;
      background: rgba(14,17,23,0.92);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
      padding: 0 2rem;
      display: flex; align-items: center; justify-content: space-between;
      height: 64px;
    }
    .nav-logo {
      font-family: 'Playfair Display', serif;
      font-size: 1.1rem;
      color: var(--gold);
      letter-spacing: 0.05em;
    }
    .nav-links { display: flex; gap: 2rem; list-style: none; }
    .nav-links a {
      color: var(--text-muted); text-decoration: none;
      font-size: 0.85rem; letter-spacing: 0.08em; text-transform: uppercase;
      transition: color 0.3s;
    }
    .nav-links a:hover { color: var(--gold); }

    /* ── HERO ── */
    .hero {
      min-height: 100vh;
      display: flex; align-items: center; justify-content: center;
      position: relative; overflow: hidden;
      padding: 6rem 2rem 4rem;
    }
    .hero-bg {
      position: absolute; inset: 0;
      background:
        radial-gradient(ellipse 80% 60% at 50% 40%, rgba(58,111,216,0.12) 0%, transparent 70%),
        radial-gradient(ellipse 40% 40% at 80% 70%, rgba(201,168,76,0.08) 0%, transparent 60%),
        linear-gradient(180deg, #0E1117 0%, #161B25 100%);
    }
    .hero-lines {
      position: absolute; inset: 0; overflow: hidden; opacity: 0.06;
    }
    .hero-lines::before {
      content: '';
      position: absolute; top: 0; left: 50%; transform: translateX(-50%);
      width: 1px; height: 100%; background: var(--gold);
    }
    .hero-lines::after {
      content: '';
      position: absolute; top: 50%; left: 0; transform: translateY(-50%);
      width: 100%; height: 1px; background: var(--gold);
    }

    .hero-inner {
      position: relative; text-align: center; max-width: 860px;
      animation: fadeUp 1.2s ease both;
    }
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(40px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .hero-eyebrow {
      display: inline-flex; align-items: center; gap: 0.75rem;
      font-size: 0.78rem; letter-spacing: 0.18em; text-transform: uppercase;
      color: var(--gold); margin-bottom: 1.5rem;
    }
    .hero-eyebrow::before, .hero-eyebrow::after {
      content: ''; width: 40px; height: 1px; background: var(--gold); opacity: 0.6;
    }

    h1 {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2.8rem, 7vw, 5.5rem);
      line-height: 1.1;
      color: #fff;
      margin-bottom: 0.3em;
    }
    h1 span { color: var(--gold); font-style: italic; }

    .hero-sub {
      font-size: 1.05rem; color: var(--text-muted);
      max-width: 560px; margin: 1.5rem auto 2.5rem;
      font-weight: 300;
    }

    .hero-badge {
      display: inline-block;
      border: 1px solid var(--border);
      background: rgba(201,168,76,0.06);
      padding: 0.5rem 1.5rem;
      border-radius: 2px;
      font-size: 0.8rem; letter-spacing: 0.1em; color: var(--gold-light);
      text-transform: uppercase;
    }

    .scroll-hint {
      position: absolute; bottom: 2.5rem; left: 50%; transform: translateX(-50%);
      display: flex; flex-direction: column; align-items: center; gap: 0.5rem;
      color: var(--text-muted); font-size: 0.72rem; letter-spacing: 0.15em;
      text-transform: uppercase; animation: bounce 2s infinite;
    }
    .scroll-hint::after {
      content: '↓'; font-size: 1.2rem; color: var(--gold);
    }
    @keyframes bounce {
      0%,100% { transform: translateX(-50%) translateY(0); }
      50%      { transform: translateX(-50%) translateY(8px); }
    }

    /* ── SECTIONS ── */
    section { padding: 5rem 2rem; }

    .container { max-width: 900px; margin: 0 auto; }

    .section-label {
      font-size: 0.72rem; letter-spacing: 0.2em; text-transform: uppercase;
      color: var(--gold); margin-bottom: 0.75rem;
      display: flex; align-items: center; gap: 0.6rem;
    }
    .section-label::after { content: ''; flex: 1; height: 1px; background: var(--border); }

    h2 {
      font-family: 'Playfair Display', serif;
      font-size: clamp(1.8rem, 4vw, 2.6rem);
      color: #fff; margin-bottom: 1.5rem; line-height: 1.2;
    }

    p { color: var(--text); margin-bottom: 1.2rem; font-size: 1rem; }

    /* ── INTRO STRIP ── */
    .intro-strip {
      background: var(--dark2);
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
    }
    .intro-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 0;
    }
    .intro-stat {
      padding: 2.5rem 2rem;
      border-right: 1px solid var(--border);
      text-align: center;
    }
    .intro-stat:last-child { border-right: none; }
    .stat-num {
      font-family: 'Playfair Display', serif;
      font-size: 2.8rem; color: var(--gold); display: block; line-height: 1;
    }
    .stat-label { font-size: 0.78rem; color: var(--text-muted); letter-spacing: 0.1em; text-transform: uppercase; margin-top: 0.4rem; }

    /* ── CARDS ── */
    .cards-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.5rem; margin-top: 2.5rem;
    }
    .card {
      background: var(--dark2);
      border: 1px solid var(--border);
      border-radius: 4px;
      padding: 2rem;
      transition: border-color 0.3s, transform 0.3s;
      position: relative; overflow: hidden;
    }
    .card::before {
      content: '';
      position: absolute; top: 0; left: 0; right: 0; height: 3px;
      background: linear-gradient(90deg, var(--gold), transparent);
    }
    .card:hover { border-color: var(--gold); transform: translateY(-4px); }
    .card-icon { font-size: 2rem; margin-bottom: 1rem; }
    .card h3 {
      font-family: 'Playfair Display', serif;
      font-size: 1.2rem; color: #fff; margin-bottom: 0.75rem;
    }
    .card p { font-size: 0.9rem; color: var(--text-muted); margin: 0; line-height: 1.7; }

    /* ── TIMELINE ── */
    .timeline { margin-top: 2.5rem; position: relative; }
    .timeline::before {
      content: ''; position: absolute; left: 20px; top: 0; bottom: 0;
      width: 1px; background: var(--border);
    }
    .tl-item {
      display: flex; gap: 2rem; margin-bottom: 2.5rem;
      padding-left: 60px; position: relative;
    }
    .tl-dot {
      position: absolute; left: 12px; top: 4px;
      width: 17px; height: 17px; border-radius: 50%;
      background: var(--dark); border: 2px solid var(--gold);
      z-index: 1;
    }
    .tl-year {
      font-family: 'Playfair Display', serif;
      font-size: 0.85rem; color: var(--gold); font-weight: 700;
      min-width: 60px; padding-top: 2px;
      letter-spacing: 0.05em;
    }
    .tl-content h4 {
      font-family: 'Playfair Display', serif;
      color: #fff; margin-bottom: 0.3rem; font-size: 1rem;
    }
    .tl-content p { font-size: 0.88rem; color: var(--text-muted); margin: 0; }

    /* ── QUOTE ── */
    .quote-block {
      background: var(--dark2);
      border-left: 4px solid var(--gold);
      padding: 2.5rem 2.5rem 2.5rem 3rem;
      margin: 3rem 0;
      position: relative;
    }
    .quote-block::before {
      content: '"';
      font-family: 'Playfair Display', serif;
      font-size: 6rem; color: var(--gold); opacity: 0.15;
      position: absolute; top: -1rem; left: 1rem; line-height: 1;
    }
    .quote-text {
      font-family: 'Playfair Display', serif;
      font-size: 1.25rem; font-style: italic;
      color: #fff; line-height: 1.6; margin-bottom: 1rem;
    }
    .quote-source { font-size: 0.8rem; color: var(--gold); letter-spacing: 0.1em; text-transform: uppercase; }

    /* ── ARTICLES ── */
    .articles-list { margin-top: 2.5rem; }
    .article-item {
      display: grid; grid-template-columns: 80px 1fr;
      gap: 1.5rem; align-items: start;
      padding: 1.5rem 0;
      border-bottom: 1px solid var(--border);
    }
    .article-item:last-child { border-bottom: none; }
    .art-num {
      font-family: 'Playfair Display', serif;
      font-size: 2.5rem; color: var(--gold); opacity: 0.35;
      font-weight: 900; line-height: 1; text-align: right;
    }
    .art-body h4 {
      font-family: 'Playfair Display', serif;
      font-size: 1.05rem; color: #fff; margin-bottom: 0.3rem;
    }
    .art-body p { font-size: 0.88rem; color: var(--text-muted); margin: 0; }
    .art-tag {
      display: inline-block; margin-top: 0.5rem;
      font-size: 0.68rem; letter-spacing: 0.12em; text-transform: uppercase;
      padding: 0.2rem 0.6rem; border: 1px solid var(--border);
      color: var(--gold); border-radius: 2px;
    }

    /* ── DARK SECTION ── */
    .dark-section { background: var(--dark3); }

    /* ── FOOTER ── */
    footer {
      background: #080B10;
      border-top: 1px solid var(--border);
      padding: 3rem 2rem;
      text-align: center;
    }
    .footer-logo {
      font-family: 'Playfair Display', serif;
      font-size: 1.5rem; color: var(--gold); margin-bottom: 0.5rem;
    }
    .footer-sub { font-size: 0.8rem; color: var(--text-muted); }
    .footer-divider { width: 40px; height: 1px; background: var(--border); margin: 1.5rem auto; }
    .footer-note { font-size: 0.75rem; color: #4A5268; }

    /* ── RESPONSIVE ── */
    @media (max-width: 640px) {
      .nav-links { display: none; }
      .intro-grid { grid-template-columns: 1fr 1fr; }
      .intro-stat { border-right: none; border-bottom: 1px solid var(--border); }
      .article-item { grid-template-columns: 50px 1fr; }
    }
  </style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo">Ley 181 · 1995</div>
  <ul class="nav-links">
    <li><a href="#contexto">Contexto</a></li>
    <li><a href="#principios">Principios</a></li>
    <li><a href="#historia">Historia</a></li>
    <li><a href="#articulos">Artículos Clave</a></li>
    <li><a href="#impacto">Impacto</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-bg"></div>
  <div class="hero-lines"></div>
  <div class="hero-inner">
    <div class="hero-eyebrow">Blog Universitario · Derecho Deportivo</div>
    <h1>Ley <span>181</span> de 1995</h1>
    <p class="hero-sub">
      La Ley del Deporte de Colombia: un análisis completo de la norma que transformó el fomento del deporte, la recreación y la educación física en el país.
    </p>
    <div class="hero-badge">República de Colombia · Congreso de la República</div>
  </div>
  <div class="scroll-hint">Explorar</div>
</section>

<!-- STATS STRIP -->
<div class="intro-strip">
  <div class="intro-grid">
    <div class="intro-stat">
      <span class="stat-num">1995</span>
      <div class="stat-label">Año de promulgación</div>
    </div>
    <div class="intro-stat">
      <span class="stat-num">100+</span>
      <div class="stat-label">Artículos</div>
    </div>
    <div class="intro-stat">
      <span class="stat-num">3</span>
      <div class="stat-label">Ejes principales</div>
    </div>
    <div class="intro-stat">
      <span class="stat-num">30+</span>
      <div class="stat-label">Años de vigencia</div>
    </div>
  </div>
</div>

<!-- CONTEXTO -->
<section id="contexto">
  <div class="container">
    <div class="section-label">01 · Contexto</div>
    <h2>¿Qué es la Ley 181 de 1995?</h2>
    <p>
      La Ley 181 del 18 de enero de 1995, conocida como la <strong style="color:#fff">Ley del Deporte</strong>, fue expedida por el Congreso de la República de Colombia con el objetivo de fomentar, patrocinar, masificar, planificar, coordinar, ejecutar e inspeccionar el deporte, la recreación y el aprovechamiento del tiempo libre en el territorio nacional.
    </p>
    <p>
      Esta ley establece el Sistema Nacional del Deporte, define los organismos rectores del deporte colombiano y garantiza el acceso de todos los ciudadanos a la práctica del deporte como un derecho fundamental vinculado a la salud, la educación y el bienestar social.
    </p>

    <div class="quote-block">
      <div class="quote-text">
        "El deporte, la recreación y el aprovechamiento del tiempo libre son elementos fundamentales de la educación y factor básico en la formación integral de la persona."
      </div>
      <div class="quote-source">Artículo 1 — Ley 181 de 1995</div>
    </div>

    <div class="cards-grid">
      <div class="card">
        <div class="card-icon">⚖️</div>
        <h3>Fundamento Constitucional</h3>
        <p>Se fundamenta en el Artículo 52 de la Constitución Política de 1991, que reconoce el deporte como derecho de todas las personas.</p>
      </div>
      <div class="card">
        <div class="card-icon">🏛️</div>
        <h3>Coldeportes</h3>
        <p>Crea y define las funciones del Instituto Colombiano del Deporte (Coldeportes) como organismo rector del deporte nacional.</p>
      </div>
      <div class="card">
        <div class="card-icon">🎓</div>
        <h3>Educación Física</h3>
        <p>Establece la obligatoriedad de la educación física en los establecimientos educativos del país como parte integral del currículo.</p>
      </div>
    </div>
  </div>
</section>

<!-- PRINCIPIOS -->
<section id="principios" class="dark-section">
  <div class="container">
    <div class="section-label">02 · Principios</div>
    <h2>Principios Fundamentales</h2>
    <p>La ley se rige por un conjunto de principios que garantizan el acceso equitativo y el desarrollo integral del deporte en Colombia.</p>

    <div class="cards-grid">
      <div class="card">
        <div class="card-icon">🌍</div>
        <h3>Universalidad</h3>
        <p>Todos los colombianos tienen derecho a la práctica del deporte y la recreación sin discriminación alguna.</p>
      </div>
      <div class="card">
        <div class="card-icon">🤝</div>
        <h3>Participación Comunitaria</h3>
        <p>El Estado promueve y facilita la participación de las comunidades en la organización y fomento del deporte.</p>
      </div>
      <div class="card">
        <div class="card-icon">⭐</div>
        <h3>Ética Deportiva</h3>
        <p>Se garantiza el juego limpio, el respeto y la honestidad como valores esenciales en toda práctica deportiva.</p>
      </div>
      <div class="card">
        <div class="card-icon">🔬</div>
        <h3>Ciencia y Tecnología</h3>
        <p>Promueve la investigación científica aplicada al deporte para mejorar el rendimiento y la salud de los atletas.</p>
      </div>
      <div class="card">
        <div class="card-icon">♿</div>
        <h3>Integración</h3>
        <p>Incluye el deporte para personas con discapacidad como parte integral del sistema deportivo nacional.</p>
      </div>
      <div class="card">
        <div class="card-icon">💰</div>
        <h3>Financiación</h3>
        <p>Define mecanismos de financiación pública para garantizar la sostenibilidad del deporte colombiano.</p>
      </div>
    </div>
  </div>
</section>

<!-- HISTORIA -->
<section id="historia">
  <div class="container">
    <div class="section-label">03 · Historia</div>
    <h2>Línea de Tiempo del Deporte en Colombia</h2>
    <p>El deporte organizado en Colombia tiene una historia rica que culminó con la promulgación de la Ley 181.</p>

    <div class="timeline">
      <div class="tl-item">
        <div class="tl-dot"></div>
        <div class="tl-year">1936</div>
        <div class="tl-content">
          <h4>Primeros Juegos Olímpicos</h4>
          <p>Colombia participa por primera vez en los Juegos Olímpicos de Berlín, marcando el inicio de su proyección deportiva internacional.</p>
        </div>
      </div>
      <div class="tl-item">
        <div class="tl-dot"></div>
        <div class="tl-year">1948</div>
        <div class="tl-content">
          <h4>Creación del Instituto Nacional de Deportes</h4>
          <p>Se crea el primer organismo estatal encargado de la coordinación del deporte en el país.</p>
        </div>
      </div>
      <div class="tl-item">
        <div class="tl-dot"></div>
        <div class="tl-year">1968</div>
        <div class="tl-content">
          <h4>Fundación de Coldeportes</h4>
          <p>El Decreto 2743 crea el Instituto Colombiano de la Juventud y el Deporte (Coldeportes), referente institucional del deporte nacional.</p>
        </div>
      </div>
      <div class="tl-item">
        <div class="tl-dot"></div>
        <div class="tl-year">1991</div>
        <div class="tl-content">
          <h4>Constitución Política</h4>
          <p>El Artículo 52 de la nueva Constitución eleva el deporte a derecho fundamental de todos los colombianos.</p>
        </div>
      </div>
      <div class="tl-item">
        <div class="tl-dot"></div>
        <div class="tl-year">1995</div>
        <div class="tl-content">
          <h4>Promulgación de la Ley 181</h4>
          <p>El 18 de enero se expide la Ley del Deporte, consolidando el marco normativo completo del deporte, la recreación y la educación física en Colombia.</p>
        </div>
      </div>
      <div class="tl-item">
        <div class="tl-dot"></div>
        <div class="tl-year">2011</div>
        <div class="tl-content">
          <h4>Ley 1445 — Reforma al Fútbol</h4>
          <p>Se modifica parcialmente la Ley 181 en lo relacionado con el fútbol profesional colombiano y su organización.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ARTÍCULOS CLAVE -->
<section id="articulos" class="dark-section">
  <div class="container">
    <div class="section-label">04 · Artículos Clave</div>
    <h2>Artículos Más Relevantes</h2>
    <p>La Ley 181 contiene disposiciones fundamentales que estructuran el deporte colombiano. Estos son sus artículos más destacados.</p>

    <div class="articles-list">
      <div class="article-item">
        <div class="art-num">1</div>
        <div class="art-body">
          <h4>Objeto de la Ley</h4>
          <p>Establece el objetivo general: fomentar, patrocinar, masificar, planificar y ejecutar el deporte, la recreación y el aprovechamiento del tiempo libre.</p>
          <span class="art-tag">Objeto</span>
        </div>
      </div>
      <div class="article-item">
        <div class="art-num">3</div>
        <div class="art-body">
          <h4>Clasificación del Deporte</h4>
          <p>Define las distintas categorías: deporte formativo, deporte social comunitario, deporte universitario, deporte asociado, deporte competitivo y deporte de alto rendimiento.</p>
          <span class="art-tag">Clasificación</span>
        </div>
      </div>
      <div class="article-item">
        <div class="art-num">16</div>
        <div class="art-body">
          <h4>Educación Física Obligatoria</h4>
          <p>Estipula que la educación física es de obligatorio cumplimiento en todos los establecimientos educativos oficiales y privados del país en todos los niveles.</p>
          <span class="art-tag">Educación</span>
        </div>
      </div>
      <div class="article-item">
        <div class="art-num">48</div>
        <div class="art-body">
          <h4>Sistema Nacional del Deporte</h4>
          <p>Crea y define el Sistema Nacional del Deporte como el conjunto de organismos, articulados entre sí, para formular, coordinar, ejecutar y vigilar la política deportiva nacional.</p>
          <span class="art-tag">Sistema</span>
        </div>
      </div>
      <div class="article-item">
        <div class="art-num">71</div>
        <div class="art-body">
          <h4>Derechos del Deportista</h4>
          <p>Reconoce los derechos de los deportistas profesionales, incluyendo condiciones laborales dignas, seguridad social y libre contratación.</p>
          <span class="art-tag">Derechos</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- IMPACTO -->
<section id="impacto">
  <div class="container">
    <div class="section-label">05 · Impacto</div>
    <h2>Impacto y Vigencia Actual</h2>
    <p>
      Después de más de tres décadas de vigencia, la Ley 181 de 1995 sigue siendo el pilar normativo del deporte colombiano. Su implementación ha permitido el crecimiento sostenido del deporte de alto rendimiento, evidenciado en los resultados históricos de Colombia en Juegos Olímpicos, Panamericanos y competencias mundiales.
    </p>
    <p>
      La ley ha sido parcialmente modificada y complementada por normas posteriores, pero su estructura fundamental permanece intacta. El Ministerio del Deporte —que reemplazó a Coldeportes en 2019— continúa aplicando sus lineamientos para la planificación y financiación del deporte nacional.
    </p>

    <div class="cards-grid">
      <div class="card">
        <div class="card-icon">🥇</div>
        <h3>Alto Rendimiento</h3>
        <p>Colombia ha multiplicado su participación y resultados en competencias olímpicas, logrando medallería histórica en categorías como ciclismo, judo y atletismo.</p>
      </div>
      <div class="card">
        <div class="card-icon">🏫</div>
        <h3>Educación Física</h3>
        <p>La obligatoriedad de la clase de educación física ha impactado a millones de estudiantes en todo el territorio nacional.</p>
      </div>
      <div class="card">
        <div class="card-icon">🏙️</div>
        <h3>Infraestructura</h3>
        <p>Los planes de financiación de la ley han impulsado la construcción y adecuación de escenarios deportivos en municipios de todo el país.</p>
      </div>
    </div>

    <div class="quote-block" style="margin-top:3rem">
      <div class="quote-text">
        "La recreación y el aprovechamiento del tiempo libre son un derecho social, cuyo ejercicio el Estado fomentará y estimulará en conformidad con la ley."
      </div>
      <div class="quote-source">Artículo 52 — Constitución Política de Colombia, 1991</div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">Ley 181 · 1995</div>
  <div class="footer-sub">Blog Universitario — Análisis del Marco Normativo Deportivo Colombiano</div>
  <div class="footer-divider"></div>
  <div class="footer-note">Trabajo académico · Todos los derechos sobre la ley pertenecen al Congreso de la República de Colombia</div>
</footer>

</body>
</html>
