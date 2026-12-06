from pathlib import Path
import zipfile, textwrap

root = Path("/mnt/data/angel_capstone_portfolio")
root.mkdir(exist_ok=True)

files = {
"index.html": """<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Angel Quintana's IT learning and professional portfolio.">
  <title>Angel Quintana | IT Portfolio</title>
  <link rel="stylesheet" href="styles.css">
  <script src="script.js" defer></script>
</head>
<body>
  <a class="skip-link" href="#main">Skip to main content</a>
  <header class="site-header">
    <div class="container nav-wrap">
      <a class="brand" href="index.html" aria-label="Angel Quintana home">AQ<span>.</span></a>
      <button class="menu-toggle" type="button" aria-expanded="false" aria-controls="primary-nav">
        <span class="sr-only">Toggle navigation</span><span aria-hidden="true">☰</span>
      </button>
      <nav id="primary-nav" class="primary-nav" aria-label="Main navigation">
        <a href="index.html" aria-current="page">Home</a>
        <a href="about.html">About</a>
        <a href="projects.html">Projects</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>

  <main id="main">
    <section class="hero">
      <div class="container hero-grid">
        <div>
          <p class="eyebrow">IT student • Aspiring web developer</p>
          <h1>Building practical skills, <span>one project at a time.</span></h1>
          <p class="hero-copy">I'm Angel Quintana. I’m studying information technology and developing my skills in web design, programming, troubleshooting, and accessible digital experiences.</p>
          <div class="button-row">
            <a class="button" href="projects.html">Explore my projects</a>
            <a class="button button-outline" href="about.html">More about me</a>
          </div>
        </div>
        <aside class="hero-card" aria-label="Portfolio focus areas">
          <p class="card-kicker">CURRENT FOCUS</p>
          <h2>Learning by doing</h2>
          <ul class="focus-list">
            <li><span>01</span> HTML & semantic structure</li>
            <li><span>02</span> CSS & responsive layouts</li>
            <li><span>03</span> JavaScript & DOM interaction</li>
            <li><span>04</span> Accessibility & usability</li>
          </ul>
        </aside>
      </div>
    </section>

    <section class="section">
      <div class="container">
        <div class="section-heading">
          <p class="eyebrow">A little about my approach</p>
          <h2>Professional experience meets technical learning.</h2>
          <p>My background in customer service and security has helped me build communication, attention to detail, and problem-solving skills. I’m bringing those strengths into IT.</p>
        </div>
        <div class="three-cards">
          <article class="info-card"><div class="card-icon" aria-hidden="true">⌘</div><h3>Problem solving</h3><p>I enjoy breaking a challenge into manageable steps, testing solutions, and learning from the results.</p></article>
          <article class="info-card"><div class="card-icon" aria-hidden="true">▤</div><h3>Web development</h3><p>I’m practicing clean HTML, organized CSS, and JavaScript features that make websites useful.</p></article>
          <article class="info-card"><div class="card-icon" aria-hidden="true">◎</div><h3>User focused</h3><p>I value clear navigation, readable content, mobile-friendly layouts, and accessible interactions.</p></article>
        </div>
      </div>
    </section>

    <section class="cta-band">
      <div class="container cta-content">
        <div><p class="eyebrow">Take a closer look</p><h2>See what I’m learning and creating.</h2></div>
        <a class="button button-light" href="projects.html">View project work</a>
      </div>
    </section>
  </main>

  <footer class="site-footer"><div class="container footer-row"><p>© <span id="year">2026</span> Angel Quintana</p><p>IT Portfolio · Built with HTML, CSS & JavaScript</p></div></footer>
</body>
</html>
""",
"about.html": """<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Learn about Angel Quintana, an information technology student.">
  <title>About | Angel Quintana</title>
  <link rel="stylesheet" href="styles.css">
  <script src="script.js" defer></script>
</head>
<body>
  <a class="skip-link" href="#main">Skip to main content</a>
  <header class="site-header"><div class="container nav-wrap">
    <a class="brand" href="index.html" aria-label="Angel Quintana home">AQ<span>.</span></a>
    <button class="menu-toggle" type="button" aria-expanded="false" aria-controls="primary-nav"><span class="sr-only">Toggle navigation</span><span aria-hidden="true">☰</span></button>
    <nav id="primary-nav" class="primary-nav" aria-label="Main navigation">
      <a href="index.html">Home</a><a href="about.html" aria-current="page">About</a><a href="projects.html">Projects</a><a href="contact.html">Contact</a>
    </nav>
  </div></header>
  <main id="main">
    <section class="page-hero"><div class="container"><p class="eyebrow">About me</p><h1>Curious, dependable, and ready to grow.</h1><p>My path into technology is built on real-world experience and a commitment to keep learning.</p></div></section>
    <section class="section"><div class="container about-layout">
      <div><p class="eyebrow">My story</p><h2>From hands-on work to information technology.</h2>
        <p>I am an information technology student interested in how digital tools are designed, built, and maintained. I’m developing a foundation in web technologies while exploring the many ways IT helps people and organizations solve everyday problems.</p>
        <p>Before focusing on IT, I gained experience in security and customer-facing roles. Those jobs taught me to communicate clearly, stay observant, follow procedures, work with a team, and remain calm when solving problems.</p>
        <p>My goal is to keep strengthening my technical skills and build projects that demonstrate thoughtful design, reliable functionality, and an understanding of the people using them.</p>
      </div>
      <aside class="detail-panel"><h2>Skills in progress</h2><ul class="tag-list"><li>HTML5</li><li>CSS3</li><li>JavaScript</li><li>Responsive design</li><li>Git & GitHub</li><li>Accessibility</li><li>Problem solving</li><li>Customer service</li></ul><h3>Education</h3><p>Information Technology studies</p><p class="muted">Continuing to build practical skills through coursework and independent projects.</p></aside>
    </div></section>
    <section class="section section-muted"><div class="container"><div class="section-heading"><p class="eyebrow">What guides my work</p><h2>Three values I bring to every project.</h2></div>
      <div class="three-cards">
        <article class="info-card"><h3>Keep learning</h3><p>Technology changes constantly, so I stay open to feedback and new approaches.</p></article>
        <article class="info-card"><h3>Pay attention</h3><p>Small details matter, from a clear label to a layout that works on a phone.</p></article>
        <article class="info-card"><h3>Make it useful</h3><p>A good solution should be understandable, practical, and built around user needs.</p></article>
      </div>
    </div></section>
  </main>
  <footer class="site-footer"><div class="container footer-row"><p>© <span id="year">2026</span> Angel Quintana</p><p>IT Portfolio · Built with HTML, CSS & JavaScript</p></div></footer>
</body>
</html>
""",
"projects.html": """<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Web development and programming coursework projects by Angel Quintana.">
  <title>Projects | Angel Quintana</title>
  <link rel="stylesheet" href="styles.css">
  <script src="script.js" defer></script>
</head>
<body>
  <a class="skip-link" href="#main">Skip to main content</a>
  <header class="site-header"><div class="container nav-wrap">
    <a class="brand" href="index.html" aria-label="Angel Quintana home">AQ<span>.</span></a>
    <button class="menu-toggle" type="button" aria-expanded="false" aria-controls="primary-nav"><span class="sr-only">Toggle navigation</span><span aria-hidden="true">☰</span></button>
    <nav id="primary-nav" class="primary-nav" aria-label="Main navigation">
      <a href="index.html">Home</a><a href="about.html">About</a><a href="projects.html" aria-current="page">Projects</a><a href="contact.html">Contact</a>
    </nav>
  </div></header>
  <main id="main">
    <section class="page-hero"><div class="container"><p class="eyebrow">Selected coursework</p><h1>Projects that show my progress.</h1><p>These examples represent the concepts I’ve been practicing in my IT and web development coursework.</p></div></section>
    <section class="section"><div class="container">
      <div class="filter-bar"><label for="project-filter">Filter projects</label><select id="project-filter"><option value="all">All projects</option><option value="html">HTML & CSS</option><option value="javascript">JavaScript</option><option value="accessibility">Accessibility</option></select><p id="filter-status" class="muted" aria-live="polite">Showing all projects.</p></div>
      <div class="project-grid" id="project-list">
        <article class="project-card" data-category="html accessibility"><div class="project-number">01 / WEB DESIGN</div><h2>Responsive multi-page website</h2><p>A multi-page site built with semantic HTML and a shared stylesheet. The layout adapts across desktop, tablet, and mobile screen sizes.</p><ul class="project-tags"><li>HTML</li><li>CSS Grid</li><li>Media queries</li></ul><p class="project-outcome">Focus: page structure, navigation, responsive layout, and readable content.</p></article>
        <article class="project-card" data-category="javascript"><div class="project-number">02 / JAVASCRIPT</div><h2>Interactive to-do list</h2><p>A small task manager concept that uses JavaScript events to add tasks, update the page dynamically, and respond to user input.</p><ul class="project-tags"><li>JavaScript</li><li>DOM</li><li>Events</li></ul><p class="project-outcome">Focus: event listeners, DOM updates, and interactive behavior.</p></article>
        <article class="project-card" data-category="javascript accessibility"><div class="project-number">03 / FORMS</div><h2>Accessible contact form</h2><p>A form exercise using connected labels, appropriate input types, required-field checks, and visible validation feedback in the page.</p><ul class="project-tags"><li>HTML forms</li><li>Validation</li><li>ARIA live</li></ul><p class="project-outcome">Focus: usable forms, input validation, and clear error messages.</p></article>
      </div>
      <p class="note">Project descriptions summarize coursework and practice exercises. Replace or expand these entries with final screenshots, repository links, and completed project details as your work develops.</p>
    </div></section>
  </main>
  <footer class="site-footer"><div class="container footer-row"><p>© <span id="year">2026</span> Angel Quintana</p><p>IT Portfolio · Built with HTML, CSS & JavaScript</p></div></footer>
</body>
</html>
""",
"contact.html": """<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Contact Angel Quintana about IT and web development opportunities.">
  <title>Contact | Angel Quintana</title>
  <link rel="stylesheet" href="styles.css">
  <script src="script.js" defer></script>
</head>
<body>
  <a class="skip-link" href="#main">Skip to main content</a>
  <header class="site-header"><div class="container nav-wrap">
    <a class="brand" href="index.html" aria-label="Angel Quintana home">AQ<span>.</span></a>
    <button class="menu-toggle" type="button" aria-expanded="false" aria-controls="primary-nav"><span class="sr-only">Toggle navigation</span><span aria-hidden="true">☰</span></button>
    <nav id="primary-nav" class="primary-nav" aria-label="Main navigation">
      <a href="index.html">Home</a><a href="about.html">About</a><a href="projects.html">Projects</a><a href="contact.html" aria-current="page">Contact</a>
    </nav>
  </div></header>
  <main id="main">
    <section class="page-hero"><div class="container"><p class="eyebrow">Get in touch</p><h1>Let’s connect.</h1><p>Use the form below to practice sending a message. This draft validates the fields in your browser; it does not send or store messages.</p></div></section>
    <section class="section"><div class="container contact-layout">
      <div><h2>Start a conversation</h2><p>I’m interested in learning from others in technology, discussing web projects, and exploring opportunities to grow my IT skills.</p><div class="contact-callout"><strong>Portfolio status</strong><p>Student portfolio draft prepared for peer review.</p></div></div>
      <form id="contact-form" class="contact-form" novalidate>
        <div class="form-field"><label for="name">Your name <span aria-hidden="true">*</span></label><input id="name" name="name" type="text" autocomplete="name" required><small class="field-error" id="name-error"></small></div>
        <div class="form-field"><label for="email">Email address <span aria-hidden="true">*</span></label><input id="email" name="email" type="email" autocomplete="email" required><small class="field-error" id="email-error"></small></div>
        <div class="form-field"><label for="subject">Subject <span aria-hidden="true">*</span></label><input id="subject" name="subject" type="text" required><small class="field-error" id="subject-error"></small></div>
        <div class="form-field"><label for="message">Message <span aria-hidden="true">*</span></label><textarea id="message" name="message" rows="5" required></textarea><small class="field-error" id="message-error"></small></div>
        <button class="button" type="submit">Check my message</button>
        <p id="form-status" class="form-status" role="status" aria-live="polite"></p>
      </form>
    </div></section>
  </main>
  <footer class="site-footer"><div class="container footer-row"><p>© <span id="year">2026</span> Angel Quintana</p><p>IT Portfolio · Built with HTML, CSS & JavaScript</p></div></footer>
</body>
</html>
""",
"styles.css": """@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@500;600;700;800&display=swap');
:root{--ink:#17243a;--muted:#5c687a;--blue:#3159c9;--cyan:#dff4f4;--paper:#f7f9fc;--white:#fff;--line:#dfe5ef;--shadow:0 18px 45px rgba(23,36,58,.09)}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--white);color:var(--ink);font-family:'DM Sans',Arial,sans-serif;line-height:1.65}h1,h2,h3{font-family:Manrope,'DM Sans',sans-serif;line-height:1.15;letter-spacing:-.035em}h1{font-size:clamp(2.5rem,6vw,4.8rem);margin:.35rem 0 1.2rem}h2{font-size:clamp(1.7rem,3vw,2.5rem);margin:.4rem 0 1rem}h3{font-size:1.2rem;margin:.5rem 0}p{margin:.5rem 0 1rem}.container{width:min(1120px,calc(100% - 2.5rem));margin-inline:auto}.skip-link{position:absolute;left:-9999px;top:1rem;background:#fff;padding:.7rem 1rem;z-index:10}.skip-link:focus{left:1rem}.site-header{border-bottom:1px solid var(--line);background:#fff;position:relative;z-index:5}.nav-wrap{min-height:76px;display:flex;align-items:center;justify-content:space-between}.brand{font:800 1.6rem Manrope,sans-serif;color:var(--ink);text-decoration:none}.brand span{color:var(--blue)}.primary-nav{display:flex;gap:1.8rem}.primary-nav a{color:var(--muted);text-decoration:none;font-weight:600}.primary-nav a:hover,.primary-nav a[aria-current=page]{color:var(--blue)}.menu-toggle{display:none;background:#fff;border:1px solid var(--line);border-radius:8px;padding:.45rem .7rem;font-size:1.2rem;color:var(--ink)}.sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}
.hero{background:linear-gradient(125deg,#f3f7ff 0%,#eef9fa 100%);padding:clamp(4rem,8vw,7rem) 0}.hero-grid{display:grid;grid-template-columns:1.2fr .8fr;gap:4rem;align-items:center}.eyebrow{color:var(--blue);font-size:.78rem;font-weight:700;letter-spacing:.15em;text-transform:uppercase}.hero h1 span{color:var(--blue)}.hero-copy{max-width:640px;color:var(--muted);font-size:1.12rem}.button-row{display:flex;gap:.9rem;flex-wrap:wrap;margin-top:1.8rem}.button{display:inline-flex;justify-content:center;align-items:center;background:var(--blue);border:2px solid var(--blue);border-radius:8px;color:#fff;text-decoration:none;font:700 .95rem 'DM Sans',sans-serif;padding:.8rem 1.2rem;cursor:pointer}.button:hover{background:#2446a7;border-color:#2446a7}.button-outline{background:transparent;color:var(--blue)}.button-outline:hover{color:#fff}.hero-card,.detail-panel{background:#fff;border:1px solid var(--line);border-radius:18px;padding:2rem;box-shadow:var(--shadow)}.card-kicker,.project-number{font-size:.75rem;color:var(--blue);font-weight:700;letter-spacing:.13em}.hero-card h2{font-size:1.8rem}.focus-list{list-style:none;padding:0;margin:1.4rem 0 0}.focus-list li{padding:.75rem 0;border-top:1px solid var(--line);font-weight:600}.focus-list span{color:var(--blue);font-size:.8rem;margin-right:.8rem}
.section{padding:5rem 0}.section-muted{background:var(--paper)}.section-heading{max-width:720px;margin-bottom:2rem}.section-heading>p:last-child{color:var(--muted)}.three-cards{display:grid;grid-template-columns:repeat(3,1fr);gap:1.2rem}.info-card,.project-card{border:1px solid var(--line);border-radius:14px;padding:1.6rem;background:#fff}.info-card p,.project-card p{color:var(--muted)}.card-icon{font-size:1.6rem;color:var(--blue)}.cta-band{background:var(--ink);color:#fff;padding:3rem 0}.cta-content{display:flex;justify-content:space-between;align-items:center;gap:2rem}.cta-content .eyebrow{color:#9db5ff}.cta-content h2{margin-bottom:0}.button-light{background:#fff;border-color:#fff;color:var(--ink)}.button-light:hover{background:var(--cyan);border-color:var(--cyan);color:var(--ink)}.site-footer{background:#111c2e;color:#c7d0df;padding:1.2rem 0;font-size:.85rem}.footer-row{display:flex;justify-content:space-between;gap:1rem;flex-wrap:wrap}.footer-row p{margin:.25rem 0}.page-hero{background:var(--paper);padding:4.5rem 0}.page-hero h1{max-width:850px;font-size:clamp(2.4rem,5vw,4rem)}.page-hero p:last-child{max-width:700px;color:var(--muted);font-size:1.08rem}.about-layout,.contact-layout{display:grid;grid-template-columns:1.2fr .8fr;gap:4rem;align-items:start}.about-layout>div p{color:var(--muted)}.detail-panel h2{font-size:1.5rem}.detail-panel h3{margin-top:2rem}.tag-list,.project-tags{display:flex;flex-wrap:wrap;gap:.55rem;list-style:none;padding:0}.tag-list li,.project-tags li{background:#edf2ff;color:#294ba8;padding:.35rem .7rem;border-radius:99px;font-size:.8rem;font-weight:700}.muted,.note{color:var(--muted)}.filter-bar{display:flex;align-items:center;gap:1rem;flex-wrap:wrap;margin-bottom:1.5rem}.filter-bar label{font-weight:700}.filter-bar select{padding:.65rem 2rem .65rem .8rem;border:1px solid #aeb9ca;border-radius:8px;background:#fff;color:var(--ink);font:inherit}.filter-bar p{margin:0}.project-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:1.2rem}.project-card h2{font-size:1.5rem;margin-top:.8rem}.project-outcome{border-top:1px solid var(--line);padding-top:.9rem;font-size:.9rem}.note{margin-top:1.5rem;font-size:.9rem}.contact-layout{grid-template-columns:.8fr 1.2fr}.contact-layout>div p{color:var(--muted)}.contact-callout{background:var(--cyan);border-radius:12px;padding:1.2rem;margin-top:2rem}.contact-callout p{margin-bottom:0}.contact-form{padding:1.8rem;border:1px solid var(--line);border-radius:16px;box-shadow:var(--shadow)}.form-field{margin-bottom:1rem}.form-field label{display:block;font-weight:700;margin-bottom:.35rem}.form-field input,.form-field textarea{width:100%;padding:.75rem .85rem;border:1px solid #aeb9ca;border-radius:8px;font:inherit;color:var(--ink);background:#fff}.form-field input:focus,.form-field textarea:focus,.filter-bar select:focus{outline:3px solid #cbd7ff;outline-offset:1px;border-color:var(--blue)}.field-error{display:block;color:#b42318;min-height:1.25rem;font-size:.83rem}.form-status{font-weight:700;margin:.8rem 0 0}.form-status.success{color:#176b43}.form-status.error{color:#b42318}
@media(max-width:760px){.hero-grid,.about-layout,.contact-layout{grid-template-columns:1fr;gap:2rem}.three-cards{grid-template-columns:1fr}.project-grid{grid-template-columns:1fr}.cta-content{align-items:flex-start;flex-direction:column}.menu-toggle{display:block}.nav-wrap{flex-wrap:wrap;padding:.8rem 0}.primary-nav{display:none;flex-basis:100%;flex-direction:column;gap:0;padding:.6rem 0}.primary-nav.open{display:flex}.primary-nav a{padding:.7rem 0;border-top:1px solid var(--line)}}
@media(max-width:420px){.container{width:min(100% - 1.5rem,1120px)}.hero{padding:3.2rem 0}.section{padding:3.5rem 0}.hero-card,.detail-panel,.contact-form{padding:1.25rem}.button-row{flex-direction:column;align-items:stretch}.footer-row{flex-direction:column;gap:.25rem}}
""",
"script.js": """// Shared interactions for the portfolio.
document.addEventListener('DOMContentLoaded', () => {
  const year = document.querySelectorAll('#year');
  year.forEach((item) => { item.textContent = new Date().getFullYear(); });

  // Accessible mobile navigation toggle.
  const menuButton = document.querySelector('.menu-toggle');
  const navigation = document.querySelector('#primary-nav');
  if (menuButton && navigation) {
    menuButton.addEventListener('click', () => {
      const isOpen = navigation.classList.toggle('open');
      menuButton.setAttribute('aria-expanded', String(isOpen));
    });
  }

  // Project category filter.
  const filter = document.querySelector('#project-filter');
  const projectList = document.querySelector('#project-list');
  const filterStatus = document.querySelector('#filter-status');
  if (filter && projectList && filterStatus) {
    const cards = Array.from(projectList.querySelectorAll('.project-card'));
    filter.addEventListener('change', () => {
      const selected = filter.value;
      let visible = 0;
      cards.forEach((card) => {
        const categories = card.dataset.category.split(' ');
        const show = selected === 'all' || categories.includes(selected);
        card.hidden = !show;
        if (show) visible += 1;
      });
      filterStatus.textContent = `Showing ${visible} ${visible === 1 ? 'project' : 'projects'}.`;
    });
  }

  // Client-side validation: no data is sent or stored.
  const form = document.querySelector('#contact-form');
  if (form) {
    const fields = ['name', 'email', 'subject', 'message'];
    const status = document.querySelector('#form-status');
    form.addEventListener('submit', (event) => {
      event.preventDefault();
      let valid = true;
      fields.forEach((fieldName) => {
        const field = form.elements[fieldName];
        const error = document.querySelector(`#${fieldName}-error`);
        let message = '';
        if (!field.value.trim()) {
          message = 'Please complete this field.';
        } else if (fieldName === 'email' && !/^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$/.test(field.value.trim())) {
          message = 'Enter a valid email address.';
        }
        error.textContent = message;
        field.setAttribute('aria-invalid', String(Boolean(message)));
        if (message) valid = false;
      });
      status.className = `form-status ${valid ? 'success' : 'error'}`;
      status.textContent = valid
        ? 'Your form looks good. This portfolio demo does not send messages.'
        : 'Please fix the highlighted fields and try again.';
      if (!valid) {
        const firstInvalid = form.querySelector('[aria-invalid="true"]');
        if (firstInvalid) firstInvalid.focus();
      }
    });
  }
});
"""
}

for name, content in files.items():
    (root / name).write_text(content, encoding="utf-8")

zip_path = Path("/mnt/data/angel_capstone_portfolio.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in root.iterdir():
        z.write(p, arcname=p.name)

print(f"Created {len(files)} project files in {root}")
print(f"ZIP: {zip_path} ({zip_path.stat().st_size:,} bytes)")