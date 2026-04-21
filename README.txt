<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>BeatRadar — Know When Your Beats Hit</title>
<meta name="description" content="Connect your BeatStars, Airbit, YouTube, and Google Drive. BeatRadar automatically monitors every beat you've ever made for TV and radio placements — in real time." />
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Space+Mono:ital,wght@0,400;0,700;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet" />
<style>
:root {
--green: #00ff88;
--amber: #ffaa00;
--red: #ff3b3b;
--bg: #050508;
--bg2: #0c0c12;
--border: rgba(0,255,136,0.15);
--text: #e8e8f0;
--muted: #666680;
}

```
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

html { scroll-behavior: smooth; }

body {
background: var(--bg);
color: var(--text);
font-family: 'DM Sans', sans-serif;
font-weight: 300;
line-height: 1.6;
overflow-x: hidden;
}

/* ── RADAR CANVAS ── */
#radar-canvas {
position: fixed;
top: 50%;
left: 50%;
transform: translate(-50%, -50%);
width: 900px;
height: 900px;
opacity: 0.07;
pointer-events: none;
z-index: 0;
}

/* ── NAV ── */
nav {
position: fixed;
top: 0; left: 0; right: 0;
z-index: 100;
display: flex;
align-items: center;
justify-content: space-between;
padding: 20px 48px;
background: rgba(5,5,8,0.85);
backdrop-filter: blur(12px);
border-bottom: 1px solid var(--border);
}

.logo {
font-family: 'Bebas Neue', sans-serif;
font-size: 28px;
letter-spacing: 3px;
color: var(--green);
text-decoration: none;
}

.logo span { color: var(--text); }

.nav-cta {
background: var(--green);
color: #000;
font-family: 'Space Mono', monospace;
font-size: 11px;
font-weight: 700;
letter-spacing: 2px;
text-transform: uppercase;
padding: 10px 24px;
border: none;
cursor: pointer;
text-decoration: none;
transition: all 0.2s;
}

.nav-cta:hover { background: #00cc6a; transform: translateY(-1px); }

/* ── HERO ── */
.hero {
position: relative;
z-index: 1;
min-height: 100vh;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
text-align: center;
padding: 120px 24px 80px;
}

.hero-badge {
font-family: 'Space Mono', monospace;
font-size: 10px;
letter-spacing: 3px;
text-transform: uppercase;
color: var(--green);
border: 1px solid var(--border);
padding: 6px 16px;
margin-bottom: 40px;
display: inline-block;
animation: fadeUp 0.6s ease both;
}

.hero h1 {
font-family: 'Bebas Neue', sans-serif;
font-size: clamp(64px, 10vw, 140px);
line-height: 0.9;
letter-spacing: 2px;
margin-bottom: 32px;
animation: fadeUp 0.6s 0.1s ease both;
}

.hero h1 .line1 { display: block; color: var(--text); }
.hero h1 .line2 { display: block; color: var(--green); }
.hero h1 .line3 { display: block; color: var(--text); }

.hero-sub {
font-size: clamp(16px, 2vw, 20px);
color: var(--muted);
max-width: 560px;
margin: 0 auto 48px;
animation: fadeUp 0.6s 0.2s ease both;
line-height: 1.7;
}

.hero-sub strong { color: var(--text); font-weight: 500; }

.hero-cta-group {
display: flex;
flex-direction: column;
align-items: center;
gap: 16px;
animation: fadeUp 0.6s 0.3s ease both;
}

.btn-primary {
display: inline-block;
background: var(--green);
color: #000;
font-family: 'Space Mono', monospace;
font-size: 13px;
font-weight: 700;
letter-spacing: 2px;
text-transform: uppercase;
padding: 18px 48px;
border: none;
cursor: pointer;
text-decoration: none;
transition: all 0.2s;
position: relative;
overflow: hidden;
}

.btn-primary::after {
content: '';
position: absolute;
inset: 0;
background: rgba(255,255,255,0.15);
transform: translateX(-100%);
transition: transform 0.3s;
}

.btn-primary:hover::after { transform: translateX(0); }
.btn-primary:hover { transform: translateY(-2px); box-shadow: 0 12px 40px rgba(0,255,136,0.3); }

.founding-note {
font-family: 'Space Mono', monospace;
font-size: 11px;
color: var(--amber);
letter-spacing: 1px;
}

/* ── PAIN SECTION ── */
.pain {
position: relative;
z-index: 1;
padding: 80px 24px;
max-width: 800px;
margin: 0 auto;
text-align: center;
}

.pain-quote {
font-family: 'Space Mono', monospace;
font-size: clamp(18px, 3vw, 28px);
line-height: 1.6;
color: var(--muted);
border-left: 3px solid var(--green);
padding-left: 32px;
text-align: left;
margin-bottom: 24px;
}

.pain-quote em { color: var(--text); font-style: normal; }

.pain-source {
font-family: 'Space Mono', monospace;
font-size: 11px;
color: var(--muted);
letter-spacing: 2px;
text-align: left;
padding-left: 35px;
}

/* ── DIVIDER ── */
.divider {
width: 100%;
height: 1px;
background: var(--border);
margin: 0;
position: relative;
z-index: 1;
}

/* ── HOW IT WORKS ── */
.how {
position: relative;
z-index: 1;
padding: 100px 24px;
max-width: 1100px;
margin: 0 auto;
}

.section-label {
font-family: 'Space Mono', monospace;
font-size: 10px;
letter-spacing: 4px;
text-transform: uppercase;
color: var(--green);
margin-bottom: 24px;
display: block;
}

.section-title {
font-family: 'Bebas Neue', sans-serif;
font-size: clamp(40px, 6vw, 80px);
letter-spacing: 2px;
margin-bottom: 64px;
line-height: 1;
}

.steps {
display: grid;
grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
gap: 2px;
}

.step {
background: var(--bg2);
padding: 48px 36px;
border: 1px solid var(--border);
position: relative;
transition: border-color 0.3s;
}

.step:hover { border-color: var(--green); }

.step-num {
font-family: 'Bebas Neue', sans-serif;
font-size: 80px;
line-height: 1;
color: rgba(0,255,136,0.1);
position: absolute;
top: 16px;
right: 24px;
}

.step-icon {
font-size: 32px;
margin-bottom: 20px;
display: block;
}

.step h3 {
font-family: 'Bebas Neue', sans-serif;
font-size: 28px;
letter-spacing: 1px;
margin-bottom: 12px;
color: var(--text);
}

.step p {
color: var(--muted);
font-size: 15px;
line-height: 1.7;
}

.step p strong { color: var(--green); font-weight: 400; }

/* ── PLATFORMS ── */
.platforms {
position: relative;
z-index: 1;
padding: 60px 24px;
max-width: 1100px;
margin: 0 auto;
}

.platform-grid {
display: flex;
flex-wrap: wrap;
gap: 12px;
margin-top: 40px;
}

.platform-tag {
font-family: 'Space Mono', monospace;
font-size: 11px;
letter-spacing: 2px;
text-transform: uppercase;
padding: 10px 20px;
border: 1px solid var(--border);
color: var(--muted);
display: flex;
align-items: center;
gap: 8px;
transition: all 0.2s;
}

.platform-tag:hover { border-color: var(--green); color: var(--green); }
.platform-tag .dot { width: 6px; height: 6px; background: var(--green); border-radius: 50%; animation: pulse 2s infinite; }

/* ── PRICING ── */
.pricing {
position: relative;
z-index: 1;
padding: 100px 24px;
max-width: 680px;
margin: 0 auto;
text-align: center;
}

.price-card {
background: var(--bg2);
border: 1px solid var(--green);
padding: 60px 48px;
position: relative;
box-shadow: 0 0 80px rgba(0,255,136,0.08);
}

.founding-badge {
position: absolute;
top: -14px;
left: 50%;
transform: translateX(-50%);
background: var(--amber);
color: #000;
font-family: 'Space Mono', monospace;
font-size: 10px;
font-weight: 700;
letter-spacing: 2px;
text-transform: uppercase;
padding: 6px 20px;
white-space: nowrap;
}

.price-amount {
font-family: 'Bebas Neue', sans-serif;
font-size: 100px;
line-height: 1;
color: var(--green);
letter-spacing: -2px;
}

.price-amount sup {
font-size: 40px;
vertical-align: super;
color: var(--muted);
}

.price-amount sub {
font-size: 24px;
vertical-align: baseline;
color: var(--muted);
}

.price-note {
font-family: 'Space Mono', monospace;
font-size: 11px;
color: var(--amber);
letter-spacing: 2px;
margin: 12px 0 32px;
}

.price-features {
list-style: none;
margin-bottom: 40px;
text-align: left;
}

.price-features li {
font-family: 'Space Mono', monospace;
font-size: 12px;
letter-spacing: 1px;
color: var(--muted);
padding: 10px 0;
border-bottom: 1px solid rgba(255,255,255,0.05);
display: flex;
align-items: center;
gap: 12px;
}

.price-features li::before {
content: '→';
color: var(--green);
font-size: 14px;
flex-shrink: 0;
}

.price-features li span { color: var(--text); }

/* ── EMAIL FORM (waitlist) ── */
.form-section {
position: relative;
z-index: 1;
padding: 80px 24px;
max-width: 600px;
margin: 0 auto;
text-align: center;
}

.form-section h2 {
font-family: 'Bebas Neue', sans-serif;
font-size: 48px;
letter-spacing: 2px;
margin-bottom: 16px;
}

.form-section p {
color: var(--muted);
margin-bottom: 32px;
}

.email-form {
display: flex;
gap: 0;
max-width: 480px;
margin: 0 auto;
}

.email-form input[type="email"] {
flex: 1;
background: var(--bg2);
border: 1px solid var(--border);
border-right: none;
color: var(--text);
font-family: 'Space Mono', monospace;
font-size: 13px;
padding: 16px 20px;
outline: none;
transition: border-color 0.2s;
}

.email-form input[type="email"]:focus { border-color: var(--green); }
.email-form input[type="email"]::placeholder { color: var(--muted); }

.email-form button {
background: var(--green);
color: #000;
font-family: 'Space Mono', monospace;
font-size: 11px;
font-weight: 700;
letter-spacing: 2px;
text-transform: uppercase;
padding: 16px 28px;
border: none;
cursor: pointer;
transition: background 0.2s;
white-space: nowrap;
}

.email-form button:hover { background: #00cc6a; }

.form-disclaimer {
font-family: 'Space Mono', monospace;
font-size: 10px;
color: var(--muted);
letter-spacing: 1px;
margin-top: 16px;
}

/* ── FOOTER ── */
footer {
position: relative;
z-index: 1;
border-top: 1px solid var(--border);
padding: 40px 48px;
display: flex;
align-items: center;
justify-content: space-between;
flex-wrap: gap;
gap: 16px;
}

footer .logo { font-size: 20px; }

footer p {
font-family: 'Space Mono', monospace;
font-size: 10px;
color: var(--muted);
letter-spacing: 1px;
}

/* ── TICKER ── */
.ticker-wrap {
position: relative;
z-index: 1;
overflow: hidden;
border-top: 1px solid var(--border);
border-bottom: 1px solid var(--border);
padding: 12px 0;
background: var(--bg2);
}

.ticker {
display: flex;
gap: 64px;
animation: ticker 20s linear infinite;
white-space: nowrap;
}

.ticker span {
font-family: 'Space Mono', monospace;
font-size: 11px;
letter-spacing: 3px;
text-transform: uppercase;
color: var(--muted);
flex-shrink: 0;
}

.ticker span b { color: var(--green); font-weight: 400; }

/* ── ANIMATIONS ── */
@keyframes fadeUp {
from { opacity: 0; transform: translateY(24px); }
to { opacity: 1; transform: translateY(0); }
}

@keyframes pulse {
0%, 100% { opacity: 1; transform: scale(1); }
50% { opacity: 0.4; transform: scale(0.8); }
}

@keyframes ticker {
0% { transform: translateX(0); }
100% { transform: translateX(-50%); }
}

@keyframes spin {
from { transform: rotate(0deg); }
to { transform: rotate(360deg); }
}

/* ── SCAN INDICATOR ── */
.scan-bar {
width: 100%;
height: 2px;
background: var(--bg2);
position: relative;
overflow: hidden;
margin: 32px 0;
}

.scan-bar::after {
content: '';
position: absolute;
top: 0; left: -30%;
width: 30%;
height: 100%;
background: linear-gradient(90deg, transparent, var(--green), transparent);
animation: scan 2s linear infinite;
}

@keyframes scan {
from { left: -30%; }
to { left: 100%; }
}

/* ── RESPONSIVE ── */
@media (max-width: 768px) {
nav { padding: 16px 24px; }
.hero { padding: 100px 16px 60px; }
.price-card { padding: 48px 24px; }
.email-form { flex-direction: column; }
.email-form input[type="email"] { border-right: 1px solid var(--border); border-bottom: none; }
footer { flex-direction: column; align-items: flex-start; padding: 32px 24px; }
}
```

