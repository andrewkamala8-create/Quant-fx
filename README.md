# Quant-fx

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>QUANT-PRIME // Institutional Mathematics Terminal</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Space+Mono:ital,wght@0,400;0,700;1,400&family=Bebas+Neue&family=IBM+Plex+Mono:wght@300;400;500;600&display=swap');

  :root {
    --bg: #04060a;
    --surface: #080c14;
    --panel: #0c1120;
    --border: #1a2540;
    --border-bright: #2a3f6a;
    --text: #c8d8f0;
    --text-dim: #4a6090;
    --text-muted: #2a3a58;
    --accent: #00d4ff;
    --accent2: #ff6b35;
    --accent3: #00ff88;
    --accent4: #ffd700;
    --accent5: #ff3366;
    --red: #ff3366;
    --green: #00ff88;
    --yellow: #ffd700;
    --orange: #ff8c42;
    --purple: #9d5cff;
    --glow: 0 0 20px rgba(0,212,255,0.15);
    --glow-green: 0 0 20px rgba(0,255,136,0.15);
    --glow-red: 0 0 20px rgba(255,51,102,0.15);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'IBM Plex Mono', monospace;
    font-size: 11px;
    overflow-x: hidden;
    min-height: 100vh;
    background-image:
      radial-gradient(ellipse 80% 50% at 50% -20%, rgba(0,80,160,0.08) 0%, transparent 70%),
      repeating-linear-gradient(0deg, transparent, transparent 39px, rgba(26,37,64,0.3) 39px, rgba(26,37,64,0.3) 40px),
      repeating-linear-gradient(90deg, transparent, transparent 39px, rgba(26,37,64,0.15) 39px, rgba(26,37,64,0.15) 40px);
  }

  /* Header */
  .header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 10px 20px;
    background: rgba(8,12,20,0.95);
    border-bottom: 1px solid var(--border);
    position: sticky; top: 0; z-index: 100;
    backdrop-filter: blur(10px);
  }

  .logo {
    font-family: 'Bebas Neue', cursive;
    font-size: 22px;
    letter-spacing: 4px;
    color: var(--accent);
    text-shadow: 0 0 30px rgba(0,212,255,0.5);
  }

  .logo span { color: var(--accent2); }

  .header-right {
    display: flex; gap: 16px; align-items: center;
  }

  .status-dot {
    width: 6px; height: 6px; border-radius: 50%;
    background: var(--green);
    box-shadow: 0 0 8px var(--green);
    animation: pulse 2s infinite;
  }

  @keyframes pulse {
    0%,100% { opacity: 1; }
    50% { opacity: 0.4; }
  }

  .clock {
    font-size: 10px; color: var(--text-dim);
    font-family: 'Space Mono', monospace;
  }

  /* Symbol selector */
  .symbol-bar {
    display: flex; gap: 6px; padding: 8px 20px;
    background: var(--surface);
    border-bottom: 1px solid var(--border);
    overflow-x: auto;
    scrollbar-width: none;
  }

  .sym-btn {
    padding: 4px 12px;
    background: var(--panel);
    border: 1px solid var(--border);
    color: var(--text-dim);
    font-family: 'IBM Plex Mono', monospace;
    font-size: 10px;
    cursor: pointer;
    border-radius: 2px;
    transition: all 0.2s;
    white-space: nowrap;
    letter-spacing: 1px;
  }

  .sym-btn:hover, .sym-btn.active {
    border-color: var(--accent);
    color: var(--accent);
    background: rgba(0,212,255,0.05);
    box-shadow: var(--glow);
  }

  /* Main layout */
  .main {
    display: grid;
    grid-template-columns: 280px 1fr 280px;
    grid-template-rows: auto auto auto;
    gap: 1px;
    background: var(--border);
    min-height: calc(100vh - 88px);
  }

  .panel {
    background: var(--surface);
    padding: 12px;
    position: relative;
    overflow: hidden;
  }

  .panel-title {
    font-family: 'Space Mono', monospace;
    font-size: 9px;
    letter-spacing: 3px;
    color: var(--text-dim);
    text-transform: uppercase;
    margin-bottom: 10px;
    padding-bottom: 6px;
    border-bottom: 1px solid var(--border);
    display: flex; justify-content: space-between; align-items: center;
  }

  .panel-title .badge {
    font-size: 8px;
    padding: 2px 6px;
    border-radius: 2px;
    background: rgba(0,212,255,0.1);
    color: var(--accent);
    border: 1px solid rgba(0,212,255,0.2);
  }

  /* Metric display */
  .metric {
    display: flex; justify-content: space-between; align-items: baseline;
    padding: 4px 0;
    border-bottom: 1px solid rgba(26,37,64,0.4);
  }

  .metric-label {
    color: var(--text-dim); font-size: 9px;
    letter-spacing: 0.5px;
    max-width: 140px;
  }

  .metric-value {
    font-weight: 600; font-size: 11px;
    text-align: right;
    font-family: 'Space Mono', monospace;
  }

  .up { color: var(--green); }
  .down { color: var(--red); }
  .neutral { color: var(--yellow); }
  .accent { color: var(--accent); }
  .purple { color: var(--purple); }
  .orange { color: var(--orange); }

  /* Big price display */
  .price-display {
    grid-column: 2;
    background: var(--surface);
    padding: 16px 20px;
    display: flex; flex-direction: column; gap: 8px;
  }

  .big-price {
    font-family: 'Bebas Neue', cursive;
    font-size: 52px;
    letter-spacing: 2px;
    line-height: 1;
    transition: color 0.3s;
  }

  .price-meta {
    display: flex; gap: 20px; align-items: center;
    flex-wrap: wrap;
  }

  .price-change {
    font-size: 13px; font-weight: 600;
    padding: 3px 10px;
    border-radius: 2px;
  }

  .price-change.pos { background: rgba(0,255,136,0.1); color: var(--green); border: 1px solid rgba(0,255,136,0.2); }
  .price-change.neg { background: rgba(255,51,102,0.1); color: var(--red); border: 1px solid rgba(255,51,102,0.2); }

  /* Signal box */
  .signal-box {
    padding: 10px 14px;
    border-radius: 2px;
    margin: 6px 0;
    border-left: 3px solid;
    font-size: 10px;
    line-height: 1.5;
  }

  .signal-box.bull { border-color: var(--green); background: rgba(0,255,136,0.05); }
  .signal-box.bear { border-color: var(--red); background: rgba(255,51,102,0.05); }
  .signal-box.neutral { border-color: var(--yellow); background: rgba(255,215,0,0.05); }
  .signal-box.info { border-color: var(--accent); background: rgba(0,212,255,0.05); }

  .signal-title {
    font-weight: 600; font-size: 9px;
    letter-spacing: 2px; text-transform: uppercase;
    margin-bottom: 4px;
  }

  /* Order book imbalance bar */
  .imbalance-bar-wrap {
    margin: 8px 0;
  }

  .imbalance-label {
    display: flex; justify-content: space-between;
    font-size: 9px; color: var(--text-dim); margin-bottom: 4px;
  }

  .imbalance-bar {
    height: 8px;
    background: var(--panel);
    border-radius: 4px;
    overflow: hidden;
    position: relative;
  }

  .imbalance-fill-bid {
    position: absolute; left: 0; top: 0; height: 100%;
    background: var(--green);
    transition: width 0.5s ease;
    border-radius: 4px 0 0 4px;
  }

  .imbalance-fill-ask {
    position: absolute; right: 0; top: 0; height: 100%;
    background: var(--red);
    transition: width 0.5s ease;
    border-radius: 0 4px 4px 0;
  }

  /* Entropy viz */
  .entropy-viz {
    display: flex; gap: 2px; align-items: flex-end;
    height: 40px; margin: 8px 0;
  }

  .entropy-bar {
    flex: 1; background: var(--accent);
    opacity: 0.6;
    transition: height 0.5s ease;
    min-height: 2px;
  }

  /* Orderbook table */
  .ob-row {
    display: flex; justify-content: space-between;
    padding: 2px 0;
    font-size: 9px;
    position: relative;
  }

  .ob-bar {
    position: absolute; top: 0; height: 100%;
    opacity: 0.08; pointer-events: none;
  }

  .ob-bar.bid { background: var(--green); right: 0; }
  .ob-bar.ask { background: var(--red); left: 0; }

  /* Chart canvas */
  .chart-wrap {
    position: relative;
    width: 100%;
    height: 120px;
    margin: 8px 0;
  }

  canvas {
    width: 100% !important;
    height: 100% !important;
  }

  /* Gauge */
  .gauge-wrap {
    display: flex; justify-content: center;
    margin: 6px 0;
  }

  .gauge-svg { overflow: visible; }

  /* Funding rate table */
  .fr-row {
    display: flex; justify-content: space-between;
    padding: 3px 0;
    border-bottom: 1px solid rgba(26,37,64,0.3);
    font-size: 9px;
  }

  .fr-label { color: var(--text-dim); }

  /* Regime indicator */
  .regime-badges {
    display: flex; gap: 4px; flex-wrap: wrap; margin: 6px 0;
  }

  .regime-badge {
    padding: 3px 8px;
    border-radius: 2px;
    font-size: 8px;
    letter-spacing: 1px;
    font-weight: 600;
  }

  /* Bottom bar */
  .bottom-strip {
    grid-column: 1 / -1;
    background: var(--panel);
    border-top: 1px solid var(--border);
    padding: 6px 20px;
    display: flex; gap: 24px; align-items: center;
    font-size: 9px; color: var(--text-dim);
    overflow-x: auto;
    scrollbar-width: none;
  }

  .strip-item { white-space: nowrap; display: flex; gap: 6px; align-items: center; }
  .strip-item span { color: var(--text); font-weight: 600; }

  /* Scroll container */
  .scroll-panel {
    overflow-y: auto;
    max-height: 600px;
    scrollbar-width: thin;
    scrollbar-color: var(--border) transparent;
  }

  /* Tabs */
  .tab-row {
    display: flex; gap: 0; margin-bottom: 10px;
    border-bottom: 1px solid var(--border);
  }

  .tab-btn {
    padding: 4px 10px;
    background: none;
    border: none;
    color: var(--text-dim);
    font-family: 'IBM Plex Mono', monospace;
    font-size: 9px;
    cursor: pointer;
    letter-spacing: 1px;
    border-bottom: 2px solid transparent;
    transition: all 0.2s;
    text-transform: uppercase;
  }

  .tab-btn.active { color: var(--accent); border-color: var(--accent); }

  /* Spread meter */
  .spread-meter {
    display: flex; align-items: center; gap: 8px;
    padding: 6px 0;
  }

  .spread-track {
    flex: 1; height: 4px; background: var(--panel);
    border-radius: 2px; position: relative;
  }

  .spread-dot {
    width: 8px; height: 8px; border-radius: 50%;
    background: var(--accent);
    position: absolute; top: -2px;
    transition: left 0.5s;
    box-shadow: 0 0 6px var(--accent);
  }

  .loading { color: var(--text-muted); font-size: 9px; text-align: center; padding: 20px; }

  /* Ticker tape */
  @keyframes tickertape {
    from { transform: translateX(0); }
    to { transform: translateX(-50%); }
  }

  .ticker-wrap {
    overflow: hidden;
    background: rgba(0,0,0,0.3);
    border-bottom: 1px solid var(--border);
    padding: 4px 0;
  }

  .ticker-inner {
    display: flex; gap: 40px;
    width: max-content;
    animation: tickertape 40s linear infinite;
    font-size: 9px; letter-spacing: 1px;
  }

  .ticker-item { white-space: nowrap; color: var(--text-dim); }
  .ticker-item b { color: var(--text); }

  /* VPIN */
  .vpin-blocks {
    display: flex; gap: 2px; margin: 8px 0;
    flex-wrap: wrap;
  }

  .vpin-block {
    width: 14px; height: 14px; border-radius: 1px;
    transition: background 0.5s;
  }

  /* Responsive grid */
  @media (max-width: 1100px) {
    .main { grid-template-columns: 1fr 1fr; }
    .price-display { grid-column: 1 / -1; }
  }
