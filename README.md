# Elevare-Coaching
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Elevare Coaching — Academic & Admissions Coaching</title>
<meta name="description" content="Elevare Coaching helps students and families reach their goals with expert, coach-driven support through testing, essays, and admissions." />
<link rel="icon" href="favicon.svg" type="image/svg+xml" />
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:wght@600;700&display=swap" rel="stylesheet">
<link href="https://assets.calendly.com/assets/external/widget.css" rel="stylesheet" />
<script src="https://assets.calendly.com/assets/external/widget.js" async></script>
<style>
:root{--navy:#1A2B4C; --ink:#1B2741; --gold:#C9A227; --stone:#5B657A; --white:#fff; --radius:16px; --shadow:0 10px 30px rgba(14,26,43,.08);}
*{box-sizing:border-box}
html,body{margin:0;padding:0;font-family:Inter, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial;color:var(--stone);scroll-behavior:smooth;background:linear-gradient(180deg,#F9FAFD 0%, #F3F6FC 55%, #E9F0FF 100%)}
h1,h2,h3,h4{color:var(--ink)}
h1,h2{font-family:"Playfair Display", serif}
a{color:var(--navy);text-decoration:none}
a:hover{text-decoration:underline}
.container{max-width:1140px;margin:auto;padding:0 24px}


header{position:sticky;top:0;z-index:50;background:rgba(255,255,255,.96);backdrop-filter:saturate(180%) blur(6px);border-bottom:1px solid #e7edf5}
.nav{display:flex;align-items:center;justify-content:space-between;height:76px}
.brand{display:flex;align-items:center;gap:12px}.logo{width:36px;height:36px}
nav ul{display:flex;align-items:center;gap:26px;list-style:none;margin:0;padding:0}
nav a{display:inline-flex;align-items:center;height:40px;line-height:40px}
.btn{display:inline-flex;align-items:center;justify-content:center;height:40px;padding:0 16px;border-radius:999px;border:1px solid var(--navy);color:#fff;background:var(--navy);font-weight:600}
.btn.alt{background:transparent;color:var(--navy)}
.btn:hover{transform:translateY(-1px);box-shadow:0 8px 22px rgba(14,26,43,.12)}


.hero{position:relative;min-height:80vh;display:flex;align-items:center}
.hero::before{content:"";position:absolute;inset:0;background:url('https://images.unsplash.com/photo-1523580846011-d3a5bc25702b?q=80&w=2200&auto=format&fit=crop') center/cover no-repeat}
.hero::after{content:"";position:absolute;inset:0;background:linear-gradient(0deg, rgba(255,255,255,.15), rgba(255,255,255,.0))}
.hero-inner{position:relative;z-index:2;padding:100px 0;}
.quote{font-family:"Playfair Display", serif;color:var(--ink);font-size:2.6rem;line-height:1.2;margin:0 0 18px;max-width:860px}
.hero-ctas{display:flex;gap:12px;flex-wrap:wrap;margin-top:20px}
.hero-ctas .btn{background:var(--navy);color:#fff;border-color:var(--navy)}
.hero-ctas .btn.alt{background:transparent;color:var(--navy);border-color:var(--navy)}


section{padding:72px 0;position:relative;color:var(--ink)}
section::before{content:"";position:absolute;inset:0;z-index:-1;opacity:0.15;background-size:cover;background-position:center}


#about::before{background-image:url('https://images.unsplash.com/photo-1496317899792-9d7dbcd928a1?q=80&w=2000&auto=format&fit=crop')}
#services::before{background-image:url('https://images.unsplash.com/photo-1513258496099-48168024aec0?q=80&w=2000&auto=format&fit=crop')}
#coaches::before{background-image:url('https://images.unsplash.com/photo-1523240795612-9a054b0db644?q=80&w=2000&auto=format&fit=crop')}
#cases::before{background-image:url('https://images.unsplash.com/photo-1506377247377-2a5b3b417ebb?q=80&w=2000&auto=format&fit=crop')}
#testimonials::before{background-image:url('https://images.unsplash.com/photo-1484807352052-23338990c6c6?q=80&w=2000&auto=format&fit=crop')}
#gallery::before{background-image:url('https://images.unsplash.com/photo-1507679799987-c73779587ccf?q=80&w=2000&auto=format&fit=crop')}


.pill{display:inline-block;padding:6px 12px;border-radius:999px;background:#fff;border:1px solid rgba(14,26,43,.12);color:var(--ink);font-size:.82rem}
.lead{font-size:1.08rem;line-height:1.7;color:var(--stone)}
.grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:24px}
.card{background:#fff;border:1px solid rgba(14,26,43,.08);border-radius:var(--radius);padding:22px;box-shadow:var(--shadow)}
footer{background:var(--navy);color:#d3dcee;padding:44px 0;margin-top:40px}
.footer-grid{display:grid;grid-template-columns:2fr 1fr 1fr;gap:24px}
.topnav{display:flex;align-items:center;gap:24px;white-space:nowrap;flex-wrap:nowrap}
.topnav a{padding:0 .25rem;letter-spacing:.2px}
.topnav .btn.alt{height:40px;line-height:40px;padding:0 16px}
</style>
</head>
<body>
<header>
<div class="container nav">
<div class="brand">
<svg class="logo" viewBox="0 0 64 64" aria-hidden="true"><path d="M8 40l24-24 24 24h-8L32 24 16 40z" fill="url(#g)"/></svg>
<h1>Elevare Coaching</h1>
</div>
<nav aria-label="Primary">
<ul class="topnav">
<li><a href="#home">Home</a></li>
<li><a href="#about">About</a></li>
<li><a href="#services">Services</a></li>
<li><a href="#coaches">Our Coaches</a></li>
<li><a href="#cases">Case Studies</a></li>
<li><a href="#testimonials">Testimonials</a></li>
<li><a href="#gallery">Gallery</a></li>
<li><a href="#contact" class="btn alt">Contact</a></li>
</ul>
</nav>
</div>
</header>


<section id="home" class="hero">
<div class="container hero-inner">
<h2 class="quote">“Guidance that lifts students to reach their goals.” <small style="display:block;font-family:Inter,system-ui;font-size:1rem;opacity:.9;margin-top:8px">— Elevare Coaching</small></h2>
<div class="hero-ctas">
<a class="btn" href="#" onclick="Calendly.initPopupWidget({ url: 'https://calendly.com/elevarecoaching/consult' }); return false;">Book a Consult</a>
