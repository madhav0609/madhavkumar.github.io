# madhavkumar.github.io
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Madhav Kumar — Portfolio</title>
  <meta name="description" content="Portfolio of Madhav Kumar — Where Vision Meets Value. Java | Python | MS Office | Projects & Contact" />
  <style>
    :root{
      --bg-dark:#0f1724;--card-dark:#0b1220;--text-dark:#e6eef8;--muted-dark:#9aa4b2;--accent:#3b82f6;--glass-dark:rgba(255,255,255,0.03);
      --bg-light:#f9fafb;--card-light:#ffffff;--text-light:#111827;--muted-light:#6b7280;--glass-light:rgba(0,0,0,0.03)
    }
    *{box-sizing:border-box;transition:background 0.5s ease,color 0.5s ease,border-color 0.5s ease}
    html,body{height:100%;margin:0;font-family:Inter,ui-sans-serif,system-ui,Segoe UI,Roboto,'Helvetica Neue',Arial;scroll-behavior:smooth}
    body{background:var(--bg-dark);color:var(--text-dark);overflow-x:hidden;transition:background 0.5s ease,color 0.5s ease}

    .container{max-width:1100px;margin:28px auto;padding:28px;animation:fadeIn 1s ease-in-out}
    header{display:flex;align-items:center;gap:18px;opacity:0;transform:translateY(-20px);transition:all 1s ease;position:sticky;top:0;background:rgba(15,23,36,0.8);backdrop-filter:blur(10px);padding:12px 24px;border-radius:12px;z-index:10}
    header.visible{opacity:1;transform:translateY(0)}

    .profile-pic{width:110px;height:110px;border-radius:50%;object-fit:cover;border:3px solid var(--accent);box-shadow:0 0 20px rgba(59,130,246,0.5);animation:float 4s ease-in-out infinite}
    h1{margin:0;font-size:28px}
    .tag{color:var(--muted-dark);margin-top:6px}

    nav{margin-left:auto;display:flex;align-items:center;gap:12px}
    nav a{color:var(--muted-dark);text-decoration:none;position:relative;padding:6px 10px;border-radius:6px;transition:all 0.3s ease}
    nav a::after{content:'';position:absolute;width:0;height:2px;background:var(--accent);left:0;bottom:-3px;transition:width 0.3s ease}
    nav a:hover::after{width:100%}
    nav a.active{color:var(--accent);box-shadow:0 0 8px rgba(59,130,246,0.7);}
    nav a.active::after{width:100%}

    .toggle-btn{cursor:pointer;padding:6px 10px;border-radius:8px;border:1px solid var(--muted-dark);font-size:13px;color:var(--muted-dark);transition:background 0.3s ease,color 0.3s ease}
    .toggle-btn:hover{background:var(--accent);color:#fff}

    .grid{display:grid;grid-template-columns:1fr 320px;gap:22px;margin-top:28px}
    .card{background:var(--card-dark);padding:20px;border-radius:12px;box-shadow:0 6px 20px rgba(2,6,23,0.6);opacity:0;transform:translateY(40px);transition:background 0.5s ease,color 0.5s ease,opacity 1s ease,transform 1s ease}
    .card.visible{opacity:1;transform:translateY(0)}

    .skills{display:flex;flex-wrap:wrap;gap:8px;margin-top:8px}
    .skill{background:var(--glass-dark);padding:8px 10px;border-radius:8px;font-weight:600;animation:pulse 3s infinite ease-in-out}

    .project{padding:14px;background:linear-gradient(90deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:10px;transition:transform 0.4s ease,box-shadow 0.4s ease}
    .project:hover{transform:scale(1.03);box-shadow:0 6px 20px rgba(59,130,246,0.4)}

    footer{margin-top:28px;color:var(--muted-dark);text-align:center;font-size:14px;opacity:0;transform:translateY(20px);transition:all 1s ease}
    footer.visible{opacity:1;transform:translateY(0)}

    @keyframes fadeIn {0%{opacity:0;transform:translateY(20px)}100%{opacity:1;transform:translateY(0)}}
    @keyframes float {0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}
    @keyframes pulse {0%,100%{opacity:1}50%{opacity:0.7}}

    @media (max-width:900px){.grid{grid-template-columns:1fr}.right{order:2}.profile-pic{width:86px;height:86px}}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <img src="197b68a6-caaa-482f-b49f-8104a19f3422.png" alt="Madhav Kumar Photo" class="profile-pic" />
      <div>
        <h1>Madhav Kumar</h1>
        <div class="tag">Where Vision Meets Value</div>
        <div style="margin-top:8px;color:var(--muted-dark)">B.Tech (IT) | MBA • Java • Python • MS Office</div>
      </div>
      <nav>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#education">Education</a>
        <a href="#contact">Contact</a>
        <div class="toggle-btn" id="themeToggle">Light Mode</div>
      </nav>
    </header>

    <section class="grid">
      <main class="card">
        <section id="about">
          <h2>About Me</h2>
          <p>I’m a passionate and adaptable individual with a strong foundation in technology and management. I enjoy blending technical knowledge with business strategy to create meaningful solutions. With experience in business development and project management, I aim to contribute innovative ideas wherever I work.</p>
        </section>

        <section id="skills" style="margin-top:20px">
          <h2>Skills</h2>
          <div class="skills">
            <div class="skill">Java</div>
            <div class="skill">Python</div>
            <div class="skill">C</div>
            <div class="skill">SQL</div>
            <div class="skill">HTML</div>
            <div class="skill">MS Office</div>
            <div class="skill">Visual Studio Code</div>
            <div class="skill">Problem Solving</div>
            <div class="skill">Project Management</div>
          </div>
        </section>

        <section id="projects" style="margin-top:20px">
          <h2>Projects</h2>
          <div class="project">
            <h4>Mental Health Detection — <span class="meta">Sep 2024</span></h4>
            <div class="meta">AI system using CNN (facial) & LSTM (audio) for real-time emotion detection. Web interface included.</div>
          </div>
          <div class="project">
            <h4>Library Management System — <span class="meta">Jul 2024</span></h4>
            <div class="meta">Java-based ERP to manage books, users & inventory built using Java Collections API.</div>
          </div>
          <div class="project">
            <h4>Break Out Ball Game — <span class="meta">Sep 2024</span></h4>
            <div class="meta">Java GUI game using Swing & AWT featuring paddle control, collision detection and scoring.</div>
          </div>
        </section>

        <section id="education" style="margin-top:20px">
          <h2>Education</h2>
          <div class="meta">
            <strong>MBA</strong> — Mittal School of Business, Lovely Professional University (Since July 2025)<br>
            <strong>B.Tech (Information Technology)</strong> — Bengal Institute of Technology, Kolkata (2021–2025) — CGPA: 7.9<br>
            <strong>Intermediate (PCM)</strong> — Diksha International School, Bhagalpur (2019–2021) — 64.4%<br>
            <strong>Matriculation</strong> — St. Paul’s School, Bhagalpur (2018–2019) — 74%
          </div>
        </section>
      </main>

      <aside class="right card" id="contact">
        <h3>Contact</h3>
        <div><strong>Email:</strong> <span class="meta">madhavverma2644@gmail.com</span></div>
        <div><strong>Phone:</strong> <span class="meta">+91-9507401408</span></div>
        <div><strong>Location:</strong> <span class="meta">Bhagalpur, Bihar, India</span></div>
        <div style="margin-top:12px">
          <a class="btn" href="mailto:madhavverma2644@gmail.com">Email Me</a>
          <a style="margin-left:8px;color:var(--muted-dark);text-decoration:none" href="https://www.linkedin.com/in/madhav-kumar-50886a290" target="_blank">LinkedIn</a>
        </div>
      </aside>
    </section>

    <footer>
      Built with care • <span id="year"></span> • <a href="mailto:madhavverma2644@gmail.com" style="color:var(--muted-dark);text-decoration:none">madhavverma2644@gmail.com</a>
    </footer>
  </div>

  <script>
    const year=document.getElementById('year');year.textContent=new Date().getFullYear();

    const themeBtn=document.getElementById('themeToggle');
    themeBtn.addEventListener('click',()=>{
      const dark=document.body.dataset.theme!=='light';
      if(dark){
        document.body.dataset.theme='light';
        document.body.style.background='var(--bg-light)';
        document.body.style.color='var(--text-light)';
        document.querySelectorAll('.card').forEach(el=>{el.style.background='var(--card-light)';el.style.color='var(--text-light)';});
        themeBtn.textContent='Dark Mode';
      }else{
        document.body.dataset.theme='dark';
        document.body.style.background='var(--bg-dark)';
        document.body.style.color='var(--text-dark)';
        document.querySelectorAll('.card').forEach(el=>{el.style.background='var(--card-dark)';el.style.color='var(--text-dark)';});
        themeBtn.textContent='Light Mode';
      }
    });

    // Reveal animation
    const observer=new IntersectionObserver(entries=>{
      entries.forEach(entry=>{
        if(entry.isIntersecting){entry.target.classList.add('visible');}
      });
    },{threshold:0.2});
    document.querySelectorAll('header,.card,footer').forEach(el=>observer.observe(el));

    // Active nav highlight
    const sections=document.querySelectorAll('section[id]');
    const navLinks=document.querySelectorAll('nav a');

    window.addEventListener('scroll',()=>{
      let current='';
      sections.forEach(section=>{
        const sectionTop=section.offsetTop-100;
        if(pageYOffset>=sectionTop){current=section.getAttribute('id');}
      });
      navLinks.forEach(link=>{
        link.classList.remove('active');
        if(link.getAttribute('href').includes(current)) link.classList.add('active');
      });
    });
  </script>
</body>
</html>