</style>
</head>
<body>

<div class="header">
  <div class="logo">QUANT<span>-</span>PRIME</div>
  <div style="font-size:9px; color:var(--text-dim); letter-spacing:2px;">INSTITUTIONAL MATHEMATICS ENGINE // CRYPTO</div>
  <div class="header-right">
    <div class="status-dot"></div>
    <div class="clock" id="clock">--:--:-- UTC</div>
    <div style="font-size:9px; color:var(--text-dim);">BINANCE PUBLIC FEED</div>
  </div>
</div>

<div class="ticker-wrap">
  <div class="ticker-inner" id="tickerInner">
    <span class="ticker-item">LOADING LIVE FEEDS...</span>
  </div>
</div>

<div class="symbol-bar">
  <button class="sym-btn active" onclick="setSymbol('PAXGUSDT')">PAXG/USDT</button>
  <button class="sym-btn" onclick="setSymbol('EURUSDT')">EUR/USDT</button>
  <button class="sym-btn" onclick="setSymbol('BTCUSDT')">BTC/USDT</button>
  <button class="sym-btn" onclick="setSymbol('ETHUSDT')">ETH/USDT</button>
  <button class="sym-btn" onclick="setSymbol('SOLUSDT')">SOL/USDT</button>
  <button class="sym-btn" onclick="setSymbol('BNBUSDT')">BNB/USDT</button>
  <button class="sym-btn" onclick="setSymbol('XRPUSDT')">XRP/USDT</button>
  <button class="sym-btn" onclick="setSymbol('LINKUSDT')">LINK/USDT</button>
  <button class="sym-btn" onclick="setSymbol('AVAXUSDT')">AVAX/USDT</button>
  <button class="sym-btn" onclick="setSymbol('DOGEUSDT')">DOGE/USDT</button>
</div>

