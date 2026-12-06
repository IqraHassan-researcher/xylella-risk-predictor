# xylella-risk-predictor.
<title>Xylella Risk Predictor</title>
<meta name="claude:viewport-fit-sides" content="cover">
<style>
/* layout concept: a weathered field-notebook ledger — hero as a cracked-bark banner,
   predictor as a two-column instrument panel (dials left, readout right), stacking on phone */
:root{
  --bg:#f3ede1;
  --bg-alt:#e8dec9;
  --ink:#2c2417;
  --ink-soft:#5c5240;
  --olive:#5b6b3b;
  --olive-dark:#3c4826;
  --rust:#a6552c;
  --line:#c9bb9d;
  --card:#faf6ec;
  --low:#5b7a3a;
  --med:#b5852f;
  --high:#9c3b2b;
  color-scheme: light;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#1c1912;
    --bg-alt:#272117;
    --ink:#ece4d2;
    --ink-soft:#bcae91;
    --olive:#8ea35f;
    --olive-dark:#aebf86;
    --rust:#d08458;
    --line:#4a4030;
    --card:#241f16;
    --low:#7fa059;
    --med:#d1a04a;
    --high:#d2695a;
    color-scheme: dark;
  }
}
:root[data-theme="dark"]{
  --bg:#1c1912;
  --bg-alt:#272117;
  --ink:#ece4d2;
  --ink-soft:#bcae91;
  --olive:#8ea35f;
  --olive-dark:#aebf86;
  --rust:#d08458;
  --line:#4a4030;
  --card:#241f16;
  --low:#7fa059;
  --med:#d1a04a;
  --high:#d2695a;
  color-scheme: dark;
}

*{box-sizing:border-box;}
body{
  margin:0;
  background:var(--bg);
  color:var(--ink);
  font-family:'Source Serif 4', Georgia, 'Times New Roman', serif;
  line-height:1.5;
}
.wrap{
  max-width:880px;
  margin:0 auto;
  padding-left:max(16px, env(safe-area-inset-left,0px));
  padding-right:max(16px, env(safe-area-inset-right,0px));
}
h1,h2,h3{font-family:'Fraunces', Georgia, serif; font-weight:700; text-wrap:balance; margin:0;}
.eyebrow{
  font-family:'JetBrains Mono', ui-monospace, monospace;
  font-size:0.72rem;
  letter-spacing:0.14em;
  text-transform:uppercase;
  color:var(--rust);
}
.mono{font-family:'JetBrains Mono', ui-monospace, monospace;}

/* hero */
.hero{
  background:
    repeating-linear-gradient(135deg, color-mix(in srgb, var(--olive-dark) 10%, transparent) 0px, transparent 2px, transparent 40px),
    linear-gradient(180deg, var(--bg-alt), var(--bg));
  border-bottom:1px solid var(--line);
  padding-block:clamp(36px,6vw,64px) 40px;
}
.hero h1{font-size:clamp(1.9rem,4.4vw,3rem); color:var(--ink); margin-top:10px;}
.hero p{max-width:62ch; color:var(--ink-soft); font-size:1.05rem;}
.stat-row{
  display:flex; flex-wrap:wrap; gap:14px;
  margin-top:26px;
}
.stat{
  background:var(--card);
  border:1px solid var(--line);
  border-radius:3px;
  padding:12px 16px;
  min-width:160px;
  flex:1 1 180px;
}
.stat b{
  display:block; font-family:'Fraunces',serif; font-size:1.5rem; color:var(--olive-dark);
}
.stat span{font-size:0.8rem; color:var(--ink-soft);}

/* predictor */
.panel{
  padding-block:40px 20px;
}
.panel h2{font-size:1.5rem; margin-bottom:4px;}
.panel .sub{color:var(--ink-soft); font-size:0.95rem; margin-bottom:28px;}

.grid{
  display:grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap:28px;
  align-items:start;
}
@media (max-width:760px){
  .grid{grid-template-columns:1fr;}
}

.controls{
  background:var(--card);
  border:1px solid var(--line);
  border-radius:4px;
  padding:22px;
  display:flex;
  flex-direction:column;
  gap:20px;
  min-width:0;
}
.field{display:flex; flex-direction:column; gap:6px; min-width:0;}
.field label{
  display:flex; justify-content:space-between; align-items:baseline;
  font-size:0.85rem; color:var(--ink);
}
.field label .val{font-family:'JetBrains Mono',monospace; color:var(--olive-dark); font-variant-numeric:tabular-nums;}
.field small{color:var(--ink-soft); font-size:0.72rem;}
input[type="range"]{
  width:100%;
  accent-color:var(--olive);
  height:20px;
  cursor:pointer;
}

.readout{
  display:flex; flex-direction:column; gap:16px; min-width:0;
}
.badge-card{
  background:var(--card);
  border:1px solid var(--line);
  border-radius:4px;
  padding:22px;
  text-align:center;
}
.score{
  font-family:'Fraunces',serif;
  font-size:3.2rem;
  font-variant-numeric:tabular-nums;
  margin:4px 0;
}
.badge{
  display:inline-block;
  font-family:'JetBrains Mono',monospace;
  font-size:0.78rem;
  letter-spacing:0.08em;
  text-transform:uppercase;
  padding:5px 14px;
  border-radius:999px;
  color:#fff;
}
.badge.low{background:var(--low);}
.badge.med{background:var(--med);}
.badge.high{background:var(--high);}
.badge-card .caption{color:var(--ink-soft); font-size:0.82rem; margin-top:10px;}

.chart-card{
  background:var(--card);
  border:1px solid var(--line);
  border-radius:4px;
  padding:18px 18px 10px;
  min-width:0;
}
.chart-card h3{font-size:0.95rem; margin-bottom:2px;}
.chart-card .caption{color:var(--ink-soft); font-size:0.78rem; margin-bottom:8px;}
svg.chart{width:100%; height:auto; display:block; overflow:visible;}
.chart text{font-family:'JetBrains Mono',monospace; font-size:9px; fill:var(--ink-soft);}
.axis-line{stroke:var(--line); stroke-width:1;}
.risk-curve{fill:none; stroke:var(--rust); stroke-width:2.2;}
.risk-fill{fill:color-mix(in srgb, var(--rust) 16%, transparent);}
.marker{fill:var(--olive-dark); stroke:var(--card); stroke-width:1.5;}

