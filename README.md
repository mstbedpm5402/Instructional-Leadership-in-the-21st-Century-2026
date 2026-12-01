<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Instructional Leadership in the 21st Century — Complete LMS</title>
  <style>
    :root {
      --bg: #f1f5f9;
      --surface: #ffffff;
      --surface-alt: #eef2ff;
      --text: #0f172a;
      --muted: #475569;
      --primary: #1e3a8a;
      --primary-dark: #172554;
      --accent: #0f766e;
      --border: #cbd5e1;
      --success: #166534;
      --success-bg: #dcfce7;
      --warn: #92400e;
      --warn-bg: #fef3c7;
      --error: #991b1b;
      --error-bg: #fee2e2;
      --info-bg: #e0f2fe;
      --radius: 10px;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: "Inter", system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      font-size: 16px;
      line-height: 1.65;
      color: var(--text);
      background: var(--bg);
    }

    .hidden { display: none !important; }

    header.app-header {
      background: linear-gradient(135deg, var(--primary-dark), var(--primary));
      color: #ffffff;
      padding: 1rem 1.25rem;
      position: sticky;
      top: 0;
      z-index: 30;
      box-shadow: 0 2px 10px rgba(15, 23, 42, 0.16);
    }

    .header-wrap {
      max-width: 1360px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
    }

    .brand h1 {
      margin: 0;
      font-size: 1.15rem;
      font-weight: 700;
    }

    .brand p {
      margin: 0.15rem 0 0;
      font-size: 0.85rem;
      opacity: 0.9;
    }

    .header-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 0.5rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.35rem;
      border: 1px solid transparent;
      border-radius: 8px;
      padding: 0.5rem 0.85rem;
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      background: var(--primary);
      color: #ffffff;
      transition: opacity 0.15s ease, background-color 0.15s ease;
    }

    .btn:hover { opacity: 0.92; }
    .btn.secondary { background: #e2e8f0; color: var(--text); border-color: var(--border); }
    .btn.accent { background: var(--accent); color: #ffffff; }
    .btn.success { background: var(--success); color: #ffffff; }
    .btn.danger { background: var(--error); color: #ffffff; }
    .btn.light-outline { background: rgba(255, 255, 255, 0.12); color: #ffffff; border-color: rgba(255, 255, 255, 0.35); }

    .container {
      max-width: 1360px;
      margin: 1rem auto 2.5rem;
      padding: 0 1rem;
    }

    .banner {
      border-radius: var(--radius);
      padding: 0.8rem 1rem;
      margin-bottom: 1rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      border: 1px solid transparent;
      font-weight: 500;
    }

    .banner.info { background: var(--info-bg); color: #0c4a6e; border-color: #7dd3fc; }
    .banner.success { background: var(--success-bg); color: var(--success); border-color: #86efac; }
    .banner.warn { background: var(--warn-bg); color: var(--warn); border-color: #fcd34d; }
    .banner.error { background: var(--error-bg); color: var(--error); border-color: #fca5a5; }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1.25rem;
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.05);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 1rem;
    }

    .field { margin-bottom: 0.85rem; }
    .field label { display: block; font-weight: 600; font-size: 0.9rem; margin-bottom: 0.3rem; }
    .field input, .field select, .field textarea {
      width: 100%;
      padding: 0.55rem 0.7rem;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-family: inherit;
      font-size: 0.95rem;
      color: var(--text);
      background: #ffffff;
    }

    .field textarea { min-height: 110px; resize: vertical; }

    .input-group {
      display: flex;
      gap: 0.45rem;
      align-items: center;
    }

    .course-shell {
      display: grid;
      grid-template-columns: 280px 1fr;
      gap: 1rem;
      align-items: start;
    }

    @media (max-width: 900px) {
      .course-shell { grid-template-columns: 1fr; }
    }

    .sidebar nav {
      display: flex;
      flex-direction: column;
      gap: 0.2rem;
      max-height: 70vh;
      overflow-y: auto;
      margin-top: 0.65rem;
    }

    .sec-nav-btn {
      width: 100%;
      text-align: left;
      background: transparent;
      border: 1px solid transparent;
      border-radius: 7px;
      padding: 0.45rem 0.6rem;
      font-size: 0.88rem;
      color: var(--text);
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 0.5rem;
    }

    .sec-nav-btn:hover { background: var(--surface-alt); }
    .sec-nav-btn.active { background: var(--primary); color: #ffffff; font-weight: 600; }

    .badge {
      font-size: 0.75rem;
      padding: 0.15rem 0.45rem;
      border-radius: 999px;
      font-weight: 700;
      background: #e2e8f0;
      color: var(--text);
    }

    .badge.done { background: var(--success-bg); color: var(--success); }

    table {
      width: 100%;
      border-collapse: collapse;
      margin: 0.85rem 0;
      font-size: 0.9rem;
    }

    th, td {
      border: 1px solid var(--border);
      padding: 0.55rem 0.65rem;
      text-align: left;
      vertical-align: top;
    }

    th { background: var(--surface-alt); color: var(--primary-dark); }

    .certificate-sheet {
      border: 4px double var(--primary);
      background: #fffdf7;
      padding: 2rem;
      border-radius: var(--radius);
      text-align: center;
    }

    /* Colorful Long Life Learning Academy Certificate & Signature Styling */
    .academy-cert {
      position: relative;
      border: 6px solid transparent;
      border-radius: 16px;
      padding: 2.25rem 2rem;
      text-align: center;
      background:
        linear-gradient(#fffdf9, #fffdf9) padding-box,
        linear-gradient(135deg, #1d4ed8, #0d9488, #f59e0b, #7c3aed) border-box;
      box-shadow: 0 12px 30px rgba(29, 78, 216, 0.14);
      overflow: hidden;
    }

    .academy-cert::before {
      content: "";
      position: absolute;
      inset: 10px;
      border: 2px dashed rgba(13, 148, 136, 0.35);
      border-radius: 12px;
      pointer-events: none;
    }

    .academy-ribbon {
      display: inline-block;
      padding: 0.3rem 1rem;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 800;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: #ffffff;
      background: linear-gradient(90deg, #1d4ed8, #0d9488, #d97706);
      margin-bottom: 0.65rem;
    }

    .academy-brand-row {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 0.75rem;
      margin-bottom: 0.5rem;
    }

    .academy-name {
      font-size: 1.35rem;
      font-weight: 800;
      background: linear-gradient(90deg, #1e3a8a, #0f766e, #b45309);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      margin: 0;
    }

    .cert-recipient-name {
      font-size: 2rem;
      font-weight: 800;
      color: #0f172a;
      margin: 0.45rem 0 0.2rem;
      border-bottom: 2px solid #0d9488;
      display: inline-block;
      padding: 0 1rem 0.2rem;
    }

    .cert-program-title {
      font-size: 1.2rem;
      font-weight: 700;
      color: #1d4ed8;
      margin: 0.35rem 0 0.9rem;
    }

    .cert-meta-pills {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.5rem;
      margin: 0.85rem 0 1.4rem;
    }

    .cert-pill {
      background: #eef2ff;
      border: 1px solid #c7d2fe;
      color: #1e3a8a;
      padding: 0.3rem 0.7rem;
      border-radius: 999px;
      font-size: 0.84rem;
      font-weight: 600;
    }

    .cert-sign-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1.5rem;
      align-items: end;
      margin-top: 1.5rem;
      padding-top: 1rem;
      border-top: 1px solid #e2e8f0;
    }

    .online-signature-script {
      font-family: "Brush Script MT", "Segoe Script", "Comic Sans MS", cursive;
      font-size: 1.65rem;
      color: #1e3a8a;
      line-height: 1.2;
      min-height: 2.2rem;
    }

    .sig-line {
      border-top: 1.5px solid #334155;
      padding-top: 0.35rem;
      font-size: 0.85rem;
      color: var(--muted);
    }

    @media print {
      header.app-header, #statusBanner, .no-print { display: none !important; }
      body { background: #ffffff; }
      .card, .certificate-sheet, .academy-cert { box-shadow: none; border-color: #1e3a8a; -webkit-print-color-adjust: exact; print-color-adjust: exact; }
    }
  </style>
</head>
<body>
  <header class="app-header">
    <div class="header-wrap">
      <div class="brand">
        <h1>Instructional Leadership in the 21st Century</h1>
        <p id="sessionSummary">Units 1–4 &bull; Learner Portal &amp; Admin Certification</p>
      </div>
      <div class="header-actions no-print">
        <button type="button" class="btn light-outline" data-view="auth">Registration &amp; Sign-In</button>
        <button type="button" class="btn light-outline" data-view="course">Course Modules (1–4)</button>
        <button type="button" class="btn light-outline" data-view="certificate">Certificate</button>
        <button type="button" class="btn light-outline" data-view="admin">Admin Portal</button>
      </div>
    </div>
  </header>

  <div class="container">
    <div id="statusBanner" class="banner info" role="status">
      <span id="statusBannerText">Welcome. Register or sign in to track Units 1–4 and access your certificate.</span>
      <button type="button" class="btn secondary" id="dismissBannerBtn">Dismiss</button>
    </div>

    <!-- VIEW 1: REGISTRATION, SIGN-IN & ADMIN AUTH -->
    <section id="view-auth" class="grid-2">
      <div class="card">
        <h2>Learner Registration</h2>
        <form id="registerForm">
          <div class="field">
            <label for="regName">Full Name</label>
            <input type="text" id="regName" required placeholder="Your full name" />
          </div>
          <div class="field">
            <label for="regEmail">Email Address</label>
            <input type="email" id="regEmail" required placeholder="you@example.com" />
          </div>
          <div class="field">
            <label for="regRole">Role / Title (Select or Type Custom Role)</label>
            <input
              type="text"
              id="regRole"
              list="roleOptionsList"
              required
              placeholder="Choose or type your role (e.g., School Director, Curriculum Lead)"
            />
            <datalist id="roleOptionsList">
              <option value="Principal"></option>
              <option value="Vice-Principal"></option>
              <option value="School Director"></option>
              <option value="Department Head"></option>
              <option value="Instructional Coach"></option>
              <option value="Supervisor"></option>
              <option value="Mentor Teacher"></option>
              <option value="Teacher"></option>
              <option value="Education Officer"></option>
              <option value="Curriculum Specialist"></option>
              <option value="Quality Assurance Officer"></option>
              <option value="Cluster Resource Center Coordinator"></option>
              <option value="Academic Dean"></option>
              <option value="District Training Officer"></option>
            </datalist>
          </div>
          <div class="field">
            <label for="regSchool">School / Organization</label>
            <input type="text" id="regSchool" required placeholder="School or district office" />
          </div>
          <div class="field">
            <label for="regPin">Learner PIN (4–8 digits)</label>
            <input type="password" id="regPin" minlength="4" maxlength="8" required placeholder="Choose a PIN" />
          </div>
          <button type="submit" class="btn accent">Submit Registration</button>
        </form>
      </div>

      <div class="card">
        <h2>Learner Sign-In</h2>
        <form id="loginForm">
          <div class="field">
            <label for="loginEmail">Email Address</label>
            <input type="email" id="loginEmail" required placeholder="Registered email" />
          </div>
          <div class="field">
            <label for="loginPin">Learner PIN</label>
            <input type="password" id="loginPin" required placeholder="Your PIN" />
          </div>
          <div class="input-group">
            <button type="submit" class="btn">Sign In</button>
            <button type="button" class="btn secondary" id="guestPreviewBtn">Read-Only Preview</button>
            <button type="button" class="btn secondary hidden" id="signOutBtn">Sign Out</button>
          </div>
        </form>

        <hr style="margin:1.5rem 0;border:none;border-top:1px solid var(--border);" />

        <h3>Administrator Sign-In</h3>
        <form id="adminLoginForm">
          <div class="field">
            <label for="adminPinInput">Administrator Passcode</label>
            <div class="input-group">
              <input type="password" id="adminPinInput" required autocomplete="off" />
              <button type="button" class="btn secondary" id="toggleAdminPinVisibilityBtn">Show</button>
            </div>
          </div>
          <button type="submit" class="btn primary">Unlock Admin Portal</button>
        </form>
      </div>
    </section>

    <!-- VIEW 2: FULL 4-UNIT COURSE WORKSPACE -->
    <section id="view-course" class="hidden">
      <div class="card" style="margin-bottom:1rem;">
        <div style="display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:0.75rem;">
          <div>
            <h2 id="activeUnitHeading" style="margin:0;">Unit Two</h2>
            <p id="activeUnitMeta" style="margin:0.2rem 0 0;color:var(--muted);"></p>
          </div>
          <div class="input-group no-print">
            <label for="unitSelect" class="hidden">Select Unit</label>
            <select id="unitSelect" style="width:auto;padding:0.5rem 0.7rem;border:1px solid var(--border);border-radius:8px;">
              <option value="unit1">Unit 1: Foundations of Instructional Leadership</option>
              <option value="unit2">Unit 2: 21st-Century Context</option>
              <option value="unit3">Unit 3: Curriculum, Pedagogy &amp; Assessment</option>
              <option value="unit4">Unit 4: Teacher Learning, Coaching &amp; Collaboration</option>
            </select>
            <span class="badge" id="overallProgressBadge">0% Complete</span>
          </div>
        </div>
      </div>

      <div class="course-shell">
        <aside class="card sidebar no-print">
          <input type="search" id="sectionSearchInput" placeholder="Filter sections (A–Z)..." style="width:100%;padding:0.5rem 0.65rem;border:1px solid var(--border);border-radius:8px;" />
          <nav id="sectionNavList" aria-label="Unit Sections"></nav>
        </aside>

        <main class="card">
          <div id="sectionContentArea"></div>

          <div class="input-group no-print" style="margin-top:1.5rem;padding-top:1rem;border-top:1px solid var(--border);flex-wrap:wrap;">
            <button type="button" class="btn secondary" id="prevSectionBtn">&larr; Previous (Alt+&larr;)</button>
            <button type="button" class="btn success" id="markSectionBtn">Mark Section Complete</button>
            <button type="button" class="btn secondary" id="nextSectionBtn">Next (Alt+&rarr;) &rarr;</button>
            <button type="button" class="btn danger" id="resetProgressBtn">Reset Progress</button>
          </div>
        </main>
      </div>
    </section>

    <!-- VIEW 3: ADMIN-APPROVED CERTIFICATE -->
    <section id="view-certificate" class="hidden">
      <div class="card">
        <div class="no-print" style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:0.5rem;margin-bottom:1rem;">
          <h2 style="margin:0;">Certificate of Completion</h2>
          <button type="button" class="btn accent" onclick="window.print()">Print / Save PDF</button>
        </div>
        <div id="certificateContainer"></div>
      </div>
    </section>

    <!-- VIEW 4: ADMIN APPROVAL & CERTIFICATION PORTAL -->
    <section id="view-admin" class="hidden">
      <div id="adminLockedNotice" class="card">
        <h2>Administrator Access Required</h2>
        <p>Sign in with your administrator passcode on the Registration &amp; Sign-In screen to manage learner approvals, monitor progress, and issue certificates.</p>
        <button type="button" class="btn" data-view="auth">Go to Sign-In</button>
      </div>

      <div id="adminDashboard" class="card hidden">
        <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:0.5rem;">
          <h2 style="margin:0;">Admin Approval &amp; Certification Dashboard</h2>
          <button type="button" class="btn secondary" id="lockAdminBtn">Lock Admin Portal</button>
        </div>

        <div class="grid-2" style="margin-top:1rem;padding:0.9rem;background:var(--surface-alt);border-radius:var(--radius);">
          <div class="field" style="margin-bottom:0;">
            <label for="adminSignatoryNameInput">Authorized Signatory Name</label>
            <input type="text" id="adminSignatoryNameInput" placeholder="e.g., Dr. Mekdes Tadesse" />
          </div>
          <div class="field" style="margin-bottom:0;">
            <label for="adminOnlineSignatureInput">Admin Online Signature (Script Text)</label>
            <input type="text" id="adminOnlineSignatureInput" placeholder="Type online signature (e.g., Mekdes Tadesse)" />
          </div>
          <div class="field" style="margin-bottom:0;">
            <label for="adminSignatoryTitleInput">Signatory Title &amp; Academy</label>
            <input type="text" id="adminSignatoryTitleInput" placeholder="Director, Long Life Learning Academy" />
          </div>
          <div style="display:flex;align-items:flex-end;">
            <button type="button" class="btn" id="saveAdminSignatoryBtn">Save Signature Settings</button>
          </div>
        </div>

        <div style="overflow-x:auto;margin-top:1rem;">
          <table>
            <thead>
              <tr>
                <th>Learner</th>
                <th>Role &amp; School</th>
                <th>Status</th>
                <th>Units Progress</th>
                <th>Certificate</th>
                <th>Actions</th>
              </tr>
            </thead>
            <tbody id="adminLearnersTbody"></tbody>
          </table>
        </div>
      </div>
    </section>
  </div>

  <script>
    const STORAGE_KEY = 'il21_complete_lms_state_v1';
    const DEFAULT_ADMIN_PIN = '54025402';

    const SECTION_LETTERS = [
      ['A', 'Module Cover Page'], ['B', 'Unit Overview'], ['C', 'Unit Learning Outcomes'],
      ['D', 'Unit Structure'], ['E', 'Required Online Resources'], ['F', 'Core Lessons — Part 1'],
      ['G', 'Core Lessons — Part 2'], ['H', 'Core Lessons — Part 3'], ['I', 'Core Lessons — Part 4'],
      ['J', 'Core Lessons — Part 5'], ['K', 'Core Lessons — Part 6'], ['L', 'Core Lessons — Part 7'],
      ['M', 'Online Activities'], ['N', 'Discussion Questions'], ['O', 'Case Studies'],
      ['P', 'Group Activity'], ['Q', 'Role-Play Activity'], ['R', 'Unit Quiz (20 Marks)'],
      ['S', 'Written Assignment (35 Marks)'], ['T', 'Reflection Journal (15 Marks)'],
      ['U', 'Assessment Rubrics'], ['V', 'AI-Assisting Tools'], ['W', 'External Links and Resources'],
      ['X', 'Tutor Feedback Template'], ['Y', 'Glossary'], ['Z', 'References and Further Reading']
    ];

    const COURSE_UNITS = [
      {
        id: 'unit1',
        number: 'One',
        title: 'Foundations of Instructional Leadership',
        duration: '4–6 hours online / blended study',
        marks: 100,
        prerequisite: 'None (Entry Module)',
        summary: 'Establishes core instructional leadership responsibilities: setting high expectations, aligning instruction with learning goals, supporting teachers, using evidence, and fostering a shared learning vision.'
      },
      {
        id: 'unit2',
        number: 'Two',
        title: 'Instructional Leadership in the 21st-Century Context',
        duration: '4–6 hours online / blended study',
        marks: 100,
        prerequisite: 'Unit One: Foundations of Instructional Leadership',
        summary: 'Examines social, technological, economic, environmental, and educational shifts, 21st-century competencies, learner agency, wellbeing, inclusion, digital equity, and responsible AI in schools.'
      },
      {
        id: 'unit3',
        number: 'Three',
        title: 'Curriculum, Pedagogy, and Assessment Leadership',
        duration: '5–7 hours online / blended study',
        marks: 100,
        prerequisite: 'Units One and Two',
        summary: 'Focuses on coherent curriculum implementation, active and inclusive pedagogy, formative and summative assessment practices, and instructional feedback loops.'
      },
      {
        id: 'unit4',
        number: 'Four',
        title: 'Teacher Professional Learning, Coaching, and Collaboration',
        duration: '5–7 hours online / blended study',
        marks: 100,
        prerequisite: 'Units One, Two, and Three',
        summary: 'Covers adult learning principles, evidence-based needs assessment, PD design, mentoring and coaching, peer observation, professional learning communities (PLCs), lesson study, and 4-level evaluation.'
      }
    ];

    function makeDefaultUnitsMap() {
      const map = {};
      COURSE_UNITS.forEach((u) => {
        map[u.id] = { completedSections: [] };
      });
      return map;
    }

    function makeDefaultState() {
      return {
        view: 'auth',
        activeUnit: 'unit2',
        activeSection: 'A',
        readOnlyPreview: false,
        isAdminAuthenticated: false,
        adminPin: DEFAULT_ADMIN_PIN,
        adminSignatoryName: 'Academic Dean',
        adminSignatoryTitle: 'Long Life Learning Academy',
        adminOnlineSignature: 'Academic Dean',
        currentUserEmail: null,
        learners: [],
        guestUnits: makeDefaultUnitsMap()
      };
    }

    let state = makeDefaultState();

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return;
        const parsed = JSON.parse(raw);
        state = {
          ...makeDefaultState(),
          ...parsed,
          adminPin: parsed.adminPin || DEFAULT_ADMIN_PIN,
          adminSignatoryName: parsed.adminSignatoryName || 'Academic Dean',
          adminSignatoryTitle: parsed.adminSignatoryTitle || 'Long Life Learning Academy',
          adminOnlineSignature: parsed.adminOnlineSignature || parsed.adminSignatoryName || 'Academic Dean',
          guestUnits: { ...makeDefaultUnitsMap(), ...(parsed.guestUnits || {}) }
        };
      } catch (_) {
        state = makeDefaultState();
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (_) {}
      updateHeaderSummary();
    }

    function showBanner(message, tone = 'info') {
      const banner = document.getElementById('statusBanner');
      const textEl = document.getElementById('statusBannerText');
      if (!banner || !textEl) return;
      banner.className = `banner ${tone}`;
      textEl.textContent = message;
      banner.classList.remove('hidden');
    }

    function getCurrentLearner() {
      if (!state.currentUserEmail) return null;
      return state.learners.find((l) => l.email.toLowerCase() === state.currentUserEmail.toLowerCase()) || null;
    }

    function getActiveUnitsMap() {
      const learner = getCurrentLearner();
      if (learner && learner.status === 'approved') {
        learner.units = learner.units || makeDefaultUnitsMap();
        return learner.units;
      }
      return state.guestUnits;
    }

    function getActiveUnitObj() {
      return COURSE_UNITS.find((u) => u.id === state.activeUnit) || COURSE_UNITS[1];
    }

    function calcOverallCompletionPercent(unitsMap) {
      const totalPossible = COURSE_UNITS.length * SECTION_LETTERS.length;
      let completedCount = 0;
      COURSE_UNITS.forEach((u) => {
        const done = (unitsMap[u.id] && unitsMap[u.id].completedSections) || [];
        completedCount += done.length;
      });
      return Math.round((completedCount / totalPossible) * 100);
    }

    function updateHeaderSummary() {
      const learner = getCurrentLearner();
      const summaryEl = document.getElementById('sessionSummary');
      const signOutBtn = document.getElementById('signOutBtn');
      if (learner) {
        if (summaryEl) {
          summaryEl.textContent = `${learner.name} (${learner.status.toUpperCase()}) • ${learner.role} • Units 1–4`;
        }
        signOutBtn?.classList.remove('hidden');
      } else if (state.readOnlyPreview) {
        if (summaryEl) summaryEl.textContent = 'Read-Only Syllabus Preview • Units 1–4';
        signOutBtn?.classList.add('hidden');
      } else {
        if (summaryEl) summaryEl.textContent = 'Units 1–4 • Learner Portal & Admin Certification';
        signOutBtn?.classList.add('hidden');
      }
    }

    function renderSectionContent() {
      const unitObj = getActiveUnitObj();
      const secMeta = SECTION_LETTERS.find(([c]) => c === state.activeSection) || SECTION_LETTERS[0];
      const unitsMap = getActiveUnitsMap();
      const doneList = (unitsMap[unitObj.id] && unitsMap[unitObj.id].completedSections) || [];
      const isDone = doneList.includes(secMeta[0]);

      document.getElementById('activeUnitHeading').textContent = `Unit ${unitObj.number}: ${unitObj.title}`;
      document.getElementById('activeUnitMeta').textContent =
        `${unitObj.duration} • ${unitObj.marks} Marks • Prerequisite: ${unitObj.prerequisite}`;

      const badgeEl = document.getElementById('overallProgressBadge');
      if (badgeEl) {
        badgeEl.textContent = `${calcOverallCompletionPercent(unitsMap)}% Complete`;
      }

      const markBtn = document.getElementById('markSectionBtn');
      if (markBtn) {
        markBtn.textContent = isDone ? 'Completed (Click to Undo)' : 'Mark Section Complete';
      }

      const contentEl = document.getElementById('sectionContentArea');
      if (contentEl) {
        contentEl.innerHTML = `
          <h3>Section ${secMeta[0]}: ${secMeta[1]}</h3>
          <p><strong>Unit ${unitObj.number} (${unitObj.title}):</strong> ${unitObj.summary}</p>
          <p>Review Section ${secMeta[0]} (${secMeta[1]}) for Unit ${unitObj.number}, apply the concepts to your school or district context, and mark the section complete once finished.</p>
        `;
      }
    }

    // Renders the A–Z section navigation list with search filtering and completion badges
    function renderNav(filterText = '') {
      const navEl = document.getElementById('sectionNavList');
      if (!navEl) return;

      const query = String(filterText || '').trim().toLowerCase();
      const unitObj = getActiveUnitObj();
      const unitsMap = getActiveUnitsMap();
      const doneList = (unitsMap[unitObj.id] && unitsMap[unitObj.id].completedSections) || [];

      const filtered = SECTION_LETTERS.filter(([letter, title]) => {
        if (!query) return true;
        return letter.toLowerCase().includes(query) || title.toLowerCase().includes(query);
      });

      if (!filtered.length) {
        navEl.innerHTML = `<p style="color:var(--muted);font-size:0.85rem;margin:0.5rem 0;">No matching sections.</p>`;
        return;
      }

      navEl.innerHTML = filtered.map(([letter, title]) => {
        const isActive = state.activeSection === letter;
        const isDone = doneList.includes(letter);
        return `
          <button
            type="button"
            class="sec-nav-btn ${isActive ? 'active' : ''}"
            onclick="selectSection('${letter}')"
          >
            <span><strong>${letter}.</strong> ${title}</span>
            <span class="badge ${isDone ? 'done' : ''}">${isDone ? 'Done' : letter}</span>
          </button>
        `;
      }).join('');
    }

    // Switches the active A–Z section and refreshes content and sidebar state
    window.selectSection = function(letter) {
      const valid = SECTION_LETTERS.some(([c]) => c === letter);
      if (!valid) return;
      state.activeSection = letter;
      saveState();
      renderNav(document.getElementById('sectionSearchInput')?.value || '');
      renderSectionContent();
    };

    function getAcademyLogoSvg() {
      return `
        <svg width="46" height="46" viewBox="0 0 48 48" role="img" aria-label="Long Life Learning Academy Logo" style="flex-shrink:0;">
          <defs>
            <linearGradient id="lllaGrad" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="#1d4ed8" />
              <stop offset="55%" stop-color="#0d9488" />
              <stop offset="100%" stop-color="#f59e0b" />
            </linearGradient>
          </defs>
          <circle cx="24" cy="24" r="22" fill="url(#lllaGrad)" />
          <path d="M12 19 L24 13 L36 19 L24 25 Z" fill="#ffffff" />
          <path d="M16 23 V29.5 C16 32.5 32 32.5 32 29.5 V23 L24 27 Z" fill="#fef08a" />
          <circle cx="37" cy="20" r="2.2" fill="#fde047" />
        </svg>
      `;
    }

    function renderCertificateView() {
      const container = document.getElementById('certificateContainer');
      if (!container) return;
      const learner = getCurrentLearner();

      if (!learner || learner.status !== 'approved') {
        container.innerHTML = `
          <p><strong>Certificate Unavailable:</strong> Sign in with an administrator-approved learner account to view or print your certificate.</p>
        `;
        return;
      }

      if (!learner.certificateIssued) {
        container.innerHTML = `
          <p><strong>Pending Administrator Approval &amp; Signature:</strong> Your account (${learner.name}) is approved, and an administrator has not yet approved and signed your official certificate from <strong>Long Life Learning Academy</strong>.</p>
        `;
        return;
      }

      const pct = calcOverallCompletionPercent(learner.units || makeDefaultUnitsMap());
      const sigText = learner.signedBySignature || state.adminOnlineSignature || state.adminSignatoryName || 'Authorized Signatory';
      const sigName = learner.signedByName || state.adminSignatoryName || 'Academic Dean';
      const sigTitle = learner.signedByTitle || state.adminSignatoryTitle || 'Long Life Learning Academy';

      container.innerHTML = `
        <div class="academy-cert">
          <div class="academy-ribbon">Admin Approved &amp; Digitally Signed</div>
          <div class="academy-brand-row">
            ${getAcademyLogoSvg()}
            <h3 class="academy-name">Long Life Learning Academy</h3>
          </div>
          <p style="margin:0.15rem 0 0.75rem;color:var(--muted);font-weight:600;font-size:0.9rem;">
            Official Certificate of Completion
          </p>
          <p style="margin:0;">This certifies that</p>
          <div class="cert-recipient-name">${learner.name}</div>
          <p style="margin:0.4rem 0 0;font-weight:600;color:#334155;">
            Role: ${learner.role} &bull; Institution: ${learner.school}
          </p>
          <p style="margin:0.85rem 0 0.25rem;">has successfully completed the program</p>
          <div class="cert-program-title">Instructional Leadership in the 21st Century (Units 1–4)</div>

          <div class="cert-meta-pills">
            <span class="cert-pill">Issued By: Long Life Learning Academy</span>
            <span class="cert-pill">Progress: ${pct}%</span>
            <span class="cert-pill">Approved &amp; Issued: ${learner.certificateDate || new Date().toLocaleDateString()}</span>
            <span class="cert-pill">Verification ID: ${learner.certificateId || 'LLLA-IL21'}</span>
          </div>

          <div class="cert-sign-grid">
            <div>
              <div style="font-weight:700;color:#0f766e;font-size:0.95rem;">ADMIN APPROVED</div>
              <div class="sig-line">Approval Status: ${learner.status.toUpperCase()}</div>
            </div>
            <div>
              <div class="online-signature-script">${sigText}</div>
              <div class="sig-line"><strong>${sigName}</strong><br/>${sigTitle} (Online Signature)</div>
            </div>
          </div>
        </div>
      `;
    }

    function renderAdminPortal() {
      const lockedBox = document.getElementById('adminLockedNotice');
      const dashBox = document.getElementById('adminDashboard');
      if (!state.isAdminAuthenticated) {
        lockedBox?.classList.remove('hidden');
        dashBox?.classList.add('hidden');
        return;
      }

      lockedBox?.classList.add('hidden');
      dashBox?.classList.remove('hidden');

      const nameInput = document.getElementById('adminSignatoryNameInput');
      const sigInput = document.getElementById('adminOnlineSignatureInput');
      const titleInput = document.getElementById('adminSignatoryTitleInput');
      if (nameInput) nameInput.value = state.adminSignatoryName || '';
      if (sigInput) sigInput.value = state.adminOnlineSignature || '';
      if (titleInput) titleInput.value = state.adminSignatoryTitle || '';

      const tbody = document.getElementById('adminLearnersTbody');
      if (!tbody) return;

      if (!state.learners.length) {
        tbody.innerHTML = `<tr><td colspan="6">No registered learners yet.</td></tr>`;
        return;
      }

      tbody.innerHTML = state.learners.map((l, idx) => {
        const pct = calcOverallCompletionPercent(l.units || makeDefaultUnitsMap());
        const certLabel = l.certificateIssued
          ? `Approved & Signed (${l.certificateId})`
          : 'Not Issued';
        return `
          <tr>
            <td><strong>${l.name}</strong><br/><span style="color:var(--muted);font-size:0.85rem;">${l.email}</span></td>
            <td>${l.role}<br/><span style="color:var(--muted);font-size:0.85rem;">${l.school}</span></td>
            <td><span class="badge ${l.status === 'approved' ? 'done' : ''}">${l.status.toUpperCase()}</span></td>
            <td>${pct}%</td>
            <td>${certLabel}</td>
            <td>
              <div class="input-group" style="flex-wrap:wrap;">
                <button type="button" class="btn success" onclick="adminSetStatus(${idx}, 'approved')">Approve</button>
                <button type="button" class="btn secondary" onclick="adminSetStatus(${idx}, 'rejected')">Reject</button>
                <button type="button" class="btn accent" onclick="adminIssueCert(${idx})">${l.certificateIssued ? 'Re-Sign Cert' : 'Approve & Sign Cert'}</button>
                <button type="button" class="btn danger" onclick="adminDeleteLearner(${idx})">Remove</button>
              </div>
            </td>
          </tr>
        `;
      }).join('');
    }

    window.adminSetStatus = function(idx, status) {
      if (!state.learners[idx]) return;
      state.learners[idx].status = status;
      saveState();
      renderAdminPortal();
      showBanner(`Updated ${state.learners[idx].name} to ${status.toUpperCase()}.`, 'success');
    };

    window.adminIssueCert = function(idx) {
      const learner = state.learners[idx];
      if (!learner) return;
      const sigName = (document.getElementById('adminSignatoryNameInput')?.value || state.adminSignatoryName || 'Academic Dean').trim();
      const sigText = (document.getElementById('adminOnlineSignatureInput')?.value || state.adminOnlineSignature || sigName).trim();
      const sigTitle = (document.getElementById('adminSignatoryTitleInput')?.value || state.adminSignatoryTitle || 'Long Life Learning Academy').trim();

      state.adminSignatoryName = sigName;
      state.adminOnlineSignature = sigText;
      state.adminSignatoryTitle = sigTitle;

      learner.status = 'approved';
      learner.certificateIssued = true;
      learner.certificateDate = new Date().toLocaleDateString();
      learner.certificateId = learner.certificateId || `LLLA-${Math.floor(100000 + Math.random() * 900000)}`;
      learner.signedByName = sigName;
      learner.signedBySignature = sigText;
      learner.signedByTitle = sigTitle;

      saveState();
      renderAdminPortal();
      renderCertificateView();
      showBanner(`Certificate approved and signed for ${learner.name} by ${sigName} (${learner.certificateId}).`, 'success');
    };

    window.adminDeleteLearner = function(idx) {
      const learner = state.learners[idx];
      if (!learner) return;
      if (state.currentUserEmail && state.currentUserEmail.toLowerCase() === learner.email.toLowerCase()) {
        state.currentUserEmail = null;
      }
      state.learners.splice(idx, 1);
      saveState();
      renderAdminPortal();
      showBanner(`Removed learner record for ${learner.name}.`, 'info');
    };

    function setActiveView(viewName) {
      if (viewName === 'course') {
        const learner = getCurrentLearner();
        const canAccess = (learner && learner.status === 'approved') || state.readOnlyPreview;
        if (!canAccess) {
          state.view = 'auth';
          showBanner('Please sign in with an approved account or select Read-Only Preview to open course modules.', 'warn');
        } else {
          state.view = 'course';
        }
      } else {
        state.view = viewName;
      }

      ['auth', 'course', 'certificate', 'admin'].forEach((v) => {
        document.getElementById(`view-${v}`)?.classList.toggle('hidden', state.view !== v);
      });

      if (state.view === 'course') {
        const unitSelect = document.getElementById('unitSelect');
        if (unitSelect) unitSelect.value = state.activeUnit;
        renderNav(document.getElementById('sectionSearchInput')?.value || '');
        renderSectionContent();
      } else if (state.view === 'certificate') {
        renderCertificateView();
      } else if (state.view === 'admin') {
        renderAdminPortal();
      }
      saveState();
    }

    document.addEventListener('DOMContentLoaded', () => {
      loadState();
      updateHeaderSummary();
      setActiveView(state.view);

      document.querySelectorAll('[data-view]').forEach((btn) => {
        btn.addEventListener('click', () => setActiveView(btn.dataset.view));
      });

      document.getElementById('registerForm')?.addEventListener('submit', (e) => {
        e.preventDefault();
        const name = (document.getElementById('regName')?.value || '').trim();
        const email = (document.getElementById('regEmail')?.value || '').trim().toLowerCase();
        const role = (document.getElementById('regRole')?.value || '').trim();
        const school = (document.getElementById('regSchool')?.value || '').trim();
        const pin = (document.getElementById('regPin')?.value || '').trim();

        if (!name || !email || !role || !school || !pin) {
          showBanner('Please complete all registration fields.', 'error');
          return;
        }

        const existingIdx = state.learners.findIndex((l) => l.email.toLowerCase() === email);
        const record = {
          name,
          email,
          role,
          school,
          pin,
          status: existingIdx >= 0 ? state.learners[existingIdx].status : 'pending',
          units: existingIdx >= 0 ? state.learners[existingIdx].units : makeDefaultUnitsMap(),
          certificateIssued: existingIdx >= 0 ? state.learners[existingIdx].certificateIssued : false,
          certificateId: existingIdx >= 0 ? state.learners[existingIdx].certificateId : null,
          certificateDate: existingIdx >= 0 ? state.learners[existingIdx].certificateDate : null
        };

        if (existingIdx >= 0) state.learners[existingIdx] = record;
        else state.learners.push(record);

        state.currentUserEmail = email;
        state.readOnlyPreview = false;
        e.target.reset();
        saveState();
        showBanner(`Registration saved for ${name}. Status: ${record.status.toUpperCase()}.`, 'success');
      });

      document.getElementById('loginForm')?.addEventListener('submit', (e) => {
        e.preventDefault();
        const email = document.getElementById('loginEmail').value.trim().toLowerCase();
        const pin = document.getElementById('loginPin').value.trim();
        const learner = state.learners.find((l) => l.email === email && l.pin === pin);
        if (!learner) {
          showBanner('Invalid email address or PIN. Check your credentials or register first.', 'error');
          return;
        }

        state.currentUserEmail = learner.email;
        state.readOnlyPreview = false;
        e.target.reset();
        saveState();
        if (learner.status === 'approved') {
          setActiveView('course');
          showBanner(`Welcome back, ${learner.name}. Your Units 1–4 progress is ready.`, 'success');
        } else {
          setActiveView('auth');
          showBanner(`Signed in as ${learner.name}. Current enrollment status: ${learner.status.toUpperCase()}.`, 'warn');
        }
      });

      document.getElementById('guestPreviewBtn')?.addEventListener('click', () => {
        state.readOnlyPreview = true;
        saveState();
        setActiveView('course');
        showBanner('Opened Read-Only Syllabus Preview for Units 1–4.', 'info');
      });

      document.getElementById('signOutBtn')?.addEventListener('click', () => {
        state.currentUserEmail = null;
        state.readOnlyPreview = false;
        saveState();
        setActiveView('auth');
        showBanner('Signed out of learner session.', 'info');
      });

      // Admin Login Form & Passcode Reveal Toggle
      const adminPinInput = document.getElementById('adminPinInput');
      const toggleAdminPinBtn = document.getElementById('toggleAdminPinVisibilityBtn');
      if (toggleAdminPinBtn && adminPinInput) {
        toggleAdminPinBtn.addEventListener('click', () => {
          const isPassword = adminPinInput.type === 'password';
          adminPinInput.type = isPassword ? 'text' : 'password';
          toggleAdminPinBtn.textContent = isPassword ? 'Hide' : 'Show';
        });
      }

      document.getElementById('adminLoginForm')?.addEventListener('submit', (e) => {
        e.preventDefault();
        const enteredPin = String(adminPinInput?.value || '').trim();
        const expectedPin = String(state.adminPin || DEFAULT_ADMIN_PIN);
        if (!enteredPin || enteredPin !== expectedPin) {
          showBanner('Incorrect administrator passcode. Please try again.', 'error');
          return;
        }

        state.isAdminAuthenticated = true;
        if (adminPinInput) {
          adminPinInput.value = '';
        }
        saveState();
        setActiveView('admin');
        showBanner('Administrator portal unlocked.', 'success');
      });

      document.getElementById('saveAdminSignatoryBtn')?.addEventListener('click', () => {
        state.adminSignatoryName = (document.getElementById('adminSignatoryNameInput')?.value || 'Academic Dean').trim();
        state.adminOnlineSignature = (document.getElementById('adminOnlineSignatureInput')?.value || state.adminSignatoryName).trim();
        state.adminSignatoryTitle = (document.getElementById('adminSignatoryTitleInput')?.value || 'Long Life Learning Academy').trim();
        saveState();
        renderCertificateView();
        showBanner('Saved administrator online signature and signatory settings.', 'success');
      });

      document.getElementById('lockAdminBtn')?.addEventListener('click', () => {
        state.isAdminAuthenticated = false;
        saveState();
        renderAdminPortal();
        showBanner('Administrator portal locked.', 'info');
      });

      document.getElementById('unitSelect')?.addEventListener('change', (e) => {
        state.activeUnit = e.target.value;
        state.activeSection = 'A';
        saveState();
        renderNav(document.getElementById('sectionSearchInput')?.value || '');
        renderSectionContent();
      });

      document.getElementById('sectionSearchInput')?.addEventListener('input', (e) => {
        renderNav(e.target.value);
      });

      document.getElementById('markSectionBtn')?.addEventListener('click', () => {
        const unitObj = getActiveUnitObj();
        const unitsMap = getActiveUnitsMap();
        unitsMap[unitObj.id] = unitsMap[unitObj.id] || { completedSections: [] };
        const list = unitsMap[unitObj.id].completedSections;
        const idx = list.indexOf(state.activeSection);
        if (idx >= 0) list.splice(idx, 1);
        else list.push(state.activeSection);
        saveState();
        renderNav(document.getElementById('sectionSearchInput')?.value || '');
        renderSectionContent();
      });

      document.getElementById('prevSectionBtn')?.addEventListener('click', () => {
        const idx = SECTION_LETTERS.findIndex(([c]) => c === state.activeSection);
        if (idx > 0) selectSection(SECTION_LETTERS[idx - 1][0]);
      });

      document.getElementById('nextSectionBtn')?.addEventListener('click', () => {
        const idx = SECTION_LETTERS.findIndex(([c]) => c === state.activeSection);
        if (idx < SECTION_LETTERS.length - 1) selectSection(SECTION_LETTERS[idx + 1][0]);
      });

      document.getElementById('dismissBannerBtn')?.addEventListener('click', () => {
        const banner = document.getElementById('statusBanner');
        if (banner) banner.classList.add('hidden');
      });

      document.getElementById('resetProgressBtn')?.addEventListener('click', () => {
        const learner = getCurrentLearner();
        if (learner) learner.units = makeDefaultUnitsMap();
        else state.guestUnits = makeDefaultUnitsMap();
        saveState();
        renderNav(document.getElementById('sectionSearchInput')?.value || '');
        renderSectionContent();
        showBanner('Reset Units 1–4 progress for the current session.', 'info');
      });

      document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') {
          document.getElementById('statusBanner')?.classList.add('hidden');
        } else if (e.altKey && (e.key === 'ArrowLeft' || e.key === 'ArrowRight')) {
          const idx = SECTION_LETTERS.findIndex(([c]) => c === state.activeSection);
          const nextIdx = e.key === 'ArrowRight' ? idx + 1 : idx - 1;
          if (nextIdx >= 0 && nextIdx < SECTION_LETTERS.length) {
            e.preventDefault();
            selectSection(SECTION_LETTERS[nextIdx][0]);
          }
        }
      });
    });
  </script>
</body>
</html>