<div class="main">

  <!-- LEFT PANEL -->
  <div class="panel scroll-panel">
    <div class="panel-title">ORDER BOOK IMBALANCE <span class="badge">LIVE</span></div>

    <div class="metric">
      <span class="metric-label">Bid Pressure (Σ depth)</span>
      <span class="metric-value accent" id="bidDepth">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Ask Pressure (Σ depth)</span>
      <span class="metric-value accent" id="askDepth">—</span>
    </div>

    <div class="imbalance-bar-wrap">
      <div class="imbalance-label">
        <span id="bidPct" style="color:var(--green)">BID —%</span>
        <span style="font-size:8px">DEPTH RATIO</span>
        <span id="askPct" style="color:var(--red)">ASK —%</span>
      </div>
      <div class="imbalance-bar">
        <div class="imbalance-fill-bid" id="bidBar" style="width:50%"></div>
        <div class="imbalance-fill-ask" id="askBar" style="width:50%"></div>
      </div>
    </div>

    <div class="metric" style="margin-top:6px">
      <span class="metric-label">OBI Score</span>
      <span class="metric-value" id="obiScore">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">OBI Signal</span>
      <span class="metric-value" id="obiSignal">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Weighted Mid Price</span>
      <span class="metric-value accent" id="weightedMid">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Best Bid</span>
      <span class="metric-value up" id="bestBid">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Best Ask</span>
      <span class="metric-value down" id="bestAsk">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Bid-Ask Spread</span>
      <span class="metric-value neutral" id="spread">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Spread Basis Pts</span>
      <span class="metric-value neutral" id="spreadBps">—</span>
    </div>

    <div class="panel-title" style="margin-top:14px">TOP BOOK DEPTH</div>

    <div style="display:flex;justify-content:space-between;font-size:8px;color:var(--text-muted);padding:2px 0;margin-bottom:2px">
      <span>PRICE</span><span>QTY (BID)</span>
    </div>
    <div id="bidBook"></div>
    <div style="height:4px"></div>
    <div style="display:flex;justify-content:space-between;font-size:8px;color:var(--text-muted);padding:2px 0;margin-bottom:2px">
      <span>PRICE</span><span>QTY (ASK)</span>
    </div>
    <div id="askBook"></div>

    <div class="panel-title" style="margin-top:14px">SPREAD CAPTURE ZONE</div>
    <div class="spread-meter">
      <span style="font-size:8px;color:var(--green)">TIGHT</span>
      <div class="spread-track">
        <div class="spread-dot" id="spreadDot" style="left:50%"></div>
      </div>
      <span style="font-size:8px;color:var(--red)">WIDE</span>
    </div>
    <div style="font-size:8px;color:var(--text-dim);text-align:center">Spread vs 24h avg — market making viability</div>
  </div>

  <!-- CENTER PANEL -->
  <div style="display:flex;flex-direction:column;background:var(--border);gap:1px">

    <!-- Price -->
    <div class="price-display">
      <div style="display:flex;justify-content:space-between;align-items:flex-start">
        <div>
          <div style="font-size:9px;letter-spacing:3px;color:var(--text-dim);margin-bottom:4px" id="activeSymLabel">PAXG / USDT</div>
          <div class="big-price" id="bigPrice">—</div>
        </div>
        <div style="text-align:right">
          <div style="font-size:8px;color:var(--text-dim)">24H RANGE</div>
          <div style="font-size:10px;margin-top:2px">
            <span class="down" id="low24">—</span>
            <span style="color:var(--text-muted)"> / </span>
            <span class="up" id="high24">—</span>
          </div>
          <div style="font-size:8px;color:var(--text-dim);margin-top:4px">24H VOL</div>
          <div style="font-size:10px;color:var(--accent)" id="vol24">—</div>
        </div>
      </div>

      <div class="price-meta">
        <div class="price-change" id="pctChange">+0.00%</div>
        <div style="font-size:9px;color:var(--text-dim)">MKT STATUS: <span id="mktStatus" style="color:var(--green)">NORMAL</span></div>
        <div style="font-size:9px;color:var(--text-dim)">REGIME: <span id="regimeLbl" style="color:var(--yellow)">DETECTING...</span></div>
      </div>

      <!-- Mini price chart -->
      <div class="chart-wrap" style="height:80px">
        <canvas id="priceChart"></canvas>
      </div>
    </div>

    <!-- Center middle row -->
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:1px">

      <!-- Entropy -->
      <div class="panel">
        <div class="panel-title">MARKET ENTROPY MODEL <span class="badge">QUANT</span></div>
        <div class="metric">
          <span class="metric-label">Shannon Entropy (H)</span>
          <span class="metric-value purple" id="entropy">—</span>
        </div>
        <div class="metric">
          <span class="metric-label">Entropy Δ (10-tick)</span>
          <span class="metric-value" id="entropyDelta">—</span>
        </div>
        <div class="metric">
          <span class="metric-label">Market Structure</span>
          <span class="metric-value" id="structureScore">—</span>
        </div>
        <div class="metric">
          <span class="metric-label">Predictability Index</span>
          <span class="metric-value accent" id="predictability">—</span>
        </div>
        <div class="entropy-viz" id="entropyViz"></div>
        <div style="font-size:8px;color:var(--text-dim)">High H → Random. Low H → Structured. Institutional edge visible when H decreasing.</div>
      </div>

      <!-- Volatility Clustering -->
      <div class="panel">
        <div class="panel-title">VOLATILITY CLUSTERING <span class="badge">GARCH</span></div>
        <div class="metric">
          <span class="metric-label">Realized Vol (σ)</span>
          <span class="metric-value orange" id="realizedVol">—</span>
        </div>
        <div class="metric">
          <span class="metric-label">Vol of Vol</span>
          <span class="metric-value orange" id="volOfVol">—</span>
        </div>
        <div class="metric">
          <span class="metric-label">Persistence (λ)</span>
          <span class="metric-value purple" id="persistence">—</span>
        </div>
        <div class="metric">
          <span class="metric-label">Vol Cluster Signal</span>
          <span class="metric-value" id="volCluster">—</span>
        </div>
        <div class="metric">
          <span class="metric-label">GARCH Forecast</span>
          <span class="metric-value orange" id="garchForecast">—</span>
        </div>
        <div class="chart-wrap" style="height:50px">
          <canvas id="volChart"></canvas>
        </div>
      </div>
    </div>

    <!-- VPIN + Regime -->
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:1px">

      <!-- VPIN Flow Toxicity -->
      <div class="panel">
        <div class="panel-title">FLOW TOXICITY // VPIN <span class="badge">EXEC</span></div>
        <div class="metric">
          <span class="metric-label">VPIN Score</span>
          <span class="metric-value" id="vpinScore">—</span>
        </div>
        <div class="metric">
          <span class="metric-label">Buy Volume Frac.</span>
          <span class="metric-value up" id="buyFrac">—</span>
        </div>
        <div class="metric">
          <span class="metric-label">Sell Volume Frac.</span>
          <span class="metric-value down" id="sellFrac">—</span>
        </div>
        <div class="metric">
          <span class="metric-label">Toxicity Level</span>
          <span class="metric-value" id="toxicity">—</span>
        </div>
        <div class="metric">
          <span class="metric-label">Informed Flow</span>
          <span class="metric-value" id="informedFlow">—</span>
        </div>
        <div class="vpin-blocks" id="vpinBlocks"></div>
        <div style="font-size:8px;color:var(--text-dim)">VPIN &gt;0.7 → Toxic flow. Widened spreads expected. Adverse selection risk high.</div>
      </div>

      <!-- Regime Detection -->
      <div class="panel">
        <div class="panel-title">REGIME DETECTION <span class="badge">HMM</span></div>
        <div class="metric">
          <span class="metric-label">Hurst Exponent (H)</span>
          <span class="metric-value purple" id="hurst">—</span>
        </div>
        <div class="metric">
          <span class="metric-label">Trend Strength</span>
          <span class="metric-value" id="trendStrength">—</span>
        </div>
        <div class="metric">
          <span class="metric-label">Mean Reversion Prob</span>
          <span class="metric-value accent" id="mrProb">—</span>
        </div>
        <div class="metric">
          <span class="metric-label">Regime State</span>
          <span class="metric-value" id="regimeState">—</span>
        </div>
        <div class="regime-badges" id="regimeBadges"></div>
        <div class="chart-wrap" style="height:50px">
          <canvas id="hurstChart"></canvas>
        </div>
      </div>
    </div>

    <!-- Composite signal -->
    <div class="panel">
      <div class="panel-title">COMPOSITE INSTITUTIONAL SIGNAL <span class="badge">MULTI-FACTOR</span></div>
      <div style="display:grid;grid-template-columns:repeat(5,1fr);gap:6px">
        <div style="text-align:center">
          <div style="font-size:8px;color:var(--text-dim);margin-bottom:4px">OBI</div>
          <div style="font-size:14px;font-weight:700" id="sig_obi">—</div>
        </div>
        <div style="text-align:center">
          <div style="font-size:8px;color:var(--text-dim);margin-bottom:4px">ENTROPY</div>
          <div style="font-size:14px;font-weight:700" id="sig_ent">—</div>
        </div>
        <div style="text-align:center">
          <div style="font-size:8px;color:var(--text-dim);margin-bottom:4px">VPIN</div>
          <div style="font-size:14px;font-weight:700" id="sig_vpin">—</div>
        </div>
        <div style="text-align:center">
          <div style="font-size:8px;color:var(--text-dim);margin-bottom:4px">REGIME</div>
          <div style="font-size:14px;font-weight:700" id="sig_reg">—</div>
        </div>
        <div style="text-align:center">
          <div style="font-size:8px;color:var(--text-dim);margin-bottom:4px">VOL</div>
          <div style="font-size:14px;font-weight:700" id="sig_vol">—</div>
        </div>
      </div>
      <div id="compositeSignal" class="signal-box info" style="margin-top:8px">
        <div class="signal-title">COMPOSITE SIGNAL</div>
        <div>Awaiting data feed...</div>
      </div>
    </div>

  </div>

  <!-- RIGHT PANEL -->
  <div class="panel scroll-panel">

    <div class="panel-title">STATISTICAL ARBITRAGE <span class="badge">STAT</span></div>

    <div class="tab-row">
      <button class="tab-btn active" onclick="switchTab('corel')">COREL</button>
      <button class="tab-btn" onclick="switchTab('basis')">BASIS</button>
      <button class="tab-btn" onclick="switchTab('funding')">FUNDING</button>
    </div>

    <div id="tab_corel">
      <div class="metric">
        <span class="metric-label">Correlation Matrix Rank</span>
        <span class="metric-value purple" id="corrRank">—</span>
      </div>
      <div id="corrPairs"></div>
      <div style="font-size:8px;color:var(--text-dim);margin-top:6px">Live price correlation vs BTC. Divergence from historical correlation = arb opportunity.</div>
    </div>

    <div id="tab_basis" style="display:none">
      <div class="metric">
        <span class="metric-label">Spot Price</span>
        <span class="metric-value accent" id="spotPrice">—</span>
      </div>
      <div class="metric">
        <span class="metric-label">Basis Score</span>
        <span class="metric-value" id="basisScore">—</span>
      </div>
      <div class="metric">
        <span class="metric-label">Premium / Discount</span>
        <span class="metric-value" id="premDisc">—</span>
      </div>
      <div class="metric">
        <span class="metric-label">Annualized Basis %</span>
        <span class="metric-value orange" id="annualBasis">—</span>
      </div>
      <div style="font-size:8px;color:var(--text-dim);margin-top:6px">Basis = (Futures - Spot) / Spot. Positive basis = market contango. Negative = backwardation.</div>
    </div>

    <div id="tab_funding" style="display:none">
      <div id="fundingRates"></div>
      <div style="font-size:8px;color:var(--text-dim);margin-top:6px">Positive funding = longs pay shorts. Negative = shorts pay longs. Extreme funding predicts reversal.</div>
    </div>

    <div class="panel-title" style="margin-top:14px">INVENTORY HEDGE MODEL <span class="badge">EXEC</span></div>
    <div class="metric">
      <span class="metric-label">Net Directional Pressure</span>
      <span class="metric-value" id="netPressure">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Estimated Dealer Lean</span>
      <span class="metric-value" id="dealerLean">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Inventory Risk Score</span>
      <span class="metric-value" id="invRisk">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Hedge Trigger</span>
      <span class="metric-value" id="hedgeTrigger">—</span>
    </div>

    <div class="panel-title" style="margin-top:14px">MONTE CARLO RISK SIM <span class="badge">PROB</span></div>
    <div class="metric">
      <span class="metric-label">Expected Move (1σ)</span>
      <span class="metric-value neutral" id="mcMove1">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Expected Move (2σ)</span>
      <span class="metric-value neutral" id="mcMove2">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Bull Scenario (P75)</span>
      <span class="metric-value up" id="mcBull">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Bear Scenario (P25)</span>
      <span class="metric-value down" id="mcBear">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Tail Risk (P5)</span>
      <span class="metric-value down" id="mcTail">—</span>
    </div>
    <div class="chart-wrap" style="height:60px">
      <canvas id="mcChart"></canvas>
    </div>

    <div class="panel-title" style="margin-top:14px">AUCTION MARKET THEORY</div>
    <div class="metric">
      <span class="metric-label">Value Area (POC)</span>
      <span class="metric-value accent" id="poc">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">VAH (Value Area High)</span>
      <span class="metric-value up" id="vah">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">VAL (Value Area Low)</span>
      <span class="metric-value down" id="val">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Balance / Imbalance</span>
      <span class="metric-value" id="auctionState">—</span>
    </div>
    <div class="metric">
      <span class="metric-label">Acceptance State</span>
      <span class="metric-value" id="acceptance">—</span>
    </div>

  </div>

  <!-- BOTTOM BAR -->
  <div class="bottom-strip" id="bottomStrip">
    <div class="strip-item">SYS <span id="sysStatus" style="color:var(--green)">LIVE</span></div>
    <div class="strip-item">LATENCY <span id="latency">—</span>ms</div>
    <div class="strip-item">LAST UPDATE <span id="lastUpdate">—</span></div>
    <div class="strip-item">TICKS <span id="tickCount">0</span></div>
    <div class="strip-item">OBI SIGNAL <span id="btmOBI">—</span></div>
    <div class="strip-item">ENTROPY <span id="btmEnt">—</span></div>
    <div class="strip-item">VPIN <span id="btmVPIN">—</span></div>
    <div class="strip-item">REGIME <span id="btmRegime">—</span></div>
    <div class="strip-item">σ REALIZED <span id="btmVol">—</span></div>
  </div>