</style>
</head>
<body>

<!-- RADAR BG -->

<canvas id="radar-canvas"></canvas>

<!-- NAV -->

<nav>
<a class="logo" href="#">BEAT<span>RADAR</span></a>
<a class="nav-cta" href="https://buy.stripe.com/bJe7sMga3dWN9WO6BQ5c400" target="_blank">Get Early Access — $9/mo</a>
</nav>

<!-- HERO -->

<section class="hero">
<div class="hero-badge">🔴 Live — Founding Member Offer</div>
<h1>
<span class="line1">Your Beat</span>
<span class="line2">Is On TV.</span>
<span class="line3">Do You Know?</span>
</h1>
<p class="hero-sub">
You made a beat. It got synced. Now you're <strong>waiting 90 days</strong> for a BMI check with no idea what aired, when, or how much you're owed.
<br /><br />
<strong>BeatRadar fixes that.</strong>
</p>
<div class="hero-cta-group">
<a class="btn-primary" href="https://buy.stripe.com/bJe7sMga3dWN9WO6BQ5c400" target="_blank">
Start Monitoring My Beats →
</a>
<span class="founding-note">⚡ Founding member price — $9/mo. Limited spots.</span>
</div>
</section>

<!-- TICKER -->

<div class="ticker-wrap">
<div class="ticker">
<span>🟢 <b>Detection Active</b> · 50,000+ TV &amp; Radio Channels</span>
<span>🟢 Connect <b>BeatStars</b> · Airbit · YouTube · Google Drive · Dropbox</span>
<span>🟢 Real-Time Alerts — <b>Know Before BMI Pays</b></span>
<span>🟢 Earnings Estimator — <b>Know Your Check Before It Arrives</b></span>
<span>🟢 <b>Detection Active</b> · 50,000+ TV &amp; Radio Channels</span>
<span>🟢 Connect <b>BeatStars</b> · Airbit · YouTube · Google Drive · Dropbox</span>
<span>🟢 Real-Time Alerts — <b>Know Before BMI Pays</b></span>
<span>🟢 Earnings Estimator — <b>Know Your Check Before It Arrives</b></span>
</div>
</div>

