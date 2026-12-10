<!DOCTYPE html>
<html lang="en-GB">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>The Barnstaple Companion — Daily Organiser &amp; Tea-Break Coach</title>
  <style>
    :root {
      --bg-cream: #FAF6EE;
      --card-bg: #FFFDF9;
      --ink: #1F2421;
      --ink-muted: #4A5550;
      --sage: #2E5A44;
      --sage-light: #E6EFEA;
      --navy: #1E3A5F;
      --navy-light: #E8EEF5;
      --amber: #8C5319;
      --amber-light: #FDF3E3;
      --danger: #9B2226;
      --danger-light: #FDECEC;
      --border: #CFC7B8;
      --shadow: 0 3px 10px rgba(31, 36, 33, 0.08);
      --base-font: 18px;
      --radius: 12px;
    }

    body.font-large { --base-font: 21px; }
    body.font-xlarge { --base-font: 24px; }

    body.high-contrast {
      --bg-cream: #FFFFFF;
      --card-bg: #FFFFFF;
      --ink: #000000;
      --ink-muted: #111111;
      --sage: #004D26;
      --sage-light: #E0F5EA;
      --navy: #00264D;
      --navy-light: #E0ECFF;
      --amber: #663300;
      --amber-light: #FFF2CC;
      --border: #000000;
      --shadow: none;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: Verdana, "Segoe UI", Arial, sans-serif;
      font-size: var(--base-font);
      line-height: 1.55;
      background-color: var(--bg-cream);
      color: var(--ink);
    }

    /* Sticky Top Accessibility & Backup Bar */
    .top-bar {
      position: sticky;
      top: 0;
      z-index: 100;
      background: #EFE9DC;
      border-bottom: 2px solid var(--border);
      padding: 10px 16px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: space-between;
    }

    body.high-contrast .top-bar { background: #F2F2F2; }

    .control-group {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    .control-label {
      font-weight: bold;
      font-size: 0.85em;
      margin-right: 4px;
    }

    button, .btn {
      font-family: inherit;
      font-size: 0.9em;
      font-weight: bold;
      padding: 10px 14px;
      border-radius: 10px;
      border: 2px solid var(--border);
      background: var(--card-bg);
      color: var(--ink);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      min-height: 46px;
      transition: transform 0.05s ease, background 0.15s ease;
    }

    button:hover { background: #F1ECE1; }
    button:active { transform: scale(0.98); }

    button.active-pill {
      background: var(--navy);
      color: #FFFFFF;
      border-color: var(--navy);
    }

    button.btn-primary {
      background: var(--sage);
      color: #FFFFFF;
      border-color: var(--sage);
    }
    button.btn-primary:hover { background: #234634; }

    button.btn-navy {
      background: var(--navy);
      color: #FFFFFF;
      border-color: var(--navy);
    }
    button.btn-navy:hover { background: #152A45; }

    button.btn-amber {
      background: var(--amber-light);
      color: var(--amber);
      border-color: var(--amber);
    }

    button.btn-danger {
      background: var(--danger-light);
      color: var(--danger);
      border-color: var(--danger);
    }

    /* Header & Main Navigation */
    .app-header {
      max-width: 980px;
      margin: 18px auto 10px;
      padding: 0 16px;
      text-align: center;
    }

    .app-title {
      margin: 0;
      font-size: 1.75em;
      color: var(--sage);
      letter-spacing: -0.3px;
    }

    .app-subtitle {
      margin: 4px 0 0;
      color: var(--ink-muted);
      font-size: 0.95em;
    }

    .nav-tabs {
      max-width: 980px;
      margin: 14px auto;
      padding: 0 16px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 10px;
    }

    .nav-tab {
      justify-content: center;
      padding: 14px 12px;
      font-size: 0.95em;
      border: 2px solid var(--border);
      background: var(--card-bg);
      box-shadow: var(--shadow);
    }

    .nav-tab.active {
      background: var(--sage);
      color: #FFFFFF;
      border-color: var(--sage);
    }

    /* Main Content Container */
    .container {
      max-width: 980px;
      margin: 0 auto 40px;
      padding: 0 16px;
    }

    .tab-panel { display: none; }
    .tab-panel.active { display: block; }

    .card {
      background: var(--card-bg);
      border: 2px solid var(--border);
      border-radius: var(--radius);
      padding: 20px;
      margin-bottom: 20px;
      box-shadow: var(--shadow);
    }

    .card-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      border-bottom: 2px solid var(--border);
      padding-bottom: 12px;
      margin-bottom: 16px;
    }

    .card-title {
      margin: 0;
      font-size: 1.25em;
      color: var(--navy);
    }

    /* Forms & Inputs */
    label {
      display: block;
      font-weight: bold;
      margin-bottom: 6px;
      font-size: 0.95em;
    }

    input[type="text"], input[type="date"], select, textarea {
      width: 100%;
      font-family: inherit;
      font-size: 1em;
      padding: 12px;
      border: 2px solid var(--border);
      border-radius: 10px;
      background: #FFFFFF;
      color: var(--ink);
      margin-bottom: 12px;
    }

    input:focus, select:focus, textarea:focus {
      outline: 3px solid var(--navy);
      border-color: var(--navy);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 14px;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 12px;
    }

    /* Lists & Items */
    .item-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 12px;
      border: 2px solid var(--border);
      border-radius: 10px;
      margin-bottom: 10px;
      background: #FFFFFF;
    }

    .item-row.done {
      background: var(--sage-light);
      text-decoration: line-through;
      opacity: 0.85;
    }

    .badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 20px;
      font-size: 0.8em;
      font-weight: bold;
      background: var(--navy-light);
      color: var(--navy);
      border: 1px solid var(--navy);
    }

    .badge-sage {
      background: var(--sage-light);
      color: var(--sage);
      border-color: var(--sage);
    }

    .badge-amber {
      background: var(--amber-light);
      color: var(--amber);
      border-color: var(--amber);
    }

    /* Diary Entry Card */
    .diary-entry {
      border: 2px solid var(--border);
      border-left: 8px solid var(--sage);
      border-radius: 10px;
      padding: 16px;
      margin-bottom: 14px;
      background: #FFFFFF;
    }

    .diary-meta {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 8px;
      font-size: 0.9em;
      color: var(--ink-muted);
    }

    /* Passport Stamps */
    .passport-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
      gap: 10px;
      margin-top: 12px;
    }

    .stamp-box {
      border: 2px dashed var(--border);
      border-radius: 10px;
      padding: 12px;
      text-align: center;
      background: #FFFFFF;
      font-size: 0.85em;
    }

    .stamp-box.earned {
      border: 2px solid var(--sage);
      background: var(--sage-light);
      color: var(--sage);
      font-weight: bold;
    }

    /* Chat / Ask Barnaby */
    .chat-box {
      border: 2px solid var(--border);
      border-radius: 10px;
      background: #FFFFFF;
      padding: 14px;
      max-height: 420px;
      overflow-y: auto;
      margin-bottom: 14px;
    }

    .chat-msg {
      padding: 12px 14px;
      border-radius: 10px;
      margin-bottom: 12px;
      border: 2px solid var(--border);
    }

    .chat-barnaby {
      background: var(--sage-light);
      border-color: var(--sage);
    }

    .chat-user {
      background: var(--navy-light);
      border-color: var(--navy);
    }

    .tip-banner {
      background: var(--amber-light);
      border: 2px solid var(--amber);
      border-radius: 10px;
      padding: 12px 14px;
      margin-top: 10px;
      font-size: 0.92em;
    }

    .toast {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: var(--navy);
      color: #FFFFFF;
      padding: 14px 18px;
      border-radius: 10px;
      font-weight: bold;
      box-shadow: 0 4px 14px rgba(0,0,0,0.25);
      z-index: 999;
      display: none;
    }

    .footer-bar {
      max-width: 980px;
      margin: 24px auto 40px;
      padding: 16px;
      border-top: 2px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      font-size: 0.9em;
      color: var(--ink-muted);
    }

    /* UK A4 Print Formatting */
    @page {
      size: A4 portrait;
      margin: 14mm;
    }

    @media print {
      body {
        background: #FFFFFF !important;
        color: #000000 !important;
        font-size: 13pt !important;
      }
      .top-bar, .nav-tabs, .no-print, .footer-bar, button {
        display: none !important;
      }
      .container {
        max-width: 100% !important;
        margin: 0 !important;
        padding: 0 !important;
      }
      .card {
        box-shadow: none !important;
        border: 2px solid #000000 !important;
        break-inside: avoid;
      }
      body[data-print="week"] .tab-panel { display: none !important; }
      body[data-print="week"] #tab-week { display: block !important; }

      body[data-print="diary"] .tab-panel { display: none !important; }
      body[data-print="diary"] #tab-diary { display: block !important; }

      body[data-print="ice"] .tab-panel { display: none !important; }
      body[data-print="ice"] #tab-health { display: block !important; }
      body[data-print="ice"] .non-ice-health { display: none !important; }
    }
  </style>
</head>
<body>

  <!-- Sticky Accessibility & Backup Bar -->
  <div class="top-bar no-print" role="region" aria-label="Text size and backup controls">
    <div class="control-group">
      <span class="control-label">Text Size:</span>
      <button id="btn-font-normal" class="active-pill" onclick="setFontSize('normal')">Normal</button>
      <button id="btn-font-large" onclick="setFontSize('large')">Large</button>
      <button id="btn-font-xlarge" onclick="setFontSize('xlarge')">Extra Large</button>
      <button id="btn-contrast" onclick="toggleContrast()">🌗 High Contrast</button>
      <button id="btn-read-page" onclick="readCurrentTab()">🔊 Read Page Aloud</button>
    </div>
    <div class="control-group">
      <button class="btn-amber" onclick="exportBackup()">💾 Save Backup</button>
      <button onclick="document.getElementById('restore-file').click()">📂 Restore Backup</button>
      <input type="file" id="restore-file" accept=".json" style="display:none" onchange="importBackup(event)" />
    </div>
  </div>

  <!-- Header -->
  <header class="app-header">
    <h1 class="app-title">☕ The Barnstaple Companion</h1>
    <p class="app-subtitle">Your North Devon Daily Organiser, Keepsake Diary &amp; Friendly Tech Helper</p>
  </header>

  <!-- Main 5-Tab Navigation -->
  <nav class="nav-tabs no-print" aria-label="Main sections">
    <button class="nav-tab active" data-tab="week" onclick="switchTab('week')">📅 My Week</button>
    <button class="nav-tab" data-tab="diary" onclick="switchTab('diary')">📔 My Diary</button>
    <button class="nav-tab" data-tab="health" onclick="switchTab('health')">🏥 Health &amp; ICE</button>
    <button class="nav-tab" data-tab="coach" onclick="switchTab('coach')">☕ Tea-Break Coach</button>
    <button class="nav-tab" data-tab="barnaby" onclick="switchTab('barnaby')">✨ Ask Barnaby (AI)</button>
  </nav>

  <main class="container">

    <!-- ==================== TAB 1: MY WEEK ==================== -->
    <section id="tab-week" class="tab-panel active">
      <div class="card">
        <div class="card-header">
          <h2 class="card-title">📅 My Barnstaple Week (Monday Start)</h2>
          <button class="btn-navy no-print" onclick="printSection('week')">🖨️ Print My Week (UK A4)</button>
        </div>

        <div class="grid-3 no-print">
          <div>
            <label for="week-day">Day of the Week</label>
            <select id="week-day">
              <option>Monday</option>
              <option>Tuesday</option>
              <option>Wednesday</option>
              <option>Thursday</option>
              <option>Friday</option>
              <option>Saturday</option>
              <option>Sunday</option>
            </select>
          </div>
          <div>
            <label for="week-time">Time / Note (Optional)</label>
            <input type="text" id="week-time" placeholder="e.g. 10:30 am" />
          </div>
          <div>
            <label for="week-task">What's On?</label>
            <input type="text" id="week-task" placeholder="e.g. Pannier Market or Bin Day" />
          </div>
        </div>
        <div class="control-group no-print" style="margin-bottom:16px;">
          <button class="btn-primary" onclick="addWeekItem()">➕ Add to My Week</button>
          <button onclick="dictateToInput('week-task')">🎤 Speak Reminder</button>
        </div>

        <div id="week-list"></div>
      </div>

      <div class="grid-2">
        <!-- Birthdays & Greeting Cards -->
        <div class="card">
          <div class="card-header">
            <h3 class="card-title">🎂 Birthdays &amp; Cards to Send</h3>
          </div>
          <div class="no-print">
            <label for="bday-name">Name &amp; Occasion</label>
            <input type="text" id="bday-name" placeholder="e.g. Grandson Leo — 10th Birthday" />
            <label for="bday-date">Date (DD/MM)</label>
            <input type="text" id="bday-date" placeholder="e.g. 18/12" />
            <button class="btn-primary" onclick="addBirthday()">➕ Add Birthday</button>
          </div>
          <div id="bday-list" style="margin-top:14px;"></div>
        </div>

        <!-- Trusted Local Numbers -->
        <div class="card">
          <div class="card-header">
            <h3 class="card-title">☎️ Trusted North Devon Numbers</h3>
          </div>
          <div class="no-print">
            <label for="contact-name">Service / Person</label>
            <input type="text" id="contact-name" placeholder="e.g. North Devon Council / Plumber" />
            <label for="contact-phone">Phone Number</label>
            <input type="text" id="contact-phone" placeholder="e.g. 01271 327711" />
            <button class="btn-primary" onclick="addContact()">➕ Save Number</button>
          </div>
          <div id="contact-list" style="margin-top:14px;"></div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 2: MY DIARY ==================== -->
    <section id="tab-diary" class="tab-panel">
      <div class="card">
        <div class="card-header">
          <h2 class="card-title">📔 My Keepsake Diary &amp; Memories</h2>
          <button class="btn-navy no-print" onclick="printSection('diary')">🖨️ Print Diary Pages (UK A4)</button>
        </div>

        <div class="no-print">
          <div class="tip-banner" style="margin-bottom:14px;">
            <strong>💡 Memory Prompt Idea:</strong> <span id="memory-prompt-text">What is your favourite walk or cuppa spot around Barnstaple or North Devon?</span>
            <div style="margin-top:8px;">
              <button class="btn-amber" onclick="nextMemoryPrompt()">💡 Inspire Me: New Prompt</button>
            </div>
          </div>

          <div class="grid-2">
            <div>
              <label for="diary-title">Entry Title</label>
              <input type="text" id="diary-title" placeholder="e.g. Afternoon tea by the River Taw" />
            </div>
            <div>
              <label for="diary-tag">Moment / Mood Tag</label>
              <select id="diary-tag">
                <option value="☕ Everyday Moment">☕ Everyday Moment</option>
                <option value="👨‍👩‍👧‍👦 Family &amp; Grandkids">👨‍👩‍👧‍👦 Family &amp; Grandkids</option>
                <option value="🌊 Barnstaple Outing">🌊 Barnstaple Outing</option>
                <option value="🕰️ Childhood Memory">🕰️ Childhood Memory</option>
                <option value="🌻 Garden &amp; Weather">🌻 Garden &amp; Weather</option>
              </select>
            </div>
          </div>

          <label for="diary-body">Your Note or Story</label>
          <textarea id="diary-body" rows="4" placeholder="Write a few lines about your day, a memory for the family, or something that made you smile..."></textarea>

          <div class="control-group" style="margin-bottom:18px;">
            <button class="btn-primary" onclick="saveDiaryEntry()">💾 Save Diary Entry</button>
            <button onclick="dictateToInput('diary-body')">🎤 Speak Diary Entry</button>
          </div>

          <div class="grid-2" style="border-top:2px solid var(--border); padding-top:14px;">
            <div>
              <label for="diary-search">🔍 Search Entries</label>
              <input type="text" id="diary-search" placeholder="Type a word to filter..." oninput="renderDiary()" />
            </div>
            <div>
              <label for="diary-filter">Filter by Tag</label>
              <select id="diary-filter" onchange="renderDiary()">
                <option value="ALL">Show All Entries</option>
                <option value="☕ Everyday Moment">☕ Everyday Moment</option>
                <option value="👨‍👩‍👧‍👦 Family &amp; Grandkids">👨‍👩‍👧‍👦 Family &amp; Grandkids</option>
                <option value="🌊 Barnstaple Outing">🌊 Barnstaple Outing</option>
                <option value="🕰️ Childhood Memory">🕰️ Childhood Memory</option>
                <option value="🌻 Garden &amp; Weather">🌻 Garden &amp; Weather</option>
              </select>
            </div>
          </div>
        </div>

        <div id="diary-list"></div>
      </div>
    </section>

    <!-- ==================== TAB 3: HEALTH & ICE ==================== -->
    <section id="tab-health" class="tab-panel">
      <!-- ICE Fridge Sheet -->
      <div class="card">
        <div class="card-header">
          <h2 class="card-title">🚨 In Case of Emergency (ICE) Fridge Sheet</h2>
          <button class="btn-navy no-print" onclick="printSection('ice')">🖨️ Print ICE Fridge Sheet (UK A4)</button>
        </div>
        <p style="margin-top:0; color:var(--ink-muted);">Keep a printed copy on your fridge door so paramedics or neighbours have key details right away.</p>

        <div class="grid-2">
          <div>
            <label for="ice-name">Full Name</label>
            <input type="text" id="ice-name" oninput="saveICE()" placeholder="e.g. Arthur &amp; Margaret Thorne" />
          </div>
          <div>
            <label for="ice-dob">Date of Birth (DD/MM/YYYY)</label>
            <input type="text" id="ice-dob" oninput="saveICE()" placeholder="e.g. 14/05/1954" />
          </div>
          <div>
            <label for="ice-nhs">NHS Number</label>
            <input type="text" id="ice-nhs" oninput="saveICE()" placeholder="e.g. 485 777 3456" />
          </div>
          <div>
            <label for="ice-gp">GP Surgery &amp; Phone</label>
            <input type="text" id="ice-gp" oninput="saveICE()" placeholder="e.g. Litchdon Medical Centre — 01271 323443" />
          </div>
          <div>
            <label for="ice-kin">Next of Kin (Name &amp; Mobile)</label>
            <input type="text" id="ice-kin" oninput="saveICE()" placeholder="e.g. Sarah (Daughter) — 07700 900412" />
          </div>
          <div>
            <label for="ice-allergies">Allergies / Key Conditions</label>
            <input type="text" id="ice-allergies" oninput="saveICE()" placeholder="e.g. Penicillin allergy; Mild blood pressure" />
          </div>
        </div>
      </div>

      <div class="grid-2 non-ice-health">
        <!-- Repeat Prescriptions -->
        <div class="card">
          <div class="card-header">
            <h3 class="card-title">💊 Repeat Prescriptions</h3>
          </div>
          <div class="no-print">
            <label for="med-name">Medicine &amp; Dose</label>
            <input type="text" id="med-name" placeholder="e.g. Amlodipine 5mg — 1 each morning" />
            <label for="med-chemist">Chemist / Reorder Note</label>
            <input type="text" id="med-chemist" placeholder="e.g. Boots High St — Order every 28 days" />
            <button class="btn-primary" onclick="addMed()">➕ Add Prescription</button>
          </div>
          <div id="med-list" style="margin-top:14px;"></div>
        </div>

        <!-- GP & Hospital Appointments -->
        <div class="card">
          <div class="card-header">
            <h3 class="card-title">🩺 GP, Dentist &amp; Optician Log</h3>
          </div>
          <div class="no-print">
            <label for="appt-title">Appointment &amp; Date/Time</label>
            <input type="text" id="appt-title" placeholder="e.g. Specsavers Eye Test — Thu 11:00 am" />
            <label for="appt-notes">Questions to Ask the Doctor</label>
            <input type="text" id="appt-notes" placeholder="e.g. Ask about reading glasses prescription" />
            <button class="btn-primary" onclick="addAppt()">➕ Add Appointment</button>
          </div>
          <div id="appt-list" style="margin-top:14px;"></div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 4: TEA-BREAK COACH ==================== -->
    <section id="tab-coach" class="tab-panel">
      <!-- North Devon Digital Passport -->
      <div class="card">
        <div class="card-header">
          <h2 class="card-title">🛂 North Devon Digital Passport</h2>
          <span class="badge badge-sage" id="stamp-counter">0 / 6 Stamps Earned</span>
        </div>
        <p style="margin-top:0;">Collect all 6 stamps by trying out the scam-buster game, local trivia, and Barnaby AI helper!</p>
        <div class="passport-grid" id="passport-grid"></div>
      </div>

      <div class="grid-2">
        <!-- Spot the Dodgy Message (UK Scam Buster) -->
        <div class="card">
          <div class="card-header">
            <h3 class="card-title">🛡️ Spot the Dodgy Message</h3>
            <span class="badge" id="scam-progress">Message 1 of 6</span>
          </div>
          <div id="scam-box" style="background:#FFF; border:2px solid var(--border); border-radius:10px; padding:14px; margin-bottom:12px;"></div>
          <div class="control-group" style="margin-bottom:12px;">
            <button class="btn-primary" onclick="answerScam(true)">✅ Looks Genuine</button>
            <button class="btn-danger" onclick="answerScam(false)">🚨 Dodgy / Scam!</button>
          </div>
          <div id="scam-feedback" style="display:none;" class="tip-banner"></div>
          <button id="scam-next-btn" style="display:none; margin-top:10px;" class="btn-navy" onclick="nextScam()">Next Message ➡️</button>
        </div>

        <!-- North Devon & 1960s/70s Trivia -->
        <div class="card">
          <div class="card-header">
            <h3 class="card-title">🏆 Cuppa Trivia Quiz</h3>
            <span class="badge" id="trivia-progress">Question 1 of 5</span>
          </div>
          <p id="trivia-question" style="font-weight:bold;"></p>
          <div id="trivia-options"></div>
          <div id="trivia-feedback" style="display:none;" class="tip-banner"></div>
          <button id="trivia-next-btn" style="display:none; margin-top:10px;" class="btn-navy" onclick="nextTrivia()">Next Question ➡️</button>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 5: ASK BARNABY (AI) ==================== -->
    <section id="tab-barnaby" class="tab-panel">
      <div class="card">
        <div class="card-header">
          <h2 class="card-title">✨ Ask Barnaby — Your Friendly AI Tea-Break Helper</h2>
        </div>
        <p style="margin-top:0;">Practise asking an AI assistant everyday questions in plain British English. Barnaby explains <em>why</em> your question worked so you build real confidence!</p>

        <!-- One-Tap Quick Starters -->
        <div style="margin-bottom:14px;">
          <strong>Tap a starter question to try:</strong>
          <div class="control-group" style="margin-top:8px;">
            <button class="btn-amber" onclick="askPreset('Write a polite letter to North Devon Council asking about an assisted garden waste bin collection.')">✉️ Polite Council Letter</button>
            <button class="btn-amber" onclick="askPreset('Suggest a cosy, easy supper for two using potatoes, cheddar cheese, and leeks.')">🍲 Easy Supper Idea</button>
            <button class="btn-amber" onclick="askPreset('Explain in plain English what Two-Factor Authentication means on my iPad.')">🔒 Plain-English Tech</button>
            <button class="btn-amber" onclick="askPreset('Plan a gentle, flat afternoon outing near Barnstaple for when our grandchildren visit.')">🌊 Barnstaple Outing</button>
          </div>
        </div>

        <!-- Conversation Box -->
        <div class="chat-box" id="barnaby-chat"></div>

        <!-- Input & Voice -->
        <label for="barnaby-input">Ask Barnaby anything:</label>
        <textarea id="barnaby-input" rows="2" placeholder="e.g. How do I spot a fake Royal Mail text message?"></textarea>
        <div class="control-group">
          <button class="btn-primary" onclick="sendToBarnaby()">✨ Ask Barnaby</button>
          <button onclick="dictateToInput('barnaby-input')">🎤 Speak Question</button>
          <button class="btn-navy" onclick="copyLastPromptToGemini()">📋 Copy Prompt for Live Gemini</button>
        </div>

        <!-- AI Coaching Tip -->
        <div class="tip-banner" id="barnaby-coaching-tip">
          <strong>🎓 Why That Worked (AI Tip):</strong> Giving clear context—like mentioning <em>North Devon</em> or asking for <em>plain English</em>—helps AI give tailored, sensible answers. Always double-check dates, phone numbers, and medical facts.
        </div>

        <!-- Fill-in-the-Blank Prompt Builder -->
        <details style="margin-top:16px; border:2px solid var(--border); border-radius:10px; padding:12px; background:#FFF;">
          <summary style="font-weight:bold; cursor:pointer;">🧩 Open Fill-in-the-Blank Prompt Builder</summary>
          <div class="grid-2" style="margin-top:12px;">
            <div>
              <label for="builder-task">I want help to:</label>
              <select id="builder-task">
                <option value="write a polite email to">Write a polite email to...</option>
                <option value="explain in plain English">Explain in plain English...</option>
                <option value="suggest 3 simple ideas for">Suggest 3 simple ideas for...</option>
                <option value="summarise this letter about">Summarise a letter about...</option>
              </select>
            </div>
            <div>
              <label for="builder-topic">Topic / Details:</label>
              <input type="text" id="builder-topic" placeholder="e.g. my broadband renewal bill" />
            </div>
          </div>
          <button class="btn-primary" onclick="runPromptBuilder()">✨ Build &amp; Ask Barnaby</button>
        </details>
      </div>
    </section>

  </main>

  <!-- Footer -->
  <footer class="footer-bar no-print">
    <div>🔒 All your notes stay privately saved on this device.</div>
    <div class="control-group">
      <button class="btn-danger" onclick="clearSampleData()">🧹 Clear Sample Data</button>
      <button onclick="restoreSampleData()">🔄 Restore Sample Data</button>
    </div>
  </footer>

  <div class="toast" id="toast"></div>

  <script>
    const STORAGE_KEY = 'barnstaple_companion_v1';

    const DEFAULT_DATA = {
      fontSize: 'normal',
      highContrast: false,
      week: [
        { id: 1, day: 'Monday', time: '08:00 am', task: 'North Devon Council Recycling & Food Caddy out', done: false },
        { id: 2, day: 'Tuesday', time: '10:30 am', task: 'Coffee morning & browse at Barnstaple Pannier Market', done: false },
        { id: 3, day: 'Wednesday', time: '02:00 pm', task: 'Gentle stroll along the Tarka Trail by River Taw', done: false },
        { id: 4, day: 'Friday', time: '09:30 am', task: 'Collect repeat prescription from High Street Chemist', done: false }
      ],
      birthdays: [
        { id: 1, name: 'Granddaughter Lily (Turned 8)', date: '22/12' },
        { id: 2, name: 'Cousin David in Bideford', date: '14/01' }
      ],
      contacts: [
        { id: 1, name: 'North Devon Council (General)', phone: '01271 327711' },
        { id: 2, name: 'NHS Non-Emergency Medical', phone: '111' },
        { id: 3, name: 'Ring & Ride Community Transport', phone: '01271 328866' }
      ],
      diary: [
        {
          id: 1,
          date: '10/12/2026',
          title: 'Crisp morning walk by Long Bridge',
          tag: '🌊 Barnstaple Outing',
          body: 'Stopped for a warm pot of tea and a toasted teacake after picking up fresh flowers at the Pannier Market. Lovely sunshine over the estuary.'
        }
      ],
      ice: {
        name: 'Arthur & Margaret Thorne',
        dob: '14/05/1954',
        nhs: '485 777 3456',
        gp: 'Litchdon Medical Centre — 01271 323443',
        kin: 'Sarah (Daughter) — 07700 900412',
        allergies: 'Penicillin allergy; carries reading glasses'
      },
      meds: [
        { id: 1, name: 'Atorvastatin 20mg — 1 tablet each evening', chemist: 'Boots High St — Reorder every 28 days' }
      ],
      appts: [
        { id: 1, title: 'GP Routine Check-up — Tuesday 10:15 am', notes: 'Ask if flu & shingles jabs are up to date' }
      ],
      stamps: {
        firstVisit: true,
        scamBuster: false,
        triviaAce: false,
        askedBarnaby: false,
        diaryKeeper: false,
        backupSaved: false
      }
    };

    const MEMORY_PROMPTS = [
      'What is your favourite walk or cuppa spot around Barnstaple or North Devon?',
      'What was your very first job, and how much was your first week’s pay packet?',
      'Which song from the 1960s or 1970s always makes you tap your foot?',
      'What is a family recipe or Sunday dinner tradition you hope the grandkids keep?',
      'Tell a story about a memorable seaside holiday in Devon or Cornwall.'
    ];
    let promptIdx = 0;

    const SCAM_SCENARIOS = [
      {
        sender: 'SMS from +44 7911 842910',
        text: '“Royal Mail: Your parcel is held at Barnstaple depot due to a £1.99 unpaid shipping fee. Pay now at royalmail-redelivery-fee-uk.com to avoid return.”',
        isSafe: false,
        explanation: '🚨 Dodgy! Royal Mail never texts a random mobile number asking for £1.99 via an unofficial web link.'
      },
      {
        sender: 'NHS Surgery Reminder',
        text: '“Reminder: You have an appointment at Litchdon Medical Centre tomorrow at 10:15 am. Reply CANCEL if you cannot attend.”',
        isSafe: true,
        explanation: '✅ Looks genuine! It names your actual surgery, states your real appointment time, and does not ask for bank details or strange links.'
      },
      {
        sender: 'WhatsApp from Unknown Number',
        text: '“Hi Mum, dropped my phone in the sink so texting from a mate’s number. Can you urgently transfer £350 for a bill? Will pay you back tonight x”',
        isSafe: false,
        explanation: '🚨 Classic “Hi Mum / Hi Dad” scam! Always ring your son or daughter on their normal saved number before sending a penny.'
      },
      {
        sender: 'Email from “HMRC Tax Refund”',
        text: '“You are due a £418.60 tax rebate. Click here and enter your debit card details within 24 hours to claim.”',
        isSafe: false,
        explanation: '🚨 Scam! HMRC never emails or texts offering a tax rebate via a link asking for your debit card number.'
      },
      {
        sender: 'Pop-up Box on Screen',
        text: '“⚠️ CRITICAL ALERT! Your iPad has 4 viruses! Call Microsoft Support immediately on 0800-FAKE-999 or your photos will be deleted!”',
        isSafe: false,
        explanation: '🚨 Scareware pop-up! Real companies never flash alarms telling you to ring a helpline. Simply close the browser tab.'
      },
      {
        sender: 'North Devon Council Email',
        text: '“Your Garden Waste collection subscription renewal window is open. Log in via northdevon.gov.uk if you wish to renew.”',
        isSafe: true,
        explanation: '✅ Genuine pattern! It directs you to the official .gov.uk domain without creating artificial panic.'
      }
    ];
    let scamIdx = 0;
    let scamScore = 0;

    const TRIVIA_QUESTIONS = [
      {
        q: 'Which historic 13th-century stone bridge spans the River Taw right in Barnstaple?',
        options: ['Barnstaple Long Bridge', 'Clifton Suspension Bridge', 'Tamar Bridge'],
        answer: 0,
        fact: 'Barnstaple Long Bridge dates back to the late 13th century and originally had 16 arches!'
      },
      {
        q: 'What is the name of the famous covered market in Barnstaple town centre?',
        options: ['Covent Garden', 'The Pannier Market', 'Borough Market'],
        answer: 1,
        fact: 'Barnstaple’s Victorian Pannier Market dates from 1855 and sits right alongside Butchers’ Row.'
      },
      {
        q: 'Which scenic traffic-free walking and cycling path runs alongside the Taw Estuary?',
        options: ['The Pennine Way', 'The Tarka Trail', 'Offa’s Dyke Path'],
        answer: 1,
        fact: 'Named after Henry Williamson’s 1927 novel Tarka the Otter, the Tarka Trail traces a figure-eight across North Devon.'
      },
      {
        q: 'In 1966, which stadium hosted England’s World Cup Final victory over West Germany?',
        options: ['Old Trafford', 'Wembley Stadium', 'Villa Park'],
        answer: 1,
        fact: 'England won 4–2 after extra time at Wembley on 30 July 1966!'
      },
      {
        q: 'When checking a website address, what ending shows it is an official UK Government site?',
        options: ['.gov.uk', '.uk-official.com', '.net-uk'],
        answer: 0,
        fact: 'Official UK government and local council websites end in .gov.uk (such as northdevon.gov.uk or gov.uk).'
      }
    ];
    let triviaIdx = 0;
    let triviaScore = 0;

    let appData = loadData();
    let lastUserPrompt = '';

    function loadData() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return JSON.parse(JSON.stringify(DEFAULT_DATA));
        return Object.assign(JSON.parse(JSON.stringify(DEFAULT_DATA)), JSON.parse(raw));
      } catch (e) {
        return JSON.parse(JSON.stringify(DEFAULT_DATA));
      }
    }

    function saveData() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appData));
      } catch (e) {
        showToast('Note: Browser storage is restricted in this mode.');
      }
    }

    function showToast(msg) {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.style.display = 'block';
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => { t.style.display = 'none'; }, 3200);
    }

    function escapeHTML(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    /* Accessibility */
    function setFontSize(size) {
      appData.fontSize = size;
      document.body.classList.remove('font-large', 'font-xlarge');
      if (size === 'large') document.body.classList.add('font-large');
      if (size === 'xlarge') document.body.classList.add('font-xlarge');

      ['normal', 'large', 'xlarge'].forEach(s => {
        document.getElementById('btn-font-' + s).classList.toggle('active-pill', s === size);
      });
      saveData();
    }

    function toggleContrast() {
      appData.highContrast = !appData.highContrast;
      document.body.classList.toggle('high-contrast', appData.highContrast);
      document.getElementById('btn-contrast').classList.toggle('active-pill', appData.highContrast);
      saveData();
    }

    function speakText(text) {
      if (!('speechSynthesis' in window)) {
        showToast('Read Aloud is not supported in this browser.');
        return;
      }
      window.speechSynthesis.cancel();
      const utter = new SpeechSynthesisUtterance(text);
      utter.lang = 'en-GB';
      utter.rate = 0.95;
      window.speechSynthesis.speak(utter);
      showToast('🔊 Reading aloud...');
    }

    function readCurrentTab() {
      if ('speechSynthesis' in window && window.speechSynthesis.speaking) {
        window.speechSynthesis.cancel();
        showToast('⏹️ Stopped reading.');
        return;
      }
      const activePanel = document.querySelector('.tab-panel.active');
      if (activePanel) speakText(activePanel.innerText);
    }

    /* Voice Dictation */
    function dictateToInput(targetId) {
      const SpeechRec = window.SpeechRecognition || window.webkitSpeechRecognition;
      if (!SpeechRec) {
        showToast('Voice dictation works best in Chrome, Edge, or Safari.');
        return;
      }
      const rec = new SpeechRec();
      rec.lang = 'en-GB';
      rec.interimResults = false;
      showToast('🎤 Listening... please speak clearly.');
      rec.onresult = (e) => {
        const transcript = e.results[0][0].transcript;
        const el = document.getElementById(targetId);
        el.value = (el.value ? el.value + ' ' : '') + transcript;
        showToast('✅ Added what you said!');
      };
      rec.onerror = () => showToast('Could not hear clearly — please try again.');
      rec.start();
    }

    /* Navigation */
    function switchTab(tabName) {
      document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
      document.querySelectorAll('.nav-tab').forEach(b => b.classList.remove('active'));
      document.getElementById('tab-' + tabName).classList.add('active');
      document.querySelector(`.nav-tab[data-tab="${tabName}"]`).classList.add('active');
    }

    /* UK A4 Print */
    function printSection(sectionName) {
      document.body.setAttribute('data-print', sectionName);
      window.print();
      setTimeout(() => document.body.removeAttribute('data-print'), 500);
    }

    /* Backup & Restore */
    function exportBackup() {
      appData.stamps.backupSaved = true;
      saveData();
      renderPassport();
      const blob = new Blob([JSON.stringify(appData, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      const today = new Date().toLocaleDateString('en-GB').replace(/\//g, '-');
      a.href = url;
      a.download = `barnstaple-companion-backup-${today}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('💾 Backup file saved to your device!');
    }

    function importBackup(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const parsed = JSON.parse(e.target.result);
          appData = Object.assign(JSON.parse(JSON.stringify(DEFAULT_DATA)), parsed);
          saveData();
          renderAll();
          showToast('📂 Backup restored successfully!');
        } catch (err) {
          showToast('Sorry, that backup file could not be read.');
        }
      };
      reader.readAsText(file);
    }

    /* Tab 1: My Week */
    function renderWeek() {
      const list = document.getElementById('week-list');
      if (!appData.week.length) {
        list.innerHTML = '<p style="color:var(--ink-muted);">No plans added yet for this week.</p>';
        return;
      }
      list.innerHTML = appData.week.map(item => `
        <div class="item-row ${item.done ? 'done' : ''}">
          <div>
            <span class="badge">${escapeHTML(item.day)}</span>
            ${item.time ? `<span class="badge badge-amber">${escapeHTML(item.time)}</span>` : ''}
            <strong style="margin-left:8px;">${escapeHTML(item.task)}</strong>
          </div>
          <div class="control-group no-print">
            <button onclick="toggleWeekItem(${item.id})">${item.done ? '↩️ Undo' : '✅ Done'}</button>
            <button class="btn-danger" onclick="deleteWeekItem(${item.id})">🗑️ Remove</button>
          </div>
        </div>
      `).join('');
    }

    function addWeekItem() {
      const day = document.getElementById('week-day').value;
      const time = document.getElementById('week-time').value.trim();
      const task = document.getElementById('week-task').value.trim();
      if (!task) { showToast('Please type what is on first.'); return; }
      appData.week.push({ id: Date.now(), day, time, task, done: false });
      document.getElementById('week-time').value = '';
      document.getElementById('week-task').value = '';
      saveData();
      renderWeek();
      showToast('📅 Added to My Week!');
    }

    function toggleWeekItem(id) {
      const item = appData.week.find(i => i.id === id);
      if (item) item.done = !item.done;
      saveData();
      renderWeek();
    }

    function deleteWeekItem(id) {
      appData.week = appData.week.filter(i => i.id !== id);
      saveData();
      renderWeek();
    }

    function renderBirthdays() {
      const list = document.getElementById('bday-list');
      list.innerHTML = appData.birthdays.map(b => `
        <div class="item-row">
          <div><span class="badge badge-amber">${escapeHTML(b.date)}</span> <strong>${escapeHTML(b.name)}</strong></div>
          <button class="btn-danger no-print" onclick="deleteBirthday(${b.id})">🗑️</button>
        </div>
      `).join('');
    }

    function addBirthday() {
      const name = document.getElementById('bday-name').value.trim();
      const date = document.getElementById('bday-date').value.trim() || 'Soon';
      if (!name) return;
      appData.birthdays.push({ id: Date.now(), name, date });
      document.getElementById('bday-name').value = '';
      document.getElementById('bday-date').value = '';
      saveData();
      renderBirthdays();
      showToast('🎂 Birthday saved!');
    }

    function deleteBirthday(id) {
      appData.birthdays = appData.birthdays.filter(b => b.id !== id);
      saveData();
      renderBirthdays();
    }

    function renderContacts() {
      const list = document.getElementById('contact-list');
      list.innerHTML = appData.contacts.map(c => `
        <div class="item-row">
          <div><strong>${escapeHTML(c.name)}</strong><br/><span style="color:var(--navy); font-weight:bold;">${escapeHTML(c.phone)}</span></div>
          <button class="btn-danger no-print" onclick="deleteContact(${c.id})">🗑️</button>
        </div>
      `).join('');
    }

    function addContact() {
      const name = document.getElementById('contact-name').value.trim();
      const phone = document.getElementById('contact-phone').value.trim();
      if (!name || !phone) return;
      appData.contacts.push({ id: Date.now(), name, phone });
      document.getElementById('contact-name').value = '';
      document.getElementById('contact-phone').value = '';
      saveData();
      renderContacts();
      showToast('☎️ Number saved!');
    }

    function deleteContact(id) {
      appData.contacts = appData.contacts.filter(c => c.id !== id);
      saveData();
      renderContacts();
    }

    /* Tab 2: My Diary */
    function nextMemoryPrompt() {
      promptIdx = (promptIdx + 1) % MEMORY_PROMPTS.length;
      document.getElementById('memory-prompt-text').textContent = MEMORY_PROMPTS[promptIdx];
    }

    function saveDiaryEntry() {
      const title = document.getElementById('diary-title').value.trim() || 'Everyday Note';
      const tag = document.getElementById('diary-tag').value;
      const body = document.getElementById('diary-body').value.trim();
      if (!body) { showToast('Please write or speak a few lines for your diary.'); return; }
      const date = new Date().toLocaleDateString('en-GB');
      appData.diary.unshift({ id: Date.now(), date, title, tag, body });
      appData.stamps.diaryKeeper = true;
      document.getElementById('diary-title').value = '';
      document.getElementById('diary-body').value = '';
      saveData();
      renderDiary();
      renderPassport();
      showToast('📔 Diary entry saved!');
    }

    function renderDiary() {
      const search = (document.getElementById('diary-search')?.value || '').toLowerCase();
      const filter = document.getElementById('diary-filter')?.value || 'ALL';
      const filtered = appData.diary.filter(entry => {
        const matchesTag = filter === 'ALL' || entry.tag === filter;
        const matchesSearch = !search ||
          entry.title.toLowerCase().includes(search) ||
          entry.body.toLowerCase().includes(search);
        return matchesTag && matchesSearch;
      });

      const list = document.getElementById('diary-list');
      if (!filtered.length) {
        list.innerHTML = '<p style="color:var(--ink-muted);">No matching diary entries yet.</p>';
        return;
      }
      list.innerHTML = filtered.map(entry => `
        <article class="diary-entry">
          <div class="diary-meta">
            <span><strong>📅 ${escapeHTML(entry.date)}</strong></span>
            <span class="badge badge-sage">${escapeHTML(entry.tag)}</span>
          </div>
          <h3 style="margin:4px 0 8px; color:var(--navy);">${escapeHTML(entry.title)}</h3>
          <p style="margin:0 0 12px; white-space:pre-line;">${escapeHTML(entry.body)}</p>
          <div class="control-group no-print">
            <button onclick="speakDiary(${entry.id})">🔊 Read Aloud</button>
            <button class="btn-danger" onclick="deleteDiary(${entry.id})">🗑️ Delete</button>
          </div>
        </article>
      `).join('');
    }

    function speakDiary(id) {
      const entry = appData.diary.find(d => d.id === id);
      if (entry) speakText(`${entry.title}, written on ${entry.date}. ${entry.body}`);
    }

    function deleteDiary(id) {
      appData.diary = appData.diary.filter(d => d.id !== id);
      saveData();
      renderDiary();
    }

    /* Tab 3: Health & ICE */
    function renderICE() {
      document.getElementById('ice-name').value = appData.ice.name || '';
      document.getElementById('ice-dob').value = appData.ice.dob || '';
      document.getElementById('ice-nhs').value = appData.ice.nhs || '';
      document.getElementById('ice-gp').value = appData.ice.gp || '';
      document.getElementById('ice-kin').value = appData.ice.kin || '';
      document.getElementById('ice-allergies').value = appData.ice.allergies || '';
    }

    function saveICE() {
      appData.ice = {
        name: document.getElementById('ice-name').value,
        dob: document.getElementById('ice-dob').value,
        nhs: document.getElementById('ice-nhs').value,
        gp: document.getElementById('ice-gp').value,
        kin: document.getElementById('ice-kin').value,
        allergies: document.getElementById('ice-allergies').value
      };
      saveData();
    }

    function renderMeds() {
      const list = document.getElementById('med-list');
      list.innerHTML = appData.meds.map(m => `
        <div class="item-row">
          <div><strong>${escapeHTML(m.name)}</strong><br/><span style="font-size:0.9em; color:var(--ink-muted);">${escapeHTML(m.chemist)}</span></div>
          <button class="btn-danger no-print" onclick="deleteMed(${m.id})">🗑️</button>
        </div>
      `).join('');
    }

    function addMed() {
      const name = document.getElementById('med-name').value.trim();
      const chemist = document.getElementById('med-chemist').value.trim();
      if (!name) return;
      appData.meds.push({ id: Date.now(), name, chemist });
      document.getElementById('med-name').value = '';
      document.getElementById('med-chemist').value = '';
      saveData();
      renderMeds();
      showToast('💊 Prescription added!');
    }

    function deleteMed(id) {
      appData.meds = appData.meds.filter(m => m.id !== id);
      saveData();
      renderMeds();
    }

    function renderAppts() {
      const list = document.getElementById('appt-list');
      list.innerHTML = appData.appts.map(a => `
        <div class="item-row">
          <div><strong>${escapeHTML(a.title)}</strong>${a.notes ? `<br/><span style="font-size:0.9em; color:var(--sage);">Ask: ${escapeHTML(a.notes)}</span>` : ''}</div>
          <button class="btn-danger no-print" onclick="deleteAppt(${a.id})">🗑️</button>
        </div>
      `).join('');
    }

    function addAppt() {
      const title = document.getElementById('appt-title').value.trim();
      const notes = document.getElementById('appt-notes').value.trim();
      if (!title) return;
      appData.appts.push({ id: Date.now(), title, notes });
      document.getElementById('appt-title').value = '';
      document.getElementById('appt-notes').value = '';
      saveData();
      renderAppts();
      showToast('🩺 Appointment saved!');
    }

    function deleteAppt(id) {
      appData.appts = appData.appts.filter(a => a.id !== id);
      saveData();
      renderAppts();
    }

    /* Tab 4: Tea-Break Coach */
    function renderPassport() {
      const stampDefs = [
        { key: 'firstVisit', label: '☕ First Cuppa Check-In' },
        { key: 'scamBuster', label: '🛡️ Scam-Buster Spotter' },
        { key: 'triviaAce', label: '🏆 North Devon Trivia' },
        { key: 'askedBarnaby', label: '✨ Asked Barnaby AI' },
        { key: 'diaryKeeper', label: '📔 Keepsake Storyteller' },
        { key: 'backupSaved', label: '💾 Safe Backup Pro' }
      ];
      const earnedCount = stampDefs.filter(s => appData.stamps[s.key]).length;
      document.getElementById('stamp-counter').textContent = `${earnedCount} / 6 Stamps Earned`;
      document.getElementById('passport-grid').innerHTML = stampDefs.map(s => `
        <div class="stamp-box ${appData.stamps[s.key] ? 'earned' : ''}">
          ${appData.stamps[s.key] ? '✅ STAMPED<br/>' : '⬜ '} ${s.label}
        </div>
      `).join('');
    }

    function renderScam() {
      const item = SCAM_SCENARIOS[scamIdx];
      document.getElementById('scam-progress').textContent = `Message ${scamIdx + 1} of ${SCAM_SCENARIOS.length}`;
      document.getElementById('scam-box').innerHTML = `
        <div style="font-size:0.85em; color:var(--ink-muted); margin-bottom:6px;"><strong>${escapeHTML(item.sender)}</strong></div>
        <div>${escapeHTML(item.text)}</div>
      `;
      document.getElementById('scam-feedback').style.display = 'none';
      document.getElementById('scam-next-btn').style.display = 'none';
    }

    function answerScam(userSaysSafe) {
      const item = SCAM_SCENARIOS[scamIdx];
      const correct = userSaysSafe === item.isSafe;
      if (correct) scamScore++;
      const fb = document.getElementById('scam-feedback');
      fb.innerHTML = `<strong>${correct ? 'Spot on!' : 'Good try — watch closely:'}</strong> ${escapeHTML(item.explanation)}`;
      fb.style.display = 'block';
      document.getElementById('scam-next-btn').style.display = 'inline-flex';
      appData.stamps.scamBuster = true;
      saveData();
      renderPassport();
    }

    function nextScam() {
      scamIdx = (scamIdx + 1) % SCAM_SCENARIOS.length;
      renderScam();
    }

    function renderTrivia() {
      const item = TRIVIA_QUESTIONS[triviaIdx];
      document.getElementById('trivia-progress').textContent = `Question ${triviaIdx + 1} of ${TRIVIA_QUESTIONS.length}`;
      document.getElementById('trivia-question').textContent = item.q;
      document.getElementById('trivia-options').innerHTML = item.options.map((opt, i) => `
        <button style="width:100%; margin-bottom:8px; justify-content:flex-start;" onclick="answerTrivia(${i})">${escapeHTML(opt)}</button>
      `).join('');
      document.getElementById('trivia-feedback').style.display = 'none';
      document.getElementById('trivia-next-btn').style.display = 'none';
    }

    function answerTrivia(choiceIdx) {
      const item = TRIVIA_QUESTIONS[triviaIdx];
      const correct = choiceIdx === item.answer;
      if (correct) triviaScore++;
      const fb = document.getElementById('trivia-feedback');
      fb.innerHTML = `<strong>${correct ? '🎉 Correct!' : 'Not quite!'}</strong> ${escapeHTML(item.fact)}`;
      fb.style.display = 'block';
      document.getElementById('trivia-next-btn').style.display = 'inline-flex';
      appData.stamps.triviaAce = true;
      saveData();
      renderPassport();
    }

    function nextTrivia() {
      triviaIdx = (triviaIdx + 1) % TRIVIA_QUESTIONS.length;
      renderTrivia();
    }

    /* Tab 5: Ask Barnaby (AI) */
    function initBarnaby() {
      addBarnabyMessage(
        'Barnaby',
        'Hello! Put the kettle on and ask me anything—from drafting a polite letter to the council, to simple supper ideas, or explaining confusing tech jargon in plain English.'
      );
    }

    function addBarnabyMessage(sender, text) {
      const chat = document.getElementById('barnaby-chat');
      const isBot = sender === 'Barnaby';
      const div = document.createElement('div');
      div.className = 'chat-msg ' + (isBot ? 'chat-barnaby' : 'chat-user');
      div.innerHTML = `
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px;">
          <strong>${isBot ? '☕ Barnaby' : '👤 You'}</strong>
          ${isBot ? `<button style="padding:4px 10px; min-height:36px;" onclick="speakText(this.parentElement.nextElementSibling.innerText)">🔊 Read Aloud</button>` : ''}
        </div>
        <div style="white-space:pre-line;">${escapeHTML(text)}</div>
      `;
      chat.appendChild(div);
      chat.scrollTop = chat.scrollHeight;
    }

    function generateBarnabyReply(prompt) {
      const p = prompt.toLowerCase();
      if (p.includes('council') || p.includes('letter') || p.includes('email')) {
        return {
          reply: `Here is a polite draft you can use:\n\nDear Sir or Madam,\n\nI am writing as a Barnstaple resident regarding ${prompt.replace(/write a polite (letter|email) to /i, '')}.\n\nCould you please confirm the arrangements and let me know if you need any further details from me? Thank you very much for your help.\n\nKind regards,\n[Your Name & Postcode]`,
          tip: 'Notice how stating who you are (“a Barnstaple resident”) and asking a clear question helps AI write a polite, UK-appropriate letter.'
        };
      }
      if (p.includes('supper') || p.includes('dinner') || p.includes('recipe') || p.includes('potato')) {
        return {
          reply: `How about a comforting Devon Cheese & Leek Potato Bake?\n\n1. Slice cooked potatoes and gently softened leeks into a small oven dish.\n2. Pour over a splash of milk or single cream, season with black pepper, and top with grated mature Cheddar.\n3. Bake at 190°C (170°C Fan) for 20–25 minutes until golden and bubbling.`,
          tip: 'Listing the exact ingredients you already have in the fridge stops AI from suggesting complicated shopping lists.'
        };
      }
      if (p.includes('two-factor') || p.includes('scam') || p.includes('ipad') || p.includes('tech')) {
        return {
          reply: `In plain English: Two-Factor Authentication is simply a “belt and braces” security check.\n\nEven if someone guesses your password, they still cannot open your account without a one-time 6-digit code sent to your own phone or iPad. It is one of the best ways to keep online banking and email safe.`,
          tip: 'Adding the phrase “explain in plain English” tells AI to skip technical jargon and use everyday comparisons.'
        };
      }
      if (p.includes('barnstaple') || p.includes('outing') || p.includes('grandchild')) {
        return {
          reply: `Here is a gentle, flat afternoon outing in Barnstaple:\n\n1. Start at the covered Pannier Market for a browse out of the breeze.\n2. Walk along the flat path beside the River Taw towards Rock Park, where there are plenty of benches and space for children to play.\n3. Finish with tea and scones in town before heading home.`,
          tip: 'Mentioning practical needs—like “gentle, flat” or “for grandchildren”—helps AI tailor recommendations to your pace.'
        };
      }
      return {
        reply: `That is a great question! Here is how I would approach "${prompt}":\n\n• Start with the main goal in one clear sentence.\n• Mention any UK or Barnstaple details (like £ currency or local services).\n• If you would like a full live web answer too, tap “Copy Prompt for Live Gemini” below and paste it straight into Gemini!`,
        tip: 'Being specific—who it is for, how long you want the answer, and any local UK context—always improves AI replies.'
      };
    }

    function askPreset(text) {
      document.getElementById('barnaby-input').value = text;
      sendToBarnaby();
    }

    function sendToBarnaby() {
      const input = document.getElementById('barnaby-input');
      const text = input.value.trim();
      if (!text) { showToast('Please type or speak a question first.'); return; }
      lastUserPrompt = text;
      addBarnabyMessage('You', text);
      input.value = '';

      const res = generateBarnabyReply(text);
      addBarnabyMessage('Barnaby', res.reply);
      document.getElementById('barnaby-coaching-tip').innerHTML = `<strong>🎓 Why That Worked (AI Tip):</strong> ${escapeHTML(res.tip)}`;

      appData.stamps.askedBarnaby = true;
      saveData();
      renderPassport();
    }

    function runPromptBuilder() {
      const task = document.getElementById('builder-task').value;
      const topic = document.getElementById('builder-topic').value.trim() || 'my household utility bill';
      const built = `Please ${task} ${topic}. Keep it polite, clear, and written in plain British English.`;
      document.getElementById('barnaby-input').value = built;
      sendToBarnaby();
    }

    function copyLastPromptToGemini() {
      const promptToCopy = lastUserPrompt || document.getElementById('barnaby-input').value.trim() || 'Help me plan a relaxing week in Barnstaple, North Devon.';
      if (navigator.clipboard) {
        navigator.clipboard.writeText(promptToCopy);
        showToast('📋 Prompt copied! Ready to paste into Gemini.');
      } else {
        showToast('Prompt ready: ' + promptToCopy);
      }
    }

    /* Sample Data Controls */
    function clearSampleData() {
      if (!confirm('Clear all sample schedule, diary, and health entries so you can start fresh?')) return;
      appData.week = [];
      appData.birthdays = [];
      appData.contacts = [];
      appData.diary = [];
      appData.ice = { name: '', dob: '', nhs: '', gp: '', kin: '', allergies: '' };
      appData.meds = [];
      appData.appts = [];
      saveData();
      renderAll();
      showToast('🧹 Sample data cleared — ready for your own entries!');
    }

    function restoreSampleData() {
      appData = JSON.parse(JSON.stringify(DEFAULT_DATA));
      saveData();
      renderAll();
      showToast('🔄 Barnstaple sample data restored!');
    }

    function renderAll() {
      setFontSize(appData.fontSize || 'normal');
      document.body.classList.toggle('high-contrast', !!appData.highContrast);
      document.getElementById('btn-contrast').classList.toggle('active-pill', !!appData.highContrast);
      renderWeek();
      renderBirthdays();
      renderContacts();
      renderDiary();
      renderICE();
      renderMeds();
      renderAppts();
      renderPassport();
      renderScam();
      renderTrivia();
    }

    /* Boot */
    renderAll();
    initBarnaby();
  </script>
</body>
</html>