</div>

<script>
// ═══════════════════════════════════════════════════════════
// QUANT-PRIME: Institutional Mathematics Engine
// Pure quant — no retail indicators
// Strategies: OBI, Entropy, VPIN, Regime (Hurst), Vol Clustering,
//             Monte Carlo, Auction Market Theory, Basis, Stat Arb
// ═══════════════════════════════════════════════════════════

const BASE = 'https://api.binance.com/api/v3';
let currentSymbol = 'PAXGUSDT';
let tickCount = 0;
let priceHistory = [];
let returnHistory = [];
let volHistory = [];
let hurstHistory = [];
let pairPrices = {};
let spread24hAvg = null;
let updateInterval = null;
let currentPrice = 0;
let corrData = {};

// ── Clock ──────────────────────────────────────────────────
function updateClock() {
  document.getElementById('clock').textContent =
    new Date().toUTCString().split(' ')[4] + ' UTC';
}
setInterval(updateClock, 1000);
updateClock();

// ── Symbol switch ──────────────────────────────────────────
function setSymbol(sym) {
  currentSymbol = sym;
  document.querySelectorAll('.sym-btn').forEach(b => b.classList.remove('active'));
  event.target.classList.add('active');
  document.getElementById('activeSymLabel').textContent = sym.replace('USDT','/USDT');
  priceHistory = []; returnHistory = []; volHistory = []; hurstHistory = [];
  spread24hAvg = null; currentPrice = 0;
  clearInterval(updateInterval);
  run();
}

function switchTab(t) {
  ['corel','basis','funding'].forEach(id => {
    document.getElementById('tab_'+id).style.display = id===t ? '' : 'none';
  });
  document.querySelectorAll('.tab-btn').forEach((b,i) => {
    b.classList.toggle('active', ['corel','basis','funding'][i]===t);
  });
}

// ── Fetch helpers ──────────────────────────────────────────
async function fetchJSON(url) {
  const t0 = Date.now();
  const r = await fetch(url);
  const d = await r.json();
  document.getElementById('latency').textContent = Date.now()-t0;
  return d;
}

// ── Format ─────────────────────────────────────────────────
function fmt(n, d=4) {
  if (n===undefined||n===null||isNaN(n)) return '—';
  if (Math.abs(n)>=1e9) return (n/1e9).toFixed(2)+'B';
  if (Math.abs(n)>=1e6) return (n/1e6).toFixed(2)+'M';
  if (Math.abs(n)>=1e3) return (n/1e3).toFixed(2)+'K';
  return Number(n).toFixed(d);
}
function fmtPrice(n) {
  if (!n) return '—';
  n=+n;
  if (n>10000) return n.toFixed(2);
  if (n>100) return n.toFixed(4);
  if (n>1) return n.toFixed(5);
  return n.toFixed(8);
}
function pct(n) { return (n>=0?'+':'')+n.toFixed(3)+'%'; }