<!-- PAIN -->

<section class="pain">
<div class="pain-quote">
<em>"My beat got synced to a show. I don't know when it aired. I don't know how much it played. I'll only find out next quarter through BMI."</em>
</div>
<p class="pain-source">— Every producer who's ever had a sync placement</p>
<div class="scan-bar"></div>
<p style="color: var(--muted); font-family: 'Space Mono', monospace; font-size: 12px; letter-spacing: 1px;">This is a $4.7B royalty industry running on quarterly PDFs and guesswork. BeatRadar is the dashboard producers have never had.</p>
</section>

<div class="divider"></div>

<!-- HOW IT WORKS -->

<section class="how">
<span class="section-label">// How It Works</span>
<h2 class="section-title">Three Steps.<br />Total Visibility.</h2>

<div class="steps">
<div class="step">
<span class="step-num">01</span>
<span class="step-icon">🔗</span>
<h3>Connect Your Catalog</h3>
<p>Link your <strong>BeatStars, Airbit, YouTube, Google Drive, or Dropbox</strong>. BeatRadar automatically imports every beat you've ever made — no manual uploads.</p>
</div>
<div class="step">
<span class="step-num">02</span>
<span class="step-icon">📡</span>
<h3>We Monitor Everything</h3>
<p>Your beats are fingerprinted and watched across <strong>50,000+ TV and radio stations</strong> globally, 24/7. The moment one airs, we know.</p>
</div>
<div class="step">
<span class="step-num">03</span>
<span class="step-icon">💰</span>
<h3>Know Before BMI Does</h3>
<p>Get instant alerts with the <strong>show name, channel, airdate, and estimated royalty</strong> — 90 days before your PRO statement arrives.</p>
</div>
</div>
</section>