.map-card{
  background:var(--card);
  border:1px solid var(--line);
  border-radius:4px;
  padding:18px 18px 16px;
  margin-bottom:28px;
  min-width:0;
}
.map-head{
  display:flex; justify-content:space-between; align-items:flex-start; gap:12px; flex-wrap:wrap;
  margin-bottom:10px;
}
.map-head h3{font-size:0.95rem; margin-bottom:2px;}
.map-head .caption{color:var(--ink-soft); font-size:0.78rem;}
.view-toggle{
  display:flex; border:1px solid var(--line); border-radius:999px; overflow:hidden; flex:0 0 auto;
}
.view-toggle button{
  font-family:'JetBrains Mono',monospace;
  font-size:0.72rem;
  letter-spacing:0.04em;
  text-transform:uppercase;
  border:none;
  background:transparent;
  color:var(--ink-soft);
  padding:7px 14px;
  cursor:pointer;
}
.view-toggle button.active{background:var(--olive); color:#fff;}
.locate-row{display:flex; gap:10px; align-items:center; flex-wrap:wrap; margin-bottom:12px;}
.locate-btn{
  font-family:'JetBrains Mono',monospace;
  font-size:0.75rem;
  letter-spacing:0.03em;
  background:var(--rust);
  color:#fff;
  border:none;
  border-radius:3px;
  padding:9px 16px;
  cursor:pointer;
}
.locate-btn:disabled{opacity:0.6; cursor:default;}
.locate-status{font-size:0.78rem; color:var(--ink-soft);}
.map-frame{
  position:relative;
  border-radius:3px;
  overflow:hidden;
  border:1px solid var(--line);
  background:#0e1709;
}
.sat-img{
  position:absolute;
  inset:0;
  width:100%;
  height:100%;
  object-fit:cover;
  display:none;
}
svg.region-map{width:100%; height:auto; display:block; position:relative; z-index:1;}
.map-src-note{font-size:0.68rem; color:var(--ink-soft); margin-top:6px;}

.infect-card{
  background:var(--card);
  border:1px solid var(--line);
  border-radius:4px;
  padding:18px;
  margin-top:16px;
  display:flex;
  gap:18px;
  flex-wrap:wrap;
}
.infect-card svg{flex:0 0 150px; width:150px; height:150px;}
.infect-card .infect-text{flex:1 1 220px; min-width:0;}
.infect-card h4{font-size:0.9rem; margin-bottom:6px;}
.infect-card p{font-size:0.82rem; color:var(--ink-soft); margin:0;}

/* dashboard */
.dash-summary{
  display:flex; flex-wrap:wrap; gap:14px;
  margin-bottom:28px;
}
.dash-summary .stat{flex:1 1 150px;}

.zone-grid{
  display:grid;
  grid-template-columns:repeat(auto-fill, minmax(230px,1fr));
  gap:16px;
  margin-top:10px;
}
.zone-card{
  background:var(--card);
  border:1px solid var(--line);
  border-radius:4px;
  padding:16px;
  display:flex;
  flex-direction:column;
  gap:10px;
  min-width:0;
  cursor:pointer;
  transition:border-color 0.15s;
}
.zone-card:hover, .zone-card.selected{border-color:var(--olive);}
.zone-card .zc-top{display:flex; justify-content:space-between; align-items:flex-start; gap:8px;}
.zone-card h4{font-family:'Fraunces',serif; font-size:1.05rem; margin:0;}
.zone-card .zc-sub{font-size:0.72rem; color:var(--ink-soft);}
.zone-badge{
  font-family:'JetBrains Mono',monospace;
  font-size:0.68rem;
  letter-spacing:0.05em;
  text-transform:uppercase;
  padding:3px 9px;
  border-radius:999px;
  color:#fff;
  flex:0 0 auto;
}
.zone-badge.low{background:var(--low);}
.zone-badge.med{background:var(--med);}
.zone-badge.high{background:var(--high);}
.zc-metrics{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:8px 12px;
}
.zc-metric{min-width:0;}
.zc-metric .lab{font-size:0.68rem; text-transform:uppercase; letter-spacing:0.05em; color:var(--ink-soft);}
.zc-metric .v{font-family:'JetBrains Mono',monospace; font-size:0.92rem; color:var(--ink); font-variant-numeric:tabular-nums;}
.zc-bar{height:5px; border-radius:3px; background:var(--line); overflow:hidden; margin-top:2px;}
.zc-bar .fill{height:100%; border-radius:3px;}

.dash-map-wrap{
  display:grid;
  grid-template-columns:1fr 1.3fr;
  gap:24px;
  align-items:start;
}
@media (max-width:760px){ .dash-map-wrap{grid-template-columns:1fr;} }
.legend{
  display:flex; gap:16px; flex-wrap:wrap;
  margin-top:10px;
  font-size:0.76rem;
  color:var(--ink-soft);
}
.legend .dot{display:inline-block; width:9px; height:9px; border-radius:50%; margin-right:5px; vertical-align:middle;}

.formula{
  background:var(--card);
  border:1px solid var(--line);
  border-radius:4px;
  padding:16px 20px;
  font-family:'JetBrains Mono',monospace;
  font-size:0.78rem;
  color:var(--ink-soft);
  overflow-x:auto;
  white-space:pre;
}

/* honesty note */
.note{
  margin-block:40px 56px;
  padding:22px;
  border-left:3px solid var(--rust);
  background:var(--bg-alt);
  border-radius:0 4px 4px 0;
}
.note h3{font-size:1rem; margin-bottom:8px;}
.note p{color:var(--ink-soft); font-size:0.9rem; margin:0 0 10px;}
.note ul{margin:0; padding-left:20px; color:var(--ink-soft); font-size:0.88rem;}
.note li{margin-bottom:4px;}

footer{
  padding-block:20px 40px;
  color:var(--ink-soft);
  font-size:0.75rem;
  border-top:1px solid var(--line);
}
</style>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400..700&family=Source+Serif+4:opsz,wght@8..60,400;8..60,600&family=JetBrains+Mono:wght@400;500&display=swap">

<section class="hero">
  <div class="wrap">
    <div class="eyebrow">Plant health · vector-borne bacterial disease</div>
    <h1>Xylella fastidiosa spread risk<br>in olive groves</h1>
    <p><em>Xylella fastidiosa</em> is a bacterium that clogs a tree's water-conducting vessels, causing Olive Quick Decline Syndrome. Since its 2013 detection in Puglia, Italy, it has killed or severely damaged an estimated 21 million olive trees and pushed regional olive oil output down by more than 65%. It spreads locally on the wings of the meadow spittlebug (<em>Philaenus spumarius</em>) and over longer distances in infected planting material, with no cure once a tree is infected.</p>
    <div class="stat-row">
      <div class="stat"><b>~21M</b><span>olive trees affected, Puglia region</span></div>
      <div class="stat"><b>&minus;65%</b><span>regional olive oil production, 2013&ndash;2022</span></div>
      <div class="stat"><b>&minus;4.5&deg;C</b><span>winter minimum lethal to the bacterium (EFSA)</span></div>
    </div>
  </div>
</section>

<section class="panel">
  <div class="wrap">
    <h2>Regional risk dashboard</h2>
    <p class="sub">Six zones across the Salento peninsula, scored with the same model below &mdash; area, land cover, humidity and risk at a glance.</p>

    <div class="dash-summary" id="dashSummary"></div>

    <div class="dash-map-wrap">
      <div>
        <div class="map-frame" style="margin-bottom:6px;">
          <img class="sat-img" id="satImgDash" alt="NASA satellite imagery of the Salento peninsula">
          <svg class="region-map" id="dashMap" viewBox="0 0 400 520"></svg>
        </div>
        <p class="map-src-note" id="dashMapNote">Map view: illustrated, approximate positions only.</p>
        <div class="view-toggle" style="margin-top:8px;">
          <button type="button" id="dashViewMapBtn" class="active">Map</button>
          <button type="button" id="dashViewSatBtn">Satellite</button>
        </div>
        <div class="legend" style="margin-top:10px;">
          <span><span class="dot" style="background:var(--low)"></span>Low risk zone</span>
          <span><span class="dot" style="background:var(--med)"></span>Medium risk zone</span>
          <span><span class="dot" style="background:var(--high)"></span>High risk zone</span>
        </div>
      </div>
      <div class="zone-grid" id="zoneGrid"></div>
    </div>
  </div>
</section>

<section class="panel">
  <div class="wrap">
    <h2>Estimate local spread risk</h2>
    <p class="sub">Move the sliders to describe a grove's site conditions. The score below updates live.</p>

    <div class="map-card">
      <div class="map-head">
        <div>
          <h3>Locate the grove</h3>
          <p class="caption">Zoomed to the Salento peninsula, the original 2013 infected zone. Satellite view loads real NASA imagery when online.</p>
        </div>
        <div class="view-toggle">
          <button type="button" id="viewMapBtn" class="active">Map</button>
          <button type="button" id="viewSatBtn">Satellite</button>
        </div>
      </div>
      <div class="locate-row">
        <button type="button" class="locate-btn" id="locateBtn">Detect my location</button>
        <span class="locate-status" id="locateStatus">Or drag the distance slider below manually.</span>
      </div>
      <div class="map-frame">
        <img class="sat-img" id="satImg" alt="NASA satellite imagery of the Salento peninsula">
        <svg class="region-map" id="regionMap" viewBox="0 0 400 520"></svg>
      </div>
      <p class="map-src-note" id="mapSrcNote">Map view: illustrated, approximate positions only.</p>
      <div class="legend">
        <span><span class="dot" style="background:var(--high)"></span>Known outbreak town (2013 infected zone)</span>
        <span><span class="dot" style="background:var(--olive-dark)"></span>Your grove (detected)</span>
      </div>
    </div>

    <div class="infect-card">
      <div class="infect-text">
        <h4>What leaf scorch looks like</h4>
        <p>Infected olive trees show progressive leaf scorching and bronzing starting at branch tips, followed by twig dieback and canopy thinning &mdash; the visible signs of Olive Quick Decline Syndrome. No freely-licensed photo could be verified for use here, so none is embedded. Field diagnosis requires lab confirmation (PCR/ELISA testing), not visual inspection alone.</p>
        <p style="margin-top:10px;">Real, source-credited photographs:
          <a href="https://gd.eppo.int/taxon/XYLEFA/photos" target="_blank" rel="noopener">EPPO Global Database photo gallery</a> &middot;
          <a href="https://www.eurekalert.org/multimedia/616319" target="_blank" rel="noopener">EurekAlert, olive field in Gallipoli, Italy</a>
        </p>
      </div>
    </div>

    <div class="grid">
      <div class="controls">
        <div class="field">
          <label for="dist">Distance from nearest known outbreak <span class="val" id="distVal">500 m</span></label>
          <input type="range" id="dist" min="0" max="20000" step="50" value="500">
          <small>Vector-driven spread is typically local; risk decays sharply beyond ~1&ndash;2 km per EFSA epidemiological models.</small>
        </div>
        <div class="field">
          <label for="winter">Average winter minimum temperature <span class="val" id="winterVal">6.0&deg;C</span></label>
          <input type="range" id="winter" min="-10" max="15" step="0.5" value="6">
          <small>Bacterial populations collapse below about &minus;4.5&deg;C to &minus;4.1&deg;C (Bodino et al., 2020); risk rises sharply above 0&deg;C.</small>
        </div>
        <div class="field">
          <label for="summer">Average summer temperature <span class="val" id="summerVal">28&deg;C</span></label>
          <input type="range" id="summer" min="15" max="40" step="0.5" value="28">
          <small>Bacterial multiplication is fastest between roughly 25&deg;C and 32&deg;C; growth slows outside that band.</small>
        </div>
        <div class="field">
          <label for="humidity">Relative humidity <span class="val" id="humidityVal">55%</span></label>
          <input type="range" id="humidity" min="20" max="95" step="1" value="55">
          <small>Moderate humidity favors spittlebug nymph survival in spring ground vegetation.</small>
        </div>
        <div class="field">
          <label for="veg">Ground vegetation cover near trees <span class="val" id="vegVal">40%</span></label>
          <input type="range" id="veg" min="0" max="100" step="5" value="40">
          <small>Dense spontaneous vegetation hosts spittlebug nymphs over winter &mdash; a key control-management lever.</small>
        </div>
        <div class="field">
          <label for="wind">Prevailing wind speed <span class="val" id="windVal">8 km/h</span></label>
          <input type="range" id="wind" min="0" max="40" step="1" value="8">
          <small>Light wind (5&ndash;15 km/h) aids adult spittlebug short hops; strong wind suppresses flight activity.</small>
        </div>
      </div>

      <div class="readout">
        <div class="badge-card">
          <div class="eyebrow">Estimated risk</div>
          <div class="score" id="scoreNum">&mdash;%</div>
          <span class="badge" id="badge">&mdash;</span>
          <p class="caption" id="badgeCaption"></p>
        </div>
        <div class="chart-card">
          <h3>Risk vs. distance from outbreak</h3>
          <p class="caption">Other factors held at current slider values &middot; your site marked</p>
          <svg class="chart" id="distChart" viewBox="0 0 320 180"></svg>
        </div>
      </div>
    </div>

    <h3 style="margin-top:34px; font-size:1rem;">The formula behind the score</h3>
    <p class="sub" style="margin-bottom:10px;">A logistic (sigmoid) model combining four weighted, literature-grounded factors:</p>
    <div class="formula" id="formulaBox"></div>
  </div>
</section>

<section class="panel">
  <div class="wrap">
    <h2>How the outbreak has reshaped the land</h2>
    <p class="sub">Beyond individual trees, the epidemic has measurable effects on land use and local climate across Puglia.</p>
    <div class="stat-row">
      <div class="stat"><b>8,000 ha</b><span>olive trees affected in the initial 2013 outbreak (EFSA)</span></div>
      <div class="stat"><b>&ge;5 km</b><span>minimum buffer zone required around the infected zone under EU Reg. 2020/1201</span></div>
      <div class="stat"><b>105 plants</b><span>confirmed infected in 2021 EPPO monitoring of the demarcated area (17 in the buffer zone)</span></div>
      <div class="stat"><b>2024</b><span>new detection at Triggiano, Bari &mdash; outside the demarcated zone, confirming continued northward spread</span></div>
    </div>
    <p class="sub" style="margin-top:18px;">Loss of olive canopy also removes shading and transpiration cooling over the affected land, and bare, dead-root groves are more exposed to topsoil erosion in heavy rain &mdash; both are documented ecological consequences of large-scale tree die-off, though site-specific measurements for Puglia were not found in this search.</p>
    <p class="sub" style="margin-top:6px;">Sources:
      <a href="https://www.efsa.europa.eu/en/press/news/131126" target="_blank" rel="noopener">EFSA, 2013</a> &middot;
      <a href="https://eur-lex.europa.eu/eli/reg_impl/2020/1201/2024-06-05" target="_blank" rel="noopener">EU Implementing Regulation 2020/1201</a> &middot;
      <a href="https://gd.eppo.int/reporting/article-7788" target="_blank" rel="noopener">EPPO Global Database reporting</a>
    </p>
  </div>
</section>

<section class="wrap">
  <div class="note">
    <h3>What this is &mdash; and isn't</h3>
    <p>This is a simplified, transparent stand-in for a real predictive model, not a validated scientific tool. It encodes published thresholds (EFSA's Xylella risk assessments, Bodino et al. 2020 on cold-induced bacterial mortality) into one illustrative logistic function with hand-set weights. A production model would be trained on labeled outbreak data and continuously updated, and would draw on:</p>
    <ul>
      <li><strong>Satellite &amp; remote sensing</strong> &mdash; Sentinel-2/Landsat NDVI and canopy-stress indices to detect declining trees early</li>
      <li><strong>Climate records</strong> &mdash; ECMWF/Copernicus daily temperature, humidity and wind reanalysis for vector-activity modeling</li>
      <li><strong>Government &amp; scientific surveillance</strong> &mdash; EFSA and EPPO outbreak registries, regional phytosanitary inspection logs, confirmed-case GPS coordinates</li>
      <li><strong>Vector monitoring networks</strong> &mdash; field trap counts and life-stage surveys for <em>Philaenus spumarius</em></li>
    </ul>
  </div>
</section>

<footer>
  <div class="wrap">Illustrative model for educational purposes &middot; not for operational phytosanitary decisions &middot; thresholds drawn from EFSA Xylella fastidiosa risk assessments and Bodino et al. (2020), Journal of Pest Science</div>
</footer>

<script>
(function(){
  'use strict';

  var ids = ['dist','winter','summer','humidity','veg','wind'];
  var els = {};
  ids.forEach(function(id){ els[id] = document.getElementById(id); });

  var labelFmt = {
    dist: function(v){ return v >= 1000 ? (v/1000).toFixed(1).replace(/\.0$/,'') + ' km' : v + ' m'; },
    winter: function(v){ return parseFloat(v).toFixed(1) + '°C'; },
    summer: function(v){ return parseFloat(v).toFixed(1) + '°C'; },
    humidity: function(v){ return v + '%'; },
    veg: function(v){ return v + '%'; },
    wind: function(v){ return v + ' km/h'; }
  };

  function clamp01(x){ return Math.max(0, Math.min(1, x)); }
  function sigmoid(x){ return 1 / (1 + Math.exp(-x)); }

  // --- component suitability sub-scores, each in [0,1], grounded in cited thresholds ---

  function distanceFactor(distM){
    // exponential decay: vector-driven spread is highly local.
    // half-risk distance ~800m per EFSA local-spread modeling.
    return Math.exp(-distM / 1150);
  }

  function winterFactor(tC){
    // logistic ramp: near-total bacterial die-off below -4.5C (Bodino et al.),
    // full survival above ~2C.
    return sigmoid((tC - (-1.2)) / 1.6);
  }

  function summerFactor(tC){
    // bell curve peaking in the 25-32C optimal multiplication band.
    var center = 28.5, width = 7.5;
    return Math.exp(-Math.pow((tC - center) / width, 2));
  }

  function humidityFactor(h){
    // broad optimum around 45-70% RH for nymph survival; tapers at extremes.
    var center = 57, width = 28;
    return Math.exp(-Math.pow((h - center) / width, 2));
  }

  function vegFactor(v){
    // more ground cover = more overwintering nymph habitat, roughly linear.
    return clamp01(v / 100);
  }

  function windFactor(w){
    // bell curve: light wind (5-15 km/h) aids short dispersal hops;
    // calm or strong wind suppresses flight activity.
    var center = 10, width = 9;
    return Math.exp(-Math.pow((w - center) / width, 2));
  }

  function vectorActivity(humidity, veg, wind){
    return clamp01(0.45 * humidityFactor(humidity) + 0.35 * vegFactor(veg) + 0.20 * windFactor(wind));
  }

  function climateSuitability(winter, summer){
    return clamp01(0.6 * winterFactor(winter) + 0.4 * summerFactor(summer));
  }

  // weights
  var W = { dist: 2.6, climate: 2.4, vector: 1.6, bias: -2.3 };

  function riskScore(distM, winter, summer, humidity, veg, wind){
    var d = distanceFactor(distM);
    var c = climateSuitability(winter, summer);
    var v = vectorActivity(humidity, veg, wind);
    var z = W.bias + W.dist * d + W.climate * c + W.vector * v;
    return sigmoid(z);
  }

  function badgeFor(p){
    if (p < 0.33) return { cls: 'low', label: 'Low', caption: 'Conditions unfavorable for establishment or spread.' };
    if (p < 0.66) return { cls: 'med', label: 'Medium', caption: 'Monitor vegetation management and nearby surveillance reports.' };
    return { cls: 'high', label: 'High', caption: 'Conditions favor both vector activity and bacterial survival — prioritize inspection.' };
  }

  var scoreNum = document.getElementById('scoreNum');
  var badgeEl = document.getElementById('badge');
  var badgeCaption = document.getElementById('badgeCaption');
  var formulaBox = document.getElementById('formulaBox');
  var chartSvg = document.getElementById('distChart');

  function currentValues(){
    return {
      dist: parseFloat(els.dist.value),
      winter: parseFloat(els.winter.value),
      summer: parseFloat(els.summer.value),
      humidity: parseFloat(els.humidity.value),
      veg: parseFloat(els.veg.value),
      wind: parseFloat(els.wind.value)
    };
  }

  function drawChart(vals){
    var W_px = 320, H_px = 180;
    var padL = 34, padR = 10, padT = 14, padB = 26;
    var plotW = W_px - padL - padR, plotH = H_px - padT - padB;
    var maxDist = 10000;
    var steps = 60;
    var pts = [];
    for (var i = 0; i <= steps; i++){
      var dm = (maxDist / steps) * i;
      var r = riskScore(dm, vals.winter, vals.summer, vals.humidity, vals.veg, vals.wind);
      pts.push([dm, r]);
    }
    function X(dm){ return padL + (dm / maxDist) * plotW; }
    function Y(r){ return padT + (1 - r) * plotH; }

    var linePath = pts.map(function(p, i){ return (i === 0 ? 'M' : 'L') + X(p[0]).toFixed(1) + ' ' + Y(p[1]).toFixed(1); }).join(' ');
    var fillPath = linePath + ' L' + X(maxDist).toFixed(1) + ' ' + Y(0).toFixed(1) + ' L' + X(0).toFixed(1) + ' ' + Y(0).toFixed(1) + ' Z';

    var curDist = Math.min(vals.dist, maxDist);
    var curRisk = riskScore(vals.dist, vals.winter, vals.summer, vals.humidity, vals.veg, vals.wind);
    var markerX = X(curDist), markerY = Y(curRisk);

    var svgParts = [];
    svgParts.push('<line class="axis-line" x1="' + padL + '" y1="' + (padT+plotH) + '" x2="' + (padL+plotW) + '" y2="' + (padT+plotH) + '"/>');
    svgParts.push('<line class="axis-line" x1="' + padL + '" y1="' + padT + '" x2="' + padL + '" y2="' + (padT+plotH) + '"/>');
    [0, 2500, 5000, 7500, 10000].forEach(function(dm){
      var x = X(dm);
      svgParts.push('<text x="' + x.toFixed(1) + '" y="' + (padT+plotH+12) + '" text-anchor="middle">' + (dm/1000) + 'km</text>');
    });
    [0, 0.5, 1].forEach(function(r){
      var y = Y(r);
      svgParts.push('<text x="' + (padL-6) + '" y="' + (y+3) + '" text-anchor="end">' + Math.round(r*100) + '%</text>');
    });
    svgParts.push('<path class="risk-fill" d="' + fillPath + '"/>');
    svgParts.push('<path class="risk-curve" d="' + linePath + '"/>');
    svgParts.push('<circle class="marker" cx="' + markerX.toFixed(1) + '" cy="' + markerY.toFixed(1) + '" r="4.5"/>');
    chartSvg.setAttribute('viewBox', '0 0 ' + W_px + ' ' + H_px);
    chartSvg.innerHTML = svgParts.join('');
  }

  function update(){
    ids.forEach(function(id){
      document.getElementById(id + 'Val').textContent = labelFmt[id](els[id].value);
    });
    var vals = currentValues();
    var p = riskScore(vals.dist, vals.winter, vals.summer, vals.humidity, vals.veg, vals.wind);
    var pct = Math.round(p * 100);
    scoreNum.textContent = pct + '%';
    var b = badgeFor(p);
    badgeEl.textContent = b.label;
    badgeEl.className = 'badge ' + b.cls;
    badgeCaption.textContent = b.caption;

    var d = distanceFactor(vals.dist).toFixed(2);
    var c = climateSuitability(vals.winter, vals.summer).toFixed(2);
    var v = vectorActivity(vals.humidity, vals.veg, vals.wind).toFixed(2);
    formulaBox.textContent =
      'risk = sigmoid( bias + w_dist·distance_factor + w_climate·climate_suitability + w_vector·vector_activity )\n\n' +
      '  distance_factor(d)      = exp(-d / 1150m)                    → ' + d + '\n' +
      '  climate_suitability     = 0.6·winter_survival + 0.4·summer_growth → ' + c + '\n' +
      '  vector_activity         = 0.45·humidity + 0.35·vegetation + 0.20·wind → ' + v + '\n\n' +
      '  weights: w_dist=' + W.dist + ', w_climate=' + W.climate + ', w_vector=' + W.vector + ', bias=' + W.bias + '\n' +
      '  → risk = ' + pct + '%';

    drawChart(vals);
  }

  // --- illustrated region map (southern Italy / Puglia) ---
  // Not real cartography: a simplified stand-in since live map/satellite tiles
  // cannot load inside this sandbox. Positions are approximate projections only.

  var OUTBREAK_POINTS = [
    { name: 'Gallipoli (first detection, 2013)', lat: 40.056, lon: 17.992 },
    { name: 'Alezio', lat: 40.149, lon: 17.991 },
    { name: 'Nardò', lat: 40.181, lon: 17.932 },
    { name: 'Galatone', lat: 40.142, lon: 18.069 },
    { name: 'Taviano', lat: 39.973, lon: 18.072 },
    { name: 'Lecce (zone edge)', lat: 40.352, lon: 18.169 }
  ];

  // bounding box for projection: Salento peninsula only (the original 2013 EU
  // demarcated "infected zone"), not all of Puglia, per the requested zoom-in.
  var BBOX = { lonMin: 17.5, lonMax: 18.35, latMin: 39.7, latMax: 40.8 };
  var MAP_W = 400, MAP_H = 520;
  var GIBS_URL = 'https://gibs.earthdata.nasa.gov/wms/epsg4326/best/wms.cgi' +
    '?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap' +
    '&LAYERS=VIIRS_SNPP_CorrectedReflectance_TrueColor' +
    '&CRS=EPSG:4326&BBOX=' + BBOX.latMin + ',' + BBOX.lonMin + ',' + BBOX.latMax + ',' + BBOX.lonMax +
    '&WIDTH=' + MAP_W + '&HEIGHT=' + MAP_H + '&FORMAT=image/jpeg&TIME=2023-07-15';

  function project(lat, lon){
    var x = ((lon - BBOX.lonMin) / (BBOX.lonMax - BBOX.lonMin)) * MAP_W;
    var y = (1 - (lat - BBOX.latMin) / (BBOX.latMax - BBOX.latMin)) * MAP_H;
    return [x, y];
  }

  function haversineKm(lat1, lon1, lat2, lon2){
    var R = 6371;
    var dLat = (lat2 - lat1) * Math.PI / 180;
    var dLon = (lon2 - lon1) * Math.PI / 180;
    var a = Math.sin(dLat/2)*Math.sin(dLat/2) +
            Math.cos(lat1*Math.PI/180)*Math.cos(lat2*Math.PI/180)*
            Math.sin(dLon/2)*Math.sin(dLon/2);
    return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
  }

  var regionMap = document.getElementById('regionMap');
  var satImg = document.getElementById('satImg');
  var mapSrcNote = document.getElementById('mapSrcNote');
  var locateBtn = document.getElementById('locateBtn');
  var locateStatus = document.getElementById('locateStatus');
  var viewMapBtn = document.getElementById('viewMapBtn');
  var viewSatBtn = document.getElementById('viewSatBtn');
  var mapView = 'map';
  var userPoint = null; // {lat, lon}
  var satState = 'idle'; // idle | loading | loaded | failed

  // stylized Salento peninsula outline (illustrative, not accurate coastline)
  var LAND_PATH = 'M 60 10 L 340 10 L 360 60 L 330 140 L 350 220 L 300 300 L 310 380 L 250 460 L 190 510 L 150 470 L 170 390 L 110 320 L 130 240 L 70 160 L 90 80 Z';

  function seededRand(seed){
    var x = Math.sin(seed) * 10000;
    return x - Math.floor(x);
  }

  function drawMap(){
    var parts = [];
    parts.push('<defs><clipPath id="landClip"><path d="' + LAND_PATH + '"/></clipPath></defs>');

    if (mapView === 'satellite' && satState === 'loaded'){
      // real NASA imagery is behind the SVG (the <img>); draw markers only.
      mapSrcNote.textContent = 'Satellite view: NASA GIBS, VIIRS true-color, 2023-07-15.';
    } else if (mapView === 'satellite'){
      parts.push('<rect width="' + MAP_W + '" height="' + MAP_H + '" fill="#1c2b14"/>');
      parts.push('<g clip-path="url(#landClip)">');
      parts.push('<rect width="' + MAP_W + '" height="' + MAP_H + '" fill="#3a4d22"/>');
      for (var i = 0; i < 160; i++){
        var rx = seededRand(i*7.1) * MAP_W;
        var ry = seededRand(i*3.3+1) * MAP_H;
        var r = 1.5 + seededRand(i*5.9+2) * 3.5;
        var tone = seededRand(i*2.1+3);
        var fill = tone < 0.5 ? '#4f6a2c' : (tone < 0.8 ? '#5e7a36' : '#2e3f1b');
        parts.push('<circle cx="' + rx.toFixed(1) + '" cy="' + ry.toFixed(1) + '" r="' + r.toFixed(1) + '" fill="' + fill + '" opacity="0.8"/>');
      }
      parts.push('</g>');
      parts.push('<path d="' + LAND_PATH + '" fill="none" stroke="#0e1709" stroke-width="2"/>');
      mapSrcNote.textContent = satState === 'failed'
        ? 'Satellite view: illustrated fallback — NASA imagery could not load (offline or blocked).'
        : 'Satellite view: loading NASA imagery… showing illustrated fallback for now.';
    } else {
      parts.push('<rect width="' + MAP_W + '" height="' + MAP_H + '" fill="color-mix(in srgb, var(--olive) 10%, var(--bg-alt))"/>');
      parts.push('<path d="' + LAND_PATH + '" fill="var(--bg-alt)" stroke="var(--line)" stroke-width="2"/>');
      parts.push('<g clip-path="url(#landClip)" opacity="0.5">');
      for (var gx = 0; gx < MAP_W; gx += 20){
        parts.push('<line x1="' + gx + '" y1="0" x2="' + gx + '" y2="' + MAP_H + '" stroke="var(--line)" stroke-width="0.5"/>');
      }
      for (var gy = 0; gy < MAP_H; gy += 20){
        parts.push('<line x1="0" y1="' + gy + '" x2="' + MAP_W + '" y2="' + gy + '" stroke="var(--line)" stroke-width="0.5"/>');
      }
      parts.push('</g>');
      mapSrcNote.textContent = 'Map view: illustrated, approximate positions only.';
    }

    OUTBREAK_POINTS.forEach(function(p){
      var xy = project(p.lat, p.lon);
      parts.push('<circle cx="' + xy[0].toFixed(1) + '" cy="' + xy[1].toFixed(1) + '" r="5.5" fill="var(--high)" stroke="#fff" stroke-width="1.2"/>');
    });

    if (userPoint){
      var uxy = project(userPoint.lat, userPoint.lon);
      parts.push('<circle cx="' + uxy[0].toFixed(1) + '" cy="' + uxy[1].toFixed(1) + '" r="7" fill="var(--olive-dark)" stroke="#fff" stroke-width="1.6"/>');
      parts.push('<circle cx="' + uxy[0].toFixed(1) + '" cy="' + uxy[1].toFixed(1) + '" r="12" fill="none" stroke="var(--olive-dark)" stroke-width="1.2" opacity="0.6"/>');
    }

    regionMap.setAttribute('viewBox', '0 0 ' + MAP_W + ' ' + MAP_H);
    regionMap.innerHTML = parts.join('');
  }

  function setView(v){
    mapView = v;
    viewMapBtn.classList.toggle('active', v === 'map');
    viewSatBtn.classList.toggle('active', v === 'satellite');
    satImg.style.display = (v === 'satellite' && satState === 'loaded') ? 'block' : 'none';
    if (v === 'satellite' && satState === 'idle'){
      satState = 'loading';
      satImg.onload = function(){ satState = 'loaded'; satImg.style.display = 'block'; drawMap(); };
      satImg.onerror = function(){ satState = 'failed'; satImg.style.display = 'none'; drawMap(); };
      satImg.src = GIBS_URL;
    }
    drawMap();
  }
  viewMapBtn.addEventListener('click', function(){ setView('map'); });
  viewSatBtn.addEventListener('click', function(){ setView('satellite'); });

  locateBtn.addEventListener('click', function(){
    if (!('geolocation' in navigator)){
      locateStatus.textContent = 'Geolocation is not available in this browser.';
      return;
    }
    locateBtn.disabled = true;
    locateStatus.textContent = 'Requesting location…';
    navigator.geolocation.getCurrentPosition(function(pos){
      var lat = pos.coords.latitude, lon = pos.coords.longitude;
      userPoint = { lat: lat, lon: lon };
      var nearest = null, nearestKm = Infinity;
      OUTBREAK_POINTS.forEach(function(p){
        var km = haversineKm(lat, lon, p.lat, p.lon);
        if (km < nearestKm){ nearestKm = km; nearest = p; }
      });
      var meters = Math.round(nearestKm * 1000);
      var sliderMax = parseFloat(els.dist.max);
      els.dist.value = Math.min(meters, sliderMax);
      update();
      drawMap();
      locateStatus.textContent = 'Nearest known outbreak: ' + nearest.name + ', ' +
        (nearestKm < 1 ? meters + ' m' : nearestKm.toFixed(1) + ' km') + ' away.';
      locateBtn.disabled = false;
    }, function(err){
      locateStatus.textContent = 'Could not get your location (' + (err.message || 'permission denied') + '). Use the slider instead.';
      locateBtn.disabled = false;
    }, { timeout: 10000 });
  });

  drawMap();

  // --- regional dashboard: six zones scored with the same riskScore() model ---

  var ZONES = [
    { name: 'Gallipoli', lat: 40.056, lon: 17.992, areaKm2: 41, land: 'Coastal olive groves', humidity: 62, winter: 7.5, summer: 29.5, veg: 55, wind: 11 },
    { name: 'Alezio', lat: 40.149, lon: 17.991, areaKm2: 19, land: 'Intensive olive monoculture', humidity: 58, winter: 7.0, summer: 29.0, veg: 60, wind: 9 },
    { name: 'Nardò', lat: 40.181, lon: 17.932, areaKm2: 190, land: 'Mixed olive & arable', humidity: 56, winter: 6.5, summer: 28.5, veg: 45, wind: 10 },
    { name: 'Galatone', lat: 40.142, lon: 18.069, areaKm2: 24, land: 'Olive groves, dense understory', humidity: 60, winter: 7.0, summer: 29.0, veg: 65, wind: 8 },
    { name: 'Taviano', lat: 39.973, lon: 18.072, areaKm2: 22, land: 'Coastal olive groves', humidity: 63, winter: 7.8, summer: 29.8, veg: 50, wind: 12 },
    { name: 'Lecce', lat: 40.352, lon: 18.169, areaKm2: 239, land: 'Urban fringe & mixed farmland', humidity: 54, winter: 5.5, summer: 27.5, veg: 35, wind: 9 }
  ];

  ZONES.forEach(function(z){
    z.risk = riskScore(0, z.winter, z.summer, z.humidity, z.veg, z.wind);
    z.badge = badgeFor(z.risk);
  });

  function renderDashSummary(){
    var totalArea = ZONES.reduce(function(s,z){ return s + z.areaKm2; }, 0);
    var avgRisk = ZONES.reduce(function(s,z){ return s + z.risk; }, 0) / ZONES.length;
    var avgHumidity = ZONES.reduce(function(s,z){ return s + z.humidity; }, 0) / ZONES.length;
    var highCount = ZONES.filter(function(z){ return z.badge.cls === 'high'; }).length;
    var html =
      '<div class="stat"><b>' + ZONES.length + '</b><span>zones monitored, Salento peninsula</span></div>' +
      '<div class="stat"><b>' + totalArea.toLocaleString() + ' km²</b><span>total land area covered</span></div>' +
      '<div class="stat"><b>' + Math.round(avgHumidity) + '%</b><span>average relative humidity</span></div>' +
      '<div class="stat"><b>' + Math.round(avgRisk*100) + '%</b><span>average predicted risk · ' + highCount + ' zone(s) high</span></div>';
    document.getElementById('dashSummary').innerHTML = html;
  }

  function riskColorVar(badge){
    return badge.cls === 'high' ? 'var(--high)' : (badge.cls === 'med' ? 'var(--med)' : 'var(--low)');
  }

  function renderZoneGrid(){
    var grid = document.getElementById('zoneGrid');
    grid.innerHTML = ZONES.map(function(z, i){
      var pct = Math.round(z.risk * 100);
      return '<div class="zone-card" data-idx="' + i + '">' +
        '<div class="zc-top"><h4>' + z.name + '</h4><span class="zone-badge ' + z.badge.cls + '">' + z.badge.label + '</span></div>' +
        '<div class="zc-sub">' + z.land + '</div>' +
        '<div class="zc-metrics">' +
          '<div class="zc-metric"><div class="lab">Area</div><div class="v">' + z.areaKm2 + ' km²</div></div>' +
          '<div class="zc-metric"><div class="lab">Humidity</div><div class="v">' + z.humidity + '%</div></div>' +
          '<div class="zc-metric"><div class="lab">Winter min</div><div class="v">' + z.winter.toFixed(1) + '°C</div></div>' +
          '<div class="zc-metric"><div class="lab">Risk</div><div class="v">' + pct + '%</div></div>' +
        '</div>' +
        '<div class="zc-bar"><div class="fill" style="width:' + pct + '%; background:' + riskColorVar(z.badge) + '"></div></div>' +
      '</div>';
    }).join('');
    Array.prototype.forEach.call(grid.querySelectorAll('.zone-card'), function(card){
      card.addEventListener('click', function(){
        Array.prototype.forEach.call(grid.querySelectorAll('.zone-card'), function(c){ c.classList.remove('selected'); });
        card.classList.add('selected');
        drawDashMap(parseInt(card.getAttribute('data-idx'), 10));
      });
    });
  }

  var dashMap = document.getElementById('dashMap');
  var satImgDash = document.getElementById('satImgDash');
  var dashMapNote = document.getElementById('dashMapNote');
  var dashViewMapBtn = document.getElementById('dashViewMapBtn');
  var dashViewSatBtn = document.getElementById('dashViewSatBtn');
  var dashView = 'map';
  var dashSatState = 'idle';

  function drawDashMap(selectedIdx){
    var parts = [];
    parts.push('<defs><clipPath id="landClip2"><path d="' + LAND_PATH + '"/></clipPath></defs>');
    if (dashView === 'satellite' && dashSatState === 'loaded'){
      dashMapNote.textContent = 'Satellite view: NASA GIBS, VIIRS true-color, 2023-07-15.';
    } else if (dashView === 'satellite'){
      parts.push('<rect width="' + MAP_W + '" height="' + MAP_H + '" fill="#1c2b14"/>');
      parts.push('<g clip-path="url(#landClip2)"><rect width="' + MAP_W + '" height="' + MAP_H + '" fill="#3a4d22"/>');
      for (var i = 0; i < 160; i++){
        var rx = seededRand(i*7.1+50) * MAP_W, ry = seededRand(i*3.3+51) * MAP_H;
        var r = 1.5 + seededRand(i*5.9+52) * 3.5;
        var tone = seededRand(i*2.1+53);
        var fill = tone < 0.5 ? '#4f6a2c' : (tone < 0.8 ? '#5e7a36' : '#2e3f1b');
        parts.push('<circle cx="' + rx.toFixed(1) + '" cy="' + ry.toFixed(1) + '" r="' + r.toFixed(1) + '" fill="' + fill + '" opacity="0.8"/>');
      }
      parts.push('</g><path d="' + LAND_PATH + '" fill="none" stroke="#0e1709" stroke-width="2"/>');
      dashMapNote.textContent = dashSatState === 'failed'
        ? 'Satellite view: illustrated fallback — NASA imagery could not load (offline or blocked).'
        : 'Satellite view: loading NASA imagery… showing illustrated fallback for now.';
    } else {
      parts.push('<rect width="' + MAP_W + '" height="' + MAP_H + '" fill="color-mix(in srgb, var(--olive) 10%, var(--bg-alt))"/>');
      parts.push('<path d="' + LAND_PATH + '" fill="var(--bg-alt)" stroke="var(--line)" stroke-width="2"/>');
      dashMapNote.textContent = 'Map view: illustrated, approximate positions only.';
    }
    ZONES.forEach(function(z, i){
      var xy = project(z.lat, z.lon);
      var selected = (i === selectedIdx);
      parts.push('<circle cx="' + xy[0].toFixed(1) + '" cy="' + xy[1].toFixed(1) + '" r="' + (selected ? 9 : 6.5) + '" fill="' + riskColorVar(z.badge) + '" stroke="#fff" stroke-width="' + (selected ? 2 : 1.2) + '"/>');
      if (selected){
        parts.push('<circle cx="' + xy[0].toFixed(1) + '" cy="' + xy[1].toFixed(1) + '" r="15" fill="none" stroke="' + riskColorVar(z.badge) + '" stroke-width="1.2" opacity="0.6"/>');
      }
    });
    dashMap.setAttribute('viewBox', '0 0 ' + MAP_W + ' ' + MAP_H);
    dashMap.innerHTML = parts.join('');
  }

  function setDashView(v){
    dashView = v;
    dashViewMapBtn.classList.toggle('active', v === 'map');
    dashViewSatBtn.classList.toggle('active', v === 'satellite');
    satImgDash.style.display = (v === 'satellite' && dashSatState === 'loaded') ? 'block' : 'none';
    if (v === 'satellite' && dashSatState === 'idle'){
      dashSatState = 'loading';
      satImgDash.onload = function(){ dashSatState = 'loaded'; satImgDash.style.display = 'block'; drawDashMap(); };
      satImgDash.onerror = function(){ dashSatState = 'failed'; satImgDash.style.display = 'none'; drawDashMap(); };
      satImgDash.src = GIBS_URL;
    }
    drawDashMap();
  }
  dashViewMapBtn.addEventListener('click', function(){ setDashView('map'); });
  dashViewSatBtn.addEventListener('click', function(){ setDashView('satellite'); });

  renderDashSummary();
  renderZoneGrid();
  drawDashMap();

  ids.forEach(function(id){ els[id].addEventListener('input', update); });
  update();
})();
</script>