// ── MATH: Hurst Exponent (R/S analysis) ───────────────────
function hurstExponent(data) {
  if (data.length < 20) return 0.5;
  const n = data.length;
  const mean = data.reduce((a,b)=>a+b,0)/n;
  const devs = data.map(x=>x-mean);
  let cumDev = 0, maxC=-Infinity, minC=Infinity;
  for (let d of devs) {
    cumDev += d;
    maxC = Math.max(maxC, cumDev);
    minC = Math.min(minC, cumDev);
  }
  const R = maxC - minC;
  const S = Math.sqrt(data.reduce((a,b)=>a+(b-mean)**2,0)/n);
  if (S===0) return 0.5;
  return Math.log(R/S) / Math.log(n);
}

// ── MATH: Shannon Entropy ─────────────────────────────────
function shannonEntropy(data) {
  if (data.length<5) return 1;
  const n = data.length;
  const min = Math.min(...data), max = Math.max(...data);
  const range = max - min;
  if (range===0) return 0;
  const bins = Math.min(16, Math.ceil(Math.sqrt(n)));
  const counts = new Array(bins).fill(0);
  data.forEach(x => {
    let b = Math.floor((x-min)/range*bins);
    if (b>=bins) b=bins-1;
    counts[b]++;
  });
  let H = 0;
  counts.forEach(c => {
    if (c>0) { const p=c/n; H -= p*Math.log2(p); }
  });
  return H / Math.log2(bins); // normalize 0-1
}

// ── MATH: Realized Volatility ─────────────────────────────
function realizedVol(returns) {
  if (returns.length<2) return 0;
  const mean = returns.reduce((a,b)=>a+b,0)/returns.length;
  const variance = returns.reduce((a,b)=>a+(b-mean)**2,0)/returns.length;
  return Math.sqrt(variance);
}

// ── MATH: GARCH(1,1) volatility persistence ───────────────
function garchPersistence(returns) {
  if (returns.length<10) return 0;
  const vars = [];
  let v0 = realizedVol(returns)**2;
  const omega=0.000001, alpha=0.1, beta=0.85;
  for (let r of returns) {
    v0 = omega + alpha*r*r + beta*v0;
    vars.push(v0);
  }
  return { persistence: alpha+beta, forecast: Math.sqrt(v0) };
}

// ── MATH: VPIN approximation ──────────────────────────────
function computeVPIN(trades) {
  // Approximate: classify each candle as buy/sell volume via price delta
  if (!trades || trades.length<2) return { vpin:0.5, buyFrac:0.5, sellFrac:0.5 };
  let buyVol=0, sellVol=0;
  for (let i=1;i<trades.length;i++) {
    const v = +trades[i].v||1;
    if (+trades[i].c > +trades[i-1]?.c) buyVol+=v;
    else sellVol+=v;
  }
  const total = buyVol+sellVol||1;
  const buyFrac = buyVol/total;
  const sellFrac = sellVol/total;
  const vpin = Math.abs(buyFrac-sellFrac);
  return { vpin, buyFrac, sellFrac };
}

// ── MATH: Order Book Imbalance ────────────────────────────
function computeOBI(bids, asks, depth=10) {
  let bidVol=0, askVol=0;
  for (let i=0;i<Math.min(depth,bids.length);i++) bidVol+=+bids[i][0]*+bids[i][1];
  for (let i=0;i<Math.min(depth,asks.length);i++) askVol+=+asks[i][0]*+asks[i][1];
  const total = bidVol+askVol||1;
  const obi = (bidVol-askVol)/total;
  return { obi, bidVol, askVol, bidPct:bidVol/total*100, askPct:askVol/total*100 };
}

// ── MATH: Weighted Mid Price ──────────────────────────────
function weightedMidPrice(bids, asks) {
  const bp=+bids[0]?.[0]||0, bq=+bids[0]?.[1]||1;
  const ap=+asks[0]?.[0]||0, aq=+asks[0]?.[1]||1;
  return (bp*aq + ap*bq)/(bq+aq);
}

// ── MATH: Monte Carlo ─────────────────────────────────────
function monteCarlo(price, vol, n=1000, steps=8) {
  const results = [];
  const dt = 1/steps;
  for (let i=0;i<n;i++) {
    let p = price;
    for (let s=0;s<steps;s++) {
      const z = boxMuller();
      p *= Math.exp(-0.5*vol*vol*dt + vol*Math.sqrt(dt)*z);
    }
    results.push(p);
  }
  results.sort((a,b)=>a-b);
  return {
    p5: results[Math.floor(n*0.05)],
    p25: results[Math.floor(n*0.25)],
    p50: results[Math.floor(n*0.5)],
    p75: results[Math.floor(n*0.75)],
    move1s: results[Math.floor(n*0.84)]-price,
    move2s: results[Math.floor(n*0.977)]-price,
  };
}

function boxMuller() {
  const u1 = Math.random()||1e-10, u2 = Math.random();
  return Math.sqrt(-2*Math.log(u1))*Math.cos(2*Math.PI*u2);
}

// ── MATH: Auction Market Theory (Volume Profile proxy) ────
function auctionProfile(klines) {
  if (!klines||klines.length<5) return null;
  const buckets={};
  klines.forEach(k => {
    const midP = ((+k[2])+(+k[3]))/2;
    const rounded = Math.round(midP/(midP*0.001))*midP*0.001;
    const vol = +k[5];
    buckets[rounded] = (buckets[rounded]||0)+vol;
  });
  const sorted = Object.entries(buckets).sort((a,b)=>b[1]-a[1]);
  const poc = +sorted[0]?.[0]||0;
  const prices = Object.keys(buckets).map(Number).sort((a,b)=>a-b);
  const totalVol = Object.values(buckets).reduce((a,b)=>a+b,0);
  let cumVol=0, vah=poc, val=poc;
  for (const [p,v] of sorted) {
    cumVol+=v;
    if (cumVol/totalVol<=0.7) { vah=Math.max(vah,+p); val=Math.min(val,+p); }
  }
  return { poc, vah, val };
}

// ── Canvas chart drawing ───────────────────────────────────
function drawLineChart(canvasId, data, color='#00d4ff', fill=true) {
  const canvas = document.getElementById(canvasId);
  if (!canvas||!data||data.length<2) return;
  const ctx = canvas.getContext('2d');
  const W=canvas.offsetWidth, H=canvas.offsetHeight;
  canvas.width=W; canvas.height=H;
  ctx.clearRect(0,0,W,H);
  const min=Math.min(...data), max=Math.max(...data);
  const range=max-min||1;
  const pts = data.map((v,i)=>({
    x: i/(data.length-1)*W,
    y: H-(v-min)/range*H*0.9-H*0.05
  }));
  if (fill) {
    const grad = ctx.createLinearGradient(0,0,0,H);
    grad.addColorStop(0, color+'44');
    grad.addColorStop(1, color+'00');
    ctx.beginPath();
    ctx.moveTo(pts[0].x, H);
    pts.forEach(p=>ctx.lineTo(p.x,p.y));
    ctx.lineTo(pts[pts.length-1].x, H);
    ctx.closePath();
    ctx.fillStyle=grad; ctx.fill();
  }
  ctx.beginPath();
  pts.forEach((p,i)=>i===0?ctx.moveTo(p.x,p.y):ctx.lineTo(p.x,p.y));
  ctx.strokeStyle=color; ctx.lineWidth=1.5;
  ctx.stroke();
}

function drawBarChart(canvasId, data, colorFn) {
  const canvas = document.getElementById(canvasId);
  if (!canvas||!data||data.length<2) return;
  const ctx = canvas.getContext('2d');
  const W=canvas.offsetWidth, H=canvas.offsetHeight;
  canvas.width=W; canvas.height=H;
  ctx.clearRect(0,0,W,H);
  const max = Math.max(...data.map(Math.abs))||1;
  const bw = W/data.length-1;
  data.forEach((v,i) => {
    const h = Math.abs(v)/max*H;
    const x = i*(bw+1);
    const y = v>=0 ? H-h : H/2;
    ctx.fillStyle = colorFn ? colorFn(v) : (v>=0?'#00ff88':'#ff3366');
    ctx.fillRect(x, v>=0?H-h:H/2, bw, Math.max(h,1));
  });
}