<!-- PLATFORMS -->

<section class="platforms">
<span class="section-label">// Supported Platforms</span>
<h2 class="section-title" style="font-size: clamp(32px,4vw,56px);">All Your Beats.<br />One Dashboard.</h2>
<div class="platform-grid">
<div class="platform-tag"><span class="dot"></span> BeatStars</div>
<div class="platform-tag"><span class="dot"></span> Airbit</div>
<div class="platform-tag"><span class="dot"></span> YouTube</div>
<div class="platform-tag"><span class="dot"></span> Google Drive</div>
<div class="platform-tag"><span class="dot"></span> Dropbox</div>
<div class="platform-tag"><span class="dot"></span> SoundCloud</div>
<div class="platform-tag"><span class="dot" style="background: var(--amber)"></span> More Coming</div>
</div>
</section>

<div class="divider"></div>

<!-- PRICING -->

<section class="pricing">
<span class="section-label">// Pricing</span>
<h2 class="section-title">Simple.<br />Honest. Flat.</h2>

<div class="price-card">
<div class="founding-badge">⚡ Founding Member Rate — Limited Time</div>

```
<div class="price-amount"><sup>$</sup>9<sub>/mo</sub></div>
<p class="price-note">Price locks in forever for early members</p>

<ul class="price-features">
<li><span>Auto-import from all connected platforms</span></li>
<li><span>Unlimited beat catalog monitoring</span></li>
<li><span>Real-time broadcast detection alerts</span></li>
<li><span>Earnings estimator (before BMI pays out)</span></li>
<li><span>Show name, channel, airdate on every hit</span></li>
<li><span>TV + Radio coverage across 50,000+ stations</span></li>
<li><span>Cancel anytime — no contracts</span></li>
</ul>

<a class="btn-primary" href="https://buy.stripe.com/bJe7sMga3dWN9WO6BQ5c400" target="_blank" style="display: block; text-align: center; width: 100%;">
Lock In $9/Month →
</a>

<p style="font-family: 'Space Mono', monospace; font-size: 10px; color: var(--muted); margin-top: 20px; letter-spacing: 1px; text-align: center;">
Secure payment via Stripe · Cancel anytime
</p>
```

