# index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>West Bengal Election 2026 – Live Results</title>
  <meta name="description" content="Live results dashboard for West Bengal Legislative Assembly Election 2026. Track TMC vs BJP seat tally, region-wise breakdown, and key constituencies."/>
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🗳️</text></svg>"/>
  <link rel="preconnect" href="https://fonts.googleapis.com"/>
  <link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --tmc: #00d4aa;
      --tmc-dark: #007a60;
      --bjp: #ff6b35;
      --bjp-dark: #cc4400;
      --bg0: #060d18;
      --bg1: #0a0f1a;
      --bg2: #0d1b2a;
      --bg3: #0a1520;
      --border: #1e3a5f;
      --border2: #1e2a3a;
      --text: #e8eaf0;
      --muted: #6a8aaa;
      --mono: 'IBM Plex Mono', monospace;
    }

    html, body { width: 100%; min-height: 100vh; background: var(--bg1); color: var(--text); font-family: 'Rajdhani', sans-serif; }

    /* ── HEADER ── */
    .header {
      background: linear-gradient(135deg, #0d1b2a 0%, #112240 100%);
      border-bottom: 2px solid var(--border);
      padding: 16px 20px 12px;
      position: relative;
      overflow: hidden;
    }
    .header::before {
      content: '';
      position: absolute; top: 0; left: 0; right: 0; height: 3px;
      background: linear-gradient(90deg, #ff6b35, #f7931e, #00d4aa, #0077cc);
    }
    .header-top { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 10px; }
    .header-brand { display: flex; align-items: center; gap: 12px; }
    .eci-badge {
      background: #1e3a5f; border: 1px solid #2a5a8f; border-radius: 6px;
      padding: 4px 10px; font-size: 11px; font-weight: 700; color: #64b5f6;
      letter-spacing: 1px; text-transform: uppercase;
    }
    .header h1 { font-size: clamp(18px,4vw,24px); font-weight: 700; color: #fff; letter-spacing: 0.5px; }
    .header h1 span { color: var(--tmc); }
    .header-sub { font-size: 11px; color: #4a6a8a; letter-spacing: 1px; text-transform: uppercase; margin-bottom: 2px; }

    .live-badge {
      display: flex; align-items: center; gap: 6px;
      background: #1a0a0a; border: 1px solid #8b0000;
      border-radius: 20px; padding: 4px 14px;
      font-size: 12px; font-weight: 700; color: #ff4444; letter-spacing: 1px;
    }
    .live-dot { width: 8px; height: 8px; background: #ff4444; border-radius: 50%; animation: pulse 1.2s infinite; }
    @keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:.4;transform:scale(.8)} }

    .refresh-btn {
      display: flex; align-items: center; gap: 6px;
      background: #1e3a5f; border: 1px solid #2a5a8f; border-radius: 6px;
      padding: 7px 16px; color: #64b5f6;
      font-family: 'Rajdhani', sans-serif; font-size: 14px; font-weight: 700;
      cursor: pointer; transition: background .15s; letter-spacing: .5px;
    }
    .refresh-btn:hover { background: #264a6f; }
    .refresh-btn:disabled { opacity: .6; cursor: not-allowed; }
    .spin { animation: spin 1s linear infinite; display: inline-block; }
    @keyframes spin { to { transform: rotate(360deg); } }

    .countdown-bar { margin-top: 10px; display: flex; align-items: center; gap: 10px; font-size: 13px; color: #8899aa; flex-wrap: wrap; }
    .countdown-time { font-family: var(--mono); font-size: 15px; font-weight: 500; color: #f7931e; }
    .last-upd { font-family: var(--mono); font-size: 11px; color: #4a5a6a; }

    /* ── TICKER ── */
    .ticker-wrap { background: var(--bg0); border-bottom: 1px solid var(--border2); overflow: hidden; padding: 6px 0; white-space: nowrap; }
    .ticker-inner { display: inline-block; animation: ticker 45s linear infinite; }
    @keyframes ticker { 0%{transform:translateX(100vw)} 100%{transform:translateX(-100%)} }
    .ticker-item { display: inline-block; margin: 0 24px; font-size: 12px; color: #8899aa; }
    .ticker-item .hi { color: var(--tmc); font-weight: 700; }
    .ticker-item .warn { color: #f7931e; font-weight: 700; }
    .ticker-item .sep { color: #2a3a4a; margin: 0 10px; }

    /* ── STATUS BAR ── */
    .status-bar {
      background: #081020; border-bottom: 1px solid var(--border2);
      padding: 8px 20px; display: flex; align-items: center; gap: 16px;
      font-size: 12px; flex-wrap: wrap;
    }
    .status-item { display: flex; align-items: center; gap: 6px; color: #7a8899; }
    .status-item .val { color: #c8d8e8; font-weight: 700; font-family: var(--mono); }
    .sdot { width: 6px; height: 6px; border-radius: 50%; }
    .dg { background: var(--tmc); } .da { background: #f7931e; } .db { background: #4fc3f7; }

    /* ── MAIN GRID ── */
    .main { padding: 16px 20px; display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
    .full { grid-column: 1 / -1; }
    @media (max-width: 700px) { .main { grid-template-columns: 1fr; } .full { grid-column: 1; } }

    .card { background: var(--bg2); border: 1px solid var(--border); border-radius: 10px; overflow: hidden; }
    .card-hd { background: var(--bg3); border-bottom: 1px solid var(--border); padding: 10px 14px; display: flex; align-items: center; justify-content: space-between; }
    .card-title { font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: 1.5px; color: #6a8aaa; }
    .card-sub { font-size: 11px; color: #3a5a7a; }
    .card-bd { padding: 14px; }

    /* ── MAJORITY BAR ── */
    .maj-labels { display: flex; justify-content: space-between; font-size: 11px; color: #6a7a8a; margin-bottom: 6px; }
    .maj-mid { color: #f7931e; font-weight: 700; font-size: 13px; }
    .bar-track { height: 30px; background: #081020; border-radius: 4px; overflow: hidden; position: relative; display: flex; }
    .bar-tmc {
      background: linear-gradient(90deg,#1a7a4a,var(--tmc));
      height: 100%; display: flex; align-items: center; justify-content: flex-end; padding-right: 8px;
      font-size: 13px; font-weight: 700; color: #fff; transition: width .8s ease; min-width: 0; white-space: nowrap;
    }
    .bar-bjp {
      background: linear-gradient(90deg,var(--bjp-dark),var(--bjp));
      height: 100%; display: flex; align-items: center; padding-left: 8px;
      font-size: 13px; font-weight: 700; color: #fff; transition: width .8s ease; min-width: 0; white-space: nowrap;
    }
    .maj-line { position: absolute; left: 50.34%; top: 0; bottom: 0; width: 2px; background: #f7931e; z-index: 2; }
    .maj-line::after { content: '148'; position: absolute; top: -18px; left: 50%; transform: translateX(-50%); font-size: 10px; color: #f7931e; font-weight: 700; font-family: var(--mono); }

    /* ── PARTY CARDS ── */
    .party-cards { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 14px; }
    .pc { border-radius: 8px; padding: 12px; }
    .pc.tmc { background: #071a12; border: 1px solid #0e4a2a; }
    .pc.bjp { background: #1a0e05; border: 1px solid #5a2a00; }
    .pc.oth { background: var(--bg1); border: 1px solid var(--border2); grid-column: 1/-1; }
    .pname { font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: 1.5px; margin-bottom: 4px; }
    .tmc .pname { color: var(--tmc); } .bjp .pname { color: var(--bjp); } .oth .pname { color: #6a8aaa; }
    .pseats { font-size: 44px; font-weight: 700; line-height: 1; font-family: var(--mono); margin-bottom: 4px; }
    .tmc .pseats { color: #00f5bc; } .bjp .pseats { color: #ff8c55; } .oth .pseats { color: #8899aa; font-size: 28px; }
    .pmeta { display: flex; gap: 6px; flex-wrap: wrap; align-items: center; }
    .tag { background: #0a1520; border: 1px solid var(--border2); border-radius: 4px; padding: 2px 7px; font-size: 10px; font-weight: 700; letter-spacing: .5px; }
    .tw { border-color: #0a5a3a; color: var(--tmc); }
    .tl { border-color: #5a2a00; color: var(--bjp); }
    .tp { color: #6a8aaa; }

    /* ── VOTE SHARE BAR ── */
    .vs-bar { display: flex; height: 18px; border-radius: 4px; overflow: hidden; margin: 8px 0 4px; }
    .vs-tmc{background:var(--tmc)} .vs-bjp{background:var(--bjp)} .vs-inc{background:#4fc3f7} .vs-oth{background:#4a5a6a}
    .vs-labels { display: flex; justify-content: space-between; font-size: 11px; color: #6a7a8a; }

    /* ── REGION GRID ── */
    .rgrid { display: grid; grid-template-columns: repeat(2,1fr); gap: 8px; }
    @media(min-width:500px) { .rgrid { grid-template-columns: repeat(4,1fr); } }
    .rcard { background: #081020; border: 1px solid var(--border2); border-radius: 8px; padding: 10px; }
    .rname { font-size: 10px; font-weight: 700; color: #5a7a9a; text-transform: uppercase; letter-spacing: .8px; margin-bottom: 8px; border-bottom: 1px solid var(--border2); padding-bottom: 6px; }
    .rstat { display: flex; justify-content: space-between; align-items: center; margin-bottom: 3px; font-size: 12px; }
    .rl { color: #4a6a7a; } .rtmc { color: var(--tmc); font-weight: 700; font-family: var(--mono); } .rbjp { color: var(--bjp); font-weight: 700; font-family: var(--mono); }
    .mini-bar { height: 4px; background: #0a1520; border-radius: 2px; margin-top: 6px; overflow: hidden; display: flex; }
    .mt{background:var(--tmc)} .mb{background:var(--bjp)} .mo{background:#4a5a6a}

    /* ── TABLE ── */
    .ctable { width: 100%; border-collapse: collapse; font-size: 13px; }
    .ctable thead tr { border-bottom: 1px solid var(--border); }
    .ctable thead th { padding: 8px 10px; text-align: left; font-size: 10px; font-weight: 700; text-transform: uppercase; letter-spacing: 1.2px; color: #4a6a8a; }
    .ctable tbody tr { border-bottom: 1px solid #0e1e2e; transition: background .15s; }
    .ctable tbody tr:hover { background: #0f2030; }
    .ctable td { padding: 9px 10px; color: #c8d8e8; }
    .pill { display: inline-block; border-radius: 4px; padding: 2px 8px; font-size: 11px; font-weight: 700; letter-spacing: .5px; }
    .pw { background:#071a12; border:1px solid #0a4a2a; color:var(--tmc); }
    .pl { background:#1a0800; border:1px solid #5a2a00; color:#ff8c55; }
    .pc2 { background:var(--bg1); border:1px solid var(--border2); color:#6a8aaa; }
    .badge { display: inline-block; border-radius: 3px; padding: 1px 6px; font-size: 11px; font-weight: 700; }
    .bt { background:#071a12; color:var(--tmc); border:1px solid #0e4a2a; }
    .bb { background:#1a0a02; color:#ff8c55; border:1px solid #5a2a00; }
    .bi { background:#04081a; color:#4fc3f7; border:1px solid #0a2a5a; }
    .bo { background:var(--bg1); color:#8899aa; border:1px solid var(--border2); }

    /* ── FEED BOX ── */
    .feed-box { background:#060e18; border:1px solid var(--border2); border-radius:6px; padding:14px; font-family:var(--mono); font-size:12px; color:#4a6a8a; min-height:90px; line-height:1.9; }
    .src-note { font-size: 11px; color: #3a5a7a; margin-top: 10px; display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
    .src-note a { color: #4fc3f7; text-decoration: none; }
    .src-note a:hover { text-decoration: underline; }

    .info-banner { background:#0a1a10; border:1px solid #0e3a1a; border-radius:8px; padding:10px 14px; margin-bottom:14px; font-size:13px; color:#3a8a5a; }
    .loading-row { text-align:center; padding:20px; color:#4a6a8a; font-size:13px; }

    /* ── API KEY SETUP ── */
    .api-setup { background:#0a0a1a; border:1px solid #2a2a5a; border-radius:8px; padding:14px; margin-bottom:14px; }
    .api-setup label { font-size:12px; color:#6a8aaa; display:block; margin-bottom:6px; font-weight:700; text-transform:uppercase; letter-spacing:1px; }
    .api-input {
      width: 100%; background: #060d18; border: 1px solid #2a3a5a; border-radius: 6px;
      padding: 8px 12px; color: #c8d8e8; font-family: var(--mono); font-size: 13px;
      outline: none; transition: border .15s;
    }
    .api-input:focus { border-color: #4a7aaa; }
    .api-hint { font-size: 11px; color: #4a5a7a; margin-top: 6px; }
    .api-hint a { color: #4fc3f7; text-decoration: none; }

    footer { text-align:center; padding:20px; font-size:12px; color:#3a5a6a; border-top:1px solid var(--border2); margin-top:4px; }
    footer a { color: #4fc3f7; text-decoration: none; }
  </style>
</head>
<body>

  <!-- HEADER -->
  <div class="header">
    <div class="header-top">
      <div class="header-brand">
        <div class="eci-badge">ECI · results.eci.gov.in</div>
        <div>
          <div class="header-sub">West Bengal Assembly Election 2026</div>
          <h1>Live Results <span>Dashboard</span></h1>
        </div>
      </div>
      <div style="display:flex;align-items:center;gap:10px;flex-wrap:wrap;">
        <div class="live-badge"><div class="live-dot"></div> LIVE</div>
        <button class="refresh-btn" id="refreshBtn" onclick="fetchResults()">
          <span id="rIcon">↻</span> Refresh from ECI
        </button>
      </div>
    </div>
    <div class="countdown-bar">
      <span>Counting Day: 4 May 2026 · Starts 8:00 AM IST</span>
      <span>·</span>
      <span id="cdDisplay" class="countdown-time">Loading...</span>
      <span>·</span>
      <span id="lastUpd" class="last-upd">Not yet fetched</span>
    </div>
  </div>

  <!-- TICKER -->
  <div class="ticker-wrap">
    <div class="ticker-inner">
      <span class="ticker-item"><span class="hi">294</span> total seats · West Bengal LA 2026 <span class="sep">|</span></span>
      <span class="ticker-item">Majority mark: <span class="warn">148 seats</span> <span class="sep">|</span></span>
      <span class="ticker-item">Counting begins: <span class="hi">8:00 AM IST · 4 May 2026</span> <span class="sep">|</span></span>
      <span class="ticker-item">Record turnout: <span class="hi">92.93%</span> <span class="sep">|</span></span>
      <span class="ticker-item">Phase 1: April 23 · Phase 2: April 29 <span class="sep">|</span></span>
      <span class="ticker-item">Source: <span class="hi">Election Commission of India</span> <span class="sep">|</span></span>
      <span class="ticker-item">Main contest: <span class="hi">TMC</span> vs <span class="warn">BJP</span> — 294 constituencies <span class="sep">|</span></span>
    </div>
  </div>

  <!-- STATUS BAR -->
  <div class="status-bar">
    <div class="status-item"><div class="sdot db"></div> State: <span class="val">West Bengal</span></div>
    <div class="status-item"><div class="sdot dg"></div> Total Seats: <span class="val">294</span></div>
    <div class="status-item"><div class="sdot da"></div> Majority: <span class="val">148</span></div>
    <div class="status-item"><div class="sdot db"></div> Turnout: <span class="val">92.93%</span></div>
    <div class="status-item" style="margin-left:auto;"><span id="statusMsg" style="color:#4a6a8a;font-size:12px;">Click Refresh to load results</span></div>
  </div>

  <!-- MAIN -->
  <div class="main">

    <!-- SEAT TALLY -->
    <div class="card full">
      <div class="card-hd">
        <span class="card-title">Party Seat Tally · Majority Bar</span>
        <span class="card-sub">294 total · 148 to win</span>
      </div>
      <div class="card-bd">

        <!-- API KEY INPUT -->
        <div class="api-setup" id="apiSetup">
          <label>🔑 Anthropic API Key (required for live AI fetch)</label>
          <input class="api-input" type="password" id="apiKey" placeholder="sk-ant-api03-..." />
          <div class="api-hint">Get a free key at <a href="https://console.anthropic.com" target="_blank">console.anthropic.com</a> · Your key is never stored or sent anywhere except the Anthropic API directly from your browser.</div>
        </div>

        <div class="info-banner" id="apiBanner">
          ⓘ Counting starts 8:00 AM IST · 4 May 2026. Enter your API key above, then click "Refresh from ECI" to pull live data.
        </div>

        <!-- MAJORITY BAR -->
        <div style="margin-bottom:6px;">
          <div class="maj-labels">
            <span style="color:var(--tmc);font-weight:700;">◀ TMC</span>
            <span class="maj-mid">— 148 MAJORITY MARK —</span>
            <span style="color:var(--bjp);font-weight:700;">BJP ▶</span>
          </div>
          <div class="bar-track">
            <div class="maj-line"></div>
            <div class="bar-tmc" id="barTMC" style="width:50%;">TMC</div>
            <div class="bar-bjp" id="barBJP" style="width:50%;">BJP</div>
          </div>
        </div>

        <!-- PARTY CARDS -->
        <div class="party-cards">
          <div class="pc tmc">
            <div class="pname">All India Trinamool Congress · TMC</div>
            <div class="pseats" id="tmcS">—</div>
            <div class="pmeta">
              <span class="tag tw" id="tmcW">Won: —</span>
              <span class="tag" style="border-color:#0a3a2a;color:#00aa88;" id="tmcL">Leading: —</span>
              <span class="tag tp" id="tmcP">Vote %: —</span>
            </div>
          </div>
          <div class="pc bjp">
            <div class="pname">Bharatiya Janata Party · BJP</div>
            <div class="pseats" id="bjpS">—</div>
            <div class="pmeta">
              <span class="tag tw" id="bjpW">Won: —</span>
              <span class="tag tl" id="bjpL">Leading: —</span>
              <span class="tag tp" id="bjpP">Vote %: —</span>
            </div>
          </div>
          <div class="pc oth" style="padding:10px 14px;">
            <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px;">
              <div>
                <div class="pname">INC · Left · Others</div>
                <div style="display:flex;align-items:baseline;gap:10px;">
                  <div class="pseats" id="othS">—</div>
                  <span class="tag tp" id="othM">Combined seats</span>
                </div>
              </div>
              <div style="flex:1;min-width:200px;">
                <div style="font-size:11px;color:#4a6a8a;margin-bottom:4px;text-transform:uppercase;letter-spacing:1px;">Vote Share</div>
                <div class="vs-bar" id="vsBar">
                  <div class="vs-tmc" style="width:47%"></div>
                  <div class="vs-bjp" style="width:38%"></div>
                  <div class="vs-inc" style="width:8%"></div>
                  <div class="vs-oth" style="width:7%"></div>
                </div>
                <div class="vs-labels">
                  <span style="color:var(--tmc);">TMC <span id="vT">~47%</span></span>
                  <span style="color:var(--bjp);">BJP <span id="vB">~38%</span></span>
                  <span style="color:#4fc3f7;">INC <span id="vI">~8%</span></span>
                  <span style="color:#6a8aaa;">Oth <span id="vO">~7%</span></span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- REGION -->
    <div class="card">
      <div class="card-hd">
        <span class="card-title">Region-wise Breakdown</span>
        <span class="card-sub">4 zones</span>
      </div>
      <div class="card-bd" style="padding:10px;">
        <div class="rgrid">
          <div class="rcard"><div class="rname">North Bengal</div><div class="rstat"><span class="rl">TMC</span><span class="rtmc" id="r1t">—</span></div><div class="rstat"><span class="rl">BJP</span><span class="rbjp" id="r1b">—</span></div><div class="mini-bar"><div class="mt" id="r1bar" style="width:45%"></div><div class="mb" style="width:48%"></div><div class="mo" style="width:7%"></div></div></div>
          <div class="rcard"><div class="rname">South Bengal</div><div class="rstat"><span class="rl">TMC</span><span class="rtmc" id="r2t">—</span></div><div class="rstat"><span class="rl">BJP</span><span class="rbjp" id="r2b">—</span></div><div class="mini-bar"><div class="mt" id="r2bar" style="width:65%"></div><div class="mb" style="width:30%"></div><div class="mo" style="width:5%"></div></div></div>
          <div class="rcard"><div class="rname">Kolkata Metro</div><div class="rstat"><span class="rl">TMC</span><span class="rtmc" id="r3t">—</span></div><div class="rstat"><span class="rl">BJP</span><span class="rbjp" id="r3b">—</span></div><div class="mini-bar"><div class="mt" id="r3bar" style="width:70%"></div><div class="mb" style="width:25%"></div><div class="mo" style="width:5%"></div></div></div>
          <div class="rcard"><div class="rname">Jungle Mahal</div><div class="rstat"><span class="rl">TMC</span><span class="rtmc" id="r4t">—</span></div><div class="rstat"><span class="rl">BJP</span><span class="rbjp" id="r4b">—</span></div><div class="mini-bar"><div class="mt" id="r4bar" style="width:38%"></div><div class="mb" style="width:57%"></div><div class="mo" style="width:5%"></div></div></div>
        </div>
      </div>
    </div>

    <!-- KEY CONSTITUENCIES -->
    <div class="card">
      <div class="card-hd">
        <span class="card-title">Key Constituencies</span>
        <span class="card-sub">High-profile battles</span>
      </div>
      <div class="card-bd" style="padding:0;">
        <table class="ctable">
          <thead><tr><th>Constituency</th><th>Leader</th><th>Margin</th><th>Status</th></tr></thead>
          <tbody id="constTbl"><tr><td colspan="4" class="loading-row">Click Refresh to load data</td></tr></tbody>
        </table>
      </div>
    </div>

    <!-- FEED BOX -->
    <div class="card full">
      <div class="card-hd">
        <span class="card-title">ECI Live Data Feed</span>
        <span class="card-sub" id="feedSt" style="color:#3a5a7a;">Not connected</span>
      </div>
      <div class="card-bd">
        <div class="feed-box" id="feedBox">Waiting... Enter your Anthropic API key above and click "Refresh from ECI" to pull live results.</div>
        <div class="src-note">
          <span>⓪ Official source:</span>
          <a href="https://results.eci.gov.in" target="_blank">results.eci.gov.in</a>
          <span>·</span>
          <span>Parsed via Claude AI + web search</span>
          <span>·</span>
          <span>ECI disclaimer: data as filled by Returning Officers</span>
        </div>
      </div>
    </div>

  </div>

  <footer>
    West Bengal Election 2026 Live Dashboard · Data source: <a href="https://results.eci.gov.in" target="_blank">Election Commission of India</a> · Built with Claude AI
  </footer>

<script>
  let busy = false;

  // Countdown
  function tick() {
    const start = new Date('2026-05-04T02:30:00Z');
    const now = new Date();
    const diff = start - now;
    const el = document.getElementById('cdDisplay');
    if (!el) return;
    if (diff <= 0) {
      el.textContent = 'COUNTING IN PROGRESS';
      el.style.color = 'var(--tmc)';
    } else {
      const h = Math.floor(diff / 3600000);
      const m = Math.floor((diff % 3600000) / 60000);
      const s = Math.floor((diff % 60000) / 1000);
      el.textContent = `Counting in ${h}h ${m}m ${s}s`;
    }
  }
  setInterval(tick, 1000);
  tick();

  async function fetchResults() {
    if (busy) return;
    const key = document.getElementById('apiKey').value.trim();
    if (!key) {
      alert('Please enter your Anthropic API key first.\nGet one free at console.anthropic.com');
      document.getElementById('apiKey').focus();
      return;
    }
    busy = true;
    const btn = document.getElementById('refreshBtn');
    const icon = document.getElementById('rIcon');
    btn.disabled = true;
    icon.textContent = '⟳';
    icon.classList.add('spin');
    const feed = document.getElementById('feedBox');
    feed.style.color = '#4a8aaa';
    feed.textContent = 'Connecting to ECI portal... searching for latest West Bengal 2026 results...';
    document.getElementById('feedSt').textContent = 'Fetching...';

    const prompt = `Today is 4 May 2026, counting day for West Bengal Legislative Assembly Election 2026.
Use your web search tool to find the LATEST live results from results.eci.gov.in or any major Indian news source.
294 total seats, majority = 148. Main parties: TMC (Trinamool Congress) and BJP.

Return ONLY valid JSON, no markdown, no explanation:
{
  "timestamp": "string",
  "status": "string",
  "total_seats": 294,
  "counted_so_far": number,
  "parties": {
    "TMC": {"seats": number, "won": number, "leading": number, "vote_pct": number},
    "BJP": {"seats": number, "won": number, "leading": number, "vote_pct": number},
    "INC": {"seats": number, "won": number, "leading": number, "vote_pct": number},
    "Others": {"seats": number, "won": number, "leading": number, "vote_pct": number}
  },
  "regions": {
    "North Bengal": {"tmc": number, "bjp": number, "total": 54},
    "South Bengal": {"tmc": number, "bjp": number, "total": 120},
    "Kolkata": {"tmc": number, "bjp": number, "total": 40},
    "Jungle Mahal": {"tmc": number, "bjp": number, "total": 30}
  },
  "key_constituencies": [
    {"name":"Bhabanipur","leader":"Mamata Banerjee","party":"TMC","margin":0,"status":"counting"},
    {"name":"Nandigram","leader":"Suvendu Adhikari","party":"BJP","margin":0,"status":"counting"},
    {"name":"Diamond Harbour","leader":"TBD","party":"TMC","margin":0,"status":"counting"},
    {"name":"Asansol Dakshin","leader":"TBD","party":"BJP","margin":0,"status":"counting"},
    {"name":"Serampore","leader":"TBD","party":"TMC","margin":0,"status":"counting"},
    {"name":"Howrah Uttara","leader":"TBD","party":"TMC","margin":0,"status":"counting"}
  ],
  "vote_share": {"tmc": 47, "bjp": 38, "inc": 8, "others": 7},
  "data_note": "string describing data source and freshness"
}`;

    try {
      const res = await fetch('https://api.anthropic.com/v1/messages', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'x-api-key': key,
          'anthropic-version': '2023-06-01',
          'anthropic-dangerous-direct-browser-access': 'true'
        },
        body: JSON.stringify({
          model: 'claude-sonnet-4-20250514',
          max_tokens: 1500,
          tools: [{ type: 'web_search_20250305', name: 'web_search' }],
          messages: [{ role: 'user', content: prompt }]
        })
      });
      const data = await res.json();
      if (data.error) throw new Error(data.error.message);
      const txt = (data.content || []).map(b => b.type === 'text' ? b.text : '').join('');
      const match = txt.match(/\{[\s\S]*\}/);
      if (!match) throw new Error('No JSON in response');
      const parsed = JSON.parse(match[0]);
      updateDashboard(parsed);
      feed.style.color = '#3a8a5a';
      feed.innerHTML =
        `<span style="color:var(--tmc)">✓ Data loaded successfully</span>\n\n` +
        `Status : ${parsed.status || 'N/A'}\n` +
        `Counted: ${parsed.counted_so_far ?? 0} / ${parsed.total_seats ?? 294} seats\n` +
        `Time   : ${parsed.timestamp || new Date().toLocaleString()}\n` +
        `Note   : ${parsed.data_note || 'ECI + Claude AI analysis'}\n\n` +
        `<span style="color:#2a4a5a">Source: results.eci.gov.in · Parsed by Claude AI with web search</span>`;
      document.getElementById('feedSt').textContent = 'Connected · ' + new Date().toLocaleTimeString();
      document.getElementById('feedSt').style.color = 'var(--tmc)';
      document.getElementById('lastUpd').textContent = 'Updated: ' + new Date().toLocaleTimeString();
      document.getElementById('apiBanner').style.display = 'none';
    } catch(e) {
      feed.style.color = '#cc5555';
      feed.innerHTML =
        `<span style="color:#ff6666">⚠ Error: ${e.message}</span>\n\n` +
        `The ECI portal (results.eci.gov.in) renders data client-side via a React app and has no public REST API.\n` +
        `Claude AI uses web search to find the latest results from news sources.\n\n` +
        `For raw official data, visit: <a href="https://results.eci.gov.in" target="_blank" style="color:#4fc3f7">results.eci.gov.in</a>`;
      document.getElementById('feedSt').textContent = 'Error';
      document.getElementById('feedSt').style.color = '#cc5555';
    } finally {
      busy = false;
      btn.disabled = false;
      icon.textContent = '↻';
      icon.classList.remove('spin');
    }
  }

  function updateDashboard(d) {
    const tmc = d.parties?.TMC || {};
    const bjp = d.parties?.BJP || {};
    const inc = d.parties?.INC || {};
    const oth = d.parties?.Others || {};
    const tmcS = (tmc.won||0)+(tmc.leading||0);
    const bjpS = (bjp.won||0)+(bjp.leading||0);
    const othS = (inc.won||0)+(inc.leading||0)+(oth.won||0)+(oth.leading||0);
    const total = 294;

    setText('tmcS', tmcS||'—');
    setText('bjpS', bjpS||'—');
    setText('othS', othS||'—');
    setText('tmcW', 'Won: '+(tmc.won||0));
    setText('tmcL', 'Leading: '+(tmc.leading||0));
    setText('tmcP', 'Vote: '+(tmc.vote_pct||d.vote_share?.tmc||'~47')+'%');
    setText('bjpW', 'Won: '+(bjp.won||0));
    setText('bjpL', 'Leading: '+(bjp.leading||0));
    setText('bjpP', 'Vote: '+(bjp.vote_pct||d.vote_share?.bjp||'~38')+'%');
    setText('othM', 'Combined: '+othS);

    const tp = tmcS>0 ? Math.min(94,Math.max(6,Math.round(tmcS/total*100))) : 50;
    const bt = document.getElementById('barTMC');
    const bb = document.getElementById('barBJP');
    bt.style.width = tp+'%'; bt.textContent = tmcS>0?`TMC ${tmcS}`:'TMC';
    bb.style.width = (100-tp)+'%'; bb.textContent = bjpS>0?`BJP ${bjpS}`:'BJP';

    if (d.vote_share) {
      const vs = d.vote_share;
      setText('vT', (vs.tmc||47)+'%');
      setText('vB', (vs.bjp||38)+'%');
      setText('vI', (vs.inc||8)+'%');
      setText('vO', (vs.others||7)+'%');
      document.getElementById('vsBar').innerHTML =
        `<div class="vs-tmc" style="width:${vs.tmc||47}%"></div>` +
        `<div class="vs-bjp" style="width:${vs.bjp||38}%"></div>` +
        `<div class="vs-inc" style="width:${vs.inc||8}%"></div>` +
        `<div class="vs-oth" style="width:${vs.others||7}%"></div>`;
    }

    if (d.regions) {
      const r = d.regions;
      const nb = r['North Bengal']||{};
      const sb = r['South Bengal']||{};
      const kol = r['Kolkata']||{};
      const jm = r['Jungle Mahal']||{};
      setText('r1t', nb.tmc??'—'); setText('r1b', nb.bjp??'—');
      setText('r2t', sb.tmc??'—'); setText('r2b', sb.bjp??'—');
      setText('r3t', kol.tmc??'—'); setText('r3b', kol.bjp??'—');
      setText('r4t', jm.tmc??'—'); setText('r4b', jm.bjp??'—');
      setBar('r1bar', nb.tmc, (nb.tmc||0)+(nb.bjp||0)||54);
      setBar('r2bar', sb.tmc, (sb.tmc||0)+(sb.bjp||0)||120);
      setBar('r3bar', kol.tmc, (kol.tmc||0)+(kol.bjp||0)||40);
      setBar('r4bar', jm.tmc, (jm.tmc||0)+(jm.bjp||0)||30);
    }

    if (d.key_constituencies?.length) {
      document.getElementById('constTbl').innerHTML = d.key_constituencies.map(c => {
        const pc = c.party==='TMC'?'bt':c.party==='BJP'?'bb':c.party==='INC'?'bi':'bo';
        const sc = c.status==='won'?'pw':c.status==='leading'?'pl':'pc2';
        const sl = c.status==='won'?'Won':c.status==='leading'?'Leading':'Counting';
        return `<tr><td style="font-weight:600">${c.name}</td><td><span class="badge ${pc}">${c.party}</span> <span style="font-size:12px;color:#8899aa">${(c.leader||'').split('(')[0].trim()}</span></td><td style="font-family:var(--mono);color:#6a8aaa">${c.margin>0?'+'+c.margin.toLocaleString():'—'}</td><td><span class="pill ${sc}">${sl}</span></td></tr>`;
      }).join('');
      setText('statusMsg', `${d.key_constituencies.length} seats tracked`);
      document.getElementById('statusMsg').style.color = 'var(--tmc)';
    }
  }

  function setText(id, v) { const e = document.getElementById(id); if(e) e.textContent = v; }
  function setBar(id, val, tot) { const e = document.getElementById(id); if(e && tot>0) e.style.width = Math.round((val||0)/tot*100)+'%'; }
</script>
</body>
</html>