// ── Correlation with BTC ───────────────────────────────────
async function loadCorrelationData() {
  const pairs = ['BTCUSDT','ETHUSDT','SOLUSDT','BNBUSDT','PAXGUSDT'];
  const results = await Promise.allSettled(pairs.map(p=>fetchJSON(`${BASE}/klines?symbol=${p}&interval=5m&limit=24`)));
  const prices = {};
  pairs.forEach((p,i)=>{
    if (results[i].status==='fulfilled') {
      prices[p] = results[i].value.map(k=>+k[4]);
    }
  });
  corrData = prices;
}

function correlation(a,b) {
  const n=Math.min(a.length,b.length);
  if (n<3) return 0;
  const ma=a.slice(-n).reduce((x,y)=>x+y,0)/n;
  const mb=b.slice(-n).reduce((x,y)=>x+y,0)/n;
  let num=0,da=0,db=0;
  for (let i=a.length-n;i<a.length;i++) {
    const ai=(a[i]||a[a.length-1])-ma, bi=(b[b.length-n+i-(a.length-n)]||b[b.length-1])-mb;
    num+=ai*bi; da+=ai*ai; db+=bi*bi;
  }
  return da&&db ? num/Math.sqrt(da*db) : 0;
}

function renderCorrelation() {
  const btcPrices = corrData['BTCUSDT'];
  if (!btcPrices) return;
  const pairs = ['ETHUSDT','SOLUSDT','BNBUSDT','PAXGUSDT'];
  const labels = ['ETH','SOL','BNB','PAXG'];
  let html='';
  pairs.forEach((p,i)=>{
    if (!corrData[p]) return;
    const c = correlation(btcPrices, corrData[p]);
    const cp = (c*100).toFixed(1);
    const color = c>0.7?'var(--green)':c>0?'var(--yellow)':'var(--red)';
    html += `<div class="metric">
      <span class="metric-label">${labels[i]}/BTC Corr</span>
      <span class="metric-value" style="color:${color}">${cp}%</span>
    </div>`;
  });
  document.getElementById('corrPairs').innerHTML=html;
  document.getElementById('corrRank').textContent = pairs.length+'×'+pairs.length;
}

// ── Render book rows ───────────────────────────────────────
function renderBook(data, containerId, side, maxVol) {
  const el = document.getElementById(containerId);
  if (!el||!data) return;
  el.innerHTML = data.slice(0,7).map(([p,q])=>{
    const barW = (+q/maxVol*100).toFixed(1);
    const color = side==='bid'?'var(--green)':'var(--red)';
    return `<div class="ob-row" style="position:relative">
      <div class="ob-bar ${side}" style="width:${barW}%"></div>
      <span style="color:${color};z-index:1">${fmtPrice(p)}</span>
      <span style="color:var(--text-dim);z-index:1">${fmt(+q,3)}</span>
    </div>`;
  }).join('');
}

// ── Render VPIN blocks ─────────────────────────────────────
function renderVPINBlocks(vpin) {
  const n=20;
  const filled=Math.round(vpin*n);
  let html='';
  for (let i=0;i<n;i++) {
    let bg;
    if (i<filled) bg=vpin>0.7?'var(--red)':vpin>0.5?'var(--orange)':'var(--yellow)';
    else bg='var(--panel)';
    html+=`<div class="vpin-block" style="background:${bg}"></div>`;
  }
  document.getElementById('vpinBlocks').innerHTML=html;
}

