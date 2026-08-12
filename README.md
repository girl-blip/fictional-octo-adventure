<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Euthacrine Pro - Master Freelancing & Computers</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <div class="topbar">
      <h1>🚀 Euthacrine Pro</h1>
      <!-- PURPOSE: Toggle for eye comfort. PROBLEM: Needs JS. FIX: Default to light -->
      <button id="themeToggle" aria-label="Toggle Dark Mode">🌙</button>
    </div>
    <p>Step-by-step roadmap to skills + income</p>

    <!-- PURPOSE: Visual motivation to finish roadmap -->
    <!-- PROBLEM: Resets if localStorage cleared. FIX: Cloud sync later -->
    <div class="progress-bar">
      <div id="progressFill"></div>
    </div>
    <p id="progressText">0% Complete</p>

    <nav>
      <button onclick="showSection('roadmap')">Roadmap</button>
      <button onclick="showSection('freelancing')">Freelancing</button>
      <button onclick="showSection('computers')">Computers</button>
      <button onclick="showSection('resources')">Resources</button>
      <button onclick="showSection('quiz')">Quiz</button>
    </nav>
  </header>

  <main>
    <!-- ROADMAP + PROGRESS TRACKING -->
    <section id="roadmap" class="active">
      <h2>🗺️ 30-Day Expert Roadmap</h2>
      <div class="card checklist">
        <label><input type="checkbox" data-id="r1" onchange="updateProgress()"> Week 1: Computer Basics + Typing 40WPM</label>
        <label><input type="checkbox" data-id="r2" onchange="updateProgress()"> Week 2: Pick 1 Skill + 3 Portfolio Pieces</label>
        <label><input type="checkbox" data-id="r3" onchange="updateProgress()"> Week 3: Upwork + Fiverr + LinkedIn Profiles</label>
        <label><input type="checkbox" data-id="r4" onchange="updateProgress()"> Week 4: Apply to 20 Jobs + Get First Client</label>
      </div>
    </section>

    <!-- FREELANCING EXPERT -->
    <section id="freelancing">
      <h2>💼 Freelancing Masterclass</h2>
      <div class="card">
        <h3>1. Finding Your Niche in 2026</h3>
        <p>Don't be "general". Be: "Shopify product page writer for skincare brands". Niches charge 3x more.</p>
      </div>
      <div class="card">
        <h3>2. The Proposal Formula That Works</h3>
        <pre>Hi [Name], I saw you need [Problem].
I’ve helped [Result] for [Similar Client].
Here’s my 3-step plan:
1....
2....
3....
Can we do a 15min call? [Portfolio]</pre>
      </div>
      <div class="card">
        <h3>3. Pricing Like a Pro</h3>
        <ul>
          <li><b>Beginner:</b> $5-$15/hr to get reviews</li>
          <li><b>Intermediate:</b> $25-$50/hr with portfolio</li>
          <li><b>Expert:</b> $75+/hr or $500+ per project</li>
        </ul>
      </div>
    </section>

    <!-- COMPUTERS EXPERT -->
    <section id="computers">
      <h2>💻 Computer Skills for Freelancers</h2>
      <div class="card">
        <h3>1. Must-Know Tools</h3>
        <ul>
          <li><b>Google Workspace:</b> Docs, Sheets, Drive</li>
          <li><b>Communication:</b> Slack, Zoom, Loom</li>
          <li><b>Project Mgmt:</b> Trello, Notion</li>
          <li><b>Git + GitHub:</b> For all developers</li>
        </ul>
      </div>
      <div class="card">
        <h3>2. Cybersecurity Basics</h3>
        <p>Use 2FA, password manager like Bitwarden, backup to 2 places, avoid phishing.</p>
      </div>
      <div class="card">
        <h3>3. Learn to Code - Start with HTML</h3>
        <pre>&lt;h1&gt;Hello World&lt;/h1&gt;
&lt;p&gt;This is my first website&lt;/p&gt;</pre>
        <p>Save as `index.html` and open in your browser!</p>
      </div>
    </section>

    <!-- RESOURCES -->
    <section id="resources">
      <h2>📚 Free Expert Resources</h2>
      <div class="card">
        <h3>Downloadable Templates</h3>
        <!-- PURPOSE: Placeholder links. PROBLEM: Don't work yet. FIX: Upload PDFs to repo -->
        <a href="#" class="download">📄 Freelancer Contract Template</a><br>
        <a href="#" class="download">📊 Income Tracker Sheet</a><br>
        <a href="#" class="download">✍️ 50 Proposal Examples PDF</a>
      </div>
      <div class="card">
        <h3>Best Free Courses</h3>
        <p>YouTube: "Ali Mirza Freelancing", "CodeWithHarry HTML", "Canva Design School"</p>
      </div>
    </section>

    <!-- DYNAMIC QUIZ -->
    <section id="quiz">
      <h2>🧠 Dynamic Expert Quiz</h2>
      <!-- PURPOSE: JS loads questions from array. Easy to add 50+ Qs -->
      <!-- PROBLEM: Answers in source code. FIX: Use backend for real app -->
      <div id="quizContainer"></div>
      <p id="scoreText"></p>
    </section>
  </main>

  <footer>
    <p>Made with ❤️ for Euthacrine learners | Progress auto-saves</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
