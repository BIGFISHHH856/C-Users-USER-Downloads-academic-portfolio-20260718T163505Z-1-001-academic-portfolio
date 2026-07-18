
[index.html](https://github.com/user-attachments/files/30157560/index.html)
[planner.html](https://github.com/user-attachments/files/30157561/planner.html)[contact.html](
https://github.com/user-attachments/files/30157564/contact.html)
[about.html](https://github.com/user-attachments/files/30157563/about.html)
[projects.html](https://github.com/user-attachments/files/30157562/projects.html)
# Auto detect text files and perform LF normalization
* text=auto

# OS files
.DS_Store
Thumbs.db

# IDE/Editor files
.vscode/
.idea/
*.swp
*.swo
*~

# Node modules (if you add any)
node_modules/

# Environment files
.env
.env.local

# Build/dist files
dist/
build/

# Logs
*.log
npm-debug.log*

# OS-specific
*.sublime-project
*.sublime-workspace

<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>About Me — Timothy Achor</title>
  <link
    href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700&family=Source+Sans+3:wght@400;600&family=IBM+Plex+Mono:wght@400;500&display=swap"
    rel="stylesheet">
  <link rel="stylesheet" href="css/style.css">
</head>

<body>

  <header class="site-head">
    <div class="head-inner">
      <a class="brand" href="index.html">Timothy <span>Achor</span></a>
      <nav class="tabs" aria-label="Primary">
        <a href="index.html">Home</a>
        <a href="about.html" aria-current="page">About Me</a>
        <a href="projects.html">Projects</a>
        <a href="planner.html">Planner</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>

  <main class="wrap">

    <section style="padding-top:2.5rem;">
      <p class="eyebrow">Entry 002</p>
      <h1>About Me</h1>
      <p style="max-width:60ch;color:var(--ink-soft);">
        My background, goals, skills, and interests.
      </p>
    </section>

    <section>
      <h2>Educational Background</h2>
      <div class="timeline">
        <div class="entry">
          <div class="yr">2026–2030</div>
          <div>
            <strong>B.Sc. Computer Science</strong> — Miva Open University<br>
            <span style="color:var(--slate);font-size:0.92rem;">Coursework in data structures, web development, and
              databases.</span>
          </div>
        </div>
        <div class="entry">
          <div class="yr">2019–23</div>
          <div>
            <strong>High School Diploma</strong> — Innovative International High School<br>
            <span style="color:var(--slate);font-size:0.92rem;">Focused on mathematics and computing electives.</span>
          </div>
        </div>
      </div>
    </section>

    <section>
      <h2>Career Aspirations</h2>
      <p style="max-width:60ch;">
        I'm aiming toward a career in software engineering, with a particular
        interest in front-end development and building tools that make everyday
        academic and administrative work easier. Longer term, I'd like to work
        on products that sit at the intersection of education and technology.
      </p>
    </section>

    <section>
      <h2>Technical Skills</h2>
      <div class="tag-row">
        <span class="tag">HTML5</span>
        <span class="tag">CSS3</span>
        <span class="tag">JavaScript</span>
        <span class="tag">Responsive Design</span>
        <span class="tag">Git &amp; GitHub</span>
        <span class="tag">Python</span>
        <span class="tag">SQL</span>
        <span class="tag">UI/UX Basics</span>
      </div>
    </section>

    <section>
      <h2>Hobbies &amp; Interests</h2>
      <div class="tag-row">
        <span class="tag">Reading</span>
        <span class="tag">Football</span>
        <span class="tag">Photography</span>
        <span class="tag">Chess</span>
        <span class="tag">Open-source projects</span>
      </div>
    </section>

  </main>

  <footer class="site-foot">
    © 2026 Timothy Achor · Built with HTML, CSS &amp; JavaScript
  </footer>

</body>

</html>
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contact — Timothy Achor</title>
  <link
    href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700&family=Source+Sans+3:wght@400;600&family=IBM+Plex+Mono:wght@400;500&display=swap"
    rel="stylesheet">
  <link rel="stylesheet" href="css/style.css">
</head>

<body>

  <header class="site-head">
    <div class="head-inner">
      <a class="brand" href="index.html">Timothy <span>Achor</span></a>
      <nav class="tabs" aria-label="Primary">
        <a href="index.html">Home</a>
        <a href="about.html">About Me</a>
        <a href="projects.html">Projects</a>
        <a href="planner.html">Planner</a>
        <a href="contact.html" aria-current="page">Contact</a>
      </nav>
    </div>
  </header>

  <main class="wrap">

    <section style="padding-top:2.5rem;">
      <p class="eyebrow">Correspondence</p>
      <h1>Get in Touch</h1>
      <p style="max-width:60ch;color:var(--ink-soft);">
        Have a question, opportunity, or just want to say hello? Send a note
        below — the form is checked in your browser before it's marked sent.
      </p>

      <form id="contact-form" class="contact-form" novalidate>
        <div class="field">
          <label for="cf-name">Full name</label>
          <input type="text" id="cf-name" name="name" autocomplete="name">
          <span class="error" id="err-name"></span>
        </div>

        <div class="field">
          <label for="cf-email">Email address</label>
          <input type="email" id="cf-email" name="email" autocomplete="email">
          <span class="error" id="err-email"></span>
        </div>

        <div class="field">
          <label for="cf-subject">Subject</label>
          <input type="text" id="cf-subject" name="subject">
          <span class="error" id="err-subject"></span>
        </div>

        <div class="field">
          <label for="cf-message">Message</label>
          <textarea id="cf-message" name="message"></textarea>
          <span class="error" id="err-message"></span>
        </div>

        <button type="submit" class="btn">Send Message</button>
        <div id="form-status" class="form-status" role="status"></div>
      </form>
    </section>

  </main>

  <footer class="site-foot">
    © 2026 Timothy Achor · Built with HTML, CSS &amp; JavaScript
  </footer>

  <script src="js/script.js"></script>
</body>

</html>
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Timothy Achor — Academic Portfolio</title>
  <meta name="description" content="Academic portfolio and student management platform for Timothy Achor.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link
    href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700&family=Source+Sans+3:wght@400;600&family=IBM+Plex+Mono:wght@400;500&display=swap"
    rel="stylesheet">
  <link rel="stylesheet" href="css/style.css">
</head>

<body>

  <header class="site-head">
    <div class="head-inner">
      <a class="brand" href="index.html">Timothy <span>Achor</span></a>
      <nav class="tabs" aria-label="Primary">
        <a href="index.html" aria-current="page">Home</a>
        <a href="about.html">About Me</a>
        <a href="projects.html">Projects</a>
        <a href="planner.html">Planner</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>

  <main class="wrap">

    <section class="hero">
      <div>
        <p class="eyebrow">Student Record — Vol. 01</p>
        <h1>Welcome. I'm Timothy Achor.</h1>
        <p class="role">B.Sc. Data Science · Class of 2017</p>
        <p class="bio">
          I'm a computer science student who likes building small, useful things —
          this site included. It doubles as my academic portfolio and the ledger
          I use to keep my coursework, projects, and deadlines in order. Have a
          look around, and feel free to reach out on the contact page.
        </p>
      </div>

      <figure class="id-card">
        <img src="images/profile.jpg" alt="Portrait photograph of Achor [Timothy]">
        <figcaption class="id-label">Your ID — Profile Photo</figcaption>
      </figure>
    </section>

    <section>
      <p class="eyebrow">Quick Index</p>
      <div class="grid-2">
        <div class="sheet">
          <h3>About Me</h3>
          <p>Educational background, career aspirations, technical skills, and hobbies.</p>
          <a href="about.html">Read the entry →</a>
        </div>
        <div class="sheet">
          <h3>Projects</h3>
          <p>Three sample projects with descriptions, screenshots, and links.</p>
          <a href="projects.html">Browse the catalog →</a>
        </div>
        <div class="sheet">
          <h3>Academic Planner</h3>
          <p>An interactive task ledger — add, complete, and clear coursework.</p>
          <a href="planner.html">Open the planner →</a>
        </div>
        <div class="sheet">
          <h3>Contact</h3>
          <p>Send a message directly — validated in the browser, no page reload.</p>
          <a href="contact.html">Get in touch →</a>
        </div>
      </div>
    </section>

  </main>

  <footer class="site-foot">
    © 2026 Timothy Achor · Built with HTML, CSS &amp; JavaScript
  </footer>

</body>

</html>
MIT License

Copyright (c) 2026 BIGFISHHH856

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Academic Planner — Timothy Achor</title>
  <link
    href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700&family=Source+Sans+3:wght@400;600&family=IBM+Plex+Mono:wght@400;500&display=swap"
    rel="stylesheet">
  <link rel="stylesheet" href="css/style.css">
</head>

<body>

  <header class="site-head">
    <div class="head-inner">
      <a class="brand" href="index.html">Timothy <span>Achor</span></a>
      <nav class="tabs" aria-label="Primary">
        <a href="index.html">Home</a>
        <a href="about.html">About Me</a>
        <a href="projects.html">Projects</a>
        <a href="planner.html" aria-current="page">Planner</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>

  <main class="wrap">

    <section style="padding-top:2.5rem;">
      <p class="eyebrow">Ledger</p>
      <h1>Academic Planner</h1>
      <p style="max-width:60ch;color:var(--ink-soft);">
        Add coursework and deadlines below. Check a task off to stamp it
        complete, or remove it entirely. Everything is saved to this browser
        so your list is still here next time you visit.
      </p>

      <form id="task-form" class="planner-form" novalidate>
        <label for="task-input" class="visually-hidden">Task description</label>
        <input type="text" id="task-input" placeholder="e.g. Finish CS201 problem set" required
          aria-label="Task description">
        <label for="task-due" class="visually-hidden">Due date</label>
        <input type="date" id="task-due" aria-label="Due date (optional)">
        <button type="submit" class="btn">Add Task</button>
      </form>
      <p id="form-error" style="font-family:var(--mono);font-size:0.75rem;color:var(--brick);min-height:1.1em;"></p>

      <ul id="task-ledger" class="ledger" aria-live="polite"></ul>
      <p id="empty-message" class="empty-state">No tasks yet — add your first one above.</p>

      <div class="planner-meta">
        <span id="task-count">0 tasks</span> ·
        <button type="button" id="clear-completed" class="icon-btn">Clear completed</button>
      </div>
    </section>

  </main>

  <footer class="site-foot">
    © 2026 Timothy Achor · Built with HTML, CSS &amp; JavaScript
  </footer>

  <script src="js/script.js"></script>
</body>

</html>
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Projects — Achor [Timothy]</title>
  <link
    href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700&family=Source+Sans+3:wght@400;600&family=IBM+Plex+Mono:wght@400;500&display=swap"
    rel="stylesheet">
  <link rel="stylesheet" href="css/style.css">
</head>

<body>

  <header class="site-head">
    <div class="head-inner">
      <a class="brand" href="index.html">Achor <span>[Timothy]</span></a>
      <nav class="tabs" aria-label="Primary">
        <a href="index.html">Home</a>
        <a href="about.html">About Me</a>
        <a href="projects.html" aria-current="page">Projects</a>
        <a href="planner.html">Planner</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>

  <main class="wrap">

    <section style="padding-top:2.5rem;">
      <p class="eyebrow">Catalog</p>
      <h1>Projects</h1>
      <p style="max-width:60ch;color:var(--ink-soft);">
        Three entries from my coursework and personal practice. Replace the
        images, descriptions, and links below with your own work.
      </p>
    </section>

    <section style="border-top:none;padding-top:0;">
      <div class="catalog">

        <article class="card">
          <span class="punch" aria-hidden="true"></span>
          <p class="card-no">No. 01</p>
          <img src="https://placehold.co/400x220/eceee2/1c2541?text=Project+One"
            alt="Screenshot placeholder for Campus Event Finder">
          <h3>Design and Develop a Responsive Student Portfolio and Academic Management Website</h3>
          <p>A comprehensive web application that integrates student portfolio showcase with academic management
            features, including project displays, grade tracking, and course planning tools. Built with HTML5, CSS3, and
            JavaScript.</p>
          <div class="card-links">
            <a href="#" aria-label="Live demo of Campus Event Finder (placeholder link)">Live Demo</a>
            <a href="#" aria-label="Source code for Campus Event Finder (placeholder link)">Source</a>
          </div>
        </article>

        <article class="card">
          <span class="punch" aria-hidden="true"></span>
          <p class="card-no">No. 02</p>
          <img src="https://placehold.co/400x220/eceee2/1c2541?text=Project+Two"
            alt="Screenshot placeholder for Grade Tracker">
          <h3>Grade Tracker</h3>
          <p>A small tool that calculates running GPA from entered course
            grades and credit hours, with instant recalculation via
            JavaScript.</p>
          <div class="card-links">
            <a href="#" aria-label="Live demo of Grade Tracker (placeholder link)">Live Demo</a>
            <a href="#" aria-label="Source code for Grade Tracker (placeholder link)">Source</a>
          </div>
        </article>

        <article class="card">
          <span class="punch" aria-hidden="true"></span>
          <p class="card-no">No. 03</p>
          <img src="https://placehold.co/400x220/eceee2/1c2541?text=Project+Three"
            alt="Screenshot placeholder for Study Group Matcher">
          <h3>Study Group Matcher</h3>
          <p>A form-driven prototype that pairs students in the same course
            into study groups based on shared availability.</p>
          <div class="card-links">
            <a href="#" aria-label="Live demo of Study Group Matcher (placeholder link)">Live Demo</a>
            <a href="#" aria-label="Source code for Study Group Matcher (placeholder link)">Source</a>
          </div>
        </article>

      </div>
    </section>

  </main>

  <footer class="site-foot">
    © 2026 Timothy Achor · Built with HTML, CSS &amp; JavaScript
  </footer>

</body>

</html>
# academic-portfolio
personal portfolio