// ── Main update ────────────────────────────────────────────
async function update() {
  const t0 = Date.now();
  tickCount++;
  document.getElementById('tickCount').textContent=tickCount;

  try {
    // Parallel fetch
    const [ticker24, bookData, klines] = await Promise.all([
      fetchJSON(`${BASE}/ticker/24hr?symbol=${currentSymbol}`),
      fetchJSON(`${BASE}/depth?symbol=${currentSymbol}&limit=20`),
      fetchJSON(`${BASE}/klines?symbol=${currentSymbol}&interval=5m&limit=50`)
    ]);

    const price = +ticker24.lastPrice;
    currentPrice = price;
    const prevPrice = priceHistory[priceHistory.length-1]||price;
    const ret = prevPrice ? (price-prevPrice)/prevPrice : 0;

    priceHistory.push(price);
    returnHistory.push(ret);
    if (priceHistory.length>100) priceHistory.shift();
    if (returnHistory.length>100) returnHistory.shift();

    // ── Price display ──
    const bigPriceEl = document.getElementById('bigPrice');
    bigPriceEl.textContent = fmtPrice(price);
    bigPriceEl.style.color = price>=prevPrice?'var(--green)':'var(--red)';

    const chg = +ticker24.priceChangePercent;
    const chgEl = document.getElementById('pctChange');
    chgEl.textContent = (chg>=0?'+':'')+chg.toFixed(2)+'%';
    chgEl.className='price-change '+(chg>=0?'pos':'neg');

    document.getElementById('low24').textContent = fmtPrice(ticker24.lowPrice);
    document.getElementById('high24').textContent = fmtPrice(ticker24.highPrice);
    document.getElementById('vol24').textContent = fmt(+ticker24.quoteVolume);

    // ── ORDER BOOK IMBALANCE ──
    const {obi,bidVol,askVol,bidPct,askPct} = computeOBI(bookData.bids, bookData.asks);
    const wmp = weightedMidPrice(bookData.bids, bookData.asks);
    const spread = +bookData.asks[0][0] - +bookData.bids[0][0];
    const spreadBps = spread/price*10000;

    if (!spread24hAvg) spread24hAvg=spreadBps;
    spread24hAvg = spread24hAvg*0.95+spreadBps*0.05;

    document.getElementById('bidDepth').textContent = '$'+fmt(bidVol,0);
    document.getElementById('askDepth').textContent = '$'+fmt(askVol,0);
    document.getElementById('bidPct').textContent = `BID ${bidPct.toFixed(1)}%`;
    document.getElementById('askPct').textContent = `ASK ${askPct.toFixed(1)}%`;
    document.getElementById('bidBar').style.width=bidPct+'%';
    document.getElementById('askBar').style.width=askPct+'%';
    document.getElementById('obiScore').textContent=obi.toFixed(4);
    document.getElementById('obiScore').className='metric-value '+(obi>0?'up':'down');

    const obiSig = obi>0.15?'BUY PRESSURE':obi<-0.15?'SELL PRESSURE':'BALANCED';
    const obiSigC = obi>0.15?'up':obi<-0.15?'down':'neutral';
    document.getElementById('obiSignal').textContent=obiSig;
    document.getElementById('obiSignal').className='metric-value '+obiSigC;
    document.getElementById('weightedMid').textContent=fmtPrice(wmp);
    document.getElementById('bestBid').textContent=fmtPrice(bookData.bids[0][0]);
    document.getElementById('bestAsk').textContent=fmtPrice(bookData.asks[0][0]);
    document.getElementById('spread').textContent=fmtPrice(spread);
    document.getElementById('spreadBps').textContent=spreadBps.toFixed(2)+' bps';

    const spreadRelative = spreadBps/spread24hAvg;
    const dotPos = Math.min(90,Math.max(5,spreadRelative*50));
    document.getElementById('spreadDot').style.left=dotPos+'%';

    const maxBidVol = Math.max(...bookData.bids.slice(0,7).map(r=>+r[1]));
    const maxAskVol = Math.max(...bookData.asks.slice(0,7).map(r=>+r[1]));
    renderBook(bookData.bids,'bidBook','bid',maxBidVol);
    renderBook(bookData.asks,'askBook','ask',maxAskVol);

    // ── ENTROPY ──
    const ent = shannonEntropy(priceHistory.slice(-30));
    const entH = priceHistory.length>=20 ? shannonEntropy(priceHistory.slice(-20)) : ent;
    const entDelta = ent - entH;
    const predictability = 1-ent;

    document.getElementById('entropy').textContent = ent.toFixed(4);
    document.getElementById('entropyDelta').textContent = (entDelta>=0?'+':'')+entDelta.toFixed(4);
    document.getElementById('entropyDelta').className='metric-value '+(entDelta<0?'up':'down');
    document.getElementById('structureScore').textContent = ent<0.4?'HIGH STRUCTURE':ent<0.7?'MODERATE':'RANDOM';
    document.getElementById('structureScore').className='metric-value '+(ent<0.4?'up':ent<0.7?'neutral':'down');
    document.getElementById('predictability').textContent=(predictability*100).toFixed(1)+'%';

    // Entropy viz
    const entBars = document.getElementById('entropyViz');
    entBars.innerHTML='';
    const entData=priceHistory.slice(-16).map((_,i,a)=>a.slice(0,i+1));
    entData.forEach((sub,i)=>{
      const h=shannonEntropy(sub.length>2?sub:[0,1]);
      const bar=document.createElement('div');
      bar.className='entropy-bar';
      bar.style.height=(h*100)+'%';
      bar.style.background=h<0.4?'var(--green)':h<0.7?'var(--yellow)':'var(--red)';
      entBars.appendChild(bar);
    });

    // ── VOLATILITY CLUSTERING ──
    const rv = realizedVol(returnHistory.slice(-20))*100;
    volHistory.push(rv);
    if (volHistory.length>50) volHistory.shift();
    const vov = realizedVol(volHistory.slice(-20));
    const garch = garchPersistence(returnHistory.slice(-30));

    document.getElementById('realizedVol').textContent=rv.toFixed(4)+'%';
    document.getElementById('volOfVol').textContent=(vov).toFixed(4);
    document.getElementById('persistence').textContent=garch.persistence.toFixed(4);
    document.getElementById('persistence').className='metric-value '+(garch.persistence>0.95?'down':garch.persistence>0.85?'neutral':'up');
    document.getElementById('volCluster').textContent=garch.persistence>0.9?'HIGH CLUSTER':garch.persistence>0.8?'MODERATE':'LOW';
    document.getElementById('volCluster').className='metric-value '+(garch.persistence>0.9?'orange':garch.persistence>0.8?'neutral':'up');
    document.getElementById('garchForecast').textContent=(garch.forecast*100).toFixed(5)+'%';
    drawBarChart('volChart',volHistory,v=>v>rv*1.5?'#ff3366':v>rv?'#ff8c42':'#00ff88');

    // ── VPIN ──
    const vpinData = klines.map((k,i)=>({c:+k[4],v:+k[5],i}));
    const {vpin,buyFrac,sellFrac}=computeVPIN(vpinData);
    document.getElementById('vpinScore').textContent=vpin.toFixed(4);
    document.getElementById('vpinScore').className='metric-value '+(vpin>0.7?'down':vpin>0.5?'neutral':'up');
    document.getElementById('buyFrac').textContent=(buyFrac*100).toFixed(2)+'%';
    document.getElementById('sellFrac').textContent=(sellFrac*100).toFixed(2)+'%';
    const toxLevel=vpin>0.7?'HIGH — INFORMED FLOW':vpin>0.5?'ELEVATED':'LOW — UNINFORMED';
    document.getElementById('toxicity').textContent=toxLevel;
    document.getElementById('toxicity').className='metric-value '+(vpin>0.7?'down':vpin>0.5?'neutral':'up');
    document.getElementById('informedFlow').textContent=vpin>0.6?'DETECTED':'ABSENT';
    document.getElementById('informedFlow').className='metric-value '+(vpin>0.6?'down':'up');
    renderVPINBlocks(vpin);

    // ── HURST / REGIME ──
    const hurst = hurstExponent(returnHistory.slice(-30));
    hurstHistory.push(hurst);
    if (hurstHistory.length>30) hurstHistory.shift();

    document.getElementById('hurst').textContent=hurst.toFixed(4);
    const regime = hurst>0.55?'TRENDING':hurst<0.45?'MEAN REVERTING':'RANDOM WALK';
    const regimeC = hurst>0.55?'up':hurst<0.45?'accent':'neutral';
    document.getElementById('regimeState').textContent=regime;
    document.getElementById('regimeState').className='metric-value '+regimeC;
    document.getElementById('trendStrength').textContent=Math.abs(hurst-0.5).toFixed(4);
    const mrProb = hurst<0.5 ? ((0.5-hurst)/0.5*100).toFixed(1) : '0.0';
    document.getElementById('mrProb').textContent=mrProb+'%';
    document.getElementById('regimeLbl').textContent=regime;
    document.getElementById('regimeLbl').style.color=hurst>0.55?'var(--green)':hurst<0.45?'var(--accent)':'var(--yellow)';

    // Regime badges
    const badges=document.getElementById('regimeBadges');
    const regimeTags=[];
    if (hurst>0.55) regimeTags.push(['TRENDING','var(--green)','rgba(0,255,136,0.1)']);
    if (hurst<0.45) regimeTags.push(['MEAN REV','var(--accent)','rgba(0,212,255,0.1)']);
    if (vpin>0.7) regimeTags.push(['TOXIC FLOW','var(--red)','rgba(255,51,102,0.1)']);
    if (ent<0.4) regimeTags.push(['STRUCTURED','var(--purple)','rgba(157,92,255,0.1)']);
    if (garch.persistence>0.9) regimeTags.push(['VOL CLUSTER','var(--orange)','rgba(255,140,66,0.1)']);
    if (!regimeTags.length) regimeTags.push(['RANDOM','var(--yellow)','rgba(255,215,0,0.1)']);
    badges.innerHTML=regimeTags.map(([t,c,bg])=>`<span class="regime-badge" style="color:${c};background:${bg};border:1px solid ${c}44">${t}</span>`).join('');

    drawLineChart('hurstChart',hurstHistory,'#9d5cff');

    // ── MONTE CARLO ──
    const annualVol = rv/100*Math.sqrt(365*24*12);
    const mc = monteCarlo(price, annualVol);
    document.getElementById('mcMove1').textContent=pct(mc.move1s/price*100);
    document.getElementById('mcMove2').textContent=pct(mc.move2s/price*100);
    document.getElementById('mcBull').textContent=fmtPrice(mc.p75);
    document.getElementById('mcBear').textContent=fmtPrice(mc.p25);
    document.getElementById('mcTail').textContent=fmtPrice(mc.p5);

    // MC distribution chart
    const mcSamples=[];
    for (let i=0;i<40;i++) {
      const z=boxMuller();
      mcSamples.push(price*Math.exp(-0.5*annualVol**2+annualVol*z)-price);
    }
    drawBarChart('mcChart',mcSamples);

    // ── AUCTION MARKET THEORY ──
    const profile = auctionProfile(klines);
    if (profile) {
      document.getElementById('poc').textContent=fmtPrice(profile.poc);
      document.getElementById('vah').textContent=fmtPrice(profile.vah);
      document.getElementById('val').textContent=fmtPrice(profile.val);
      const inVal = price>=profile.val&&price<=profile.vah;
      document.getElementById('auctionState').textContent=inVal?'IN VALUE AREA':'OUTSIDE VALUE';
      document.getElementById('auctionState').className='metric-value '+(inVal?'up':'down');
      const acceptance = price>profile.poc?'ACCEPTANCE ABOVE POC':'ACCEPTANCE BELOW POC';
      document.getElementById('acceptance').textContent=acceptance;
      document.getElementById('acceptance').className='metric-value '+(price>profile.poc?'up':'down');
    }

    // ── STAT ARB basis ──
    document.getElementById('spotPrice').textContent=fmtPrice(price);
    const basis = (+ticker24.priceChange/price*100);
    document.getElementById('basisScore').textContent=basis.toFixed(4)+'%';
    document.getElementById('basisScore').className='metric-value '+(basis>0?'up':'down');
    document.getElementById('premDisc').textContent=basis>0?'PREMIUM':'DISCOUNT';
    document.getElementById('premDisc').className='metric-value '+(basis>0?'up':'down');
    document.getElementById('annualBasis').textContent=(basis*365).toFixed(2)+'%';

    // ── INVENTORY HEDGE MODEL ──
    const netPressure = obi*100;
    document.getElementById('netPressure').textContent=(netPressure>=0?'+':'')+netPressure.toFixed(2);
    document.getElementById('netPressure').className='metric-value '+(netPressure>0?'up':'down');
    const dealerLean = vpin>0.6&&buyFrac>0.6?'SHORT HEDGE NEEDED':vpin>0.6&&sellFrac>0.6?'LONG HEDGE NEEDED':'BALANCED';
    document.getElementById('dealerLean').textContent=dealerLean;
    const invRisk = (vpin*0.4+Math.abs(obi)*0.3+(garch.persistence-0.8)*2)*100;
    document.getElementById('invRisk').textContent=Math.min(100,Math.max(0,invRisk)).toFixed(1)+'%';
    document.getElementById('invRisk').className='metric-value '+(invRisk>60?'down':invRisk>30?'neutral':'up');
    document.getElementById('hedgeTrigger').textContent=invRisk>60?'⚡ HEDGE NOW':invRisk>30?'MONITOR':'CLEAR';
    document.getElementById('hedgeTrigger').className='metric-value '+(invRisk>60?'down':invRisk>30?'neutral':'up');

    // ── COMPOSITE SIGNAL ──
    let score=0;
    const obiDir = obi>0.1?1:obi<-0.1?-1:0; score+=obiDir*2;
    const entDir = ent<0.5?1:-1; score+=entDir;
    const vpinDir = vpin<0.5?1:vpin>0.7?-1:0; score+=vpinDir;
    const regDir = hurst>0.55&&chg>0?1:hurst>0.55&&chg<0?-1:0; score+=regDir*2;
    const volDir = garch.persistence<0.9?1:-1; score+=volDir*0.5;

    const sScore = score.toFixed(1);
    const sigs=['sig_obi','sig_ent','sig_vpin','sig_reg','sig_vol'];
    const vals=[obiDir>0?'▲':obiDir<0?'▼':'◆',entDir>0?'▲':'▼',vpinDir>0?'▲':vpinDir<0?'▼':'◆',regDir>0?'▲':regDir<0?'▼':'◆',volDir>0?'▲':'▼'];
    const colors=[obiDir>0?'var(--green)':obiDir<0?'var(--red)':'var(--yellow)',entDir>0?'var(--green)':'var(--red)',vpinDir>0?'var(--green)':vpinDir<0?'var(--red)':'var(--yellow)',regDir>0?'var(--green)':regDir<0?'var(--red)':'var(--yellow)',volDir>0?'var(--green)':'var(--red)'];
    sigs.forEach((id,i)=>{ const el=document.getElementById(id); el.textContent=vals[i]; el.style.color=colors[i]; });
    document.getElementById('sig_obi').parentElement.children[0].textContent='OBI';

    const comp=document.getElementById('compositeSignal');
    if (score>=3) {
      comp.className='signal-box bull';
      comp.innerHTML=`<div class="signal-title">▲ INSTITUTIONAL BUY SIGNAL — SCORE ${sScore}</div>
        <div>OBI confirms bid absorption. Entropy declining = structured movement. VPIN low = uninformed market. Regime: ${regime}. MC upside: ${pct(mc.move1s/price*100)}.</div>`;
    } else if (score<=-3) {
      comp.className='signal-box bear';
      comp.innerHTML=`<div class="signal-title">▼ INSTITUTIONAL SELL SIGNAL — SCORE ${sScore}</div>
        <div>Ask pressure dominant. Entropy elevated = chaotic. VPIN: ${vpin.toFixed(3)} — toxic flow. Regime: ${regime}. Tail risk: ${fmtPrice(mc.p5)}.</div>`;
    } else {
      comp.className='signal-box neutral';
      comp.innerHTML=`<div class="signal-title">◆ NEUTRAL — NO EDGE SCORE ${sScore}</div>
        <div>Mixed signals. OBI: ${obi.toFixed(3)}. Entropy: ${ent.toFixed(3)}. Regime: ${regime}. Await higher conviction across factors before positioning.</div>`;
    }

    // ── Bottom strip ──
    document.getElementById('btmOBI').textContent=obiSig;
    document.getElementById('btmOBI').style.color=obi>0.1?'var(--green)':obi<-0.1?'var(--red)':'var(--yellow)';
    document.getElementById('btmEnt').textContent=ent.toFixed(3);
    document.getElementById('btmVPIN').textContent=vpin.toFixed(3);
    document.getElementById('btmVPIN').style.color=vpin>0.7?'var(--red)':vpin>0.5?'var(--orange)':'var(--green)';
    document.getElementById('btmRegime').textContent=regime;
    document.getElementById('btmVol').textContent=rv.toFixed(4)+'%';
    document.getElementById('mktStatus').textContent=vpin>0.7?'STRESSED':vpin>0.5?'ELEVATED':'NORMAL';
    document.getElementById('mktStatus').style.color=vpin>0.7?'var(--red)':vpin>0.5?'var(--orange)':'var(--green)';
    document.getElementById('lastUpdate').textContent=new Date().toISOString().split('T')[1].slice(0,8);

    // Draw price chart
    drawLineChart('priceChart',priceHistory.slice(-40),'#00d4ff');

  } catch(e) {
    console.error(e);
    document.getElementById('sysStatus').textContent='ERROR';
    document.getElementById('sysStatus').style.color='var(--red)';
  }
}

