<!doctype html>
<html lang="it">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Scegli dove andare</title>
  <meta name="description" content="Scegli rapidamente: sito web, Instagram o Facebook." />
  <meta property="og:title" content="Scegli dove andare" />
  <meta property="og:description" content="Scegli rapidamente: sito web, Instagram o Facebook." />
  <meta property="og:type" content="website" />
  <style>
    :root{
      --bg: #0f172a;        /* slate-900 */
      --card: #111827;      /* gray-900 */
      --muted: #94a3b8;     /* slate-400 */
      --text: #e2e8f0;      /* slate-200 */
      --accent: #38bdf8;    /* sky-400 */
      --accent-2: #22d3ee;  /* cyan-400 */
      --ring: rgba(56,189,248,.55);
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial;
      background: radial-gradient(1200px 800px at 80% -10%, rgba(56,189,248,.15), transparent),
                  radial-gradient(1000px 700px at -10% 110%, rgba(34,211,238,.12), transparent),
                  var(--bg);
      color:var(--text);
      display:grid; place-items:center; padding:24px;
    }
    .wrap{width:100%; max-width:680px}
    .card{
      background:linear-gradient(180deg, rgba(255,255,255,.05), rgba(255,255,255,.02));
      border:1px solid rgba(148,163,184,.15);
      border-radius:28px; padding:28px; box-shadow: 0 20px 60px rgba(0,0,0,.35);
      backdrop-filter: blur(12px);
    }
    h1{font-size:clamp(24px,4.5vw,36px); margin:0 0 8px; letter-spacing:.2px}
    p.sub{margin:0; color:var(--muted)}
    .grid{margin-top:22px; display:grid; gap:14px}
    @media(min-width:560px){ .grid{grid-template-columns:repeat(3,1fr)} }
    .btn{
      display:flex; align-items:center; gap:12px; width:100%;
      background:var(--card); color:var(--text); text-decoration:none;
      padding:16px 18px; border-radius:18px; border:1px solid rgba(148,163,184,.16);
      transition: transform .08s ease, border-color .2s ease, box-shadow .2s ease;
      position:relative; isolation:isolate;
    }
    .btn:hover{ transform: translateY(-2px); border-color: rgba(56,189,248,.45); box-shadow: 0 10px 28px rgba(2,132,199,.25)}
    .btn:focus-visible{ outline: none; box-shadow: 0 0 0 4px var(--ring)}
    .icon{ width:28px; height:28px; flex:0 0 auto }
    .label{ font-weight:600; letter-spacing:.2px }
    .muted{ color:var(--muted); font-size:14px }
    .brand-dot{position:absolute; inset:auto 12px 12px auto; width:8px; height:8px; border-radius:999px}
    .btn.site .brand-dot{ background: linear-gradient(135deg, var(--accent), var(--accent-2)) }
    .btn.ig .brand-dot{ background:#e1306c }
    .btn.fb .brand-dot{ background:#1877f2 }
    footer{ margin-top:18px; text-align:center; color:var(--muted); font-size:12px }
    .tiny{ font-size:12px; color:var(--muted) }
  </style>
</head>
<body>
  <main class="wrap">
    <section class="card" aria-labelledby="titolo">
      <h1 id="titolo">Dove vuoi andare?</h1>
      <p class="sub">Scegli una delle opzioni qui sotto.</p>

      <div class="grid" role="list">
        <!-- SITO WEB -->
        <a class="btn site" role="listitem" href="https://www.murri-brico.com/" target="_blank" rel="noopener noreferrer"
           aria-label="Apri il sito web ufficiale">
          <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <circle cx="12" cy="12" r="10"/>
            <path d="M2 12h20M12 2a15.3 15.3 0 0 1 0 20M12 2a15.3 15.3 0 0 0 0 20"/>
          </svg>
          <div>
            <div class="label">Sito ufficiale</div>
            <div class="muted">tuo-dominio.it</div>
          </div>
          <span class="brand-dot" aria-hidden="true"></span>
        </a>

        <!-- INSTAGRAM -->
        <a class="btn ig" role="listitem" href="https://www.instagram.com/murri.srl/" target="_blank" rel="noopener noreferrer"
           aria-label="Apri la pagina Instagram">
          <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <rect x="3" y="3" width="18" height="18" rx="5" ry="5"/>
            <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/>
            <line x1="17.5" y1="6.5" x2="17.5" y2="6.5"/>
          </svg>
          <div>
            <div class="label">Instagram</div>
            <div class="muted">@tuo_profilo</div>
          </div>
          <span class="brand-dot" aria-hidden="true"></span>
        </a>

        <!-- FACEBOOK -->
        <a class="btn fb" role="listitem" href="https://facebook.com/murrisrl" target="_blank" rel="noopener noreferrer"
           aria-label="Apri la pagina Facebook">
          <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/>
          </svg>
          <div>
            <div class="label">Facebook</div>
            <div class="muted">/tuo.pagina</div>
          </div>
          <span class="brand-dot" aria-hidden="true"></span>
        </a>
      </div>

      <p class="tiny" style="margin-top:16px"></p>
    </section>
    <footer>
      © <span id="year"></span> — Scelta rapida
    </footer>
  </main>
  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
    // Facoltativo: aggiungi parametri UTM per tracciare il canale "qr"
    const addUTM = (url) => {
      try {
        const u = new URL(url);
        if(!u.searchParams.get('utm_source')){
          u.searchParams.set('utm_source','qr');
          u.searchParams.set('utm_medium','offline');
          u.searchParams.set('utm_campaign','link_hub');
        }
        return u.toString();
      } catch(e){ return url }
    };
    document.querySelectorAll('.btn').forEach(a=>{ a.href = addUTM(a.href) });
  </script>
</body>
</html>
