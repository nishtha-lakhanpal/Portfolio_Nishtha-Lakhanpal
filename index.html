<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Nishtha Lakhanpal</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@300;400;600;800&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
/* VOICE immersive, night-time, engineered: a data scientist's portfolio in the dark particle style of the references
   IDEA one 3D point cloud that is her data: it spells her name, becomes a globe, her results, clusters and a terrain as you scroll
   PICTURE a fixed full-screen WebGL-free canvas of ~4000 points with depth, pointer parallax and floating labels pinned to points
   COLOUR deep navy #060914, ink #eef1ff, pastel gradient sky #8fb6ff to lilac #c4a8ff to peach #ffb69c, mint accent
   TYPE Sora for display, Inter for text, JetBrains Mono for tiny labels
   LAYOUT framed nav on top; each section a full screen, text panel left, cloud right; phone: cloud behind, glass panels */
:root{color-scheme:dark;--bg:#060914;--panel:rgba(12,17,38,.72);--ink:#eef1ff;--mute:#a0a8c6;--line:rgba(170,185,255,.14);--sky:#8fb6ff;--lil:#c4a8ff;--peach:#ffb69c;--mint:#7ff0c4;--grad:linear-gradient(90deg,#8fb6ff,#c4a8ff 55%,#ffb69c);--ease:cubic-bezier(.76,0,.24,1);--out:cubic-bezier(.16,1,.3,1)}
*{box-sizing:border-box;min-width:0}
html{scroll-behavior:smooth}
body{margin:0;background:radial-gradient(1200px 800px at 80% 10%,#0f1a3d 0,transparent 60%),radial-gradient(900px 700px at 0% 100%,#1c1240 0,transparent 60%),var(--bg);background-attachment:fixed;color:var(--ink);font:16px/1.6 Inter,system-ui,sans-serif;overflow-x:clip}
a{color:var(--sky)}
h1,h2,h3{font-family:Sora,Inter,sans-serif;letter-spacing:-.03em;line-height:1.05;text-wrap:balance;margin:0;font-weight:600}
h2{font-size:clamp(32px,4vw,54px)}
h3{font-size:20px}
p{margin:0}
.g{background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent}
.mono{font:500 12px/1.4 "JetBrains Mono",monospace;letter-spacing:.06em;color:var(--mute)}
#stage{position:fixed;inset:0;width:100%;height:100%;z-index:0}
#labels{position:fixed;inset:0;z-index:1;pointer-events:none}
.pin{position:absolute;left:0;top:0;display:flex;align-items:center;gap:8px;transition:opacity .5s;opacity:0;will-change:transform}
.pin i{width:9px;height:9px;border:1.5px solid #fff;background:var(--bg);flex:none}
.pin span{font:500 12px "JetBrains Mono",monospace;background:#eef1ff;color:#0a0f22;padding:4px 8px;border-radius:4px;white-space:nowrap}
.pin.on{opacity:1}
nav{position:fixed;top:14px;left:max(3vw,10px);right:max(3vw,10px);z-index:5;display:flex;align-items:center;gap:10px 26px;flex-wrap:wrap;padding:12px 20px;border:1px solid var(--line);border-radius:16px;background:rgba(8,12,28,.6);backdrop-filter:blur(14px)}
nav b{font:800 18px Sora,sans-serif;letter-spacing:-.02em;margin-right:auto}
nav .links{display:flex;gap:4px 22px;flex-wrap:wrap}
nav a{position:relative;color:var(--mute);text-decoration:none;font-size:15px;padding:4px 0}
nav a::after{content:"";position:absolute;left:0;right:0;bottom:-2px;height:2px;border-radius:2px;background:var(--sky);transform:scaleX(0);transition:transform .4s var(--ease)}
nav a:hover,nav a.cur{color:var(--ink)}
nav a.cur::after,nav a:hover::after{transform:scaleX(1)}
nav .cta{color:var(--ink);border-bottom:1px solid var(--ink)}
.idx{position:fixed;right:max(2vw,10px);top:50%;translate:0 -50%;z-index:4;display:grid;gap:6px}
.idx a{font:500 12px "JetBrains Mono",monospace;color:var(--mute);text-decoration:none;padding:6px 8px;border-radius:6px;text-align:right;transition:color .3s}
.idx a.cur{color:#fff;background:rgba(143,182,255,.14)}
.clock{position:fixed;left:max(3vw,12px);bottom:16px;z-index:4}
.scrollh{position:fixed;left:50%;bottom:16px;translate:-50% 0;z-index:4;transition:opacity .5s}
main{position:relative;z-index:2}
.sec{min-height:100svh;display:grid;align-items:center;padding:110px max(5vw,16px) 70px}
.sec .in{max-width:1240px;width:100%;margin:0 auto}
.panel{max-width:560px;padding:clamp(22px,3vw,34px);border:1px solid var(--line);border-radius:22px;background:var(--panel);backdrop-filter:blur(10px)}
.panel p{color:var(--mute);margin-top:14px;font-size:17px}
.panel .mono{display:block;margin-bottom:14px}
.hero{align-items:end;padding-bottom:max(60px,9svh)}
.hero h1{font-size:clamp(40px,5.6vw,78px);font-weight:600}
.hero .sub{font:300 clamp(22px,2.6vw,34px)/1.2 Sora,sans-serif;color:#c9cfe6;margin-top:10px;letter-spacing:-.02em}
.hero .lede{color:var(--mute);font-size:17px;max-width:44ch;margin-top:18px}
.hero .heroin{max-width:760px;margin:0 auto;text-align:center}.hero .btns{justify-content:center}.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0)}
.btns{display:flex;flex-wrap:wrap;gap:12px;margin-top:28px}
.btn{display:inline-flex;align-items:center;gap:10px;min-height:48px;padding:0 24px;border-radius:24px;border:1px solid var(--line);background:rgba(255,255,255,.04);color:var(--ink);font:500 15px Inter,sans-serif;text-decoration:none;cursor:pointer;transition:transform .3s var(--out),box-shadow .3s,background .3s}
.btn.pri{background:linear-gradient(90deg,#3f8cff,#25c2e8);border:0;box-shadow:0 10px 30px -10px #3f8cff}
.btn:hover{transform:translateY(-2px);background:rgba(255,255,255,.1)}
.btn.pri:hover{box-shadow:0 14px 36px -8px #3f8cff}
.btn:focus-visible,.chip:focus-visible,.row:focus-visible,.sk:focus-visible,.idx a:focus-visible,nav a:focus-visible{outline:2px solid var(--sky);outline-offset:3px}
.facts{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px;margin-top:22px}
.fact{border:1px solid var(--line);border-radius:14px;padding:14px 16px;background:rgba(255,255,255,.03)}
.fact .n{font:600 clamp(26px,2.6vw,34px)/1.1 Sora,sans-serif;white-space:nowrap}
.fact .l{font-size:13px;color:var(--mute);margin-top:4px}
.proj ul{margin:16px 0 0;padding-left:1.1em;color:var(--mute)}
.proj li{margin:6px 0}
.tags{display:flex;flex-wrap:wrap;gap:6px;margin-top:18px}
.tag{font:500 12px "JetBrains Mono",monospace;padding:5px 10px;border-radius:6px;border:1px solid var(--line);color:#c9cfe6;transition:background .3s,color .3s}
.tag.hit{background:#eef1ff;color:#0a0f22}
.wide{max-width:1240px}
.gate{display:grid;grid-template-columns:minmax(0,.9fr) minmax(0,1.4fr);gap:0 10px;margin-top:20px}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:18px}
.chip{min-height:44px;padding:0 16px;border-radius:22px;border:1px solid var(--line);background:rgba(255,255,255,.04);color:var(--mute);font:500 15px Inter,sans-serif;cursor:pointer;transition:background .3s,color .3s}
.chip[aria-pressed=true]{background:#eef1ff;color:#0a0f22}
.fig{position:relative;min-height:380px}
.fig>svg{position:absolute;inset:0;width:100%;height:100%}
.fig text{font:500 13px "JetBrains Mono",monospace;fill:var(--mute)}
.list{display:grid;gap:8px;align-content:center}
.row{display:grid;grid-template-columns:auto minmax(0,1fr) auto;gap:4px 12px;align-items:center;padding:11px 14px;border-radius:14px;background:rgba(255,255,255,.04);border:1px solid var(--line);cursor:pointer;transition:transform .7s var(--out),background .4s}
.row.top{background:rgba(143,182,255,.14);border-color:rgba(143,182,255,.4)}
.row .rk{font:600 20px Sora,sans-serif;width:1.4em;color:var(--mute)}
.row.top .rk{color:var(--sky)}
.row .t{font-weight:600;font-size:15px;line-height:1.3}
.row .k{font-size:13px;color:var(--mute)}
.row .w{font:500 13px "JetBrains Mono",monospace;color:var(--mute);white-space:nowrap}
.bar{grid-column:2/4;height:4px;border-radius:2px;background:rgba(255,255,255,.08);overflow:hidden}
.bar i{display:block;height:100%;background:var(--grad);transition:width .8s var(--out)}
.note{margin-top:12px;font-size:13px;color:var(--mute)}
.tl{position:relative;margin-top:22px;padding-left:22px;border-left:1px solid var(--line)}
.job{position:relative;padding-bottom:22px}
.job::before{content:"";position:absolute;left:-27px;top:6px;width:9px;height:9px;border-radius:50%;background:var(--sky);box-shadow:0 0 14px var(--sky)}
.job .org{color:var(--mute);font-size:15px}
.job ul{margin:10px 0 0;padding-left:1.1em;color:var(--mute);font-size:15px}
.job li{margin:5px 0}
.skg{margin-top:18px}
.skg h3{font-size:15px;margin:16px 0 10px;color:#c9cfe6}
.sk{display:inline-flex;align-items:center;min-height:34px;margin:0 6px 8px 0;padding:0 12px;border-radius:17px;border:1px solid var(--line);background:rgba(255,255,255,.04);color:var(--ink);font:14px Inter,sans-serif;cursor:pointer;transition:background .3s,color .3s}
.sk[aria-pressed=true]{background:#eef1ff;color:#0a0f22}
.sk.used::after{content:"";width:6px;height:6px;border-radius:50%;background:var(--mint);margin-left:8px}
.skinfo{margin-top:12px;min-height:1.6em;color:var(--mute)}
.skinfo b{color:var(--ink)}
.edu{display:grid;gap:10px;margin-top:20px}
.ed{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:2px 16px;align-items:center;padding:14px 16px;border:1px solid var(--line);border-radius:14px;background:rgba(255,255,255,.03)}
.ed .sc{grid-row:1/3;grid-column:2;font:600 26px Sora,sans-serif;white-space:nowrap}
.ed .p{font-size:14px;color:var(--mute)}
.contact h2{font-size:clamp(44px,7vw,96px)}
.cl{display:grid;gap:10px;margin-top:24px}
.cr{display:flex;flex-wrap:wrap;align-items:center;gap:8px 14px;padding:14px 16px;border:1px solid var(--line);border-radius:14px;background:rgba(255,255,255,.04)}
.cr .lb{width:100%}
.cr .v{flex:1;font-weight:500;overflow-wrap:anywhere}
.cr .v a{color:var(--ink)}
.copied{font:12px "JetBrains Mono",monospace;color:var(--mint)}
footer{position:relative;z-index:2;padding:22px max(5vw,16px) 60px;color:var(--mute);font-size:14px;display:flex;flex-wrap:wrap;justify-content:space-between;gap:8px;max-width:1240px;margin:0 auto}
.loader{position:fixed;inset:0;z-index:50;display:grid;place-items:center;background:var(--bg);transition:opacity .9s var(--ease),visibility .9s}
.loader.done{opacity:0;visibility:hidden}
.loader .num{font:300 clamp(64px,12vw,150px)/1 Sora,sans-serif;font-variant-numeric:tabular-nums}
.loader .mono{text-align:center;margin-top:12px}
.js .rv{opacity:0;transform:translateY(36px);transition:opacity 1s var(--out),transform 1s var(--out)}
.js .rv.on{opacity:1;transform:none}
@media(max-width:900px){.idx{display:none}.gate{grid-template-columns:minmax(0,1fr)}.fig{min-height:140px}}
@media(max-width:760px){.sec{align-items:end;padding-top:46svh}.hero{padding-top:62svh}.panel{max-width:none}nav .links{overflow-x:auto;flex-wrap:nowrap;width:100%}nav .links a{flex:none}.clock,.scrollh{display:none}}
@media(prefers-reduced-motion:reduce){*{transition:none!important;scroll-behavior:auto!important}.js .rv{opacity:1;transform:none}.loader{display:none}}
</style>
</head>
<body>
<div class="loader" id="loader" aria-hidden="true"><div><div class="num" id="lnum">0</div><div class="mono">loading the point cloud</div></div></div>
<canvas id="stage" aria-hidden="true"></canvas>
<div id="labels" aria-hidden="true"></div>

<nav><b>NL</b><span class="links" id="navl"><a href="#s0">Home</a><a href="#s1">About</a><a href="#s2">Work</a><a href="#s5">Match</a><a href="#s6">Experience</a><a href="#s7">Skills</a></span><a class="cta" href="#s8" style="text-decoration:none">Contact ↗</a></nav>
<div class="idx" id="idx"></div>
<div class="clock mono" id="clock">00:00:00:00</div>
<div class="scrollh mono" id="scrollh">SCROLL</div>

<main>
<section class="sec hero" id="s0" data-shape="name"><div class="in"><div class="heroin">
  <h1 class="sr">Nishtha Lakhanpal</h1>
  <p class="sub rv">Data scientist and ML engineer, <span class="g">turning data into decisions.</span></p>
  <div class="btns rv"><a class="btn pri" href="#s2">See my work ↗</a><a class="btn" href="#s8">Get in touch</a></div>
</div></div></section>

<section class="sec" id="s1" data-shape="globe"><div class="in"><div class="panel rv">
  <span class="mono">01 · ABOUT</span>
  <h2>From electrical engineering to <span class="g">data science.</span></h2>
  <p>I studied EEE in Delhi, spent a year at Accenture building test automation and defect analytics for a national telecom, and am now doing my M.Tech in Data Science at NIT Jalandhar, where I research Web API recommendation.</p>
  <div class="facts">
    <div class="fact"><div class="n g">0.658</div><div class="l">NDCG@10 over 21,657 APIs</div></div>
    <div class="fact"><div class="n g">+20–33%</div><div class="l">recall on unseen APIs, sparse data</div></div>
    <div class="fact"><div class="n g">93%</div><div class="l">accuracy, NLP depression detection</div></div>
    <div class="fact"><div class="n g">1 yr</div><div class="l">industry experience, Accenture</div></div>
  </div>
</div></div></section>

<section class="sec" id="s2" data-shape="t:0.658"><div class="in"><div class="panel proj rv" id="p-rgf">
  <span class="mono">02 · WORK · SEP–NOV 2026</span>
  <h2>Recommendation, <span class="g">down to the query.</span></h2>
  <p>Reliability-gated fusion for Web API recommendation: a mixture-of-experts recommender whose neural gating network weights 13 models separately for each query.</p>
  <ul><li>NDCG@10 of 0.658 on 21,657 APIs, 7–12% above an MTFM-style fusion baseline (p &lt; 0.01).</li><li>Experts include LightGCN, kNN, TF-IDF and a transformer model.</li><li>An Open Knowledge Format (OKF) layer adds lifecycle-aware ranking and lifts recall on unseen APIs by 20–33% under sparse data.</li></ul>
  <div class="tags" data-sks="Python|PyTorch|Graph Neural Networks|Sentence-Transformers|Recommender Systems"></div>
</div></div></section>

<section class="sec" id="s3" data-shape="t:93%"><div class="in"><div class="panel proj rv" id="p-dep">
  <span class="mono">03 · WORK · OCT–NOV 2025</span>
  <h2>Reading <span class="g">between the lines.</span></h2>
  <p>Depression detection using NLP: a model that flags early signs of depression in social media posts.</p>
  <ul><li>Text preprocessing, TextBlob sentiment labelling and Bag-of-Words features.</li><li>Several ML models trained and compared; XGBoost reached 93% accuracy.</li></ul>
  <div class="tags" data-sks="Python|Scikit-learn|XGBoost|NLP|Feature Engineering"></div>
</div></div></section>

<section class="sec" id="s4" data-shape="t:9→1"><div class="in"><div class="panel proj rv" id="p-veh">
  <span class="mono">04 · WORK · JUN–JUL 2024</span>
  <h2>Nine APIs, <span class="g">one system.</span></h2>
  <p>Vehicle tracking API and dashboard: nine source APIs merged into one unified API with a dedicated route per source.</p>
  <ul><li>Better data organisation and retrieval across sources.</li><li>An Intellicus dashboard showing real-time data from the consolidated API.</li></ul>
  <div class="tags" data-sks="Python|Flask|REST APIs|Intellicus"></div>
</div></div></section>

<section class="sec" id="s5" data-shape="clusters"><div class="in"><div class="panel wide rv">
  <span class="mono">05 · MATCH</span>
  <h2>Match me to <span class="g">your role.</span></h2>
  <p>Pick what you are hiring for. A small gate re-ranks my work for you, the way my recommender weights its 13 models per query.</p>
  <div class="chips" id="intents" role="group" aria-label="Role you are hiring for"></div>
  <div class="gate"><div class="fig"><svg id="wires" aria-hidden="true"></svg></div><div class="list" id="ranked" aria-live="polite"></div></div>
  <p class="note">Scores are tag overlap between the role and each item, shown as rounded shares of 100. Click a row to jump to it.</p>
</div></div></section>

<section class="sec" id="s6" data-shape="terrain"><div class="in"><div class="panel rv">
  <span class="mono">06 · EXPERIENCE</span>
  <h2>Shipped in <span class="g">production teams.</span></h2>
  <div class="tl">
    <div class="job" id="j-acc"><span class="mono">AUG 2024 – AUG 2025</span><h3 style="margin-top:4px">Associate Software Engineer</h3><div class="org">Accenture Solutions</div><ul><li>Engineered automation testing pipelines for Airtel's Postpaid and Broadband modules, capturing quality metrics across SIT and pre-production.</li><li>Analysed defect location, recurrence and resolution time to find systemic problem areas and prioritise regression testing.</li></ul><div class="tags" data-sks="Jenkins|Bitbucket|Git"></div></div>
    <div class="job" id="j-ver" style="padding-bottom:0"><span class="mono">AUG – OCT 2023</span><h3 style="margin-top:4px">Development Intern</h3><div class="org">Veracity Global</div><ul><li>Built and tested APIs and Intellicus dashboards for Punjab, Kanpur Smart City and ATCS projects.</li><li>Merged multiple APIs into one using Python, Flask and Pandas, hosted on IIS.</li></ul><div class="tags" data-sks="Python|Flask|Pandas|REST APIs|Intellicus"></div></div>
  </div>
</div></div></section>

<section class="sec" id="s7" data-shape="spiral"><div class="in"><div class="panel rv">
  <span class="mono">07 · SKILLS AND EDUCATION</span>
  <h2>The <span class="g">toolkit.</span></h2>
  <div class="skg" id="skgrid"></div>
  <p class="skinfo" id="skinfo" aria-live="polite">Tap a skill to see where I used it. A green dot means it appears in my work.</p>
  <div class="edu">
    <div class="ed"><div><b>M.Tech, Data Science</b></div><div class="p">Dr. B R Ambedkar NIT Jalandhar · 2025–2027</div><div class="sc g">7.91</div></div>
    <div class="ed"><div><b>B.Tech, Electrical and Electronics</b></div><div class="p">MAIT Delhi · 2020–2024</div><div class="sc g">8.71</div></div>
    <div class="ed"><div><b>Class XII</b></div><div class="p">Bal Bharati Public School, Delhi · 2020</div><div class="sc g">91.4%</div></div>
  </div>
  <p style="font-size:14px">Certified: Google Cloud Engineer and ML/AI (Google), Machine Learning (NPTEL), Python Programmer (Udemy). CGPAs out of 10.</p>
</div></div></section>

<section class="sec contact" id="s8" data-shape="t:hello."><div class="in"><div class="panel rv">
  <span class="mono">08 · CONTACT</span>
  <h2>Let's <span class="g">talk.</span></h2>
  <p>Open to data scientist and ML/AI engineer roles, and research collaborations in recommender systems and generative AI.</p>
  <div class="cl">
    <div class="cr"><span class="lb mono">EMAIL</span><span class="v"><a href="mailto:nishtha.lak@gmail.com">nishtha.lak@gmail.com</a></span><button class="btn" data-copy="nishtha.lak@gmail.com" id="cp-mail">Copy</button><span class="copied" id="cp-mail-s"></span></div>
    <div class="cr"><span class="lb mono">LINKEDIN</span><span class="v"><a href="https://www.linkedin.com/in/nishtha-lakhanpal-aa26b21bb" target="_blank" rel="noopener">nishtha-lakhanpal-aa26b21bb</a></span><button class="btn" data-copy="https://www.linkedin.com/in/nishtha-lakhanpal-aa26b21bb" id="cp-li">Copy</button><span class="copied" id="cp-li-s"></span></div>
  </div>
</div></div></section>
</main>
<footer><span>© Nishtha Lakhanpal, 2026 · Jalandhar, India</span><a href="#s0">Back to top ↑</a></footer>

<script>
{
const $=s=>document.querySelector(s),$$=s=>[...document.querySelectorAll(s)];
const esc=s=>String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const RM=matchMedia('(prefers-reduced-motion: reduce)').matches;
if(!RM)document.documentElement.classList.add('js');

/* ---------- content data ---------- */
const projects=[{id:"p-rgf",t:"Reliability-gated fusion for Web API recommendation"},{id:"p-dep",t:"Depression detection using NLP"},{id:"p-veh",t:"Vehicle tracking API and dashboard"}];
const jobsT={"j-acc":"Associate Software Engineer, Accenture","j-ver":"Development Intern, Veracity Global"};
const skills=[
 {g:"Machine learning",s:["Machine Learning","Deep Learning","Recommender Systems","Graph Neural Networks","Contrastive Learning","NLP","Feature Engineering","PyTorch","Sentence-Transformers","Scikit-learn","XGBoost","Pandas","NumPy","Matplotlib"]},
 {g:"Generative AI",s:["LLMs","RAG","LangChain","Prompt Engineering","VectorDB (ChromaDB)","Embeddings","Hugging Face Transformers"]},
 {g:"Languages",s:["Python","C","C++","SQL (MySQL)"]},
 {g:"Backend and tools",s:["Flask","REST APIs","Jenkins","Bitbucket","Git","Jupyter","Intellicus","LaTeX"]}
];
$$('.tags[data-sks]').forEach(t=>{t.innerHTML=t.dataset.sks.split('|').map(k=>`<span class="tag" data-sk="${esc(k)}">${esc(k)}</span>`).join('')});
const where=k=>$$('.tags[data-sks]').filter(t=>t.dataset.sks.split('|').includes(k)).map(t=>{const host=t.closest('[id]');const p=projects.find(p=>p.id===host.id);return p?p.t:jobsT[host.id]});
$("#skgrid").innerHTML=skills.map((g,gi)=>`<h3>${esc(g.g)}</h3>${g.s.map((k,i)=>`<button class="sk${where(k).length?' used':''}" id="sk-${gi}-${i}" data-k="${esc(k)}" aria-pressed="false">${esc(k)}</button>`).join('')}`).join('');
$("#skgrid").onclick=e=>{const b=e.target.closest('.sk');if(!b)return;const on=b.getAttribute('aria-pressed')!=='true',k=b.dataset.k;$$('.sk').forEach(c=>c.setAttribute('aria-pressed',c===b&&on));$$('.tag').forEach(t=>t.classList.toggle('hit',on&&t.dataset.sk===k));const info=$("#skinfo");info.textContent='';if(!on){info.textContent='Tap a skill to see where I used it.';return}const w=where(k),bb=document.createElement('b');bb.textContent=k;info.append(bb,w.length?' is used in: '+w.join('; ')+'.':' is part of my toolkit and coursework.')};

/* ---------- 3D point cloud ---------- */
const cv=$("#stage"),ctx=cv.getContext('2d');
const N=matchMedia('(max-width:760px)').matches?2600:4200;
let seed=3;const rnd=()=>(seed=seed*16807%2147483647)/2147483647;const gauss=()=>{let u=rnd()||1e-6,v=rnd();return Math.sqrt(-2*Math.log(u))*Math.cos(6.2832*v)};
const P=new Float32Array(N*3),T=new Float32Array(N*3),SP=new Float32Array(N);
for(let i=0;i<N;i++){const r=3+rnd()*3,a=rnd()*6.28,b=Math.acos(2*rnd()-1);P[i*3]=r*Math.sin(b)*Math.cos(a);P[i*3+1]=r*Math.cos(b);P[i*3+2]=r*Math.sin(b)*Math.sin(a);SP[i]=.03+rnd()*.05}
const textPts=(lines,aspect)=>{const c=document.createElement('canvas'),w=900,h=Math.round(900/aspect);c.width=w;c.height=h;const x=c.getContext('2d');x.fillStyle='#fff';x.textAlign='center';x.textBaseline='middle';
 let fs=h/(lines.length*1.05);x.font=`800 ${fs}px Sora, sans-serif`;const mw=Math.max(...lines.map(l=>x.measureText(l).width));if(mw>w*.96){fs*=w*.96/mw;x.font=`800 ${fs}px Sora, sans-serif`}
 lines.forEach((l,i)=>x.fillText(l,w/2,h/2+(i-(lines.length-1)/2)*fs*1.02));const d=x.getImageData(0,0,w,h).data,pts=[];for(let yy=0;yy<h;yy+=3)for(let xx=0;xx<w;xx+=3)if(d[(yy*w+xx)*4+3]>128)pts.push([(xx/w-.5)*2.6,-(yy/h-.5)*2.6/aspect]);return pts};
const shapes={
 name:()=>{const wide=innerWidth>760;const pts=textPts(wide?["NISHTHA","LAKHANPAL"]:["NISHTHA","LAKHANPAL"],wide?1.7:1.5);return i=>{const p=pts[Math.floor(rnd()*pts.length)];return[p[0]+(rnd()-.5)*.012,p[1]+(rnd()-.5)*.012,(rnd()-.5)*.18]}},
 globe:()=>i=>{const k=i+.5,phi=Math.acos(1-2*k/N),th=Math.PI*(1+Math.sqrt(5))*k;const r=1.05;return[r*Math.sin(phi)*Math.cos(th),r*Math.cos(phi),r*Math.sin(phi)*Math.sin(th)]},
 clusters:()=>{const C=[[-.8,.45,.2],[.75,.5,-.3],[.85,-.45,.3],[-.7,-.5,-.25],[0,0,0]];return i=>{const c=C[i%5],s=.2;return[c[0]+gauss()*s,c[1]+gauss()*s,c[2]+gauss()*s]}},
 terrain:()=>{const cols=Math.round(Math.sqrt(N*1.6));return i=>{const gx=(i%cols)/cols,gz=Math.floor(i/cols)/(N/cols);const x=(gx-.5)*3,z=(gz-.5)*1.9;const y=.22*Math.sin(x*2.1)+.18*Math.cos(z*3.2+x)+.08*Math.sin(x*5+z*4);return[x,y-.2,z]}},
 spiral:()=>i=>{const arm=i%3,t=rnd(),a=t*7+arm*2.094,r=.15+t*1.15;return[r*Math.cos(a)+gauss()*.05,gauss()*.06*(1.2-t),r*Math.sin(a)+gauss()*.05]},
 text:s=>{const pts=textPts([s],2.2);return i=>{const p=pts[Math.floor(rnd()*pts.length)];return[p[0]*1.05,p[1]*1.05,(rnd()-.5)*.22]}}
};
const pinsFor={"t:hello.":["OPEN TO ROLES","JALANDHAR, IN"],name:["PORTFOLIO 2026","DATA SCIENCE"],globe:["JALANDHAR, IN","DELHI, IN"],"t:0.658":["NDCG@10","21,657 APIs"],"t:93%":["XGBoost","ACCURACY"],"t:9→1":["9 SOURCE APIs","1 FLASK API"],clusters:["RecSys","NLP"],terrain:["Accenture","Veracity"],spiral:["PyTorch","LangChain"]};
const spinFor={"t:hello.":.3,name:.25,"t:0.658":.3,"t:93%":.3,"t:9→1":.3};
let cur='',spinAmp=1,pinIdx=[0,1];
const labels=$("#labels");labels.innerHTML='<div class="pin" id="pin0"><i></i><span></span></div><div class="pin" id="pin1"><i></i><span></span></div>';
const pins=[$("#pin0"),$("#pin1")];
const setShape=key=>{if(key===cur)return;cur=key;const f=key.startsWith('t:')?shapes.text(key.slice(2)):shapes[key]();for(let i=0;i<N;i++){const p=f(i);T[i*3]=p[0];T[i*3+1]=p[1];T[i*3+2]=p[2]}
 if(RM)P.set(T);spinAmp=spinFor[key]??1;
 const L=pinsFor[key]||[];pins.forEach(p=>p.classList.remove('on'));
 let a=0,b=0,bx=-1e9,sx=1e9;for(let i=0;i<N;i+=7){const x=T[i*3]-T[i*3+1]*.3;if(x>bx){bx=x;a=i}if(x<sx){sx=x;b=i}}pinIdx=[a,b];
 setTimeout(()=>L.forEach((t,j)=>{pins[j].querySelector('span').textContent=t;pins[j].classList.add('on')}),RM?0:900);if(RM&&W)requestAnimationFrame(frame)};
let W=0,H=0,dpr=1,mx=0,my=0,tmx=0,tmy=0,t0=performance.now(),rot=0;
const size=()=>{dpr=Math.min(2,devicePixelRatio||1);W=innerWidth;H=innerHeight;cv.width=W*dpr;cv.height=H*dpr;const k=cur;cur='';setShape(k||'name')};
addEventListener('resize',size);
addEventListener('pointermove',e=>{tmx=e.clientX/W-.5;tmy=e.clientY/H-.5});
const c1=[143,182,255],c2=[196,168,255],c3=[255,182,156];
const col=t=>{const a=t<.5?c1:c2,b=t<.5?c2:c3,u=t<.5?t*2:(t-.5)*2;return`rgb(${a[0]+(b[0]-a[0])*u|0},${a[1]+(b[1]-a[1])*u|0},${a[2]+(b[2]-a[2])*u|0})`};
const PAL=Array.from({length:24},(_,i)=>col(i/23));
const frame=now=>{const t=(now-t0)/1000;mx+=(tmx-mx)*.05;my+=(tmy-my)*.05;rot+=RM?0:.0035;
 const ry=(cur==='name'||cur.startsWith('t:')?Math.sin(t*.4)*spinAmp*.5:rot*spinAmp)+mx*.6,rx=(cur==='terrain'?.45:cur==='spiral'?.9:.12)+my*.35;
 const cy=Math.cos(ry),sy=Math.sin(ry),cx=Math.cos(rx),sx=Math.sin(rx);
 const narrow=W<=760,nm=cur==='name',ox=narrow||nm?W*.5:cur.startsWith('t:')?W*.72:W*.68,oy=narrow?H*(nm?.33:.25):nm?H*.4:H*.5,sc=nm?(narrow?W*.37:Math.min(W*.4,H*.44)):cur.startsWith('t:')?(narrow?W*.31:W*.15):narrow?Math.min(W*.4,H*.27):Math.min(W*.26,H*.38),f=3.2;
 ctx.setTransform(dpr,0,0,dpr,0,0);ctx.clearRect(0,0,W,H);
 const pr=[];
 for(let i=0;i<N;i++){const j=i*3;if(!RM){P[j]+=(T[j]-P[j])*SP[i];P[j+1]+=(T[j+1]-P[j+1])*SP[i];P[j+2]+=(T[j+2]-P[j+2])*SP[i]}
  let x=P[j],y=P[j+1],z=P[j+2];if(!RM){x+=Math.sin(t*.8+i)*.004;y+=Math.cos(t*.7+i*1.3)*.004}
  const x1=x*cy-z*sy,z1=x*sy+z*cy,y1=y*cx-z1*sx,z2=y*sx+z1*cx;const s=f/(f+z2);const X=ox+x1*sc*s,Y=oy-y1*sc*s;
  const dep=Math.max(.15,Math.min(1,.75-z2*.45));ctx.globalAlpha=dep;ctx.fillStyle=PAL[Math.max(0,Math.min(23,((x1+1.4)/2.8*23)|0))];const r=(narrow?1.5:1.9)*s;ctx.fillRect(X,Y,r,r);
  if(i===pinIdx[0])pr[0]=[X,Y];if(i===pinIdx[1])pr[1]=[X,Y]}
 ctx.globalAlpha=1;
 pins.forEach((p,k)=>{if(pr[k]){const left=k===1,pw=p.offsetWidth;let x=left?Math.max(pr[k][0]-12,pw+12):Math.min(pr[k][0]-4,W-pw-28);p.style.transform=`translate(${x}px,${pr[k][1]-10}px) ${left?'translateX(-100%)':''}`;p.style.flexDirection=left?'row-reverse':'row'}});
 if(!RM)requestAnimationFrame(frame)};

/* ---------- sections: shape switching, nav, index, reveals ---------- */
const secs=$$('.sec');
$("#idx").innerHTML=secs.map((s,i)=>`<a href="#${s.id}" id="ix-${i}">${String(i).padStart(2,'0')}</a>`).join('');
const ixA=$$('#idx a'),navA=$$('#navl a');
const pickSec=()=>{const mid=innerHeight*.5;let a=secs[0];for(const s of secs){if(s.getBoundingClientRect().top<mid)a=s}setShape(a.dataset.shape);
 ixA.forEach(x=>x.classList.toggle('cur',x.getAttribute('href')==='#'+a.id));const navId=a.id==='s3'||a.id==='s4'?'s2':a.id;navA.forEach(x=>x.classList.toggle('cur',x.getAttribute('href')==='#'+navId));
 $("#scrollh").style.opacity=scrollY>40?0:1};
addEventListener('scroll',()=>requestAnimationFrame(pickSec),{passive:true});
const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){const el=e.target;const sib=[...el.parentElement.children].filter(c=>c.classList.contains('rv'));setTimeout(()=>el.classList.add('on'),Math.max(0,sib.indexOf(el))*110);io.unobserve(el)}}),{threshold:.12});
$$('.rv').forEach(el=>io.observe(el));
const clk=$("#clock");const st=performance.now();setInterval(()=>{const s=Math.floor((performance.now()-st)/10);const z=n=>String(n).padStart(2,'0');clk.textContent=`00:${z(Math.floor(s/6000)%60)}:${z(Math.floor(s/100)%60)}:${z(s%100)}`},50);

/* ---------- loader ---------- */
const loader=$("#loader"),lnum=$("#lnum");
size();
const go=()=>{loader.classList.add('done');pickSec();requestAnimationFrame(frame)};
if(RM){loader.style.display='none';go()}else{const a=performance.now();const tick=n=>{const p=Math.min(1,(n-a)/1100);lnum.textContent=Math.round((1-(1-p)**3)*100);if(p<1)requestAnimationFrame(tick);else go()};requestAnimationFrame(tick);setTimeout(()=>{if(!loader.classList.contains('done'))go()},2500)}
if(document.fonts)document.fonts.ready.then(()=>{const k=cur;cur='';setShape(k||'name')});

/* ---------- role matcher ---------- */
const items=[
 {id:"p-rgf",kind:"Project",t:"Reliability-gated fusion for Web API recommendation",k:"Sep–Nov 2026",tags:["recsys","gnn","dl","research","nlp"]},
 {id:"p-dep",kind:"Project",t:"Depression detection using NLP",k:"Oct–Nov 2025",tags:["nlp","ml","research"]},
 {id:"p-veh",kind:"Project",t:"Vehicle tracking API and dashboard",k:"Jun–Jul 2024",tags:["api","backend","data"]},
 {id:"j-acc",kind:"Role",t:"Associate Software Engineer, Accenture",k:"Aug 2024 – Aug 2025",tags:["testing","data","analytics"]},
 {id:"j-ver",kind:"Role",t:"Development Intern, Veracity Global",k:"Aug–Oct 2023",tags:["api","backend","data"]},
 {id:"s7",kind:"Skills",t:"Generative AI toolkit",k:"LLMs, RAG, LangChain, ChromaDB",tags:["genai","nlp","dl"]}
];
const intents=[
 {n:"ML engineer",tags:["dl","gnn","recsys","ml"]},
 {n:"Data scientist",tags:["ml","research","data","analytics","nlp"]},
 {n:"Recommender systems",tags:["recsys","gnn","research","dl"]},
 {n:"NLP / GenAI engineer",tags:["nlp","genai","dl"]},
 {n:"Data / ML platform",tags:["api","backend","data"]}
];
let ci=0,ranked=[];
$("#intents").innerHTML=intents.map((x,i)=>`<button class="chip" id="in-${i}" data-i="${i}" aria-pressed="${i===0}">${esc(x.n)}</button>`).join('');
const score=()=>{const it=intents[ci].tags;const r=items.map(x=>({...x,raw:x.tags.filter(t=>it.includes(t)).length/Math.sqrt(x.tags.length)+.05}));const sum=r.reduce((a,b)=>a+b.raw,0);r.forEach(x=>x.w=Math.round(100*x.raw/sum));return r.sort((a,b)=>b.raw-a.raw)};
const list=$("#ranked"),s=$("#wires");
const rows=items.map(x=>{const d=document.createElement('div');d.className='row';d.tabIndex=0;d.dataset.id=x.id;d.innerHTML=`<span class="rk"></span><span><span class="t">${esc(x.t)}</span><br><span class="k">${esc(x.kind)} · ${esc(x.k)}</span></span><span class="w"></span><span class="bar"><i></i></span>`;list.appendChild(d);return d});
const jump=id=>{const el=document.getElementById(id);if(el)el.scrollIntoView({behavior:RM?'auto':'smooth',block:'center'})};
rows.forEach(r=>{r.onclick=()=>jump(r.dataset.id);r.onkeydown=e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();jump(r.dataset.id)}}});
const draw=()=>{const W=s.clientWidth,H=s.clientHeight;if(!W||!H)return;const it=intents[ci];
 if(W>=list.clientWidth-2){const cy=H/2+8,gx=W/2;s.innerHTML=`<path d="M${gx} ${cy+32} L ${gx} ${H}" stroke="#8fb6ff" stroke-width="3"/><circle cx="${gx}" cy="${cy}" r="32" fill="#0c1126" stroke="#8fb6ff" stroke-width="1.5"/><text x="${gx}" y="${cy+4}" text-anchor="middle" style="fill:#eef1ff">gate</text><text x="${gx}" y="${cy-44}" text-anchor="middle">${esc(it.tags.join(' · '))}</text>`;return}
 const gx=W*.46,gy=H/2,ins=it.tags,ix=92,sr=s.getBoundingClientRect(),lr=list.getBoundingClientRect();
 let out=ins.map((t,i)=>{const y=H*(i+1)/(ins.length+1);return`<path d="M${ix} ${y} C ${gx-60} ${y}, ${gx-80} ${gy}, ${gx-40} ${gy}" fill="none" stroke="#c4a8ff" stroke-opacity=".7" stroke-width="1.5"/><rect x="${ix-4}" y="${y-4}" width="8" height="8" fill="#060914" stroke="#eef1ff"/><text x="${ix-12}" y="${y+4}" text-anchor="end">${esc(t)}</text>`}).join('');
 out+=ranked.map((x,i)=>{const r=rows.find(e=>e.dataset.id===x.id);const y=lr.top-sr.top+r.offsetTop+r.offsetHeight/2;return`<path d="M${gx+36} ${gy} C ${gx+110} ${gy}, ${W-70} ${y}, ${W+6} ${y}" fill="none" stroke="${i===0?'#8fb6ff':'#c4a8ff'}" stroke-opacity="${i===0?1:.2+x.w/90}" stroke-width="${1+x.w/7}"/>`}).join('');
 out+=`<circle cx="${gx}" cy="${gy}" r="36" fill="#0c1126" stroke="#8fb6ff" stroke-width="1.5"/><text x="${gx}" y="${gy-1}" text-anchor="middle" style="fill:#eef1ff">gate</text><text x="${gx}" y="${gy+15}" text-anchor="middle">softmax</text>`;
 s.innerHTML=out};
const render=()=>{const first=new Map(rows.map(r=>[r,r.getBoundingClientRect().top]));ranked=score();ranked.forEach((x,i)=>{const r=rows.find(e=>e.dataset.id===x.id);r.querySelector('.rk').textContent=i+1;r.querySelector('.w').textContent=x.w+'%';r.querySelector('.bar i').style.width=Math.min(100,x.w*2)+'%';r.classList.toggle('top',i===0);list.appendChild(r)});
 if(!RM)rows.forEach(r=>{const d=first.get(r)-r.getBoundingClientRect().top;if(d){r.style.transition='none';r.style.transform=`translateY(${d}px)`;requestAnimationFrame(()=>{r.style.transition='';r.style.transform=''})}});draw()};
$("#intents").onclick=e=>{const b=e.target.closest('.chip');if(!b)return;ci=+b.dataset.i;$$('#intents .chip').forEach(c=>c.setAttribute('aria-pressed',c===b));render()};
const roG=new ResizeObserver(()=>draw());roG.observe(s);roG.observe(list);
render();

$$('[data-copy]').forEach(b=>b.addEventListener('click',async()=>{const st=document.getElementById(b.id+'-s');try{await navigator.clipboard.writeText(b.dataset.copy);st.textContent='Copied'}catch(e){st.textContent='Select and copy'}setTimeout(()=>st.textContent='',2000)}));
}
</script>
</body>
</html>