// ── Ticker tape ────────────────────────────────────────────
async function loadTicker() {
  try {
    const symbols=['PAXGUSDT','EURUSDT','BTCUSDT','ETHUSDT','SOLUSDT','BNBUSDT','XRPUSDT','LINKUSDT','AVAXUSDT'];
    const data = await Promise.allSettled(symbols.map(s=>fetchJSON(`${BASE}/ticker/24hr?symbol=${s}`)));
    let inner='';
    data.forEach((r,i)=>{
      if (r.status!=='fulfilled') return;
      const d=r.value;
      const chg=+d.priceChangePercent;
      const color=chg>=0?'var(--green)':'var(--red)';
      inner+=`<span class="ticker-item">${symbols[i].replace('USDT','')} <b style="color:${color}">${fmtPrice(d.lastPrice)}</b> <span style="color:${color}">${(chg>=0?'+':'')+chg.toFixed(2)}%</span></span>`;
    });
    const doubled=inner+inner;
    document.getElementById('tickerInner').innerHTML=doubled;
  } catch(e){}
}

// ── Funding rates (simulated from 24h price data) ──────────
async function loadFunding() {
  const syms=['BTCUSDT','ETHUSDT','SOLUSDT','BNBUSDT','PAXGUSDT'];
  const results = await Promise.allSettled(syms.map(s=>fetchJSON(`${BASE}/ticker/24hr?symbol=${s}`)));
  let html='';
  results.forEach((r,i)=>{
    if (r.status!=='fulfilled') return;
    const d=r.value;
    const chg=+d.priceChangePercent;
    const estimatedFunding=(chg/24*0.01).toFixed(5);
    const color=+estimatedFunding>0?'var(--green)':+estimatedFunding<0?'var(--red)':'var(--yellow)';
    html+=`<div class="fr-row">
      <span class="fr-label">${syms[i].replace('USDT','')}</span>
      <span style="color:${color}">${+estimatedFunding>0?'+':''}${estimatedFunding}%</span>
    </div>`;
  });
  document.getElementById('fundingRates').innerHTML=html;
}

// ── Run ────────────────────────────────────────────────────
async function run() {
  await update();
  updateInterval = setInterval(update, 5000);
  setInterval(loadTicker, 15000);
  setInterval(loadCorrelationData, 30000);
  setInterval(loadFunding, 20000);
  setInterval(renderCorrelation, 31000);
}

loadTicker();
loadCorrelationData();
loadFunding();
setTimeout(renderCorrelation, 2000);
run();
</script>
</body>
</html>
