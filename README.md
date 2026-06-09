<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>How to Log Checks | Sasha Bruce Youthwork</title>
  <link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --black: #000000;
      --orange: #EF5F2A;
      --golden: #F29431;
      --coral: #E54A5D;
      --magenta: #D73A90;
      --pink: #DE5393;
      --white: #FFFFFF;
      --off-white: #FAF9F7;
      --light-gray: #F2F1EF;
      --mid-gray: #D8D6D2;
      --text: #1A1A1A;
      --text-muted: #5A5856;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'DM Sans', sans-serif;
      background: var(--off-white);
      color: var(--text);
      font-size: 16px;
      line-height: 1.6;
    }

    /* ── HEADER ── */
    header {
      background: var(--black);
      color: var(--white);
      padding: 3rem 2rem 2.5rem;
      text-align: center;
      position: relative;
      overflow: hidden;
    }
    header::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0; bottom: 0;
      background: linear-gradient(135deg, #EF5F2A22 0%, #D73A9011 50%, #E54A5D22 100%);
      pointer-events: none;
    }
    .header-eyebrow {
      font-size: 0.72rem;
      font-weight: 600;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--orange);
      margin-bottom: 0.75rem;
    }
    header h1 {
      font-family: 'DM Serif Display', serif;
      font-size: clamp(2rem, 5vw, 3.2rem);
      font-weight: 400;
      color: var(--white);
      line-height: 1.15;
      margin-bottom: 1rem;
    }
    header h1 span { color: var(--golden); font-style: italic; }
    .header-sub {
      font-size: 0.95rem;
      color: #CCCCCC;
      max-width: 560px;
      margin: 0 auto;
    }

    /* ── NAV PILLS ── */
    .nav-pills {
      background: var(--black);
      border-bottom: 1px solid #222;
      display: flex;
      justify-content: center;
      gap: 0.5rem;
      padding: 0.75rem 1.5rem;
      flex-wrap: wrap;
      position: sticky;
      top: 0;
      z-index: 100;
    }
    .nav-pill {
      display: inline-block;
      padding: 0.4rem 1.1rem;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
      letter-spacing: 0.04em;
      text-decoration: none;
      transition: background 0.2s, color 0.2s;
      cursor: pointer;
      border: none;
      background: #1E1E1E;
      color: #BBBBBB;
    }
    .nav-pill:hover, .nav-pill.active {
      background: var(--orange);
      color: var(--white);
    }

    /* ── LAYOUT ── */
    .container { max-width: 900px; margin: 0 auto; padding: 0 1.5rem; }
    section { padding: 3.5rem 0; }
    section + section { border-top: 1px solid var(--mid-gray); }

    .section-label {
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--orange);
      margin-bottom: 0.5rem;
    }
    .section-title {
      font-family: 'DM Serif Display', serif;
      font-size: clamp(1.6rem, 3.5vw, 2.2rem);
      font-weight: 400;
      color: var(--black);
      margin-bottom: 1.5rem;
      line-height: 1.2;
    }

    /* ── QUIZ SECTION ── */
    #quiz-section { background: var(--white); }
    .quiz-intro {
      background: linear-gradient(135deg, var(--orange) 0%, var(--coral) 100%);
      border-radius: 16px;
      padding: 2rem 2.5rem;
      color: var(--white);
      margin-bottom: 2.5rem;
    }
    .quiz-intro h3 {
      font-family: 'DM Serif Display', serif;
      font-size: 1.4rem;
      font-weight: 400;
      margin-bottom: 0.5rem;
    }
    .quiz-intro p { font-size: 0.92rem; opacity: 0.92; }

    .quiz-progress-bar-wrap {
      background: var(--light-gray);
      border-radius: 999px;
      height: 8px;
      margin-bottom: 2.5rem;
      overflow: hidden;
    }
    .quiz-progress-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--orange), var(--magenta));
      border-radius: 999px;
      transition: width 0.5s ease;
    }

    .question-card {
      background: var(--off-white);
      border: 1.5px solid var(--mid-gray);
      border-radius: 16px;
      padding: 2rem 2rem 1.5rem;
      margin-bottom: 1.5rem;
      transition: border-color 0.3s;
    }
    .question-card.answered { border-color: var(--mid-gray); }
    .question-card.correct { border-color: #22C55E; background: #F0FDF4; }
    .question-card.incorrect { border-color: var(--coral); background: #FFF5F5; }

    .q-meta {
      display: flex;
      align-items: center;
      gap: 0.6rem;
      margin-bottom: 0.9rem;
    }
    .q-number {
      width: 28px; height: 28px;
      background: var(--black);
      color: var(--white);
      border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-size: 0.75rem;
      font-weight: 700;
      flex-shrink: 0;
    }
    .q-type-badge {
      font-size: 0.68rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      padding: 0.2rem 0.65rem;
      border-radius: 999px;
      background: var(--light-gray);
      color: var(--text-muted);
    }
    .q-type-badge.tf { background: #EEF2FF; color: #4F46E5; }
    .q-type-badge.mc { background: #FFF7ED; color: #C2410C; }
    .q-type-badge.ms { background: #FDF4FF; color: #A21CAF; }

    .question-text {
      font-size: 1.05rem;
      font-weight: 500;
      color: var(--black);
      margin-bottom: 1.2rem;
      line-height: 1.5;
    }

    .options-list { list-style: none; display: flex; flex-direction: column; gap: 0.6rem; }
    .option-btn {
      width: 100%;
      text-align: left;
      padding: 0.75rem 1.1rem;
      border-radius: 10px;
      border: 1.5px solid var(--mid-gray);
      background: var(--white);
      font-family: 'DM Sans', sans-serif;
      font-size: 0.92rem;
      color: var(--text);
      cursor: pointer;
      transition: border-color 0.2s, background 0.2s, color 0.2s;
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }
    .option-btn:hover:not(:disabled) {
      border-color: var(--orange);
      background: #FFF8F5;
    }
    .option-btn .opt-letter {
      width: 24px; height: 24px;
      border-radius: 6px;
      background: var(--light-gray);
      display: flex; align-items: center; justify-content: center;
      font-size: 0.75rem;
      font-weight: 700;
      flex-shrink: 0;
      transition: background 0.2s, color 0.2s;
    }
    .option-btn.selected { border-color: var(--orange); background: #FFF3EE; }
    .option-btn.selected .opt-letter { background: var(--orange); color: var(--white); }
    .option-btn.correct-answer { border-color: #22C55E; background: #F0FDF4; color: #166534; }
    .option-btn.correct-answer .opt-letter { background: #22C55E; color: var(--white); }
    .option-btn.wrong-answer { border-color: var(--coral); background: #FFF5F5; color: #991B1B; }
    .option-btn.wrong-answer .opt-letter { background: var(--coral); color: var(--white); }
    .option-btn:disabled { cursor: default; }

    /* multi-select checkbox style */
    .option-btn .opt-check {
      width: 20px; height: 20px;
      border-radius: 5px;
      border: 2px solid var(--mid-gray);
      display: flex; align-items: center; justify-content: center;
      flex-shrink: 0;
      transition: border-color 0.2s, background 0.2s;
    }
    .option-btn.selected .opt-check { border-color: var(--magenta); background: var(--magenta); }
    .option-btn.selected .opt-check::after { content: '✓'; color: white; font-size: 0.7rem; font-weight: 700; }

    .submit-q-btn {
      margin-top: 1rem;
      padding: 0.65rem 1.6rem;
      background: var(--black);
      color: var(--white);
      border: none;
      border-radius: 8px;
      font-family: 'DM Sans', sans-serif;
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s;
    }
    .submit-q-btn:hover { background: var(--orange); }
    .submit-q-btn:disabled { opacity: 0.4; cursor: default; background: var(--black); }

    .feedback-box {
      margin-top: 1.1rem;
      padding: 1rem 1.2rem;
      border-radius: 10px;
      font-size: 0.9rem;
      line-height: 1.55;
      display: none;
    }
    .feedback-box.correct { background: #DCFCE7; color: #166534; border: 1px solid #BBF7D0; }
    .feedback-box.incorrect { background: #FEE2E2; color: #991B1B; border: 1px solid #FECACA; }
    .feedback-box .fb-head { font-weight: 700; margin-bottom: 0.3rem; display: flex; align-items: center; gap: 0.4rem; }

    /* Quiz Score Panel */
    .score-panel {
      display: none;
      background: var(--black);
      color: var(--white);
      border-radius: 20px;
      padding: 3rem 2.5rem;
      text-align: center;
      margin-top: 2rem;
    }
    .score-panel.visible { display: block; }
    .score-big {
      font-family: 'DM Serif Display', serif;
      font-size: 5rem;
      line-height: 1;
      color: var(--golden);
    }
    .score-label { font-size: 1rem; color: #AAAAAA; margin: 0.5rem 0 1.5rem; }
    .score-grade {
      font-size: 1.1rem;
      font-weight: 600;
      padding: 0.5rem 1.5rem;
      border-radius: 999px;
      display: inline-block;
      margin-bottom: 1.5rem;
    }
    .retake-btn {
      padding: 0.8rem 2rem;
      background: var(--orange);
      color: var(--white);
      border: none;
      border-radius: 10px;
      font-family: 'DM Sans', sans-serif;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s;
    }
    .retake-btn:hover { background: var(--coral); }

    /* ── GUIDE SECTION ── */
    .steps-timeline { position: relative; padding-left: 2.5rem; }
    .steps-timeline::before {
      content: '';
      position: absolute;
      left: 14px; top: 0; bottom: 0;
      width: 2px;
      background: linear-gradient(to bottom, var(--orange), var(--magenta), var(--orange));
    }

    .step-block {
      position: relative;
      margin-bottom: 2.5rem;
    }
    .step-dot {
      position: absolute;
      left: -2.5rem;
      top: 0.15rem;
      width: 30px; height: 30px;
      background: var(--black);
      color: var(--white);
      border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-size: 0.8rem;
      font-weight: 700;
      border: 3px solid var(--off-white);
      z-index: 1;
    }
    .step-dot.special {
      background: linear-gradient(135deg, var(--orange), var(--coral));
    }

    .step-title {
      font-family: 'DM Serif Display', serif;
      font-size: 1.3rem;
      font-weight: 400;
      color: var(--black);
      margin-bottom: 0.6rem;
    }
    .step-body {
      font-size: 0.95rem;
      color: var(--text);
      line-height: 1.7;
    }
    .step-body p { margin-bottom: 0.75rem; }
    .step-body p:last-child { margin-bottom: 0; }

    /* Info cards within steps */
    .info-card {
      border-radius: 12px;
      padding: 1.1rem 1.3rem;
      margin: 1rem 0;
      font-size: 0.9rem;
    }
    .info-card.note { background: #FFF7ED; border-left: 4px solid var(--orange); }
    .info-card.warning { background: #FFF0F4; border-left: 4px solid var(--coral); }
    .info-card.tip { background: #F5F3FF; border-left: 4px solid var(--magenta); }
    .info-card.success { background: #F0FDF4; border-left: 4px solid #22C55E; }
    .info-card strong { font-weight: 700; display: block; margin-bottom: 0.3rem; font-size: 0.78rem; letter-spacing: 0.08em; text-transform: uppercase; }

    /* Priority list */
    .priority-list {
      list-style: none;
      margin: 1rem 0;
    }
    .priority-list li {
      display: flex;
      align-items: flex-start;
      gap: 0.75rem;
      padding: 0.65rem 0;
      border-bottom: 1px dashed var(--mid-gray);
      font-size: 0.92rem;
    }
    .priority-list li:last-child { border-bottom: none; }
    .priority-badge {
      font-size: 0.68rem;
      font-weight: 700;
      letter-spacing: 0.07em;
      padding: 0.2rem 0.6rem;
      border-radius: 999px;
      white-space: nowrap;
      flex-shrink: 0;
    }
    .p1 { background: #FEE2E2; color: #991B1B; }
    .p2 { background: #FEF9C3; color: #854D0E; }
    .p3 { background: #DBEAFE; color: #1D4ED8; }
    .p4 { background: #F3E8FF; color: #7E22CE; }
    .p5 { background: #D1FAE5; color: #065F46; }

    /* Sub-step grid */
    .substep-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 0.85rem;
      margin: 1rem 0;
    }
    .substep-tile {
      background: var(--white);
      border: 1.5px solid var(--mid-gray);
      border-radius: 12px;
      padding: 1rem;
      font-size: 0.88rem;
    }
    .substep-tile .tile-icon {
      font-size: 1.3rem;
      margin-bottom: 0.4rem;
    }
    .substep-tile .tile-title {
      font-weight: 700;
      font-size: 0.82rem;
      color: var(--black);
      margin-bottom: 0.3rem;
    }
    .substep-tile p { color: var(--text-muted); line-height: 1.5; }

    /* Type pills */
    .type-pills { display: flex; flex-wrap: wrap; gap: 0.5rem; margin: 0.75rem 0; }
    .type-pill {
      padding: 0.35rem 0.85rem;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
      border: 1.5px solid var(--mid-gray);
      background: var(--white);
      color: var(--text);
    }

    /* ── FOOTER ── */
    footer {
      background: var(--black);
      color: #888;
      text-align: center;
      padding: 2rem 1.5rem;
      font-size: 0.82rem;
    }
    footer strong { color: var(--orange); }

    /* ── UTILITIES ── */
    .accent { color: var(--orange); }
    .text-magenta { color: var(--magenta); }
    .divider { height: 1px; background: var(--mid-gray); margin: 1.5rem 0; }

    @media (max-width: 600px) {
      .quiz-intro { padding: 1.4rem 1.2rem; }
      .question-card { padding: 1.4rem 1.2rem 1.2rem; }
      .score-big { font-size: 3.5rem; }
      .steps-timeline { padding-left: 2rem; }
    }
  </style>
</head>
<body>

<header>
  <div class="header-eyebrow">Sasha Bruce Youthwork · Operations</div>
  <h1>How to Log <span>Checks</span><br>in Salesforce</h1>
  <p class="header-sub">A complete guide for logging donation opportunities from the check log — step by step.</p>
</header>

<nav class="nav-pills">
  <a class="nav-pill active" href="#quiz-section" onclick="setActive(this)">📝 Quiz</a>
  <a class="nav-pill" href="#guide-section" onclick="setActive(this)">📖 Guide</a>
  <a class="nav-pill" href="#step1" onclick="setActive(this)">Step 1</a>
  <a class="nav-pill" href="#step2" onclick="setActive(this)">Step 2</a>
  <a class="nav-pill" href="#step3" onclick="setActive(this)">Step 3</a>
  <a class="nav-pill" href="#step4" onclick="setActive(this)">Step 4</a>
  <a class="nav-pill" href="#step5" onclick="setActive(this)">Step 5</a>
</nav>

<!-- ════════════════════════════════ QUIZ ════════════════════════════════ -->
<section id="quiz-section">
  <div class="container">
    <div class="section-label">Test Your Knowledge</div>
    <h2 class="section-title">Check Log Quiz</h2>

    <div class="quiz-intro">
      <h3>Before you log, let's check what you know.</h3>
      <p>15 questions covering the full check-logging process. True/False, Multiple Choice, and Multi-Select. Read each question carefully — explanations are provided after each answer.</p>
    </div>

    <div class="quiz-progress-bar-wrap">
      <div class="quiz-progress-bar" id="progressBar"></div>
    </div>

    <div id="quizContainer"></div>
    <div class="score-panel" id="scorePanel">
      <div class="score-big" id="scoreNum">—</div>
      <div class="score-label" id="scoreLabel">out of 15 correct</div>
      <div class="score-grade" id="scoreGrade"></div>
      <p id="scoreMsg" style="color:#CCCCCC;font-size:0.92rem;margin-bottom:1.5rem;"></p>
      <button class="retake-btn" onclick="initQuiz()">Retake Quiz</button>
    </div>
  </div>
</section>

<!-- ════════════════════════════════ GUIDE ════════════════════════════════ -->
<section id="guide-section" style="background:var(--off-white);">
  <div class="container">
    <div class="section-label">Step-by-Step Reference</div>
    <h2 class="section-title">The Full Check Log Process</h2>
    <p style="color:var(--text-muted);margin-bottom:2.5rem;font-size:0.95rem;">Follow these steps in order for every check log you receive. Repeat from Step 1 for each opportunity in the log.</p>

    <div class="steps-timeline">

      <!-- STEP 1 -->
      <div class="step-block" id="step1">
        <div class="step-dot">1</div>
        <div class="step-title">View the Check Log in Your Email Inbox</div>
        <div class="step-body">
          <p>Check logs are sent by <strong>operations team members</strong> and arrive in your email inbox. Each log may include one or multiple scanned documents.</p>
          <div class="info-card note">
            <strong>📎 Key Point</strong>
            Multiple scanned documents can reflect a <em>single</em> opportunity — for example, a donation letter and its accompanying check may be two separate files, but they represent one gift. Log one opportunity at a time.
          </div>
          <p>Do not batch or combine separate opportunities. Work through the log sequentially, one opportunity at a time, before moving on.</p>
        </div>
      </div>

      <!-- STEP 2 -->
      <div class="step-block" id="step2">
        <div class="step-dot special">2</div>
        <div class="step-title">Create the Opportunity in Salesforce</div>
        <div class="step-body">
          <p>Navigate to: <strong>New Opportunity | Salesforce</strong> and select <strong>Donation</strong> as the record type.</p>

          <div class="divider"></div>
          <p><strong style="font-size:0.88rem;text-transform:uppercase;letter-spacing:0.07em;color:var(--orange);">Account Name</strong></p>
          <p>Type the first few letters and select from existing accounts, or create a new one. Account types include:</p>
          <div class="substep-grid">
            <div class="substep-tile">
              <div class="tile-icon">🏠</div>
              <div class="tile-title">Household</div>
              <p>Create the contact first with all info and mailing address. The household is autogenerated.</p>
            </div>
            <div class="substep-tile">
              <div class="tile-icon">💳</div>
              <div class="tile-title">DAF Account</div>
              <p>E.g. Schwab, Fidelity Charitable, DAFGiving360. Log Account Name and Address for tax letter.</p>
            </div>
            <div class="substep-tile">
              <div class="tile-icon">🏢</div>
              <div class="tile-title">Organizational Account</div>
              <p>Log Account Name and Address so the account can receive a tax letter.</p>
            </div>
          </div>

          <div class="divider"></div>
          <p><strong style="font-size:0.88rem;text-transform:uppercase;letter-spacing:0.07em;color:var(--orange);">Contact</strong></p>
          <div class="info-card warning">
            <strong>⚠️ Household Contact Rules — Read Carefully</strong>
            If creating a new household contact: the <strong>first contact MUST be saved with a blank Account Name</strong> — the household account will be autogenerated. The <strong>second contact should then be saved with that newly autogenerated household account</strong> as their Account Name, linking both contacts to the same household.
          </div>
          <p>If the check features two people (usually spouses), log either as the primary contact, but <strong>create both contacts</strong> if they don't exist. Include: email, phone, mailing address, title, and primary affiliation.</p>
          <div class="info-card tip">
            <strong>💜 DAF Gifts with Multiple Household Contacts</strong>
            If a DAF gift is given by a household with more than one contact, the contacts who are <em>not</em> the primary contact must be added to the opportunity as <strong>Soft Credits</strong>.
          </div>

          <div class="divider"></div>
          <p><strong style="font-size:0.88rem;text-transform:uppercase;letter-spacing:0.07em;color:var(--orange);">Amount, Stage & Close Date</strong></p>
          <p>Log the gift amount. Set <strong>Stage</strong> to <em>Closed/Won</em>. Set <strong>Close Date</strong> to the date on the check.</p>

          <div class="divider"></div>
          <p><strong style="font-size:0.88rem;text-transform:uppercase;letter-spacing:0.07em;color:var(--orange);">Primary Campaign Source</strong></p>
          <p>Choose from the 12 options below, listed in order of priority — higher = higher priority. When overlap exists, the higher-priority campaign wins. Email your Salesforce admin if unsure.</p>
          <ul class="priority-list">
            <li><span class="priority-badge p1">Priority 1</span> Events</li>
            <li><span class="priority-badge p1">Priority 2</span> Lois Murals</li>
            <li><span class="priority-badge p1">Priority 3</span> Board Give-Get</li>
            <li><span class="priority-badge p2">Priority 4</span> Peer to Peer</li>
            <li><span class="priority-badge p2">Priority 5</span> Cause Marketing</li>
            <li><span class="priority-badge p2">Priority 6</span> In-Kind</li>
            <li><span class="priority-badge p3">Priority 7</span> General Support</li>
            <li><span class="priority-badge p3">Priority 8</span> Program Support</li>
            <li><span class="priority-badge p4">Priority 9</span> Workplace Giving</li>
            <li><span class="priority-badge p4">Priority 10</span> Recurring Donations Under $1,000</li>
            <li><span class="priority-badge p5">Priority 11</span> Major Gifts</li>
            <li><span class="priority-badge p5">Priority 12</span> Base-Level</li>
          </ul>
          <div class="info-card success">
            <strong>✅ Example — Board Member at an Event</strong>
            If a board member gives a gift at an event, select <strong>Events</strong> as the primary campaign (higher priority). The fact that the board member is the primary contact — or receives a soft credit — will flag the gift as a board contribution in reporting, while still counting toward event proceeds.
          </div>

          <div class="divider"></div>
          <p><strong style="font-size:0.88rem;text-transform:uppercase;letter-spacing:0.07em;color:var(--orange);">Gift Type</strong></p>
          <div class="type-pills">
            <span class="type-pill">Online Gift</span>
            <span class="type-pill">Standard Check</span>
            <span class="type-pill">Cash</span>
            <span class="type-pill">DAF</span>
            <span class="type-pill">IRA</span>
            <span class="type-pill">Bequest</span>
            <span class="type-pill">None</span>
          </div>
          <p style="font-size:0.88rem;color:var(--text-muted);">If unsure, select <em>None</em> and email your Salesforce admin.</p>

          <div class="divider"></div>
          <p><strong style="font-size:0.88rem;text-transform:uppercase;letter-spacing:0.07em;color:var(--orange);">Tribute (if applicable)</strong></p>
          <p>At the bottom of the record creation page, if the gift is in tribute to someone:</p>
          <div class="substep-grid">
            <div class="substep-tile">
              <div class="tile-icon">💛</div>
              <div class="tile-title">In Honor Of</div>
              <p>Select <em>Honor</em> as tribute type and log the Honoree Contact.</p>
            </div>
            <div class="substep-tile">
              <div class="tile-icon">🕊️</div>
              <div class="tile-title">In Memory Of</div>
              <p>Select <em>Memorial</em> as tribute type and log the Honoree Contact.</p>
            </div>
          </div>
        </div>
      </div>

      <!-- STEP 3 -->
      <div class="step-block" id="step3">
        <div class="step-dot">3</div>
        <div class="step-title">Save & Attach the Check Log File</div>
        <div class="step-body">
          <p>After saving the opportunity in Salesforce:</p>
          <ol style="padding-left:1.3rem;line-height:2;font-size:0.95rem;">
            <li>Go back to your Outlook inbox and <strong>download the check log</strong> file.</li>
            <li>Open the saved Opportunity record in Salesforce.</li>
            <li>Find the <strong>Files</strong> related list quick link on the opportunity.</li>
            <li>Upload the downloaded check log as a <strong>file record</strong> for that opportunity.</li>
          </ol>
          <div class="info-card note">
            <strong>📁 Why This Matters</strong>
            Attaching the check log creates a direct, auditable link between the scanned document and the opportunity record — essential for reconciliation and donor relations.
          </div>
        </div>
      </div>

      <!-- STEP 4 -->
      <div class="step-block" id="step4">
        <div class="step-dot special">4</div>
        <div class="step-title">Review for Possible Next Steps</div>
        <div class="step-body">
          <p>After saving and attaching the file, comb the check log for any of the following action items:</p>

          <div class="substep-grid" style="grid-template-columns:repeat(auto-fit,minmax(200px,1fr));margin-top:1rem;">
            <div class="substep-tile">
              <div class="tile-icon">🤝</div>
              <div class="tile-title">Soft Credit</div>
              <p>Check if a board member or other individual deserves a soft credit, and add it to the opportunity.</p>
            </div>
            <div class="substep-tile">
              <div class="tile-icon">🔗</div>
              <div class="tile-title">Create a Relationship</div>
              <p>If the check description indicates a relationship between the donor and someone outside their household, create it in Salesforce.</p>
            </div>
            <div class="substep-tile">
              <div class="tile-icon">📋</div>
              <div class="tile-title">Update Contact Record</div>
              <p>If a new address appears in the check log, log it as an <strong>Alternate Address</strong> in Salesforce. Only overwrite the primary household address if the donor explicitly requests the change.</p>
            </div>
            <div class="substep-tile">
              <div class="tile-icon">💌</div>
              <div class="tile-title">Thank You to Honoree</div>
              <p>For tribute gifts, a thank-you should be sent to the honoree. Honoree reports facilitate doing this in batch.</p>
            </div>
          </div>
          <div class="info-card tip">
            <strong>💡 Address Update Guidance</strong>
            If the check log reveals a new or different address for the donor, log it as an <strong>Alternate Address</strong> on their contact record in Salesforce — do not overwrite the primary mailing address. Only change the primary address if the donor has explicitly requested it. A spouse's name appearing in the check log similarly does not require a household update unless requested.
          </div>
        </div>
      </div>

      <!-- STEP 5 -->
      <div class="step-block" id="step5">
        <div class="step-dot">5</div>
        <div class="step-title">Repeat for Every Opportunity in the Check Log</div>
        <div class="step-body">
          <p>Return to the check log and move to the next opportunity. <strong>Repeat Steps 1–4</strong> until every opportunity in the check log has been logged, filed, and reviewed.</p>
          <div class="info-card success">
            <strong>✅ You're Done When…</strong>
            Every opportunity in the check log has a corresponding closed/won Salesforce record, an attached check log file, and any applicable next steps (soft credits, relationships, honoree notes) have been completed.
          </div>
        </div>
      </div>

    </div><!-- /steps-timeline -->
  </div>
</section>

<footer>
  <strong>Sasha Bruce Youthwork</strong> · Operations Reference Guide · For internal use only
</footer>

<!-- ════════════════ QUIZ LOGIC ════════════════ -->
<script>
  const questions = [
    {
      id: 1,
      type: 'tf',
      text: 'A check log may include multiple scanned documents that all represent a single opportunity.',
      options: ['True', 'False'],
      correct: [0],
      feedback: {
        correct: 'Correct! Multiple scanned documents (e.g., a donation letter and its accompanying check) can represent one opportunity. Log them as a single opportunity, not separate ones.',
        incorrect: 'Not quite. Multiple documents in one check log can reflect a single opportunity — such as a donation letter paired with its related check. Always review the full log before deciding how many opportunities to create.'
      }
    },
    {
      id: 2,
      type: 'mc',
      text: 'When creating a new household in Salesforce, what must you do to properly generate the household account?',
      options: [
        'Manually enter the household account name in the Account Name field',
        'Create the contact first with their info and mailing address — the household will be autogenerated',
        'Create the household account first, then attach the contact to it',
        'Leave the contact record blank and email your Salesforce admin'
      ],
      correct: [1],
      feedback: {
        correct: 'Correct! Due to how the Salesforce nonprofit platform works, you create the contact (with all contact info and mailing address) and the household account is autogenerated. Do not manually create or assign a household account.',
        incorrect: 'That\'s not the right approach. For households, you create the contact with their full info and mailing address — the platform automatically generates the household. Never manually create or assign the household account.'
      }
    },
    {
      id: 3,
      type: 'tf',
      text: 'If a DAF gift is given by a household with more than one contact, the contacts who are not the primary contact must be added to the opportunity as soft credits.',
      options: ['True', 'False'],
      correct: [0],
      feedback: {
        correct: 'Correct! For DAF gifts with multiple household contacts, all non-primary contacts must be added as soft credits on the opportunity record.',
        incorrect: 'This is actually true. For DAF gifts involving a household with multiple contacts, any contact who is not the primary must be recorded as a soft credit on that opportunity.'
      }
    },
    {
      id: 4,
      type: 'mc',
      text: 'A board member writes a personal check at your annual gala fundraising event. What should you select as the Primary Campaign Source?',
      options: [
        'Board Give-Get — because the donor is a board member',
        'Events — because the gift was made at an event, which has the higher priority',
        'Major Gifts — if the amount is large enough',
        'General Support — when in doubt, use this default'
      ],
      correct: [1],
      feedback: {
        correct: 'Correct! Events has a higher priority than Board Give-Get. The fact that the donor is a board member will be flagged through their contact record or soft credit — selecting Events ensures the gift is also counted in event proceeds reporting.',
        incorrect: 'The correct answer is Events. When campaign sources overlap, always follow the priority order. Events outranks Board Give-Get, so select Events. The board member\'s affiliation is captured through their contact record or soft credit, so both reporting needs are met.'
      }
    },
    {
      id: 5,
      type: 'mc',
      text: 'How many tribute types are available when logging a tribute gift?',
      options: ['0', '1', '2', '3'],
      correct: [2],
      feedback: {
        correct: 'Correct! There are exactly 2 tribute types: Honor (in honor of someone) and Memorial (in memory of someone).',
        incorrect: 'There are 2 tribute types: Honor and Memorial. Honor is used for gifts made in someone\'s name while they are living; Memorial is used for gifts made in memory of someone who has passed.'
      }
    },
    {
      id: 6,
      type: 'mc',
      text: 'What should you set as the Close Date for a donation opportunity?',
      options: [
        'Today\'s date — when you are logging it',
        'The date the check log email was sent',
        'The date printed on the check itself',
        'The end of the current fiscal quarter'
      ],
      correct: [2],
      feedback: {
        correct: 'Correct! The Close Date should always be the date on the check — not the day you log it or when the email arrived.',
        incorrect: 'The Close Date should reflect the date on the check itself, not the logging date or email date. This ensures accurate gift dating for reporting and donor records.'
      }
    },
    {
      id: 7,
      type: 'tf',
      text: 'When logging the second household contact, you should save them with the newly created household account of their household member as the Account Name.',
      options: ['True', 'False'],
      correct: [0],
      feedback: {
        correct: 'Correct! The second household contact should be saved with the household account that was autogenerated for the first contact. This properly links both contacts to the same household in Salesforce.',
        incorrect: 'This is actually true. The second household contact should be saved with the household account that was autogenerated when the first contact was created. This is how both contacts get linked to the same household record.'
      }
    },
    {
      id: 8,
      type: 'ms',
      text: 'Which of the following are valid gift types you can select when logging an opportunity? (Select all that apply)',
      options: ['Online Gift', 'Standard Check', 'Cash', 'DAF', 'IRA', 'Bequest', 'None', 'Wire Transfer'],
      correct: [0, 1, 2, 3, 4, 5, 6],
      feedback: {
        correct: 'Correct! The valid types are: Online Gift, Standard Check, Cash, DAF, IRA, Bequest, and None. "Wire Transfer" is not a listed type — if unsure, select None and contact your Salesforce admin.',
        incorrect: 'The valid gift types are: Online Gift, Standard Check, Cash, DAF, IRA, Bequest, and None. "Wire Transfer" is not listed as an option. When in doubt, select None and email your Salesforce admin.'
      }
    },
    {
      id: 9,
      type: 'mc',
      text: 'Which campaign source should you select for a recurring monthly donation of $75?',
      options: [
        'General Support',
        'Base-Level',
        'Recurring Donations Under $1,000',
        'Major Gifts'
      ],
      correct: [2],
      feedback: {
        correct: 'Correct! Recurring Donations Under $1,000 is the appropriate campaign source for a recurring gift of this amount.',
        incorrect: 'The correct choice is Recurring Donations Under $1,000. This campaign source is specifically designed to capture recurring gifts below the $1,000 threshold.'
      }
    },
    {
      id: 10,
      type: 'tf',
      text: 'If a check log mentions a new address for a donor, you should immediately update the household contact record to reflect the change.',
      options: ['True', 'False'],
      correct: [1],
      feedback: {
        correct: 'Correct — this is FALSE. You should only update the household contact record if the donor explicitly requests the change. A note in the check log alone is not enough to justify updating household information.',
        incorrect: 'This is false. Household contact records should only be updated if the donor has explicitly requested the change. A new address appearing in the check log does not automatically require an update.'
      }
    },
    {
      id: 11,
      type: 'mc',
      text: 'After saving a new opportunity, where do you attach the check log file in Salesforce?',
      options: [
        'In the Notes section of the Contact record',
        'As a file record in the Files related list quick link on the Opportunity',
        'In your Salesforce Chatter feed',
        'Attached to the email thread via Outlook integration'
      ],
      correct: [1],
      feedback: {
        correct: 'Correct! After saving the opportunity, download the check log from Outlook and upload it via the Files related list quick link directly on the Opportunity record.',
        incorrect: 'The check log should be attached as a file record using the Files related list quick link on the Opportunity itself — not on the Contact record, Chatter, or via Outlook integration.'
      }
    },
    {
      id: 12,
      type: 'ms',
      text: 'Which of the following are possible "next steps" after logging and saving an opportunity? (Select all that apply)',
      options: [
        'Add a soft credit for a board member',
        'Create a relationship between the donor and someone outside the household',
        'Send a thank-you to the honoree of a tribute gift',
        'Log a new address found in the check log as an Alternate Address in Salesforce (unless the donor explicitly requests the primary address be changed)',
        'Immediately overwrite the primary household address with any new address found in the check description'
      ],
      correct: [0, 1, 2, 3],
      feedback: {
        correct: 'Correct! Soft credits, relationships, honoree thank-yous, and logging a new address as an Alternate Address are all valid next steps. You should never overwrite the primary household address unless the donor explicitly requests that change — use the Alternate Address field instead.',
        incorrect: 'The correct next steps are: adding soft credits, creating relationships, sending honoree thank-yous, and logging any new address as an Alternate Address in Salesforce. Automatically overwriting the primary household address is not appropriate — only change the primary address when the donor explicitly requests it.'
      }
    },
    {
      id: 13,
      type: 'mc',
      text: 'A check arrives with two names — "John and Jane Smith." Neither contact exists in Salesforce. What is the correct action?',
      options: [
        'Log only John as the primary contact and skip Jane',
        'Create one combined contact record for both names',
        'Log either as the primary contact, but create both contacts in Salesforce if they don\'t exist',
        'Email your Salesforce admin and wait before logging'
      ],
      correct: [2],
      feedback: {
        correct: 'Correct! When a check features two people (typically spouses), log either as the primary contact on the opportunity, but be sure to create both contact records if they don\'t yet exist in Salesforce.',
        incorrect: 'When two people appear on a check, you should log either as the primary contact, but create both contacts in Salesforce if they don\'t already exist. Never skip the second person or merge them into one record.'
      }
    },
    {
      id: 14,
      type: 'tf',
      text: 'The Stage field for every won donation opportunity logged from a check log should be set to "Closed/Won."',
      options: ['True', 'False'],
      correct: [0],
      feedback: {
        correct: 'Correct! Every won donation being logged from a check log represents a received gift and should be set to Closed/Won. The check is in hand — the gift is confirmed.',
        incorrect: 'This is true. Since these opportunities represent actual received donations (checks in hand), the Stage should always be set to Closed/Won when logging from a check log. The qualifier matters: this applies to won donations, which is precisely what a check log records.'
      }
    },
    {
      id: 15,
      type: 'mc',
      text: 'You\'re unsure whether a gift should be classified as an IRA or a DAF. What should you do?',
      options: [
        'Select DAF, since it\'s more common',
        'Leave the Type field blank and move on',
        'Select None and email your Salesforce admin',
        'Call the donor directly to clarify'
      ],
      correct: [2],
      feedback: {
        correct: 'Correct! When unsure of the gift type, select None and email your Salesforce admin for clarification. This prevents mislabeling while ensuring the record gets corrected.',
        incorrect: 'The correct approach is to select None and email your Salesforce admin. Guessing between IRA and DAF can cause reporting errors. Leaving the field blank is not the same as selecting None, and calling the donor is not the standard internal process.'
      }
    }
  ];

  let answers = {};
  let submitted = {};

  function initQuiz() {
    answers = {};
    submitted = {};
    document.getElementById('scorePanel').classList.remove('visible');
    document.getElementById('progressBar').style.width = '0%';
    renderQuiz();
  }

  function renderQuiz() {
    const container = document.getElementById('quizContainer');
    container.innerHTML = '';
    questions.forEach((q, idx) => {
      const card = document.createElement('div');
      card.className = 'question-card';
      card.id = `qcard-${q.id}`;

      const typeLabel = q.type === 'tf' ? 'True / False' : q.type === 'mc' ? 'Multiple Choice' : 'Select All That Apply';
      const typeClass = q.type === 'tf' ? 'tf' : q.type === 'mc' ? 'mc' : 'ms';

      let optionsHTML = '';
      q.options.forEach((opt, oi) => {
        const letter = String.fromCharCode(65 + oi);
        if (q.type === 'ms') {
          optionsHTML += `<li>
            <button class="option-btn" data-qid="${q.id}" data-oi="${oi}" onclick="toggleMulti(${q.id}, ${oi}, this)">
              <span class="opt-check"></span>${opt}
            </button></li>`;
        } else {
          optionsHTML += `<li>
            <button class="option-btn" data-qid="${q.id}" data-oi="${oi}" onclick="selectSingle(${q.id}, ${oi}, this)">
              <span class="opt-letter">${letter}</span>${opt}
            </button></li>`;
        }
      });

      card.innerHTML = `
        <div class="q-meta">
          <div class="q-number">${idx + 1}</div>
          <span class="q-type-badge ${typeClass}">${typeLabel}</span>
        </div>
        <div class="question-text">${q.text}</div>
        <ul class="options-list">${optionsHTML}</ul>
        <button class="submit-q-btn" id="submit-${q.id}" onclick="submitQuestion(${q.id})" disabled>Check Answer</button>
        <div class="feedback-box" id="feedback-${q.id}"></div>
      `;
      container.appendChild(card);
    });
  }

  function selectSingle(qid, oi, btn) {
    if (submitted[qid]) return;
    const card = document.getElementById(`qcard-${qid}`);
    card.querySelectorAll('.option-btn').forEach(b => b.classList.remove('selected'));
    btn.classList.add('selected');
    answers[qid] = [oi];
    document.getElementById(`submit-${qid}`).disabled = false;
  }

  function toggleMulti(qid, oi, btn) {
    if (submitted[qid]) return;
    if (!answers[qid]) answers[qid] = [];
    btn.classList.toggle('selected');
    if (btn.classList.contains('selected')) {
      answers[qid].push(oi);
    } else {
      answers[qid] = answers[qid].filter(x => x !== oi);
    }
    document.getElementById(`submit-${qid}`).disabled = answers[qid].length === 0;
  }

  function submitQuestion(qid) {
    if (submitted[qid]) return;
    submitted[qid] = true;

    const q = questions.find(x => x.id === qid);
    const userAns = answers[qid] || [];
    const correct = q.correct;
    const isCorrect = JSON.stringify([...userAns].sort()) === JSON.stringify([...correct].sort());

    const card = document.getElementById(`qcard-${qid}`);
    card.classList.add(isCorrect ? 'correct' : 'incorrect');

    const submitBtn = document.getElementById(`submit-${qid}`);
    submitBtn.disabled = true;
    submitBtn.textContent = isCorrect ? '✓ Correct!' : '✗ Incorrect';
    submitBtn.style.background = isCorrect ? '#22C55E' : 'var(--coral)';

    // Color all options
    card.querySelectorAll('.option-btn').forEach(btn => {
      btn.disabled = true;
      const oi = parseInt(btn.dataset.oi);
      if (correct.includes(oi)) {
        btn.classList.remove('selected');
        btn.classList.add('correct-answer');
      } else if (userAns.includes(oi)) {
        btn.classList.remove('selected');
        btn.classList.add('wrong-answer');
      }
    });

    const fb = document.getElementById(`feedback-${qid}`);
    fb.className = `feedback-box ${isCorrect ? 'correct' : 'incorrect'}`;
    fb.style.display = 'block';
    fb.innerHTML = `<div class="fb-head">${isCorrect ? '✅ ' : '❌ '}${isCorrect ? 'Well done!' : 'Not quite.'}</div>${isCorrect ? q.feedback.correct : q.feedback.incorrect}`;

    updateProgress();
    checkAllAnswered();
  }

  function updateProgress() {
    const done = Object.keys(submitted).length;
    document.getElementById('progressBar').style.width = `${(done / questions.length) * 100}%`;
  }

  function checkAllAnswered() {
    if (Object.keys(submitted).length < questions.length) return;
    let score = 0;
    questions.forEach(q => {
      const userAns = answers[q.id] || [];
      if (JSON.stringify([...userAns].sort()) === JSON.stringify([...q.correct].sort())) score++;
    });
    showScore(score);
  }

  function showScore(score) {
    const panel = document.getElementById('scorePanel');
    panel.classList.add('visible');
    document.getElementById('scoreNum').textContent = score;
    document.getElementById('scoreLabel').textContent = `out of ${questions.length} correct`;
    const pct = Math.round((score / questions.length) * 100);
    let grade, color, msg;
    if (pct === 100) { grade = '🏆 Perfect Score!'; color = '#22C55E'; msg = 'You\'ve mastered the check log process. Outstanding!'; }
    else if (pct >= 80) { grade = '⭐ Great Work'; color = 'var(--golden)'; msg = 'Solid understanding! Review any missed questions before your next log.'; }
    else if (pct >= 60) { grade = '📖 Keep Studying'; color = 'var(--orange)'; msg = 'You\'re getting there — review the guide below and try again.'; }
    else { grade = '🔄 Try Again'; color = 'var(--coral)'; msg = 'Review the step-by-step guide carefully, then retake the quiz.'; }
    const gradeEl = document.getElementById('scoreGrade');
    gradeEl.textContent = grade;
    gradeEl.style.background = color + '22';
    gradeEl.style.color = color;
    document.getElementById('scoreMsg').textContent = msg;
    panel.scrollIntoView({ behavior: 'smooth', block: 'center' });
  }

  function setActive(el) {
    document.querySelectorAll('.nav-pill').forEach(p => p.classList.remove('active'));
    el.classList.add('active');
  }

  initQuiz();
</script>
</body>
</html>