</div>
</section>

<!-- EMAIL CAPTURE -->

<section class="form-section">
<h2>Not Ready to Pay Yet?</h2>
<p>Drop your email. We'll notify you when we launch new platform integrations and send producer-specific sync tips.</p>

<form class="email-form" action="https://formspree.io/f/ykdbeats@gmail.com" method="POST">
<input type="email" name="email" placeholder="yourname@email.com" required />
<button type="submit">Notify Me</button>
</form>
<p class="form-disclaimer">No spam. Just placement news and product updates.</p>
</section>

<!-- FOOTER -->

<footer>
<a class="logo" href="#">BEAT<span>RADAR</span></a>
<p>© 2026 BeatRadar · Built for producers, by a producer.</p>
<p>beatradar.io</p>
</footer>

<!-- RADAR CANVAS SCRIPT -->

<script>
const canvas = document.getElementById('radar-canvas');
const ctx = canvas.getContext('2d');
canvas.width = 900;
canvas.height = 900;
const cx = 450, cy = 450;
let angle = 0;
const dots = Array.from({length: 14}, () => ({
r: 80 + Math.random() * 360,
a: Math.random() * Math.PI * 2,
size: 2 + Math.random() * 4,
fade: 0
}));

function drawRadar() {
ctx.clearRect(0, 0, 900, 900);

// Rings
[80, 160, 240, 320, 400].forEach(r => {
ctx.beginPath();
ctx.arc(cx, cy, r, 0, Math.PI * 2);
ctx.strokeStyle = 'rgba(0,255,136,0.4)';
ctx.lineWidth = 1;
ctx.stroke();
});

// Cross hairs
ctx.strokeStyle = 'rgba(0,255,136,0.25)';
ctx.lineWidth = 1;
ctx.beginPath(); ctx.moveTo(cx, cy-410); ctx.lineTo(cx, cy+410); ctx.stroke();
ctx.beginPath(); ctx.moveTo(cx-410, cy); ctx.lineTo(cx+410, cy); ctx.stroke();

// Sweep
const sweepGrad = ctx.createConicalGradient ? null : null;
ctx.save();
ctx.translate(cx, cy);
ctx.rotate(angle);
const grad = ctx.createLinearGradient(0, 0, 400, 0);
grad.addColorStop(0, 'rgba(0,255,136,0.6)');
grad.addColorStop(1, 'rgba(0,255,136,0)');
ctx.beginPath();
ctx.moveTo(0, 0);
ctx.arc(0, 0, 410, -0.35, 0);
ctx.closePath();
ctx.fillStyle = grad;
ctx.fill();
ctx.restore();

// Blip dots
dots.forEach(dot => {
const da = ((dot.a - angle) % (Math.PI * 2) + Math.PI * 2) % (Math.PI * 2);
if (da < 0.4) dot.fade = 1;
if (dot.fade > 0) {
const dx = cx + Math.cos(dot.a) * dot.r;
const dy = cy + Math.sin(dot.a) * dot.r;
ctx.beginPath();
ctx.arc(dx, dy, dot.size, 0, Math.PI * 2);
ctx.fillStyle = `rgba(0,255,136,${dot.fade})`;
ctx.fill();
dot.fade *= 0.985;
}
});

angle += 0.008;
requestAnimationFrame(drawRadar);
}

drawRadar();
</script>

</body>
</html>
