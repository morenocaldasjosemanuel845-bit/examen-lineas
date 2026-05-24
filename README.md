<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Estudio: Líneas de Transmisión y Sistemas Eléctricos</title>
  <style>
    :root {
      --bg: #08111f;
      --bg-soft: #0f1d33;
      --card: rgba(255, 255, 255, 0.08);
      --card-strong: rgba(255, 255, 255, 0.13);
      --text: #edf4ff;
      --muted: #b7c5d8;
      --primary: #58d5ff;
      --secondary: #9c7cff;
      --accent: #35e8a6;
      --danger: #ff6b7a;
      --warning: #ffcc66;
      --shadow: 0 25px 70px rgba(0, 0, 0, 0.35);
      --radius: 26px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background:
        radial-gradient(circle at top left, rgba(88, 213, 255, 0.22), transparent 35%),
        radial-gradient(circle at 80% 10%, rgba(156, 124, 255, 0.24), transparent 30%),
        linear-gradient(135deg, #08111f 0%, #101a2c 48%, #0c1424 100%);
      color: var(--text);
      overflow-x: hidden;
    }

    body::before {
      content: "";
      position: fixed;
      inset: 0;
      pointer-events: none;
      background-image:
        linear-gradient(rgba(255,255,255,0.035) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255,255,255,0.035) 1px, transparent 1px);
      background-size: 42px 42px;
      mask-image: linear-gradient(to bottom, black, transparent 85%);
    }

    .app {
      width: min(1180px, calc(100% - 34px));
      margin: 0 auto;
      padding: 28px 0 60px;
      position: relative;
      z-index: 1;
    }

    header {
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 24px;
      align-items: stretch;
      margin-bottom: 22px;
    }

    .hero {
      padding: 34px;
      border: 1px solid rgba(255,255,255,0.14);
      background: linear-gradient(135deg, rgba(255,255,255,0.12), rgba(255,255,255,0.045));
      backdrop-filter: blur(18px);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      overflow: hidden;
      position: relative;
    }

    .hero::after {
      content: "";
      position: absolute;
      width: 250px;
      height: 250px;
      border-radius: 999px;
      background: radial-gradient(circle, rgba(88,213,255,0.28), transparent 68%);
      right: -90px;
      top: -90px;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 9px;
      padding: 8px 12px;
      border-radius: 999px;
      color: #dcf7ff;
      background: rgba(88,213,255,0.12);
      border: 1px solid rgba(88,213,255,0.22);
      font-size: 0.86rem;
      font-weight: 700;
      margin-bottom: 18px;
    }

    .pulse {
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background: var(--accent);
      box-shadow: 0 0 0 6px rgba(53,232,166,0.13);
    }

    h1 {
      font-size: clamp(2rem, 5vw, 4rem);
      line-height: 0.98;
      letter-spacing: -0.06em;
      margin-bottom: 18px;
      max-width: 760px;
    }

    .hero p {
      color: var(--muted);
      font-size: 1.05rem;
      line-height: 1.7;
      max-width: 780px;
      position: relative;
      z-index: 2;
    }

    .hero-actions {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
      margin-top: 24px;
      position: relative;
      z-index: 2;
    }

    button {
      border: 0;
      cursor: pointer;
      font-family: inherit;
      font-weight: 800;
      transition: transform 0.18s ease, box-shadow 0.18s ease, background 0.18s ease, border 0.18s ease;
    }

    button:hover {
      transform: translateY(-2px);
    }

    .btn {
      padding: 13px 18px;
      border-radius: 15px;
      color: #07111f;
      background: linear-gradient(135deg, var(--primary), var(--accent));
      box-shadow: 0 15px 32px rgba(88, 213, 255, 0.18);
    }

    .btn.secondary {
      color: var(--text);
      background: rgba(255,255,255,0.09);
      border: 1px solid rgba(255,255,255,0.15);
      box-shadow: none;
    }

    .stats-card {
      border-radius: var(--radius);
      background: rgba(255,255,255,0.075);
      border: 1px solid rgba(255,255,255,0.12);
      backdrop-filter: blur(18px);
      padding: 26px;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 20px;
    }

    .stat-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    .stat {
      background: rgba(255,255,255,0.08);
      border: 1px solid rgba(255,255,255,0.1);
      border-radius: 20px;
      padding: 18px;
    }

    .stat strong {
      display: block;
      font-size: 1.75rem;
      letter-spacing: -0.04em;
    }

    .stat span {
      display: block;
      color: var(--muted);
      font-size: 0.85rem;
      margin-top: 5px;
    }

    .progress-shell {
      height: 12px;
      background: rgba(255,255,255,0.1);
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-bar {
      height: 100%;
      width: 0%;
      border-radius: 999px;
      background: linear-gradient(90deg, var(--primary), var(--secondary), var(--accent));
      transition: width 0.35s ease;
    }

    .tabs {
      display: flex;
      gap: 10px;
      margin: 20px 0;
      overflow-x: auto;
      padding-bottom: 6px;
    }

    .tab {
      white-space: nowrap;
      color: var(--muted);
      background: rgba(255,255,255,0.07);
      border: 1px solid rgba(255,255,255,0.12);
      border-radius: 999px;
      padding: 12px 16px;
    }

    .tab.active {
      color: #07111f;
      background: linear-gradient(135deg, var(--primary), var(--accent));
    }

    .layout {
      display: grid;
      grid-template-columns: 300px 1fr;
      gap: 20px;
      align-items: start;
    }

    aside {
      position: sticky;
      top: 18px;
      background: rgba(255,255,255,0.075);
      border: 1px solid rgba(255,255,255,0.12);
      border-radius: var(--radius);
      backdrop-filter: blur(18px);
      padding: 18px;
      box-shadow: var(--shadow);
    }

    .side-title {
      font-weight: 900;
      margin-bottom: 12px;
      letter-spacing: -0.02em;
    }

    .chapter-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      max-height: 62vh;
      overflow-y: auto;
      padding-right: 4px;
    }

    .chapter-btn {
      text-align: left;
      width: 100%;
      border-radius: 16px;
      padding: 12px 13px;
      color: var(--muted);
      background: rgba(255,255,255,0.06);
      border: 1px solid transparent;
      display: flex;
      gap: 10px;
      align-items: flex-start;
    }

    .chapter-btn:hover,
    .chapter-btn.active {
      color: var(--text);
      background: rgba(88,213,255,0.12);
      border-color: rgba(88,213,255,0.25);
    }

    .chapter-number {
      width: 26px;
      height: 26px;
      min-width: 26px;
      display: inline-grid;
      place-items: center;
      border-radius: 9px;
      background: rgba(255,255,255,0.1);
      color: var(--primary);
      font-size: 0.8rem;
      font-weight: 900;
    }

    main {
      min-width: 0;
    }

    .panel {
      display: none;
      animation: fadeUp 0.35s ease both;
    }

    .panel.active {
      display: block;
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(12px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .chapter-card,
    .quiz-card,
    .result-card {
      background: rgba(255,255,255,0.075);
      border: 1px solid rgba(255,255,255,0.12);
      backdrop-filter: blur(18px);
      border-radius: var(--radius);
      padding: clamp(22px, 4vw, 36px);
      box-shadow: var(--shadow);
      min-height: 560px;
    }

    .chapter-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      color: #07111f;
      background: linear-gradient(135deg, var(--primary), var(--accent));
      border-radius: 999px;
      padding: 8px 12px;
      font-size: 0.85rem;
      font-weight: 900;
      margin-bottom: 18px;
    }

    .chapter-card h2,
    .quiz-card h2,
    .result-card h2 {
      font-size: clamp(1.8rem, 4vw, 3rem);
      line-height: 1.05;
      letter-spacing: -0.05em;
      margin-bottom: 18px;
    }

    .chapter-card p,
    .chapter-card li,
    .quiz-card p {
      color: var(--muted);
      line-height: 1.75;
      font-size: 1.02rem;
    }

    .chapter-card ul {
      margin: 18px 0 0 20px;
    }

    .formula {
      margin: 20px 0;
      padding: 18px;
      border-radius: 20px;
      background: rgba(8,17,31,0.55);
      border: 1px solid rgba(88,213,255,0.22);
      color: #eafaff;
      font-family: "SFMono-Regular", Consolas, monospace;
      overflow-x: auto;
    }

    .key-box {
      margin-top: 22px;
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 12px;
    }

    .key-item {
      padding: 15px;
      border-radius: 18px;
      background: rgba(255,255,255,0.065);
      border: 1px solid rgba(255,255,255,0.1);
    }

    .key-item strong {
      display: block;
      margin-bottom: 6px;
      color: var(--text);
    }

    .key-item span {
      color: var(--muted);
      line-height: 1.55;
      font-size: 0.94rem;
    }

    .nav-actions {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      margin-top: 20px;
    }

    .question-top {
      display: flex;
      justify-content: space-between;
      gap: 14px;
      align-items: center;
      margin-bottom: 18px;
      flex-wrap: wrap;
    }

    .question-pill {
      padding: 9px 13px;
      border-radius: 999px;
      background: rgba(88,213,255,0.12);
      color: #dff8ff;
      border: 1px solid rgba(88,213,255,0.22);
      font-weight: 900;
    }

    .score-pill {
      padding: 9px 13px;
      border-radius: 999px;
      background: rgba(53,232,166,0.12);
      color: #dcfff3;
      border: 1px solid rgba(53,232,166,0.22);
      font-weight: 900;
    }

    .question-text {
      font-size: clamp(1.35rem, 3vw, 2.05rem);
      line-height: 1.25;
      letter-spacing: -0.035em;
      margin: 16px 0 22px;
    }

    .options {
      display: grid;
      gap: 12px;
    }

    .option {
      width: 100%;
      text-align: left;
      color: var(--text);
      background: rgba(255,255,255,0.075);
      border: 1px solid rgba(255,255,255,0.12);
      border-radius: 18px;
      padding: 16px;
      line-height: 1.55;
      display: grid;
      grid-template-columns: 34px 1fr;
      gap: 12px;
      align-items: center;
    }

    .option:hover {
      border-color: rgba(88,213,255,0.35);
      background: rgba(88,213,255,0.09);
    }

    .option-letter {
      width: 34px;
      height: 34px;
      display: grid;
      place-items: center;
      border-radius: 12px;
      background: rgba(255,255,255,0.1);
      font-weight: 900;
      color: var(--primary);
    }

    .option.correct {
      background: rgba(53,232,166,0.13);
      border-color: rgba(53,232,166,0.45);
    }

    .option.wrong {
      background: rgba(255,107,122,0.12);
      border-color: rgba(255,107,122,0.42);
    }

    .option.disabled {
      pointer-events: none;
      opacity: 0.86;
    }

    .feedback {
      display: none;
      margin-top: 18px;
      border-radius: 18px;
      padding: 16px;
      background: rgba(255,255,255,0.075);
      border: 1px solid rgba(255,255,255,0.12);
      color: var(--muted);
      line-height: 1.65;
    }

    .feedback.show {
      display: block;
      animation: fadeUp 0.25s ease both;
    }

    .mini-map {
      display: flex;
      flex-wrap: wrap;
      gap: 7px;
      margin-top: 18px;
    }

    .dot {
      width: 11px;
      height: 11px;
      border-radius: 999px;
      background: rgba(255,255,255,0.18);
    }

    .dot.done {
      background: var(--accent);
    }

    .dot.current {
      background: var(--primary);
      box-shadow: 0 0 0 5px rgba(88,213,255,0.12);
    }

    .result-score {
      font-size: clamp(3.5rem, 11vw, 7rem);
      font-weight: 1000;
      letter-spacing: -0.08em;
      margin: 14px 0 8px;
      background: linear-gradient(135deg, var(--primary), var(--accent), var(--secondary));
      -webkit-background-clip: text;
      color: transparent;
    }

    .result-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin: 22px 0;
    }

    .result-mini {
      padding: 18px;
      border-radius: 18px;
      background: rgba(255,255,255,0.075);
      border: 1px solid rgba(255,255,255,0.12);
    }

    .result-mini strong {
      display: block;
      font-size: 1.6rem;
    }

    .hidden {
      display: none !important;
    }

    footer {
      margin-top: 20px;
      color: rgba(237,244,255,0.55);
      text-align: center;
      font-size: 0.9rem;
    }

    @media (max-width: 900px) {
      header,
      .layout {
        grid-template-columns: 1fr;
      }

      aside {
        position: relative;
        top: 0;
      }

      .chapter-list {
        max-height: none;
      }

      .key-box,
      .result-grid,
      .stat-grid {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <section class="hero">
        <div class="eyebrow"><span class="pulse"></span> Módulo de estudio interactivo</div>
        <h1>Líneas de transmisión y sistemas eléctricos de potencia</h1>
        <p>
          Primero repasa la teoría por capítulos y luego responde el cuestionario completo.
          La interfaz guarda tu avance mientras navegas dentro de esta página.
        </p>
        <div class="hero-actions">
          <button class="btn" onclick="goToTheory()">Comenzar teoría</button>
          <button class="btn secondary" onclick="startQuiz()">Ir directo al cuestionario</button>
        </div>
      </section>

      <section class="stats-card">
        <div>
          <div class="side-title">Tu avance</div>
          <div class="progress-shell"><div id="globalProgress" class="progress-bar"></div></div>
        </div>
        <div class="stat-grid">
          <div class="stat"><strong id="chapterStat">1/12</strong><span>Capítulo actual</span></div>
          <div class="stat"><strong>30</strong><span>Preguntas</span></div>
          <div class="stat"><strong id="scoreStat">0</strong><span>Correctas</span></div>
          <div class="stat"><strong id="phaseStat">Teoría</strong><span>Modo actual</span></div>
        </div>
      </section>
    </header>

    <nav class="tabs" aria-label="Navegación principal">
      <button id="tabTheory" class="tab active" onclick="showPanel('theory')">Teoría por capítulos</button>
      <button id="tabQuiz" class="tab" onclick="showPanel('quiz')">Cuestionario</button>
      <button id="tabResults" class="tab" onclick="showPanel('results')">Resultados</button>
    </nav>

    <section id="theoryPanel" class="panel active">
      <div class="layout">
        <aside>
          <div class="side-title">Capítulos de teoría</div>
          <div id="chapterList" class="chapter-list"></div>
        </aside>
        <main>
          <article class="chapter-card">
            <div id="chapterBadge" class="chapter-badge">Capítulo 1</div>
            <h2 id="chapterTitle"></h2>
            <div id="chapterContent"></div>
            <div class="nav-actions">
              <button class="btn secondary" onclick="prevChapter()">← Anterior</button>
              <button class="btn" onclick="nextChapter()" id="nextChapterBtn">Siguiente →</button>
            </div>
          </article>
        </main>
      </div>
    </section>

    <section id="quizPanel" class="panel">
      <article class="quiz-card">
        <div class="question-top">
          <span id="questionCounter" class="question-pill">Pregunta 1 de 30</span>
          <span id="scorePill" class="score-pill">Correctas: 0</span>
        </div>
        <h2>Cuestionario</h2>
        <div id="questionText" class="question-text"></div>
        <div id="options" class="options"></div>
        <div id="feedback" class="feedback"></div>
        <div id="miniMap" class="mini-map"></div>
        <div class="nav-actions">
          <button class="btn secondary" onclick="prevQuestion()">← Anterior</button>
          <button class="btn" onclick="nextQuestion()" id="nextQuestionBtn">Siguiente →</button>
        </div>
      </article>
    </section>

    <section id="resultsPanel" class="panel">
      <article class="result-card">
        <div class="chapter-badge">Resultados finales</div>
        <h2>Tu desempeño</h2>
        <div id="resultScore" class="result-score">0%</div>
        <p id="resultMessage" style="color: var(--muted); line-height: 1.7;"></p>
        <div class="result-grid">
          <div class="result-mini"><strong id="resultCorrect">0</strong><span>Correctas</span></div>
          <div class="result-mini"><strong id="resultWrong">0</strong><span>Incorrectas</span></div>
          <div class="result-mini"><strong id="resultTotal">30</strong><span>Total</span></div>
        </div>
        <div class="hero-actions">
          <button class="btn" onclick="restartQuiz()">Reiniciar cuestionario</button>
          <button class="btn secondary" onclick="showPanel('theory')">Volver a estudiar</button>
        </div>
      </article>
    </section>

    <footer>
      Material de repaso elaborado para estudiar teoría y practicar preguntas de líneas de transmisión.
    </footer>
  </div>

  <script>
    const chapters = [
      {
        title: "Sistema eléctrico de potencia",
        html: `
          <p>Un sistema eléctrico de potencia es el conjunto de instalaciones destinadas a generar, transmitir, distribuir y consumir energía eléctrica.</p>
          <div class="key-box">
            <div class="key-item"><strong>Generación</strong><span>Produce energía eléctrica en centrales hidráulicas, térmicas, solares, eólicas u otras.</span></div>
            <div class="key-item"><strong>Transmisión</strong><span>Transporta grandes bloques de energía a largas distancias usando alta tensión.</span></div>
            <div class="key-item"><strong>Distribución</strong><span>Entrega energía a usuarios finales en media y baja tensión.</span></div>
            <div class="key-item"><strong>Consumo</strong><span>Uso final de la energía en viviendas, industrias, comercios y servicios.</span></div>
          </div>
        `
      },
      {
        title: "Líneas de transmisión",
        html: `
          <p>Una línea de transmisión transporta energía eléctrica desde una central o subestación hacia otra subestación o centro de carga. Su objetivo es llevar energía con la menor pérdida posible.</p>
          <p>Para una misma potencia, al elevar el voltaje disminuye la corriente. Como las pérdidas resistivas dependen del cuadrado de la corriente, transmitir a alta tensión mejora la eficiencia.</p>
          <div class="formula">P = V I<br>Pérdidas = I²R</div>
          <p><strong>Idea clave:</strong> alta tensión significa menor corriente y, por tanto, menores pérdidas por efecto Joule.</p>
        `
      },
      {
        title: "Clasificación según longitud",
        html: `
          <p>Las líneas se clasifican por su longitud porque los efectos eléctricos cambian según el tamaño de la línea.</p>
          <div class="key-box">
            <div class="key-item"><strong>Línea corta</strong><span>Menor a 80 km. Se modela con impedancia serie.</span></div>
            <div class="key-item"><strong>Línea media</strong><span>Entre 80 km y 250 km aproximadamente. Usa modelo π o T.</span></div>
            <div class="key-item"><strong>Línea larga</strong><span>Mayor a 250 km. Usa parámetros distribuidos.</span></div>
            <div class="key-item"><strong>Regla general</strong><span>A mayor longitud, más importante se vuelve la capacitancia.</span></div>
          </div>
        `
      },
      {
        title: "Parámetros eléctricos: R, L, C y G",
        html: `
          <p>Una línea de transmisión se analiza mediante cuatro parámetros principales.</p>
          <div class="key-box">
            <div class="key-item"><strong>Resistencia R</strong><span>Produce pérdidas por calentamiento y caída de tensión.</span></div>
            <div class="key-item"><strong>Inductancia L</strong><span>Se asocia al campo magnético alrededor del conductor.</span></div>
            <div class="key-item"><strong>Capacitancia C</strong><span>Se produce entre conductores y entre conductor y tierra.</span></div>
            <div class="key-item"><strong>Conductancia G</strong><span>Representa pérdidas por fuga o pérdidas dieléctricas.</span></div>
          </div>
        `
      },
      {
        title: "Resistencia e inductancia",
        html: `
          <p>La resistencia depende del material, longitud, sección transversal y temperatura del conductor. Su efecto principal son las pérdidas por efecto Joule.</p>
          <div class="formula">Pérdidas resistivas = I²R</div>
          <p>La inductancia aparece porque una corriente eléctrica genera un campo magnético alrededor del conductor. Su efecto principal es producir reactancia inductiva y caída de tensión.</p>
          <div class="formula">X<sub>L</sub> = 2πfL</div>
        `
      },
      {
        title: "Capacitancia y conductancia",
        html: `
          <p>La capacitancia se forma entre conductores y entre conductor y tierra. Es pequeña en líneas cortas, pero importante en líneas medias y largas.</p>
          <p>La conductancia representa pérdidas a través del aislamiento o del medio dieléctrico. En líneas aéreas suele ser muy pequeña, por eso muchas veces se desprecia.</p>
          <p><strong>Idea clave:</strong> en una línea sin pérdidas se considera R = 0 y G = 0.</p>
          <div class="formula">Línea sin pérdidas: R = 0 y G = 0</div>
        `
      },
      {
        title: "Modelo de línea corta",
        html: `
          <p>La línea corta se modela con impedancia serie. En este caso se consideran principalmente resistencia e inductancia, mientras que la capacitancia se desprecia.</p>
          <div class="formula">Z = R + jX<br>V<sub>s</sub> = V<sub>r</sub> + IZ</div>
          <p>La caída de tensión depende de la corriente que circula y de la impedancia de la línea.</p>
        `
      },
      {
        title: "Modelo de línea media",
        html: `
          <p>En una línea media ya no se debe ignorar completamente la capacitancia. Por eso se usan modelos equivalentes más completos.</p>
          <div class="key-box">
            <div class="key-item"><strong>Modelo π</strong><span>Divide la admitancia en paralelo en dos partes, una en cada extremo.</span></div>
            <div class="key-item"><strong>Modelo T</strong><span>Representa la admitancia en el centro y divide la impedancia serie.</span></div>
          </div>
          <p><strong>Idea clave:</strong> en muchos cursos se usa el modelo π para líneas medias porque representa bien la capacitancia en los extremos.</p>
        `
      },
      {
        title: "Modelo de línea larga",
        html: `
          <p>En una línea larga los parámetros no se concentran en un punto, sino que se distribuyen a lo largo de toda la línea.</p>
          <p>Por eso se emplean ecuaciones con parámetros distribuidos, constantes de propagación e impedancia característica.</p>
          <div class="key-box">
            <div class="key-item"><strong>Parámetros distribuidos</strong><span>R, L, C y G actúan a lo largo de toda la línea.</span></div>
            <div class="key-item"><strong>Fenómenos importantes</strong><span>Corriente capacitiva, regulación, ondas viajeras y efecto Ferranti.</span></div>
          </div>
        `
      },
      {
        title: "Efecto Ferranti y SIL",
        html: `
          <p>El efecto Ferranti ocurre principalmente en líneas largas en vacío o con poca carga. Consiste en que el voltaje del extremo receptor puede ser mayor que el voltaje del extremo transmisor.</p>
          <div class="formula">Efecto Ferranti: V<sub>r</sub> &gt; V<sub>s</sub></div>
          <p>La SIL, o carga de impedancia característica, es una condición en la que la potencia reactiva inductiva y capacitiva tienden a compensarse.</p>
          <p><strong>Idea clave:</strong> cuando la línea opera cerca de su SIL, el perfil de tensión tiende a ser prácticamente plano.</p>
        `
      },
      {
        title: "Regulación, eficiencia y pérdidas",
        html: `
          <p>La regulación de voltaje mide cuánto varía la tensión del extremo receptor entre condiciones de vacío y carga. Una regulación baja indica mejor calidad de tensión.</p>
          <p>La eficiencia compara la potencia recibida con la potencia enviada.</p>
          <div class="formula">η = (P<sub>r</sub> / P<sub>s</sub>) × 100%</div>
          <div class="key-box">
            <div class="key-item"><strong>Pérdidas resistivas</strong><span>Producidas por I²R.</span></div>
            <div class="key-item"><strong>Pérdidas corona</strong><span>Relacionadas con la ionización del aire.</span></div>
            <div class="key-item"><strong>Pérdidas dieléctricas</strong><span>Asociadas a la conductancia G.</span></div>
            <div class="key-item"><strong>Efectos reactivos</strong><span>Asociados a L y C.</span></div>
          </div>
        `
      },
      {
        title: "Conductores, aisladores y protección",
        html: `
          <p>Los conductores deben tener buena conductividad, bajo peso y resistencia mecánica. En líneas aéreas se usa mucho el ACSR, que combina aluminio y acero.</p>
          <div class="key-box">
            <div class="key-item"><strong>ACSR</strong><span>Aluminio con refuerzo de acero: el aluminio conduce y el acero da resistencia mecánica.</span></div>
            <div class="key-item"><strong>Aisladores</strong><span>Sujetan el conductor y evitan el paso de corriente hacia la torre.</span></div>
            <div class="key-item"><strong>Cable de guarda</strong><span>Protege contra descargas atmosféricas y las conduce a tierra.</span></div>
            <div class="key-item"><strong>Relés e interruptores</strong><span>Detectan y despejan fallas en la línea.</span></div>
          </div>
        `
      }
    ];

    const questions = [
      { q: "¿Cuál es la función principal de un sistema eléctrico de potencia?", options: ["Almacenar energía eléctrica en bancos de baterías.", "Generar, transmitir, distribuir y consumir energía eléctrica.", "Convertir únicamente energía solar en energía térmica.", "Reducir la frecuencia de operación de los motores eléctricos."], answer: 1, explain: "Un sistema eléctrico de potencia integra generación, transmisión, distribución y consumo de energía eléctrica." },
      { q: "En el modelo de líneas de transmisión de longitud media, típicamente entre 80 km y 250 km, ¿qué representación se utiliza comúnmente para concentrar la admitancia en paralelo en los extremos de la línea?", options: ["Modelo de circuito en T.", "Modelo de circuito en π.", "Modelo de parámetros distribuidos exactos.", "Modelo de línea corta con reactancia pura."], answer: 1, explain: "El modelo π divide la admitancia en paralelo en dos partes, una en cada extremo de la línea." },
      { q: "En una línea de transmisión operando bajo la carga SIL, ¿qué ocurre con el perfil de tensión a lo largo de la línea?", options: ["El voltaje aumenta indefinidamente hacia el extremo receptor.", "El perfil de tensión se vuelve prácticamente plano.", "El voltaje cae a cero en el punto medio de la línea.", "La corriente capacitiva desaparece por completo."], answer: 1, explain: "En la condición SIL, los efectos reactivos inductivos y capacitivos se compensan aproximadamente." },
      { q: "¿Qué describe el efecto Ferranti en una línea de transmisión larga?", options: ["La tensión en el extremo receptor es mayor que la tensión en el extremo transmisor.", "La corriente de cortocircuito se anula en el extremo receptor.", "La resistencia de la línea disminuye hasta cero.", "La potencia activa aumenta sin pérdidas."], answer: 0, explain: "El efecto Ferranti se presenta en líneas largas con poca carga o en vacío, donde Vr puede superar a Vs." },
      { q: "Para modelar una línea de transmisión como una línea sin pérdidas, ¿qué condiciones teóricas deben cumplirse respecto a sus parámetros distribuidos?", options: ["R = 0 y L = 0.", "C = 0 y G = 0.", "R = 0 y G = 0.", "L = 0 y C = 0."], answer: 2, explain: "Las pérdidas resistivas se asocian a R y las dieléctricas a G; por eso se anulan en una línea sin pérdidas." },
      { q: "¿Cuál es la función principal de los aisladores en una línea de transmisión aérea?", options: ["Incrementar la conductividad del cable conductor.", "Sujetar mecánicamente el conductor a la torre y evitar el paso de corriente hacia ella.", "Reducir la resistencia óhmica para disminuir las pérdidas por calor.", "Proteger la línea contra impactos directos de rayos atmosféricos."], answer: 1, explain: "El aislador cumple función mecánica y eléctrica: sostiene el conductor y lo separa de la torre." },
      { q: "¿Por qué se transmite la energía eléctrica a altos voltajes?", options: ["Para aumentar la corriente y mejorar la potencia reactiva.", "Para eliminar completamente la resistencia de los conductores.", "Para disminuir la corriente eléctrica y reducir las pérdidas por efecto Joule.", "Para evitar el uso de transformadores en las subestaciones."], answer: 2, explain: "Para una misma potencia, elevar el voltaje reduce la corriente; así disminuyen las pérdidas I²R." },
      { q: "¿Cuál es el material más utilizado en conductores de líneas de transmisión aérea?", options: ["Cobre electrolítico puro.", "Aluminio con refuerzo de acero, ACSR.", "Hierro galvanizado de alta densidad.", "Oro aleado con bronce."], answer: 1, explain: "El ACSR combina buena conducción del aluminio con la resistencia mecánica del acero." },
      { q: "¿Cuál es el propósito del cable de guarda, o cable de tierra, situado en la parte más alta de las torres de transmisión?", options: ["Transportar la corriente de retorno de las fases del sistema.", "Medir la temperatura ambiental de la línea en tiempo real.", "Blindar la línea contra descargas atmosféricas y dirigirlas a tierra.", "Mejorar el factor de potencia de la carga en el extremo receptor."], answer: 2, explain: "El cable de guarda intercepta descargas atmosféricas y las conduce hacia tierra." },
      { q: "Por convención general en ingeniería de sistemas de potencia, ¿qué longitud máxima aproximada define a una línea de transmisión como línea corta?", options: ["Hasta 80 km.", "Entre 150 km y 300 km.", "Mayor a 500 km.", "Exactamente 1,000 km."], answer: 0, explain: "La línea corta suele considerarse hasta aproximadamente 80 km." },
      { q: "¿Qué parámetro eléctrico de una línea de transmisión está directamente asociado con las pérdidas por efecto Joule?", options: ["Capacitancia.", "Conductancia.", "Resistencia.", "Frecuencia."], answer: 2, explain: "Las pérdidas por efecto Joule se expresan como I²R, por lo que dependen de la resistencia." },
      { q: "¿Qué parámetro de la línea se relaciona con el campo magnético producido alrededor del conductor?", options: ["Inductancia.", "Capacitancia.", "Conductancia.", "Potencia aparente."], answer: 0, explain: "La inductancia está asociada al campo magnético generado por la corriente." },
      { q: "¿Qué parámetro representa el almacenamiento de carga eléctrica entre conductores o entre conductor y tierra?", options: ["Resistencia.", "Capacitancia.", "Reactancia inductiva.", "Potencia activa."], answer: 1, explain: "La capacitancia representa la capacidad de almacenar carga entre cuerpos conductores separados por un dieléctrico." },
      { q: "¿Qué representa la conductancia G en una línea de transmisión?", options: ["La oposición al paso de corriente por el conductor.", "Las pérdidas en el dieléctrico o aislamiento.", "El campo magnético de la línea.", "La potencia entregada al receptor."], answer: 1, explain: "La conductancia representa pérdidas de fuga o pérdidas dieléctricas." },
      { q: "¿Cuál es el modelo básico de una línea de transmisión corta?", options: ["Parámetros distribuidos.", "Solo impedancia serie R + jX.", "Modelo π con capacitancia en ambos extremos.", "Modelo con admitancia infinita."], answer: 1, explain: "En línea corta se desprecia la capacitancia y se usa principalmente la impedancia serie." },
      { q: "En una línea corta, ¿qué relación expresa la caída de tensión en la línea?", options: ["Vs = Vr + IZ.", "P = I²C.", "Q = V/R.", "G = R + L."], answer: 0, explain: "El voltaje transmisor es el voltaje receptor más la caída de tensión en la impedancia de línea." },
      { q: "En el modelo π de una línea media, ¿cómo se representa principalmente la capacitancia?", options: ["Se desprecia completamente.", "Se concentra en el centro de la línea.", "Se divide en dos partes, una en cada extremo.", "Se reemplaza por una resistencia pura."], answer: 2, explain: "El modelo π coloca la admitancia en paralelo dividida en ambos extremos." },
      { q: "¿Qué caracteriza principalmente a una línea de transmisión larga?", options: ["No tiene resistencia ni inductancia.", "Sus parámetros se consideran distribuidos a lo largo de toda la línea.", "Solo se analiza con corriente continua.", "Siempre trabaja sin pérdidas."], answer: 1, explain: "En líneas largas, los parámetros R, L, C y G actúan a lo largo de toda la línea." },
      { q: "¿Qué mide la regulación de voltaje en una línea de transmisión?", options: ["La variación del voltaje en el extremo receptor entre vacío y carga.", "La velocidad de propagación de la onda eléctrica.", "La temperatura del conductor.", "La longitud física del conductor."], answer: 0, explain: "La regulación indica cuánto cambia la tensión del extremo receptor al variar la carga." },
      { q: "¿Cómo se define la eficiencia de transmisión?", options: ["Como la relación entre potencia recibida y potencia enviada.", "Como la relación entre voltaje y frecuencia.", "Como la suma de resistencia e inductancia.", "Como la diferencia entre corriente activa y reactiva."], answer: 0, explain: "La eficiencia compara la potencia que llega al receptor con la potencia que sale del transmisor." },
      { q: "¿Cuál es la expresión básica de las pérdidas resistivas en una línea?", options: ["P = VI.", "P = I²R.", "P = CV².", "P = L/R."], answer: 1, explain: "Las pérdidas resistivas dependen del cuadrado de la corriente y de la resistencia." },
      { q: "¿Qué ocurre con la corriente si se eleva el voltaje para transmitir la misma potencia?", options: ["Aumenta.", "Disminuye.", "Se hace cero.", "No cambia nunca."], answer: 1, explain: "Si P = VI y P se mantiene constante, al aumentar V disminuye I." },
      { q: "¿Qué equipo permite elevar o reducir el voltaje en un sistema eléctrico de potencia?", options: ["Interruptor.", "Transformador.", "Aislador.", "Cable de guarda."], answer: 1, explain: "El transformador permite elevar o reducir niveles de tensión en corriente alterna." },
      { q: "¿Por qué se usa alta tensión en transmisión eléctrica?", options: ["Porque aumenta las pérdidas de línea.", "Porque permite reducir la corriente y las pérdidas resistivas.", "Porque elimina la necesidad de subestaciones.", "Porque reduce la frecuencia del sistema."], answer: 1, explain: "La alta tensión reduce la corriente para una misma potencia, disminuyendo las pérdidas I²R." },
      { q: "¿Qué parámetro suele despreciarse en el modelo de línea corta?", options: ["Resistencia.", "Inductancia.", "Capacitancia.", "Corriente."], answer: 2, explain: "En líneas cortas se desprecia la capacitancia por ser poco significativa." },
      { q: "¿De qué factores depende principalmente la resistencia de un conductor?", options: ["Material, longitud, sección transversal y temperatura.", "Únicamente de la frecuencia.", "Solo de la potencia aparente.", "Solo del factor de potencia."], answer: 0, explain: "La resistencia depende de la resistividad del material, longitud, área y temperatura." },
      { q: "¿Qué efecto produce principalmente la inductancia de una línea?", options: ["Corriente capacitiva.", "Caída de tensión y efectos reactivos.", "Eliminación de pérdidas.", "Protección contra rayos."], answer: 1, explain: "La inductancia genera reactancia inductiva, lo que influye en la caída de tensión y el consumo reactivo." },
      { q: "¿Por qué la capacitancia es más importante en líneas largas?", options: ["Porque la longitud aumenta el efecto capacitivo total de la línea.", "Porque desaparece la resistencia.", "Porque la corriente se vuelve nula.", "Porque el conductor deja de calentarse."], answer: 0, explain: "Mientras más larga sea la línea, mayor es la capacitancia total distribuida." },
      { q: "¿Qué fenómeno se asocia a la ionización del aire alrededor de los conductores de alta tensión?", options: ["Efecto Joule.", "Efecto corona.", "Efecto piel.", "Cortocircuito trifásico."], answer: 1, explain: "El efecto corona ocurre cuando el campo eléctrico ioniza el aire alrededor del conductor." },
      { q: "¿Qué elementos permiten detectar y despejar fallas en una línea de transmisión?", options: ["Relés e interruptores.", "Solo transformadores.", "Solo aisladores.", "Conductores ACSR."], answer: 0, explain: "Los relés detectan condiciones de falla y los interruptores aíslan la sección afectada." }
    ];

    let currentChapter = 0;
    let currentQuestion = 0;
    let selectedAnswers = Array(questions.length).fill(null);
    let lockedQuestions = Array(questions.length).fill(false);

    const chapterList = document.getElementById("chapterList");
    const chapterTitle = document.getElementById("chapterTitle");
    const chapterContent = document.getElementById("chapterContent");
    const chapterBadge = document.getElementById("chapterBadge");
    const chapterStat = document.getElementById("chapterStat");
    const scoreStat = document.getElementById("scoreStat");
    const phaseStat = document.getElementById("phaseStat");
    const globalProgress = document.getElementById("globalProgress");

    function buildChapterList() {
      chapterList.innerHTML = chapters.map((chapter, index) => `
        <button class="chapter-btn ${index === currentChapter ? 'active' : ''}" onclick="setChapter(${index})">
          <span class="chapter-number">${index + 1}</span>
          <span>${chapter.title}</span>
        </button>
      `).join("");
    }

    function renderChapter() {
      const chapter = chapters[currentChapter];
      chapterBadge.textContent = `Capítulo ${currentChapter + 1} de ${chapters.length}`;
      chapterTitle.textContent = chapter.title;
      chapterContent.innerHTML = chapter.html;
      chapterStat.textContent = `${currentChapter + 1}/${chapters.length}`;
      document.getElementById("nextChapterBtn").textContent = currentChapter === chapters.length - 1 ? "Comenzar cuestionario →" : "Siguiente →";
      buildChapterList();
      updateProgress();
    }

    function setChapter(index) {
      currentChapter = index;
      renderChapter();
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function nextChapter() {
      if (currentChapter < chapters.length - 1) {
        currentChapter++;
        renderChapter();
      } else {
        startQuiz();
      }
    }

    function prevChapter() {
      if (currentChapter > 0) {
        currentChapter--;
        renderChapter();
      }
    }

    function showPanel(panel) {
      document.getElementById("theoryPanel").classList.toggle("active", panel === "theory");
      document.getElementById("quizPanel").classList.toggle("active", panel === "quiz");
      document.getElementById("resultsPanel").classList.toggle("active", panel === "results");
      document.getElementById("tabTheory").classList.toggle("active", panel === "theory");
      document.getElementById("tabQuiz").classList.toggle("active", panel === "quiz");
      document.getElementById("tabResults").classList.toggle("active", panel === "results");
      phaseStat.textContent = panel === "theory" ? "Teoría" : panel === "quiz" ? "Quiz" : "Resultados";
      if (panel === "results") renderResults();
      updateProgress();
    }

    function goToTheory() {
      showPanel("theory");
    }

    function startQuiz() {
      showPanel("quiz");
      renderQuestion();
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function correctCount() {
      return selectedAnswers.reduce((count, answer, index) => count + (answer === questions[index].answer ? 1 : 0), 0);
    }

    function answeredCount() {
      return selectedAnswers.filter(answer => answer !== null).length;
    }

    function renderQuestion() {
      const item = questions[currentQuestion];
      document.getElementById("questionCounter").textContent = `Pregunta ${currentQuestion + 1} de ${questions.length}`;
      document.getElementById("scorePill").textContent = `Correctas: ${correctCount()}`;
      scoreStat.textContent = correctCount();
      document.getElementById("questionText").textContent = item.q;

      const selected = selectedAnswers[currentQuestion];
      const locked = lockedQuestions[currentQuestion];
      const options = document.getElementById("options");
      options.innerHTML = item.options.map((option, index) => {
        let state = "";
        if (locked) {
          if (index === item.answer) state = "correct";
          else if (index === selected && selected !== item.answer) state = "wrong";
        }
        return `
          <button class="option ${state} ${locked ? 'disabled' : ''}" onclick="selectAnswer(${index})">
            <span class="option-letter">${String.fromCharCode(65 + index)}</span>
            <span>${option}</span>
          </button>
        `;
      }).join("");

      const feedback = document.getElementById("feedback");
      if (locked) {
        const isCorrect = selected === item.answer;
        feedback.className = "feedback show";
        feedback.innerHTML = `<strong>${isCorrect ? "Correcto." : "Incorrecto."}</strong> ${item.explain}`;
      } else {
        feedback.className = "feedback";
        feedback.innerHTML = "";
      }

      document.getElementById("nextQuestionBtn").textContent = currentQuestion === questions.length - 1 ? "Ver resultados →" : "Siguiente →";
      renderMiniMap();
      updateProgress();
    }

    function selectAnswer(index) {
      if (lockedQuestions[currentQuestion]) return;
      selectedAnswers[currentQuestion] = index;
      lockedQuestions[currentQuestion] = true;
      renderQuestion();
    }

    function nextQuestion() {
      if (currentQuestion < questions.length - 1) {
        currentQuestion++;
        renderQuestion();
      } else {
        showPanel("results");
      }
    }

    function prevQuestion() {
      if (currentQuestion > 0) {
        currentQuestion--;
        renderQuestion();
      }
    }

    function renderMiniMap() {
      const miniMap = document.getElementById("miniMap");
      miniMap.innerHTML = questions.map((_, index) => {
        const done = selectedAnswers[index] !== null;
        const current = index === currentQuestion;
        return `<span class="dot ${done ? 'done' : ''} ${current ? 'current' : ''}" title="Pregunta ${index + 1}"></span>`;
      }).join("");
    }

    function renderResults() {
      const correct = correctCount();
      const total = questions.length;
      const wrong = answeredCount() - correct;
      const percent = Math.round((correct / total) * 100);

      document.getElementById("resultScore").textContent = `${percent}%`;
      document.getElementById("resultCorrect").textContent = correct;
      document.getElementById("resultWrong").textContent = wrong;
      document.getElementById("resultTotal").textContent = total;
      scoreStat.textContent = correct;

      let message = "";
      if (percent >= 90) message = "Excelente. Dominas los conceptos principales de líneas de transmisión.";
      else if (percent >= 70) message = "Buen avance. Revisa los temas donde fallaste para reforzar detalles.";
      else if (percent >= 50) message = "Vas por buen camino, pero conviene repasar teoría antes de repetir el cuestionario.";
      else message = "Necesitas reforzar la teoría. Empieza por clasificación de líneas, parámetros R-L-C-G y modelos de línea.";
      document.getElementById("resultMessage").textContent = message;
      updateProgress();
    }

    function restartQuiz() {
      selectedAnswers = Array(questions.length).fill(null);
      lockedQuestions = Array(questions.length).fill(false);
      currentQuestion = 0;
      scoreStat.textContent = 0;
      showPanel("quiz");
      renderQuestion();
    }

    function updateProgress() {
      const theoryProgress = ((currentChapter + 1) / chapters.length) * 45;
      const quizProgress = (answeredCount() / questions.length) * 55;
      const totalProgress = Math.min(100, Math.round(theoryProgress + quizProgress));
      globalProgress.style.width = `${totalProgress}%`;
    }

    renderChapter();
    renderQuestion();
  </script>
</body>
</html>
