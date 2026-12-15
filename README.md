<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Sonal Maurya — Senior Laravel Developer building scalable web applications, backend systems and AI-powered integrations." />
  <title>Sonal Maurya | Senior Laravel Developer</title> 
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root{--bg:#0b1020;--panel:#111a2d;--panel2:#151f35;--text:#f4f7ff;--muted:#a7b2c8;--line:rgba(255,255,255,.11);--accent:#8bf0cf;--accent2:#9db5ff;--max:1120px}
    *{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:radial-gradient(ellipse at 80% 0%,rgba(91,120,255,.16),transparent 34%),radial-gradient(ellipse at 5% 30%,rgba(66,222,180,.09),transparent 30%),var(--bg);color:var(--text);font-family:Manrope,system-ui,sans-serif;line-height:1.65}
    a{color:inherit;text-decoration:none}.wrap{width:min(var(--max),calc(100% - 44px));margin:auto}
    header{position:sticky;top:0;z-index:10;background:rgba(11,16,32,.82);backdrop-filter:blur(16px);border-bottom:1px solid var(--line)}
    nav{height:76px;display:flex;align-items:center;justify-content:space-between}.brand{font-weight:800;letter-spacing:-.04em;font-size:1.12rem}.brand span{color:var(--accent)}
    .navlinks{display:flex;gap:28px;color:var(--muted);font-size:.88rem}.navlinks a:hover{color:var(--accent)}.nav-cta,.btn{display:inline-flex;align-items:center;justify-content:center;gap:9px;border-radius:999px;padding:12px 18px;font-weight:800;font-size:.88rem}
    .nav-cta,.btn.primary{background:var(--accent);color:#07151a}.btn.secondary{border:1px solid var(--line);color:var(--text)}.menu{display:none;background:none;border:0;color:white;font-size:1.5rem}
    .hero{padding:100px 0 82px;display:grid;grid-template-columns:1.3fr .7fr;gap:55px;align-items:center;min-height:600px}
    .eyebrow{font:500 .76rem 'DM Mono',monospace;letter-spacing:.16em;text-transform:uppercase;color:var(--accent);display:flex;align-items:center;gap:10px}.eyebrow:before{content:"";width:28px;height:1px;background:var(--accent)}
    h1{font-size:clamp(3rem,7vw,5.8rem);line-height:1.02;letter-spacing:-.075em;margin:22px 0}.hero h1 span{color:var(--accent)}.lead{font-size:1.12rem;color:var(--muted);max-width:650px}.actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:30px}
    .hero-card{border:1px solid var(--line);border-radius:28px;padding:28px;background:linear-gradient(145deg,rgba(255,255,255,.07),rgba(255,255,255,.02));box-shadow:0 25px 80px rgba(0,0,0,.24);position:relative;overflow:hidden}
    .hero-card:after{content:"";position:absolute;width:220px;height:220px;border-radius:50%;background:rgba(139,240,207,.12);filter:blur(55px);right:-90px;top:-100px}
    .monogram{height:76px;width:76px;border-radius:22px;display:grid;place-items:center;background:linear-gradient(135deg,var(--accent),var(--accent2));color:#091522;font-size:2rem;font-weight:800;letter-spacing:-.08em;margin-bottom:26px}
    .statgrid{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:22px}.stat{padding:16px;border-radius:16px;background:rgba(255,255,255,.045);border:1px solid var(--line)}.stat strong{display:block;font-size:1.5rem;letter-spacing:-.05em}.stat small{color:var(--muted)}
    section{padding:78px 0;border-top:1px solid var(--line)}.section-head{display:flex;justify-content:space-between;align-items:end;gap:20px;margin-bottom:32px}.kicker{font:500 .72rem 'DM Mono',monospace;color:var(--accent);letter-spacing:.15em;text-transform:uppercase}h2{font-size:clamp(2rem,4vw,3.1rem);letter-spacing:-.065em;line-height:1.1;margin:10px 0 0}.section-note{color:var(--muted);max-width:420px;margin:0}
    .about-grid{display:grid;grid-template-columns:1fr 1fr;gap:18px}.about-copy,.info-card,.project,.job,.skillgroup{border:1px solid var(--line);background:rgba(255,255,255,.035);border-radius:20px;padding:25px}.about-copy p{color:var(--muted);margin:0 0 14px}.info-card h3,.skillgroup h3{margin:0 0 12px;font-size:1rem}.taglist{display:flex;flex-wrap:wrap;gap:8px}.tag{font:500 .73rem 'DM Mono',monospace;color:#d9e5f8;border:1px solid var(--line);background:rgba(255,255,255,.045);padding:7px 10px;border-radius:999px}
    .skills{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}.skillgroup p{color:var(--muted);margin:0;font-size:.92rem}
    .timeline{display:grid;gap:14px}.job{display:grid;grid-template-columns:1fr auto;gap:12px;align-items:start}.job h3{margin:0;font-size:1.08rem}.job .role{color:var(--accent);font-size:.92rem}.job time{font:500 .72rem 'DM Mono',monospace;color:var(--muted);padding-top:5px}
    .projects{display:grid;grid-template-columns:repeat(2,1fr);gap:15px}.project{transition:transform .2s,border-color .2s}.project:hover{transform:translateY(-4px);border-color:rgba(139,240,207,.45)}.project-top{display:flex;justify-content:space-between;gap:12px;align-items:center}.project h3{font-size:1.15rem;margin:0}.project .stack{font:500 .7rem 'DM Mono',monospace;color:var(--accent2)}.project p{color:var(--muted);font-size:.91rem;margin:15px 0 0}.project ul{padding-left:18px;color:var(--muted);font-size:.9rem;margin:12px 0 0}.project li{margin:6px 0}
    .edu-grid{display:grid;grid-template-columns:1fr 1fr;gap:15px}.edu{border:1px solid var(--line);border-radius:18px;padding:22px;background:rgba(255,255,255,.03)}.edu h3{margin:0 0 5px}.edu p{margin:0;color:var(--muted);font-size:.9rem}
    .contact{display:grid;grid-template-columns:1fr 1fr;gap:30px;align-items:center}.contact-panel{padding:28px;border:1px solid var(--line);border-radius:24px;background:linear-gradient(145deg,rgba(139,240,207,.09),rgba(157,181,255,.06))}.contact-links{display:grid;gap:12px}.contact-links a{padding:13px 15px;border:1px solid var(--line);border-radius:13px;color:var(--muted);overflow-wrap:anywhere}.contact-links a:hover{color:var(--accent);border-color:var(--accent)}
    footer{padding:28px 0;color:var(--muted);font-size:.8rem;border-top:1px solid var(--line)}footer .wrap{display:flex;justify-content:space-between;gap:15px;flex-wrap:wrap}
    @media(max-width:800px){.hero{grid-template-columns:1fr;padding:75px 0 60px;gap:28px}.hero-card{max-width:520px}.skills{grid-template-columns:1fr 1fr}.navlinks{display:none;position:absolute;top:76px;left:0;right:0;background:#10182a;padding:20px 24px;flex-direction:column;gap:16px;border-bottom:1px solid var(--line)}.navlinks.open{display:flex}.menu{display:block}.nav-cta{display:none}.section-head{display:block}.section-note{margin-top:14px}}
    @media(max-width:580px){.wrap{width:min(100% - 32px,var(--max))}.projects,.about-grid,.edu-grid,.contact,.skills{grid-template-columns:1fr}.job{grid-template-columns:1fr}.job time{grid-row:1}.hero{min-height:auto}.hero h1{font-size:3.45rem}section{padding:60px 0}.about-copy,.info-card,.project,.job,.skillgroup{padding:21px}}
  </style>
</head>
<body>
<header>
  <div class="wrap">
    <nav>
      <a class="brand" href="#home">SM<span>.</span></a>
      <div class="navlinks" id="navlinks">
        <a href="#about">About</a><a href="#skills">Skills</a><a href="#experience">Experience</a><a href="#projects">Projects</a><a href="#contact">Contact</a>
      </div>
      <a class="nav-cta" href="#contact">Let's connect <span>↗</span></a>
      <button class="menu" aria-label="Toggle navigation" onclick="document.getElementById('navlinks').classList.toggle('open')">☰</button>
    </nav>
  </div>
</header>
<main>
  <div class="wrap hero" id="home">
    <div>
      <div class="eyebrow">Senior Laravel Developer</div>
      <h1>Building reliable<br><span>backend</span> experiences.</h1>
      <p class="lead">I'm Sonal Maurya, a backend developer with 5+ years of experience building scalable web applications, REST APIs, multi-tenant platforms and AI-powered workflows with Laravel.</p>
      <div class="actions">
        <a class="btn primary" href="#projects">Explore my work <span>↘</span></a>
        <a class="btn secondary" href="Sonal_Maurya.pdf" download>Download résumé <span>↓</span></a>
      </div>
    </div>
    <aside class="hero-card">
      <div class="monogram">SM</div>
      <div class="kicker">Developer snapshot</div>
      <h2 style="font-size:1.8rem;margin:8px 0">Backend first.<br>Built to scale.</h2>
      <p style="color:var(--muted);font-size:.9rem;margin:0">Focused on clean Laravel development, integrations, automation and dependable application architecture.</p>
      <div class="statgrid">
        <div class="stat"><strong>5+</strong><small>Years experience</small></div>
        <div class="stat"><strong>9</strong><small>Featured projects</small></div>
        <div class="stat"><strong>API</strong><small>Backend integrations</small></div>
        <div class="stat"><strong>AI</strong><small>AI-powered workflows</small></div>
      </div>
    </aside>
  </div>

  <section id="about"><div class="wrap">
    <div class="section-head"><div><div class="kicker">01 / About</div><h2>Thoughtful code.<br>Practical solutions.</h2></div><p class="section-note">A hands-on Laravel developer experienced in taking backend features from requirements through implementation and testing.</p></div>
    <div class="about-grid">
      <div class="about-copy">
        <p>Experienced Laravel Backend Developer with 5+ years of hands-on experience in building scalable web applications. Detail-oriented, self-motivated, and a fast learner with strong problem-solving skills.</p>
        <p>Experienced in collaborating with teams, supporting frontend and Android integrations, and developing features involving payments, notifications, queues, real-time updates and AI services.</p>
      </div>
      <div class="info-card"><h3>What I work on</h3><div class="taglist"><span class="tag">Backend development</span><span class="tag">REST APIs</span><span class="tag">Multi-tenancy</span><span class="tag">Payment integrations</span><span class="tag">Queue & cron jobs</span><span class="tag">AI integrations</span><span class="tag">Real-time features</span><span class="tag">Database-driven apps</span></div></div>
    </div>
  </div></section>

  <section id="skills"><div class="wrap">
    <div class="section-head"><div><div class="kicker">02 / Toolkit</div><h2>Technologies & skills</h2></div><p class="section-note">The tools and technologies listed in my professional résumé.</p></div>
    <div class="skills">
      <div class="skillgroup"><h3>Backend</h3><div class="taglist"><span class="tag">PHP</span><span class="tag">Laravel</span><span class="tag">CodeIgniter</span><span class="tag">REST APIs</span></div></div>
      <div class="skillgroup"><h3>Frontend</h3><div class="taglist"><span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">JavaScript</span><span class="tag">jQuery</span><span class="tag">Ajax</span></div></div>
      <div class="skillgroup"><h3>Data & platforms</h3><div class="taglist"><span class="tag">MySQL</span><span class="tag">Filament</span><span class="tag">Wave</span><span class="tag">Statamic</span></div></div>
      <div class="skillgroup"><h3>Integrations</h3><p>Payments, email, Firebase push notifications, Socket updates, WhatsApp messaging and Gemini AI.</p></div>
      <div class="skillgroup"><h3>Engineering</h3><p>Queues, cron jobs, multi-tenancy, background processing, automated deployments and API handling.</p></div>
      <div class="skillgroup"><h3>Professional</h3><p>Teamwork, time management, adaptability, fast learning and problem solving.</p></div>
    </div>
  </div></section>

  <section id="experience"><div class="wrap">
    <div class="section-head"><div><div class="kicker">03 / Experience</div><h2>Where I've worked</h2></div></div>
    <div class="timeline">
      <article class="job"><div><h3>Acquaint Softtech</h3><div class="role">Sr. Laravel Developer</div></div><time> AUG 2025 — PRESENT </time></article>
      <article class="job"><div><h3>QalbIT Infotech Pvt Ltd</h3><div class="role">Sr. Backend Developer</div></div><time> JAN 2024 — JUL 2025 </time></article>
      <article class="job"><div><h3>iFlair Web Technologies</h3><div class="role">PHP Developer</div></div><time> JAN 2022 — DEC 2023 </time></article>
    </div>
  </div></section>

  <section id="projects"><div class="wrap">
    <div class="section-head"><div><div class="kicker">04 / Selected work</div><h2>Projects I've contributed to</h2></div><p class="section-note">A selection of platforms and backend features described in my résumé.</p></div>
    <div class="projects">
      <article class="project"><div class="project-top"><h3>Quickerlearning</h3><span class="stack">LARAVEL</span></div><ul><li>Developed an online course platform with quizzes, results and certificates.</li><li>Implemented cron jobs, queues and drag-and-drop functionality.</li><li>Built multi-tenancy using main and subdomains for tenant-wise access.</li></ul></article>
      <article class="project"><div class="project-top"><h3>QTamer</h3><span class="stack">LARAVEL</span></div><ul><li>Built REST APIs for mobile application integration.</li><li>Integrated payments, email, Firebase push notifications, real-time Socket updates and WhatsApp messaging.</li><li>Collaborated with Android developers on backend connectivity.</li></ul></article>
      <article class="project"><div class="project-top"><h3>QalbIT EMS</h3><span class="stack">LARAVEL · MYSQL</span></div><p>Developed an Employee Management System using Laravel, MySQL and JavaScript to streamline HR processes, including employee records, attendance tracking and performance evaluations.</p></article>
      <article class="project"><div class="project-top"><h3>Fussycleaning</h3><span class="stack">LARAVEL · GEMINI AI</span></div><ul><li>Integrated Gemini AI for dynamic content generation, smart responses and workflow automation.</li><li>Built email integration, queue-based background processing and real-time streaming support.</li><li>Enhanced performance through automation and AI-driven interactions.</li></ul></article>
      <article class="project"><div class="project-top"><h3>URL Cropner</h3><span class="stack">LARAVEL · CODEIGNITER</span></div><ul><li>Integrated Gemini AI for dynamic content generation and intelligent workflow automation.</li><li>Built email integration, background queues and real-time streaming support.</li></ul></article>
      <article class="project"><div class="project-top"><h3>Kara-AI</h3><span class="stack">LARAVEL 11 · FILAMENT</span></div><ul><li>Integrated AI-driven workflows to fetch and normalize product data from multiple APIs.</li><li>Used custom Laravel 11 commands and optimized backend data aggregation.</li></ul></article>
      <article class="project"><div class="project-top"><h3>UshAI</h3><span class="stack">LARAVEL · WAVE</span></div><ul><li>Developed an AI-powered meeting scheduling system.</li><li>Integrated AI email parsing to identify meetings and suggest available time slots based on admin availability.</li><li>Automated calendar event creation and scheduling workflows.</li></ul></article>
      <article class="project"><div class="project-top"><h3>Overdragon</h3><span class="stack">LARAVEL · FILAMENT</span></div><ul><li>Built a multi-tenant CMS to manage multiple sites and server configurations.</li><li>Implemented automated deployments, dynamic builders and scalable API handling with background jobs.</li></ul></article>
      <article class="project"><div class="project-top"><h3>Payment Integration (3D Secure)</h3><span class="stack">LARAVEL</span></div><p>Integrated 3D Secure authentication to enhance payment security and compliance.</p></article>
    </div>
  </div></section>

  <section id="education"><div class="wrap">
    <div class="section-head"><div><div class="kicker">05 / Education</div><h2>Education</h2></div></div>
    <div class="edu-grid">
      <article class="edu"><h3>SVMIT, Bharuch</h3><p>Bachelor of Engineering · CGPA 8.57</p><p>August 2018 – July 2022</p></article>
      <article class="edu"><h3>Shri K.J. Polytechnic, Bharuch</h3><p>Diploma of Engineering · CGPA 7.50</p><p>August 2015 – July 2018</p></article>
    </div>
  </div></section>

  <section id="contact"><div class="wrap contact">
    <div><div class="kicker">06 / Contact</div><h2>Have a project<br>in mind?</h2><p class="lead">I'm open to connecting about backend development opportunities and interesting engineering work.</p><a class="btn primary" href="mailto:sonalmaurya811@gmail.com">Email me <span>↗</span></a></div>
    <div class="contact-panel"><div class="contact-links">
      <a href="mailto:sonalmaurya811@gmail.com">✉ &nbsp; sonalmaurya811@gmail.com</a>
      <a href="tel:+919537017364">☎ &nbsp; +91 95370 17364</a>
      <a href="Sonal_Maurya.pdf" download>↓ &nbsp; Download résumé (PDF)</a>
      <a href="#home">⌂ &nbsp; Ahmedabad, Gujarat, India</a>
    </div></div>
  </div></section>
</main>
<footer><div class="wrap"><span>© <span id="year">2026</span> Sonal Maurya</span><span>Designed & built with care · Senior Laravel Developer</span></div></footer>
<script>document.getElementById('year').textContent=new Date().getFullYear();document.querySelectorAll('.navlinks a').forEach(a=>a.addEventListener('click',()=>document.getElementById('navlinks').classList.remove('open')));</script>
</body>
</html>
