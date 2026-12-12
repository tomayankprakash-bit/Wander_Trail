
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#172b25">
<title>WanderTrail — Curated Getaways & Ride Routes</title>
<meta name="description" content="Discover curated weekend getaways from Mumbai and Pune with scenic, rider-checked routes, stays and experiences.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">

<style>
:root{--forest:#19352c;--forest2:#29483c;--sage:#a9bba4;--lime:#d6e7a7;--cream:#f5f3eb;--paper:#fffefa;--ink:#1b2822;--muted:#68756d;--line:#e5e7df;--orange:#d77a4d;--shadow:0 18px 55px #19352c14}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--cream);color:var(--ink);font-family:'DM Sans',sans-serif}
button,input,select{font:inherit}
button{cursor:pointer}
.serif{font-family:'Playfair Display',serif}
.topline{background:var(--forest);color:#e8eedf;text-align:center;padding:9px 15px;font-size:11px;letter-spacing:.12em}
.nav{height:76px;display:flex;align-items:center;justify-content:space-between;padding:0 6.5%;background:#f8f7f1ed;position:sticky;top:0;z-index:20;border-bottom:1px solid #e5e7df;backdrop-filter:blur(14px)}
.brand{display:flex;align-items:center;gap:10px;color:var(--forest);font-weight:700;letter-spacing:.08em;font-size:17px}
.brandmark{width:34px;height:34px;border:1.5px solid var(--forest);border-radius:50%;display:grid;place-items:center;font-size:18px}
.navlinks{display:flex;gap:30px;align-items:center}
.navlinks a{color:#35443b;text-decoration:none;font-size:13px}
.navlinks a:hover{color:var(--orange)}
.navright{display:flex;gap:12px;align-items:center}
.iconbtn{border:1px solid var(--line);background:transparent;border-radius:50%;width:40px;height:40px;position:relative}
.cartcount{position:absolute;top:-4px;right:-4px;background:var(--orange);color:white;border-radius:20px;font-size:10px;padding:2px 5px}
.menu{display:none}
.btn{border:0;background:var(--forest);color:white;padding:14px 21px;border-radius:3px;font-size:12px;letter-spacing:.06em;transition:.2s}
.btn:hover{background:#315444;transform:translateY(-1px)}
.btn.light{background:var(--lime);color:var(--forest)}
.btn.outline{background:transparent;border:1px solid #b6c1b7;color:var(--forest)}
.hero{min-height:610px;background:linear-gradient(90deg,#12251fdc 0%,#12251f88 45%,#12251f05 100%),url('https://images.unsplash.com/photo-1473448912268-2022ce9509d8?auto=format&fit=crop&w=2000&q=88') center 48%/cover;display:flex;align-items:center;color:white;padding:80px 10% 105px;position:relative}
.hero:after{content:'WESTERN GHATS  •  MAHARASHTRA';position:absolute;right:6%;bottom:30px;font-size:10px;letter-spacing:.2em;color:#ffffffc9}
.eyebrow{font-size:10px;letter-spacing:.22em;text-transform:uppercase;color:var(--sage);font-weight:700}
.hero h1{font:600 clamp(46px,6.4vw,82px)/1.03 'Playfair Display',serif;max-width:720px;margin:20px 0}
.hero p{font-size:15px;line-height:1.8;color:#e5e9e3;max-width:480px}
.heroactions{display:flex;gap:12px;margin-top:30px}
.searchpanel{max-width:1080px;margin:-44px auto 0;position:relative;z-index:2;background:var(--paper);box-shadow:var(--shadow);padding:22px 25px;display:grid;grid-template-columns:1.4fr 1fr 1fr 1fr auto;gap:16px;align-items:end}
.field label{display:block;font-size:10px;letter-spacing:.13em;color:var(--muted);text-transform:uppercase;margin-bottom:9px}
.field select,.field input{width:100%;border:0;border-bottom:1px solid #d9ded5;background:transparent;padding:8px 2px;color:var(--ink);outline:none;font-size:13px}
.section{padding:94px 8%}
.sectionhead{display:flex;justify-content:space-between;align-items:end;margin-bottom:35px;gap:20px}
.sectionhead h2{font:600 clamp(32px,4vw,48px)/1.1 'Playfair Display',serif;color:var(--forest);margin:12px 0 0}
.sectionhead p{color:var(--muted);font-size:13px;max-width:360px;line-height:1.7}
.textlink{color:var(--forest);font-size:12px;text-decoration:none;border-bottom:1px solid var(--sage);padding-bottom:5px;white-space:nowrap}
.filters{display:flex;gap:8px;flex-wrap:wrap;margin:0 0 25px}
.chip{border:1px solid #d9ded5;background:transparent;border-radius:30px;padding:9px 15px;font-size:11px;color:#526157}
.chip.active,.chip:hover{background:var(--forest);color:white;border-color:var(--forest)}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
.tripcard{background:var(--paper);box-shadow:0 5px 25px #19352c0a;transition:.25s;overflow:hidden}
.tripcard:hover{transform:translateY(-5px);box-shadow:var(--shadow)}
.tripimg{height:235px;position:relative;background-size:cover;background-position:center}
.tag{position:absolute;top:15px;left:15px;background:#f8f7efed;padding:7px 10px;font-size:9px;letter-spacing:.12em;text-transform:uppercase;color:var(--forest)}
.heart{position:absolute;right:14px;top:13px;background:#ffffffdc;border:0;border-radius:50%;width:34px;height:34px;font-size:17px;color:var(--forest)}
.tripbody{padding:20px}
.tripmeta{display:flex;justify-content:space-between;color:var(--muted);font-size:10px;letter-spacing:.08em;text-transform:uppercase}
.tripbody h3{font:600 25px 'Playfair Display',serif;color:var(--forest);margin:11px 0 8px}
.tripbody p{font-size:12px;line-height:1.65;color:var(--muted);min-height:40px}
.tripfoot{display:flex;justify-content:space-between;align-items:center;border-top:1px solid var(--line);padding-top:15px;margin-top:16px}
.price{font-weight:700;color:var(--forest);font-size:18px}
.price small{display:block;font-size:9px;color:var(--muted);font-weight:400;margin-top:3px}
.smallbtn{border:1px solid #cbd5ca;background:transparent;color:var(--forest);padding:10px 13px;font-size:10px;letter-spacing:.08em}
.smallbtn:hover{background:var(--forest);color:white}
.routeband{background:var(--forest);color:white;padding:88px 8%;display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center}
.routeband h2{font:600 clamp(35px,4vw,53px)/1.12 'Playfair Display',serif;margin:14px 0 18px}
.routeband p{color:#c4d0c7;font-size:13px;line-height:1.8;max-width:480px}
.mapmock{background:#dce4d5;border-radius:4px;min-height:340px;position:relative;overflow:hidden;color:var(--forest);background-image:linear-gradient(35deg,transparent 46%,#a6b89d 47%,#a6b89d 48%,transparent 49%),linear-gradient(120deg,transparent 38%,#b3c4a9 39%,#b3c4a9 40%,transparent 41%),repeating-linear-gradient(0deg,transparent 0 45px,#ffffff55 46px 47px),repeating-linear-gradient(90deg,transparent 0 55px,#ffffff55 56px 57px)}
.mapmock:before{content:'';position:absolute;width:120%;height:160px;border:4px dashed #d77a4d;border-color:transparent transparent #d77a4d transparent;border-radius:50%;transform:rotate(-28deg);top:85px;left:-5%}
.maplabel{position:absolute;background:#fffefa;padding:10px 13px;font-size:10px;box-shadow:0 4px 15px #19352c20}
.maplabel.start{top:60px;left:12%}
.maplabel.end{bottom:60px;right:9%}
.maplabel.mid{top:47%;left:47%;background:var(--forest);color:white}
.maplegend{position:absolute;left:18px;bottom:18px;background:#fffefaeb;padding:12px 15px;font-size:10px;line-height:2}
.maplegend span{margin-right:12px}
.featuregrid{display:grid;grid-template-columns:repeat(4,1fr);gap:20px;margin-top:40px}
.feature{border-top:1px solid #cfd8cc;padding:22px 5px}
.feature .symbol{font-size:23px;color:var(--orange)}
.feature h4{font:600 19px 'Playfair Display',serif;color:var(--forest);margin:15px 0 8px}
.feature p{font-size:11px;color:var(--muted);line-height:1.7}
.proband{background:#e8eadf;padding:65px 8%;display:flex;align-items:center;justify-content:space-between;gap:30px}
.proband h2{font:600 38px 'Playfair Display',serif;color:var(--forest);margin:10px 0}
.proband p{font-size:12px;color:var(--muted);line-height:1.8;max-width:550px}
.proprice{font:600 30px 'Playfair Display',serif;color:var(--forest);white-space:nowrap}
.proprice small{font:400 11px 'DM Sans',sans-serif;color:var(--muted)}
.stories{display:grid;grid-template-columns:1.2fr .8fr;gap:22px}
.storybig{min-height:390px;background:linear-gradient(0deg,#14271fbb,transparent 70%),url('https://images.unsplash.com/photo-1519904981063-b0cf448d479e?auto=format&fit=crop&w=1200&q=85') center/cover;display:flex;align-items:end;padding:30px;color:white}
.storysmall{background:#e8eadf;padding:35px;display:flex;flex-direction:column;justify-content:space-between}
.storysmall h3{font:600 29px 'Playfair Display',serif;color:var(--forest)}
.storysmall p{font-size:12px;color:var(--muted);line-height:1.8}
.newsletter{background:#fdfcf7;text-align:center;padding:75px 20px}
.newsletter h2{font:600 39px 'Playfair Display',serif;color:var(--forest);margin:12px}
.newsletter p{font-size:12px;color:var(--muted)}
.emailform{display:flex;max-width:440px;margin:25px auto 0}
.emailform input{flex:1;border:1px solid var(--line);padding:14px;background:transparent;min-width:0}
.emailform button{border-radius:0}
.footer{background:#13271f;color:#dce4db;padding:55px 8% 25px}
.footergrid{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:35px}
.footer p,.footer a{color:#aebdb1;font-size:11px;line-height:2;text-decoration:none}
.footer h4{font-size:11px;letter-spacing:.13em;text-transform:uppercase}
.footbottom{border-top:1px solid #ffffff24;margin-top:40px;padding-top:20px;color:#8fa194;font-size:10px;display:flex;justify-content:space-between}
.modalback{position:fixed;inset:0;background:#101d18a8;z-index:50;display:none;align-items:center;justify-content:center;padding:18px}
.modalback.show{display:flex}
.modal{background:var(--paper);max-width:560px;width:100%;max-height:90vh;overflow:auto;padding:30px;position:relative}
.close{position:absolute;right:17px;top:14px;border:0;background:transparent;font-size:25px;color:var(--forest)}
.modal h2{font:600 32px 'Playfair Display',serif;color:var(--forest);margin:8px 0 12px}
.modal p{font-size:12px;color:var(--muted);line-height:1.8}
.modalrow{display:flex;justify-content:space-between;border-bottom:1px solid var(--line);padding:12px 0;font-size:12px}
.modalactions{display:flex;gap:10px;margin-top:20px}
.toast{position:fixed;bottom:22px;left:50%;transform:translate(-50%,20px);background:var(--forest);color:white;padding:13px 20px;font-size:12px;opacity:0;pointer-events:none;transition:.25s;z-index:80}
.toast.show{opacity:1;transform:translate(-50%,0)}
.cartdrawer{position:fixed;right:-420px;top:0;height:100vh;width:min(400px,100%);background:var(--paper);z-index:60;padding:28px;box-shadow:-15px 0 45px #0002;transition:.3s;overflow:auto}
.cartdrawer.open{right:0}
.cartitem{display:flex;justify-content:space-between;gap:12px;padding:15px 0;border-bottom:1px solid var(--line);font-size:12px}
.cartitem button{border:0;background:none;color:var(--orange)}
.carttotal{display:flex;justify-content:space-between;font-weight:700;margin:22px 0;color:var(--forest)}
.empty{text-align:center;padding:45px 0;color:var(--muted);font-size:13px}
.notice{font-size:10px;color:var(--muted);line-height:1.6;margin-top:14px}
.mobilelinks{display:none}

/* Responsive layout */
@media(max-width:900px){
.nav{padding:0 5%}
.navlinks{gap:15px}
.searchpanel{margin:0 5%;grid-template-columns:repeat(2,1fr)}
.searchpanel .btn{grid-column:span 2}
.section{padding:70px 5%}
.cards{grid-template-columns:repeat(2,1fr)}
.routeband{padding:70px 5%;gap:30px}
.featuregrid{grid-template-columns:repeat(2,1fr)}
.footergrid{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:640px){
.nav{height:65px}
.navlinks{display:none}
.menu{display:block}
.hero{min-height:570px;padding:65px 7% 90px;background-position:58% center}
.hero h1{font-size:52px}
.hero p{font-size:13px}
.heroactions{flex-wrap:wrap}
.searchpanel{grid-template-columns:1fr 1fr;padding:18px;margin:0}
.sectionhead{display:block}
.sectionhead p{margin-top:15px}
.cards{grid-template-columns:1fr}
.tripimg{height:250px}
.routeband{grid-template-columns:1fr}
.mapmock{min-height:280px}
.proband{display:block}
.proprice{margin:20px 0}
.stories{grid-template-columns:1fr}
.storybig{min-height:300px}
.footergrid{grid-template-columns:1fr 1fr}
.footbottom{display:block;line-height:2}
.mobilelinks.show{display:flex;position:absolute;top:65px;left:0;right:0;background:var(--paper);padding:20px 7%;flex-direction:column;gap:18px;box-shadow:var(--shadow)}
.mobilelinks a{color:var(--forest);text-decoration:none;font-size:13px}
}

/* Touring-platform additions */
.destinations{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}
.destination{height:330px;position:relative;overflow:hidden;color:white;background-size:cover;background-position:center;cursor:pointer;isolation:isolate}
.destination:before{content:"";position:absolute;inset:0;background:linear-gradient(0deg,#10251edb,transparent 68%);z-index:-1;transition:.35s}
.destination:hover:before{background:linear-gradient(0deg,#10251eef,#10251e22 85%)}
.destination .dtext{position:absolute;left:20px;right:18px;bottom:20px}
.destination .dtext small{font-size:9px;letter-spacing:.18em;text-transform:uppercase;color:#d8e5c7}
.destination .dtext h3{font:600 25px 'Playfair Display',serif;margin:8px 0}
.destination .dtext span{font-size:11px;color:#e7eee6}
.destination .darrow{position:absolute;right:18px;top:18px;width:36px;height:36px;border:1px solid #ffffff99;border-radius:50%;display:grid;place-items:center}
.tourstrip{background:#e8eadf;padding:76px 8%}
.tourstriphead{display:flex;justify-content:space-between;align-items:end;gap:20px;margin-bottom:28px}
.tourstriphead h2{font:600 clamp(32px,4vw,48px)/1.1 'Playfair Display',serif;color:var(--forest);margin:12px 0 0}
.tourlist{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.touritem{background:var(--paper);display:grid;grid-template-columns:115px 1fr;min-height:145px}
.touritem img{width:100%;height:100%;object-fit:cover}
.touritem .tourcopy{padding:17px}
.touritem small{font-size:9px;letter-spacing:.13em;color:var(--muted);text-transform:uppercase}
.touritem h3{font:600 19px 'Playfair Display',serif;color:var(--forest);margin:7px 0}
.touritem p{font-size:11px;line-height:1.5;color:var(--muted);margin:0}
.reviewgrid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.review{background:#fffefa;padding:25px;border:1px solid var(--line)}
.review .stars{color:#c67a4d;letter-spacing:.12em}
.review p{font:italic 17px/1.65 'Playfair Display',serif;color:var(--forest)}
.review small{font-size:10px;letter-spacing:.1em;color:var(--muted);text-transform:uppercase}
.faqgrid{display:grid;grid-template-columns:.8fr 1.2fr;gap:55px}
.faqgrid h2{font:600 42px 'Playfair Display',serif;color:var(--forest);margin:12px 0}
.faq details{border-bottom:1px solid #d9ded5;padding:17px 0}
.faq summary{cursor:pointer;list-style:none;font-size:13px;font-weight:600;color:var(--forest)}
.faq summary:after{content:"+";float:right;font-size:19px}
.faq details[open] summary:after{content:"−"}
.faq details p{font-size:12px;line-height:1.8;color:var(--muted);max-width:650px}
.tourform{display:grid;grid-template-columns:repeat(2,1fr);gap:13px;margin-top:18px}
.tourform input,.tourform select,.tourform textarea{width:100%;padding:13px;border:1px solid var(--line);background:#fffefa;color:var(--ink);font:12px 'DM Sans',sans-serif}
.tourform textarea{grid-column:1/-1;min-height:90px;resize:vertical}
.tourform button{justify-self:start}
@media(max-width:900px){
.destinations{grid-template-columns:repeat(2,1fr)}
.tourlist{grid-template-columns:repeat(2,1fr)}
.faqgrid{grid-template-columns:1fr;gap:20px}
}
@media(max-width:600px){
.destinations{grid-template-columns:1fr 1fr;gap:9px}
.destination{height:245px}
.destination .dtext h3{font-size:20px}
.tourstrip{padding:55px 6%}
.tourlist{grid-template-columns:1fr}
.reviewgrid{grid-template-columns:1fr}
.tourform{grid-template-columns:1fr}
.tourform textarea{grid-column:auto}
.tourstriphead{display:block}
.faqgrid h2{font-size:34px}
}
</style>
</head>

<body>
<div class="topline">A LITTLE FURTHER. A LOT MORE WONDER. &nbsp; · &nbsp; WEEKEND ESCAPES, REIMAGINED</div>

<nav class="nav">
<a class="brand" href="#home" style="text-decoration:none"><span class="brandmark">✳</span> WANDERTRAIL</a>
<div class="navlinks">
<a href="#getaways">Getaways</a>
<a href="#destinations">Destinations</a>
<a href="#tour-highlights">Tour highlights</a>
<a href="#routes">Ride & Drive</a>
<a href="#why">Why WanderTrail</a>
<a href="#stories">Field Notes</a>
</div>
<div class="navright">
<button class="iconbtn" id="cartOpen" aria-label="Open cart">♧<span class="cartcount" id="cartCount">0</span></button>
<button class="btn" onclick="document.querySelector('#getaways').scrollIntoView()">EXPLORE TRIPS</button>
<button class="iconbtn menu" id="menuBtn">☰</button>
</div>
<div class="mobilelinks" id="mobileLinks">
<a href="#getaways">Getaways</a>
<a href="#destinations">Destinations</a>
<a href="#tour-highlights">Tour highlights</a>
<a href="#routes">Ride & Drive Routes</a>
<a href="#why">Why WanderTrail</a>
<a href="#stories">Field Notes</a>
</div>
</nav>

<header class="hero" id="home">
<div>
<div class="eyebrow">THE WESTERN GHATS ARE CALLING</div>
<h1>Find your<br><em>kind of wild.</em></h1>
<p>Thoughtfully curated escapes. Roads worth remembering. Every little detail, figured out — so all you have to do is go.</p>
<div class="heroactions">
<button class="btn light" onclick="document.querySelector('#getaways').scrollIntoView()">FIND YOUR GETAWAY&nbsp; ↗</button>
<button class="btn" style="background:#ffffff20;border:1px solid #ffffff80" onclick="document.querySelector('#routes').scrollIntoView()">EXPLORE THE ROUTES</button>
</div>
</div>
</header>

<section class="searchpanel" aria-label="Find a trip">
<div class="field"><label>I'm leaving from</label>
<select id="origin"><option>Mumbai</option><option>Pune</option><option>Navi Mumbai</option><option>Thane</option></select></div>
<div class="field"><label>Going somewhere?</label>
<select id="destination"><option value="All">Anywhere</option><option value="Mountains">Mountains</option><option value="Coast">Coast</option><option value="Forest">Forest</option></select></div>
<div class="field"><label>Distance</label>
<select id="distance"><option value="400">Any distance</option><option value="150">Under 150 km</option><option value="250">Under 250 km</option><option value="400">Under 400 km</option></select></div>
<div class="field"><label>Travel style</label>
<select id="vehicle"><option>Any vehicle</option><option>Motorcycle</option><option>Self-drive car</option></select></div>
<button class="btn" id="searchTrips">FIND TRIPS ↗</button>
</section>

<section class="section" id="getaways">
<div class="sectionhead">
<div><div class="eyebrow">CURATED FOR THE CURIOUS</div><h2>Leave the usual behind.</h2></div>
<p>Little escapes, big memories. Pick a place, choose your pace, and let the road do the rest.</p>
</div>
<div class="filters">
<button class="chip active" data-filter="All">All getaways</button>
<button class="chip" data-filter="Mountains">Mountain air</button>
<button class="chip" data-filter="Coast">Coastal roads</button>
<button class="chip" data-filter="Forest">Into the wild</button>
</div>
<div class="cards" id="tripCards">
<article class="tripcard" data-type="Mountains" data-km="120" data-title="Lonavala slow escape">
<div class="tripimg" style="background-image:url('https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=900&q=85')">
<span class="tag">Mountain air</span><button class="heart" aria-label="Save Lonavala" onclick="toggleHeart(this)">♡</button></div>
<div class="tripbody">
<div class="tripmeta"><span>From Mumbai · 120 km</span><span>2 days / 1 night</span></div>
<h3>Lonavala slow escape</h3>
<p>Valley views, a tucked-away stay and winding roads through the Sahyadris.</p>
<div class="tripfoot"><div class="price">₹4,999<small>per person · indicative</small></div>
<button class="smallbtn" onclick="openTrip('Lonavala slow escape',4999,'120 km','2 days / 1 night','Valley views, a tucked-away stay and winding roads through the Sahyadris.')">DISCOVER ↗</button></div>
</div></article>

<article class="tripcard" data-type="Coast" data-km="210" data-title="Alibaug by the sea">
<div class="tripimg" style="background-image:url('https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=900&q=85')">
<span class="tag">Coastal roads</span><button class="heart" aria-label="Save Alibaug" onclick="toggleHeart(this)">♡</button></div>
<div class="tripbody">
<div class="tripmeta"><span>From Mumbai · 95 km</span><span>2 days / 1 night</span></div>
<h3>Alibaug by the sea</h3>
<p>Salt in the air, slow beach mornings and a handpicked coastal hideaway.</p>
<div class="tripfoot"><div class="price">₹5,499<small>per person · indicative</small></div>
<button class="smallbtn" onclick="openTrip('Alibaug by the sea',5499,'95 km','2 days / 1 night','Salt in the air, slow beach mornings and a handpicked coastal hideaway.')">DISCOVER ↗</button></div>
</div></article>

<article class="tripcard" data-type="Forest" data-km="280" data-title="Bhandardara wild weekend">
<div class="tripimg" style="background-image:url('https://images.unsplash.com/photo-1448375240586-882707db888b?auto=format&fit=crop&w=900&q=85')">
<span class="tag">Into the wild</span><button class="heart" aria-label="Save Bhandardara" onclick="toggleHeart(this)">♡</button></div>
<div class="tripbody">
<div class="tripmeta"><span>From Pune · 170 km</span><span>2 days / 1 night</span></div>
<h3>Bhandardara wild weekend</h3>
<p>Forest trails, lakeside stillness and starry skies far from the rush.</p>
<div class="tripfoot"><div class="price">₹6,299<small>per person · indicative</small></div>
<button class="smallbtn" onclick="openTrip('Bhandardara wild weekend',6299,'170 km','2 days / 1 night','Forest trails, lakeside stillness and starry skies far from the rush.')">DISCOVER ↗</button></div>
</div></article>
</div>
<p class="notice">Concept showcase: destinations, packages, imagery and prices are illustrative examples for the student project, not live bookable inventory.</p>
</section>

<section class="section" id="destinations">
<div class="sectionhead">
<div><div class="eyebrow">THE ROAD IS CALLING</div><h2>Find a place that moves you.</h2></div>
<p>From mist-covered ghats to quiet coastal roads, discover handpicked escapes that begin where the city ends.</p>
</div>
<div class="destinations">
<article class="destination" style="background-image:url('https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=900&q=85')" onclick="destinationSearch('Mountains')">
<div class="darrow">↗</div><div class="dtext"><small>Highland escape · 2–3 days</small><h3>Bhandardara</h3><span>Waterfalls · Lakes · Ghats</span></div>
</article>
<article class="destination" style="background-image:url('https://images.unsplash.com/photo-1512343879784-a960bf40e7f2?auto=format&fit=crop&w=900&q=85')" onclick="destinationSearch('Coast')">
<div class="darrow">↗</div><div class="dtext"><small>Coastal escape · 2–4 days</small><h3>Konkan Coast</h3><span>Sea roads · Forts · Homestays</span></div>
</article>
<article class="destination" style="background-image:url('https://images.unsplash.com/photo-1473448912268-2022ce9509d8?auto=format&fit=crop&w=900&q=85')" onclick="destinationSearch('Mountains')">
<div class="darrow">↗</div><div class="dtext"><small>Forest route · 1–2 days</small><h3>Malshej Ghat</h3><span>Curves · Clouds · Viewpoints</span></div>
</article>
<article class="destination" style="background-image:url('https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=900&q=85')" onclick="destinationSearch('Mountains')">
<div class="darrow">↗</div><div class="dtext"><small>Mountain retreat · 2 days</small><h3>Mahabaleshwar</h3><span>Valleys · Strawberry trails</span></div>
</article>
</div>
<div style="text-align:center;margin-top:25px"><a class="textlink" href="#getaways">EXPLORE CURATED GETAWAYS ↗</a></div>
</section>

<section class="tourstrip" id="tour-highlights">
<div class="tourstriphead">
<div><div class="eyebrow">ROUTES MADE FOR THE WEEKEND</div><h2>Pick your next escape.</h2></div>
<span class="textlink">CURATED FROM MUMBAI & PUNE</span>
</div>
<div class="tourlist">
<article class="touritem">
<img src="https://images.unsplash.com/photo-1519681393784-d120267933ba?auto=format&fit=crop&w=400&q=80" alt="Mountain landscape">
<div class="tourcopy"><small>Adventure · 3 days</small><h3>Into the Sahyadris</h3><p>Mountain roads, lake-side stays and slow mornings.</p></div>
</article>
<article class="touritem">
<img src="https://images.unsplash.com/photo-1500375592092-40eb2168fd21?auto=format&fit=crop&w=400&q=80" alt="Coastline">
<div class="tourcopy"><small>Coastal · 2 days</small><h3>Salt in the Air</h3><p>Follow the coast for seafood, forts and sea views.</p></div>
</article>
<article class="touritem">
<img src="https://images.unsplash.com/photo-1470770841072-f978cf4d019e?auto=format&fit=crop&w=400&q=80" alt="Lake and mountains">
<div class="tourcopy"><small>Slow travel · 2 days</small><h3>Lake Country</h3><p>A quiet reset with scenic roads and nature stays.</p></div>
</article>
</div>
</section>

<section class="section" id="make-your-tour">
<div class="sectionhead">
<div><div class="eyebrow">YOUR ROAD. YOUR RULES.</div><h2>Make your own tour.</h2></div>
<p>Have a destination in mind? Tell us how you like to travel and shape a getaway around your crew.</p>
</div>
<div class="stories">
<div class="storybig" style="background-image:linear-gradient(0deg,#14271f88,transparent 75%),url('https://images.unsplash.com/photo-1558981806-ec527fa84c39?auto=format&fit=crop&w=1200&q=85')">
<div><div class="eyebrow" style="color:#dce8c7">BUILT AROUND YOUR JOURNEY</div><h2 class="serif" style="font-size:36px;margin:10px 0">The best route is the one you choose.</h2></div>
</div>
<div class="storysmall">
<div><div class="eyebrow">PERSONALISED GETAWAY</div><h3>Let's plan a road trip that feels like yours.</h3>
<p>Choose your start point, destination, travel month and terrain. Our team can help shape the route, stay and experiences.</p>
<form class="tourform" id="customTourForm">
<input name="name" placeholder="Your name" required>
<input name="email" type="email" placeholder="Email address" required>
<select name="origin" required><option value="">Starting from</option><option>Mumbai</option><option>Pune</option><option>Other</option></select>
<input name="destination" placeholder="Where do you want to go?" required>
<select name="vehicle"><option>Motorcycle</option><option>Self-drive car</option><option>Rental bike</option></select>
<select name="terrain"><option>Mountains & ghats</option><option>Coastal roads</option><option>Forest & countryside</option><option>Mixed terrain</option></select>
<textarea name="notes" placeholder="Dates, group size or anything else we should know"></textarea>
<button class="btn" type="submit">SEND TRIP ENQUIRY ↗</button>
</form>
</div>
</div>
</section>

<section class="section" id="community" style="background:#e8eadf">
<div class="sectionhead">
<div><div class="eyebrow">REAL PEOPLE. REAL ROAD NOTES.</div><h2>Good journeys are shared.</h2></div>
<p>WanderTrail is built around honest experiences, useful route reports and a community that looks out for one another.</p>
</div>
<div class="reviewgrid">
<article class="review"><div class="stars">★★★★★</div><p>“The trip should feel like an escape, not a spreadsheet. One place for the stay and the route makes that possible.”</p><small>WanderTrail concept · Weekend traveller</small></article>
<article class="review"><div class="stars">★★★★★</div><p>“Knowing where the fuel stops and viewpoints are before leaving makes a long ride feel more considered.”</p><small>WanderTrail concept · Motorcycle rider</small></article>
<article class="review"><div class="stars">★★★★★</div><p>“A verified stay and clear road notes are exactly what we want before heading out for a couple's drive.”</p><small>WanderTrail concept · Self-drive traveller</small></article>
</div>
<p class="notice" style="margin-top:16px">These are illustrative sample testimonials for the student prototype, not verified customer reviews.</p>
</section>

<section class="section" id="faq">
<div class="faqgrid">
<div><div class="eyebrow">GOOD TO KNOW BEFORE YOU GO</div><h2>A few things you might be wondering.</h2><p style="font-size:13px;line-height:1.8;color:var(--muted)">Clear information makes for better journeys. Here's how WanderTrail is designed to work.</p></div>
<div class="faq">
<details><summary>What is WanderTrail?</summary><p>WanderTrail is a curated travel platform that brings weekend getaways, stays, activities and rider-checked ride or drive routes together in one place.</p></details>
<details><summary>Where will the first getaways start from?</summary><p>The initial launch plan focuses on weekend getaways starting from Mumbai, Navi Mumbai, Thane and Pune.</p></details>
<details><summary>Can I travel by car as well as motorcycle?</summary><p>Yes. The platform is designed for both motorcycle riders and self-drive car travellers. Selected packages may also support bike rentals.</p></details>
<details><summary>What do route checks include?</summary><p>Route information is planned to cover scenic stretches, road condition, potholes, wildlife zones, viewpoints, fuel stops and safety or help points. Each live route should show its last-verified date.</p></details>
<details><summary>What is WanderTrail Pro?</summary><p>WanderTrail Pro is a proposed optional subscription at approximately ₹149 per month, with planned offline maps, GPX downloads and detailed road layers.</p></details>
<details><summary>Are the prices and route ratings live?</summary><p>No. This student-project prototype uses illustrative sample packages and route information. A live platform would confirm partner availability, final prices, taxes and route verification before booking.</p></details>
</div>
</div>
</section>

<section class="routeband" id="routes">
<div>
<div class="eyebrow">NOT JUST THE DESTINATION</div>
<h2>The journey is<br><em>part of the story.</em></h2>
<p>Regular maps get you there. WanderTrail helps you enjoy getting there. Explore rider-checked route insights designed around the things that matter on the road.</p>
<button class="btn light" onclick="openRoute()">EXPLORE A SAMPLE ROUTE ↗</button>
</div>
<div class="mapmock">
<div class="maplabel start">● START · PUNE</div>
<div class="maplabel mid">✦ VIEWPOINT</div>
<div class="maplabel end">● Bhandardara</div>
<div class="maplegend"><div><span>◉</span> Scenic stretch</div><div><span>⛽</span> Fuel stop</div><div><span>＋</span> Help point</div></div>
</div>
</section>

<section class="section" id="why">
<div class="sectionhead">
<div><div class="eyebrow">THE WANDERTRAIL DIFFERENCE</div><h2>More than a pin on a map.</h2></div>
<p>We bring the getaway and the getting-there together — thoughtfully, transparently and with a little more care.</p>
</div>
<div class="featuregrid">
<div class="feature"><div class="symbol">⌁</div><h4>Rider-checked routes</h4><p>Scenery, road conditions, potholes and viewpoints informed by rider reports and team checks.</p></div>
<div class="feature"><div class="symbol">⌂</div><h4>Handpicked stays</h4><p>Curated stays and activities in one place, so planning feels less like another job.</p></div>
<div class="feature"><div class="symbol">⛽</div><h4>Roadside essentials</h4><p>Useful fuel stops, wildlife zones and help points along the route.</p></div>
<div class="feature"><div class="symbol">♡</div><h4>Real voices</h4><p>Honest guest and rider feedback, with route checks carrying a visible verification date.</p></div>
</div>
</section>

<section class="proband">
<div>
<div class="eyebrow">FOR THE ONES WHO GO FURTHER</div>
<h2>Meet WanderTrail Pro.</h2>
<p>Take your route planning offline. Get GPX downloads and detailed road layers for when the signal takes a little break. Your next adventure deserves a plan B.</p>
</div>
<div><div class="proprice">₹149 <small>/ month</small></div><button class="btn" onclick="showToast('WanderTrail Pro subscription is a concept feature in this demo.')">DISCOVER PRO ↗</button></div>
</section>

<section class="section" id="stories">
<div class="sectionhead">
<div><div class="eyebrow">NOTES FROM THE ROAD</div><h2>Stories worth taking the long way for.</h2></div>
<a class="textlink" href="#newsletter">GET THE WEEKEND DROP ↗</a>
</div>
<div class="stories">
<div class="storybig">
<div><div class="eyebrow" style="color:#dce8c7">FIELD NOTE 001 · THE GHATS</div><h2 class="serif" style="font-size:36px;margin:10px 0">A road with room to breathe.</h2><div style="font-size:11px;color:#e5e9e3">A little inspiration for your next open weekend.</div></div>
</div>
<div class="storysmall">
<div><div class="eyebrow">THE WANDERTRAIL PROMISE</div><h3>Go curious.<br>Come back with stories.</h3><p>From a quick coastal reset to a winding mountain ride, we're here to make the planning simpler and the journey richer.</p></div>
<a href="#getaways" class="textlink">FIND YOUR NEXT STORY ↗</a>
</div>
</div>
</section>

<section class="newsletter" id="newsletter">
<div class="eyebrow">A GOOD WEEKEND STARTS HERE</div>
<h2>Get a little lost. (The good kind.)</h2>
<p>Get our weekly getaway drop, route notes and road updates.</p>
<form class="emailform" id="newsletterForm">
<input type="email" placeholder="Your email address" required aria-label="Email address">
<button class="btn">COUNT ME IN ↗</button>
</form>
<div class="notice" id="newsletterMsg">No spam. Just roads worth riding and places worth finding.</div>
</section>

<footer class="footer">
<div class="footergrid">
<div><div class="brand" style="color:#e7eddf"><span class="brandmark" style="border-color:#a9bba4">✳</span> WANDERTRAIL</div><p style="max-width:270px">Curated getaways. Rider-checked routes. More reasons to take the long way home.</p></div>
<div><h4>Explore</h4><a href="#getaways">Getaways</a><a href="#destinations">Destinations</a><a href="#tour-highlights">Tour highlights</a><br><a href="#routes">Ride & Drive Routes</a><br><a href="#why">WanderTrail Pro</a></div>
<div><h4>Community</h4><a href="#stories">Field Notes</a><br><a href="#newsletter">Weekly Getaway Drop</a><br><a href="#why">Road Safety</a></div>
<div><h4>Say hello</h4><a href="mailto:hello@wandertrail.example">hello@wandertrail.example</a><br><a href="#newsletter">Instagram · YouTube</a><br><a href="#newsletter">WhatsApp Support</a></div>
</div>
<div class="footbottom"><span>© 2026 WANDERTRAIL · A STUDENT E-COMMERCE PROJECT</span><span>Ride responsibly. Respect the road. Leave no trace.</span></div>
</footer>

<div class="modalback" id="tripModal" onclick="if(event.target===this)closeModal('tripModal')">
<div class="modal">
<button class="close" onclick="closeModal('tripModal')">×</button>
<div class="eyebrow">YOUR NEXT LITTLE ESCAPE</div>
<h2 id="modalTitle">Trip title</h2>
<p id="modalDesc"></p>
<div class="modalrow"><span>Route distance</span><b id="modalKm"></b></div>
<div class="modalrow"><span>Duration</span><b id="modalDuration"></b></div>
<div class="modalrow"><span>Package estimate</span><b id="modalPrice"></b></div>
<p>Illustrative package concept. A real booking flow would confirm dates, partner availability, inclusions and final taxes before payment.</p>
<div class="modalactions"><button class="btn" id="addTrip">ADD TO TRIP PLAN</button><button class="btn outline" onclick="closeModal('tripModal')">KEEP EXPLORING</button></div>
</div>
</div>

<div class="modalback" id="routeModal" onclick="if(event.target===this)closeModal('routeModal')">
<div class="modal">
<button class="close" onclick="closeModal('routeModal')">×</button>
<div class="eyebrow">SAMPLE ROUTE PREVIEW</div>
<h2>Pune → Bhandardara</h2>
<p>A concept route card showing the kind of road intelligence WanderTrail aims to provide. This is not live navigation or a verified route.</p>
<div class="modalrow"><span>Scenic rating</span><b>4.8 / 5 · illustrative</b></div>
<div class="modalrow"><span>Road condition</span><b>Check before departure</b></div>
<div class="modalrow"><span>Fuel & rest stops</span><b>Plan stops along the way</b></div>
<div class="modalrow"><span>Safety reminder</span><b>Avoid night riding in unfamiliar stretches</b></div>
<p>Route data should display a last-verified date and real rider reports before launch.</p>
<button class="btn" onclick="closeModal('routeModal')">GOT IT</button>
</div>
</div>

<aside class="cartdrawer" id="cartDrawer">
<button class="close" id="cartClose">×</button>
<div class="eyebrow">YOUR WEEKEND PLAN</div>
<h2 class="serif" style="font-size:30px;color:var(--forest)">Trip shortlist</h2>
<div id="cartItems"><div class="empty">Your shortlist is waiting for a little adventure.</div></div>
<div id="cartSummary" style="display:none">
<div class="carttotal"><span>Estimated total</span><span id="cartTotal"></span></div>
<button class="btn" style="width:100%" onclick="showToast('Demo only — checkout and payments are not connected.');">CONTINUE TO BOOKING ↗</button>
<p class="notice">No payment is collected in this prototype.</p>
</div>
</aside>
<div class="toast" id="toast"></div>

<script>
const cart=[];
let selectedTrip=null;

const $=s=>document.querySelector(s);

function showToast(msg){
 const t=$('#toast');
 t.textContent=msg;
 t.classList.add('show');
 clearTimeout(window.toastTimer);
 window.toastTimer=setTimeout(()=>t.classList.remove('show'),2600);
}

function toggleHeart(b){
 b.textContent=b.textContent==='♡'?'♥':'♡';
 b.style.color=b.textContent==='♥'?'#d77a4d':'var(--forest)';
 showToast(b.textContent==='♥'?'Saved to your favourites':'Removed from favourites');
}

function openTrip(name,price,km,duration,desc){
 selectedTrip={name,price,km,duration,desc};
 $('#modalTitle').textContent=name;
 $('#modalDesc').textContent=desc;
 $('#modalKm').textContent=km;
 $('#modalDuration').textContent=duration;
 $('#modalPrice').textContent='₹'+price.toLocaleString('en-IN')+' / person';
 $('#tripModal').classList.add('show');
}

function closeModal(id){
 $('#'+id).classList.remove('show');
}

$('#addTrip').addEventListener('click',()=>{
 if(selectedTrip&&!cart.some(x=>x.name===selectedTrip.name)){
  cart.push(selectedTrip);
  renderCart();
  showToast('Added to your trip shortlist');
 }else{
  showToast('This getaway is already in your shortlist');
 }
 closeModal('tripModal');
});

function renderCart(){
 $('#cartCount').textContent=cart.length;

 $('#cartItems').innerHTML=cart.length
 ?cart.map((x,i)=>`
  <div class="cartitem">
   <div>
    <b>${x.name}</b>
    <div style="color:var(--muted);margin-top:5px">${x.duration} · ${x.km}</div>
   </div>
   <div style="text-align:right">
    <b>₹${x.price.toLocaleString('en-IN')}</b><br>
    <button onclick="removeTrip(${i})">Remove</button>
   </div>
  </div>
 `).join('')
 :'<div class="empty">Your shortlist is waiting for a little adventure.</div>';

 $('#cartSummary').style.display=cart.length?'block':'none';

 $('#cartTotal').textContent='₹'+cart.reduce((s,x)=>s+x.price,0).toLocaleString('en-IN');
}

function removeTrip(i){
 cart.splice(i,1);
 renderCart();
}

$('#cartOpen').onclick=()=>$('#cartDrawer').classList.add('open');
$('#cartClose').onclick=()=>$('#cartDrawer').classList.remove('open');

function openRoute(){
 $('#routeModal').classList.add('show');
}

$('#menuBtn').onclick=()=>$('#mobileLinks').classList.toggle('show');

document.querySelectorAll('#mobileLinks a').forEach(a=>{
 a.addEventListener('click',()=>$('#mobileLinks').classList.remove('show'));
});

function filterTrips(){
 const type=$('#destination').value;
 const km=Number($('#distance').value);
 const vehicle=$('#vehicle').value;
 let count=0;

 document.querySelectorAll('.tripcard').forEach(c=>{
  const ok=(type==='All'||c.dataset.type===type)&&Number(c.dataset.km)<=km;
  c.style.display=ok?'block':'none';
  if(ok)count++;
 });

 document.querySelectorAll('.chip').forEach(c=>{
  c.classList.toggle('active',c.dataset.filter===type);
 });

 if(!count){
  showToast('No matching sample trips. Try a wider search.');
 }else{
  $('#getaways').scrollIntoView({behavior:'smooth'});
 }
}

$('#searchTrips').onclick=filterTrips;

document.querySelectorAll('.chip').forEach(c=>{
 c.onclick=()=>{
  $('#destination').value=c.dataset.filter;
  filterTrips();
 };
});

$('#newsletterForm').addEventListener('submit',e=>{
 e.preventDefault();
 $('#newsletterMsg').textContent='Thanks for joining the WanderTrail list — this demo does not store email addresses.';
 e.target.reset();
});

function destinationSearch(kind){
 const sel=$('#destination');
 if(sel){
  sel.value=kind==='Coast'?'Coast':'Mountains';
  filterTrips();
 }else{
  $('#getaways').scrollIntoView({behavior:'smooth'});
 }
}

const customForm=$('#customTourForm');

if(customForm){
 customForm.addEventListener('submit',e=>{
  e.preventDefault();

  const d=Object.fromEntries(new FormData(customForm).entries());

  const subject=encodeURIComponent('WanderTrail custom trip enquiry');

  const body=encodeURIComponent(
   `Name: ${d.name}
Email: ${d.email}
Origin: ${d.origin}
Destination: ${d.destination}
Vehicle: ${d.vehicle}
Terrain: ${d.terrain}
Notes: ${d.notes||'None'}

This is an enquiry from the WanderTrail website prototype.`
  );

  window.location.href=`mailto:hello@wandertrail.example?subject=${subject}&body=${body}`;

  showToast('Your email app will open with the trip enquiry.');
 });
}
</script>

</body>
</html>
