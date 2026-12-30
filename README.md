<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>המקרר החכם: משימת הקבצים בפייתון</title>
  <style>
    :root {
      --bg: #f1f5f9;
      --surface: #ffffff;
      --surface-soft: #f8fafc;
      --ink: #0f172a;
      --muted: #475569;
      --line: #cbd5e1;
      --teal: #0284c7;
      --teal-soft: #e0f2fe;
      --indigo: #4f46e5;
      --indigo-soft: #eef2ff;
      --ok: #059669;
      --ok-soft: #ecfdf5;
      --bad: #dc2626;
      --bad-soft: #fef2f2;
      --warn: #d97706;
      --warn-soft: #fffbeb;
      --code-bg: #0f172a;
      --code-ink: #f8fafc;
      --radius-lg: 20px;
      --radius-md: 14px;
      --shadow: 0 12px 30px rgba(15, 23, 42, 0.08);
      --font-scale: 1;
      --font-ui: Arial, "Helvetica Neue", sans-serif;
      --font-code: Consolas, "Courier New", monospace;
    }

    html[data-fsize="large"] { --font-scale: 1.15; }
    html[data-fsize="huge"]  { --font-scale: 1.3; }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      padding: 18px 14px 64px;
      font-family: var(--font-ui);
      font-size: calc(18px * var(--font-scale));
      line-height: 1.58;
      color: var(--ink);
      background:
        radial-gradient(circle at 12% 0%, rgba(2, 132, 199, 0.14), transparent 42%),
        radial-gradient(circle at 90% 100%, rgba(79, 70, 229, 0.13), transparent 44%),
        var(--bg);
      min-height: 100vh;
    }

    .app {
      max-width: 1080px;
      margin: 0 auto;
    }

    /* Isolated LTR code */
    code, pre, .ltr-code {
      direction: ltr;
      unicode-bidi: isolate;
      font-family: var(--font-code);
    }

    code {
      background: #e2e8f0;
      color: #0f172a;
      padding: 1px 6px;
      border-radius: 6px;
      font-size: 0.9em;
    }

    pre {
      margin: 0;
      background: var(--code-bg);
      color: var(--code-ink);
      padding: 16px 18px;
      border-radius: var(--radius-md);
      overflow-x: auto;
      line-height: 1.62;
      font-size: 0.9em;
    }

    /* Top bar */
    .topbar {
      background: var(--surface);
      border: 1.5px solid var(--line);
      border-radius: var(--radius-lg);
      padding: 16px 20px;
      box-shadow: var(--shadow);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 14px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-icon {
      width: 52px;
      height: 52px;
      border-radius: 15px;
      background: linear-gradient(135deg, var(--teal), var(--indigo));
      color: #fff;
      display: grid;
      place-items: center;
      font-size: 1.6rem;
      flex-shrink: 0;
    }

    .brand h1 {
      margin: 0;
      font-family: var(--font-ui);
      font-size: 1.38em;
      font-weight: 700;
    }

    .brand p {
      margin: 2px 0 0;
      color: var(--muted);
      font-size: 0.88em;
    }

    .top-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .btn {
      font-family: var(--font-ui);
      font-size: 0.92em;
      font-weight: 700;
      border: 1.5px solid transparent;
    .team-score {
      font-family: var(--font-ui);
      font-size: 2.1em;
      font-weight: 700;
      color: var(--teal);
      line-height: 1;
    }

    .feedback-box.bad {
      background: var(--bad-soft);
      border-color: var(--bad);
      color: #991b1b;
    }

    .feedback-box.ok {
      background: var(--ok-soft);
      border-color: var(--ok);
      color: #065f46;
    }

    /* Matching rows */
    .match-row {
      display: grid;
      grid-template-columns: 180px 1fr;
      gap: 10px;
      align-items: center;
      margin-bottom: 10px;
    }

    /* Simulator */
    .sim-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 14px;
      margin-top: 14px;
    }

    .sim-panel {
      background: var(--surface-soft);
      border: 1.5px solid var(--line);
      border-radius: var(--radius-md);
      padding: 14px;
    }

    .file-tabs {
      display: flex;
    .round-pill {
      flex: 0 0 auto;
      border: 1.5px solid var(--line);
      background: var(--surface);
      color: var(--ink);
      border-radius: 999px;
      padding: 8px 14px;
      font-family: var(--font-ui);
      font-size: 0.88em;
      font-weight: 700;
      cursor: pointer;
    }
    .round-tag {
      display: inline-block;
      background: var(--teal-soft);
      color: var(--teal);
      font-family: var(--font-ui);
      font-weight: 700;
      font-size: 0.86em;
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 8px;
    }

    .stage-title {
      margin: 0 0 8px;
      font-family: var(--font-ui);
      font-size: 1.48em;
      font-weight: 700;
    }

    /* Podium & Leaderboard */
    .prize-banner {
      background: linear-gradient(135deg, var(--teal-soft), var(--indigo-soft));
      border: 2px solid var(--indigo);
      border-radius: var(--radius-lg);
      padding: 20px;
      text-align: center;
      margin-bottom: 16px;
    }

    .lb-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 14px;
      border-radius: 12px;
      border: 1.5px solid var(--line);
      background: var(--surface-soft);
      margin-bottom: 8px;
    }

    .lb-row.first {
      background: linear-gradient(90deg, var(--teal-soft), var(--indigo-soft));
      border-color: var(--teal);
    }

    .code-box {
      background: var(--surface-soft);
      border: 2px dashed var(--teal);
      border-radius: var(--radius-md);
      padding: 14px;
      margin: 14px 0;
    }

    .code-value {
      background: #fff;
      border: 1.5px solid var(--line);
      border-radius: 10px;
      padding: 10px 12px;
      margin: 8px 0;
      word-break: break-all;
      font-weight: 700;
      color: var(--indigo);
    }

    /* Instructor drawer */
    .teacher-drawer {
      display: none;
      margin-top: 16px;
      background: var(--warn-soft);
      border: 2px solid var(--warn);
      border-radius: var(--radius-lg);
      padding: 18px;
    }

    .teacher-drawer.open { display: block; }

    .footer-actions {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 10px;
      margin-top: 20px;
      padding-top: 14px;
      border-top: 1.5px solid var(--line);
    }

    .toast {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%) translateY(90px);
      background: var(--ink);
      color: #fff;
      padding: 10px 18px;
      border-radius: 999px;
      font-weight: 700;
      z-index: 9999;
      transition: transform 0.22s ease;
    }

    .toast.show { transform: translateX(-50%) translateY(0); }

    #confetti-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 9990;
    }

    .hidden { display: none !important; }
  </style>
</head>
<body>
  <canvas id="confetti-canvas"></canvas>

  <div class="app">
    <header class="topbar">
      <div class="brand">
        <div class="brand-icon">🧊</div>
        <div>
          <h1>המקרר החכם: משימת הקבצים בפייתון</h1>
          <p>משחק כיתתי עצמאי לקבוצות (עד 4 חברים) • נעילה קפדנית אחרי טעות • פודיום ופרס</p>
        </div>
      </div>
      <div class="top-actions">
        <button type="button" class="btn btn-ghost btn-sm" id="btn-sound">🔊 צלילים: פעיל</button>
        <button type="button" class="btn btn-indigo btn-sm" id="btn-podium-top">🏆 טבלת מובילים</button>
        <button type="button" class="btn btn-warn btn-sm" id="btn-instructor">👩‍🏫 מדריכה</button>
      </div>
    </header>

    <section class="group-bar" id="group-bar">
      <div id="group-status">ממתין להרשמת קבוצה...</div>
      <div style="display:flex; gap:8px; flex-wrap:wrap;">
        <button type="button" class="btn btn-ghost btn-sm" id="btn-edit-team">✏️ החלף שם קבוצה</button>
        <button type="button" class="btn btn-ghost btn-sm" id="btn-copy-link">🔗 העתק קישור לקבוצה</button>
      </div>
    </section>

    <!-- Entry Screen -->
    <section class="join-card" id="join-screen">
      <div style="font-size:2.6rem;">🧊🏆</div>
      <h2 style="margin:6px 0;">הרשמת קבוצה למשחק</h2>
      <p style="margin:0; color:var(--muted);">
        כל קבוצה פותחת את הקישור בנפרד, רושמת את שם הקבוצה ומשחקת באופן עצמאי. בסוף המשחק, הקבוצה עם הכי הרבה נקודות זוכה בפרס!
      </p>
      <div class="join-form">
        <div>
          <label class="field-label" for="team-name-input">שם הקבוצה (חובה)</label>
          <input type="text" id="team-name-input" class="input-control" placeholder="למשל: שומרי הקבצים" maxlength="32">
        </div>
        <div>
          <label class="field-label">שמות חברי הקבוצה (אופציונלי — עד 4)</label>
          <div class="members-grid">
            <input type="text" class="input-control member-input" placeholder="חבר/ת צוות 1">
            <input type="text" class="input-control member-input" placeholder="חבר/ת צוות 2">
            <input type="text" class="input-control member-input" placeholder="חבר/ת צוות 3">
            <input type="text" class="input-control member-input" placeholder="חבר/ת צוות 4">
          </div>
        </div>
        <button type="button" class="btn btn-primary" id="btn-start-group" style="justify-content:center; padding:12px;">
          🚀 התחילו משחק עצמאי
        </button>
      </div>
    </section>

    <!-- Game View -->
    <section id="game-shell" class="hidden">
      <div class="scoreboard">
        <div class="team-card">
          <div>
            <div id="hud-team-name" style="font-size:1.2em; font-weight:800;">הקבוצה שלי</div>
            <div id="hud-members" style="color:var(--muted); font-size:0.88em;"></div>
          </div>
          <div class="team-score" id="hud-score">0</div>
        </div>
        <div class="progress-box">
          <div id="hud-round-label" style="font-weight:800;">סבב 1 מתוך 7</div>
          <div id="hud-streak" style="color:var(--indigo); font-size:0.88em; font-weight:700;">רצף: 0</div>
        </div>
      </div>

      <nav class="rounds-bar" id="rounds-bar" aria-label="סבבי המשחק"></nav>
      <main class="stage" id="stage"></main>
    </section>

    <!-- Instructor Drawer -->
    <section class="teacher-drawer" id="teacher-drawer" aria-label="מגירת מדריכה">
      <strong>👩‍🏫 מגירת מדריכה — איסוף תוצאות, ייצוא ותצוגה</strong>
      <p id="teacher-note" style="margin:6px 0 10px; color:var(--ink);"></p>

      <div style="display:flex; flex-wrap:wrap; gap:8px; align-items:center; margin-bottom:12px;">
        <strong style="font-size:0.9em;">גודל גופן למקרן:</strong>
        <button type="button" class="btn btn-ghost btn-sm fsize-btn" data-size="normal">רגיל</button>
        <button type="button" class="btn btn-ghost btn-sm fsize-btn" data-size="large">גדול</button>
        <button type="button" class="btn btn-ghost btn-sm fsize-btn" data-size="huge">ענק</button>
      </div>

      <div style="background:#fff; border:1.5px solid var(--line); border-radius:12px; padding:12px; margin-bottom:10px;">
        <strong style="display:block; margin-bottom:6px;">📥 ייבוא ידני של קוד תוצאה מקבוצה:</strong>
        <div style="display:flex; gap:8px; flex-wrap:wrap;">
          <input type="text" id="import-code-input" class="input-control" style="flex:1; min-width:220px;" placeholder="FRIDGE:...">
          <button type="button" class="btn btn-primary btn-sm" id="btn-import-code">הוסף לטבלה</button>
          <button type="button" class="btn btn-ghost btn-sm" id="btn-export-csv">📄 ייצוא CSV</button>
          <button type="button" class="btn btn-ghost btn-sm" id="btn-clear-lb">🗑️ נקה טבלה</button>
        </div>
      </div>

      <div style="display:flex; gap:8px; flex-wrap:wrap;">
        <button type="button" class="btn btn-indigo btn-sm" id="btn-open-podium-drawer">🏆 פתח פודיום ופרס</button>
      </div>
    </section>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    (function () {
      const LB_STORAGE_KEY = "smart_fridge_class_lb_v1";
      const bc = typeof BroadcastChannel !== "undefined" ? new BroadcastChannel("smart_fridge_lb_channel") : null;

      const ROUNDS_META = [
        "1. חימום קל",
        "2. open ו-mode",
        "3. close מול with",
        "4. כתיבה write()",
        "5. התאמת קריאה",
        "6. סימולטור חי",
        "7. אתגר מסכם"
      ];

      const TEACHER_NOTES = [
        "חימום קצר: ודאו שכולם מבינים שמשתנים נמחקים ושקובץ טקסט שומר מידע.",
        "הדגישו ש-'r' מחזיר שגיאה אם הקובץ חסר, ואילו 'w' יוצר קובץ חדש (או דורס קיים).",
        "משל המקרר: with open סוגר את הקובץ אוטומטית גם אם יש שגיאה באמצע.",
        "write() לא מוסיף ירידת שורה לבד — חייבים להוסיף \\n.",
        "שימו לב להבדל בין readline() (שורה אחת) ל-readlines() (רשימת שורות).",
        "בסימולטור: תנו להם לראות את ההבדל בין print(line) ל-print(line, end='').",
        "שאלת סיכום על read(3) והתנהגות הקריאה בקבצים."
      ];

      const MCQ_ROUNDS = {
        0: {
          tag: "סבב 1 • חימום קל",
          title: "שאלות חימום מהירות",
          subtitle: "לכל שאלה יש ניסיון אחד בלבד — טעות ננעלת באדום עם הסבר.",
          questions: [
            {
              id: "w1",
              prompt: "מה קורה למידע שנשמר במשתנה רגיל בפייתון אחרי שסוגרים את התוכנית?",
              points: 10,
              correct: 1,
              options: [
                { text: "הוא נשמר לנצח בקובץ במחשב", why: "משתנה חי בזיכרון הזמני (RAM) ולא נשמר לדיסק." },
                { text: "הוא נמחק מזיכרון התוכנית", why: "נכון! כדי לשמור מידע לאורך זמן כותבים לקובץ." },
                { text: "הוא נשלח אוטומטית לאימייל", why: "פייתון לא שולחת משתנים לשום מקום מעצמה." }
              ]
            },
            {
              id: "w2",
              prompt: "איזו סיומת מתאימה לקובץ טקסט פשוט?",
              points: 10,
              correct: 0,
              options: [
                { text: ".txt", why: "נכון! קובצי טקסט פשוטים מסתיימים לרוב ב-.txt." },
                { text: ".mp3", why: "זו סיומת של קובץ שמע, לא קובץ טקסט." },
                { text: ".png", why: "זו סיומת של תמונה, לא קובץ טקסט." }
              ]
            }
          ]
        },
        2: {
          tag: "סבב 3 • סגירה בטוחה",
          title: "close() מול with open()",
          subtitle: "בחרו את התשובה הנכונה — תשובה שגויה ננעלת מיד.",
          questions: [
            {
              id: "c1",
              prompt: "למה עדיף להשתמש ב-<code>with open(...) as f:</code> על פני <code>f.close()</code> ידני?",
              points: 15,
              correct: 2,
              options: [
                { text: "כי with מוחק את הקובץ בסיום", why: "with לא מוחק את הקובץ, אלא סוגר אותו בבטחה." },
                { text: "כי with עובד רק עם קבצי תמונה", why: "with מתאים לקבצי טקסט ועוד סוגי משאבים." },
                { text: "כי הוא סוגר את הקובץ אוטומטית בסוף הבלוק", why: "נכון! גם אם מתרחשת שגיאה, הקובץ ייסגר." }
              ]
            }
          ]
        },
        3: {
          tag: "סבב 4 • כתיבה לקובץ",
          title: "כתיבה עם write() ו-\\n",
          subtitle: "מה יקרה בהרצת הקוד הבא?",
          code: `with open("cities.txt", "w") as f:\n    f.write("Tel Aviv")\n    f.write("Haifa")`,
          questions: [
            {
              id: "wr1",
              prompt: "איך ייראה התוכן בתוך <code>cities.txt</code>?",
              points: 15,
              correct: 0,
              options: [
                { text: "Tel AvivHaifa (בשורה אחת מחוברת)", why: "נכון! write() לא מוסיף \\n אוטומטית." },
                { text: "כל עיר בשורה נפרדת", why: "ללא \\n או כתיבת שורה חדשה, הטקסט יתחבר." },
                { text: "שגיאת תחביר בזמן ריצה", why: "הקוד תקין תחבירית וירוץ." }
              ]
            }
          ]
        },
        6: {
          tag: "סבב 7 • אתגר מסכם",
          title: "קריאה מוגבלת עם read(3)",
          subtitle: "שאלה מסכמת לפני קבלת קוד התוצאה.",
          code: `with open("words.txt", "r") as f:\n    part = f.read(3)`,
          questions: [
            {
              id: "f1",
              prompt: "מה מחזירה הפקודה <code>f.read(3)</code>?",
              points: 20,
              correct: 1,
              options: [
                { text: "3 שורות מהקובץ", why: "read(3) סופר תווים, לא שורות." },
                { text: "מחרוזת של 3 התווים הראשונים", why: "נכון! המספר ב-read(n) מגביל את מספר התווים." },
                { text: "רשימה באורך 3", why: "readlines() מחזיר רשימה, לא read(3)." }
              ]
            }
          ]
        }
      };

      const state = {
        joined: false,
        sound: true,
        round: 0,
        team: { name: "הקבוצה שלי", members: [], score: 0, streak: 0 },
        completed: [false, false, false, false, false, false, false],
        lockedMcq: {}, // { [qId]: { picked: number, isCorrect: boolean } }
        r1Match: { m0: "", m1: "" },
        r1Locked: false,
        r4Match: { m0: "", m1: "", m2: "", m3: "" },
        r4Locked: false,
        activeFile: "cities.txt",
        files: {
          "cities.txt": "Tel Aviv\nHaifa\n",
          "words.txt": "python\nfile\nloop\n",
          "students.txt": ""
        },
        consoleLog: ">>> Ready. Test write(), read(), \\n and print(line, end='')\n",
        simChecks: { wroteLine: false, sawBug: false, fixedEnd: false },
        simLocked: false,
        leaderboard: []
      };

      // Audio chimes
      let audioCtx = null;
      function playChime(type) {
        if (!state.sound) return;
        try {
          audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.type = type === "ok" ? "triangle" : "sawtooth";
          osc.frequency.value = type === "ok" ? 660 : 210;
          gain.gain.setValueAtTime(0.08, audioCtx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.25);
          osc.start();
          osc.stop(audioCtx.currentTime + 0.26);
        } catch (e) {}
      }

      function toast(msg) {
        const el = document.getElementById("toast");
        el.textContent = msg;
        el.classList.add("show");
        clearTimeout(toast._t);
        toast._t = setTimeout(() => el.classList.remove("show"), 2400);
      }

      function escapeHtml(str) {
        return String(str)
          .replace(/&/g, "&amp;")
          .replace(/</g, "&lt;")
          .replace(/>/g, "&gt;")
          .replace(/"/g, "&quot;");
      }

      // Leaderboard sync
      function loadLeaderboard() {
        try {
          const raw = localStorage.getItem(LB_STORAGE_KEY);
          state.leaderboard = raw ? JSON.parse(raw) : [];
        } catch (e) {
          state.leaderboard = [];
        }
      }

      function syncLeaderboard() {
        const cleanName = state.team.name.trim() || "הקבוצה שלי";
        const entry = {
          name: cleanName,
          members: state.team.members,
          score: state.team.score,
          updatedAt: Date.now()
        };
        const idx = state.leaderboard.findIndex((x) => x.name === cleanName);
        if (idx >= 0) state.leaderboard[idx] = entry;
        else state.leaderboard.push(entry);

        try { localStorage.setItem(LB_STORAGE_KEY, JSON.stringify(state.leaderboard)); } catch (e) {}
        if (bc) bc.postMessage({ type: "LB_UPDATE", leaderboard: state.leaderboard });
      }

      if (bc) {
        bc.onmessage = (ev) => {
          if (ev.data && ev.data.type === "LB_UPDATE" && Array.isArray(ev.data.leaderboard)) {
            state.leaderboard = ev.data.leaderboard;
            if (state.round === 7) renderStage();
          }
        };
      }

      function encodeResult() {
        const payload = JSON.stringify({
          n: state.team.name,
          m: state.team.members,
          s: state.team.score
        });
        return "FRIDGE:" + btoa(unescape(encodeURIComponent(payload)));
      }

      function decodeResult(code) {
        const trimmed = (code || "").trim();
        if (!trimmed.startsWith("FRIDGE:")) throw new Error("bad");
        const parsed = JSON.parse(decodeURIComponent(escape(atob(trimmed.slice(7)))));
        return {
          name: String(parsed.n || "קבוצה").trim(),
          members: Array.isArray(parsed.m) ? parsed.m.slice(0, 4) : [],
          score: Number(parsed.s) || 0
        };
      }

      function copyText(text, successMsg) {
        const ta = document.createElement("textarea");
        ta.value = text;
        document.body.appendChild(ta);
        ta.select();
        document.execCommand("copy");
        document.body.removeChild(ta);
        toast(successMsg);
      }

      // Confetti
      const canvas = document.getElementById("confetti-canvas");
      const ctx = canvas.getContext("2d");
      let particles = [];
      let rafId = null;

      function resizeCanvas() {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
      }
      window.addEventListener("resize", resizeCanvas);
      resizeCanvas();

      function launchConfetti() {
        const colors = ["#0284c7", "#4f46e5", "#059669", "#38bdf8", "#d97706"];
        for (let i = 0; i < 110; i++) {
          particles.push({
            x: Math.random() * canvas.width,
            y: -20 - Math.random() * 120,
            w: 7 + Math.random() * 7,
            h: 5 + Math.random() * 7,
            color: colors[Math.floor(Math.random() * colors.length)],
            vx: (Math.random() - 0.5) * 4,
            vy: 2.5 + Math.random() * 4.5,
            rot: Math.random() * Math.PI * 2,
            vr: (Math.random() - 0.5) * 0.2
          });
        }
        if (!rafId) tickConfetti();
      }

      function tickConfetti() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        particles.forEach((p) => {
          p.x += p.vx;
          p.y += p.vy;
          p.rot += p.vr;
          ctx.save();
          ctx.translate(p.x, p.y);
          ctx.rotate(p.rot);
          ctx.fillStyle = p.color;
          ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
          ctx.restore();
        });
        particles = particles.filter((p) => p.y < canvas.height + 30);
        if (particles.length) rafId = requestAnimationFrame(tickConfetti);
        else { ctx.clearRect(0, 0, canvas.width, canvas.height); rafId = null; }
      }

      // HUD & Navigation
      function updateShell() {
        document.getElementById("group-status").textContent = state.joined
          ? `קבוצה פעילה: ${state.team.name} • ${state.team.score} נק׳`
          : "ממתין להרשמת קבוצה...";

        document.getElementById("hud-team-name").textContent = `🧊 ${state.team.name}`;
        document.getElementById("hud-members").textContent = state.team.members.length
          ? `חברי הקבוצה: ${state.team.members.join(", ")}`
          : "משחק עצמאי ללא הגבלת חברים";
        document.getElementById("hud-score").textContent = state.team.score;
        document.getElementById("hud-streak").textContent = `רצף: ${state.team.streak}`;
        document.getElementById("hud-round-label").textContent = state.round < 7
          ? `סבב ${state.round + 1} מתוך 7`
          : "פודיום וטבלת מובילים";

        document.getElementById("teacher-note").textContent =
          TEACHER_NOTES[Math.min(state.round, TEACHER_NOTES.length - 1)];

        const nav = document.getElementById("rounds-bar");
        nav.innerHTML = ROUNDS_META.map((label, idx) => {
          const cls = [
            "round-pill",
            state.round === idx ? "active" : "",
            state.completed[idx] ? "done" : ""
          ].filter(Boolean).join(" ");
          return `<button type="button" class="${cls}" data-r="${idx}">${label}</button>`;
        }).join("");

        nav.querySelectorAll(".round-pill").forEach((btn) => {
          btn.addEventListener("click", () => {
            state.round = Number(btn.dataset.r);
            renderStage();
          });
        });
      }

      function checkRoundCompletion(r) {
        if (r === 1) return state.r1Locked;
        if (r === 4) return state.r4Locked;
        if (r === 5) return state.simLocked;
        const spec = MCQ_ROUNDS[r];
        if (!spec) return false;
        return spec.questions.every((q) => Boolean(state.lockedMcq[q.id]));
      }

      function renderStage() {
        syncLeaderboard();
        updateShell();
        const stage = document.getElementById("stage");

        if (state.round === 7) {
          renderPodium(stage);
          return;
        }

        if (state.round === 1) {
          renderRound1(stage);
          return;
        }

        if (state.round === 4) {
          renderRound4(stage);
          return;
        }

        if (state.round === 5) {
          renderSimulator(stage);
          return;
        }

        const spec = MCQ_ROUNDS[state.round];
        stage.innerHTML = `
          <div class="round-tag">${spec.tag}</div>
          <h2 class="stage-title">${spec.title}</h2>
          <p style="margin:0; color:var(--muted);">${spec.subtitle}</p>
          ${spec.code ? `<div style="margin-top:12px;"><pre>${escapeHtml(spec.code)}</pre></div>` : ""}
          ${spec.questions.map((q) => {
            const locked = state.lockedMcq[q.id];
            return `
              <div class="question-card">
                <div style="font-weight:800;">${q.prompt} <span style="color:var(--teal);">(${q.points} נק׳)</span></div>
                <div class="options-grid">
                  ${q.options.map((opt, idx) => {
                    let cls = "opt-btn";
                    if (locked) {
                      if (idx === locked.picked && !locked.isCorrect) cls += " picked-wrong";
                      if (idx === q.correct) cls += locked.picked === q.correct ? " picked-correct" : " correct-reveal";
                    }
                    return `<button type="button" class="${cls}" ${locked ? "disabled" : ""} data-qid="${q.id}" data-idx="${idx}">${escapeHtml(opt.text)}</button>`;
                  }).join("")}
                </div>
                ${locked ? `
                  <div class="feedback-box ${locked.isCorrect ? "ok" : "bad"}">
                    ${locked.isCorrect
                      ? `✅ תשובה נכונה! התשובה נעולה (+${locked.gained} נק׳).`
                      : `❌ תשובה שגויה — ננעלה באדום ולא ניתן לשנות. הסבר: ${escapeHtml(q.options[locked.picked].why)}`}
                  </div>
                ` : ""}
              </div>
            `;
          }).join("")}
          <div class="footer-actions">
            <button type="button" class="btn btn-ghost" id="btn-prev" ${state.round === 0 ? "disabled" : ""}>← סבב קודם</button>
            <button type="button" class="btn btn-primary" id="btn-next">
              ${state.round === 6 ? "🏆 סיום וקבלת קוד תוצאה" : "סבב הבא →"}
            </button>
          </div>
        `;

        stage.querySelectorAll(".opt-btn").forEach((btn) => {
          btn.addEventListener("click", () => {
            const qId = btn.dataset.qid;
            const idx = Number(btn.dataset.idx);
            const q = spec.questions.find((item) => item.id === qId);
            if (!q || state.lockedMcq[qId]) return;

            const isCorrect = idx === q.correct;
            let gained = 0;
            if (isCorrect) {
              state.team.streak += 1;
              gained = q.points + Math.min((state.team.streak - 1) * 3, 9);
              state.team.score += gained;
              playChime("ok");
            } else {
              state.team.streak = 0;
              playChime("bad");
            }

            state.lockedMcq[qId] = { picked: idx, isCorrect, gained };
            state.completed[state.round] = checkRoundCompletion(state.round);
            renderStage();
          });
        });

        bindNavButtons();
      }

      function renderRound1(stage) {
        const locked = state.r1Locked;
        stage.innerHTML = `
          <div class="round-tag">סבב 2 • open ו-mode</div>
          <h2 class="stage-title">התאמת מצבי הפתיחה ("r" מול "w")</h2>
          <p style="margin:0; color:var(--muted);">בדיקה אחת ננעלת — בחרו בקפידה.</p>
          <div class="question-card">
            <div class="match-row">
              <code>open("data.txt", "r")</code>
              <select class="select-control" id="r1-m0" ${locked ? "disabled" : ""}>
                <option value="">-- בחרו התאמה --</option>
                <option value="err" ${state.r1Match.m0 === "err" ? "selected" : ""}>קריאה בלבד — שגיאה אם הקובץ לא קיים</option>
                <option value="new" ${state.r1Match.m0 === "new" ? "selected" : ""}>כתיבה — יוצר קובץ חדש אם חסר</option>
              </select>
            </div>
            <div class="match-row">
              <code>open("data.txt", "w")</code>
              <select class="select-control" id="r1-m1" ${locked ? "disabled" : ""}>
                <option value="">-- בחרו התאמה --</option>
                <option value="err" ${state.r1Match.m1 === "err" ? "selected" : ""}>קריאה בלבד — שגיאה אם הקובץ לא קיים</option>
                <option value="new" ${state.r1Match.m1 === "new" ? "selected" : ""}>כתיבה — יוצר קובץ חדש אם חסר</option>
              </select>
            </div>
            <button type="button" class="btn btn-primary" id="btn-check-r1" ${locked ? "disabled" : ""}>🔒 נעל ובדוק (20 נק׳)</button>
            ${locked ? `<div class="feedback-box ${state.r1Match.ok ? "ok" : "bad"}">${state.r1Match.msg}</div>` : ""}
          </div>
          <div class="footer-actions">
            <button type="button" class="btn btn-ghost" id="btn-prev">← סבב קודם</button>
            <button type="button" class="btn btn-primary" id="btn-next">סבב הבא →</button>
          </div>
        `;

        if (!locked) {
          document.getElementById("btn-check-r1").addEventListener("click", () => {
            const m0 = document.getElementById("r1-m0").value;
            const m1 = document.getElementById("r1-m1").value;
            if (!m0 || !m1) { toast("בחרו את שני המצבים"); return; }
            const ok = m0 === "err" && m1 === "new";
            state.r1Locked = true;
            state.completed[1] = true;
            if (ok) {
              state.team.streak += 1;
              state.team.score += 20;
              playChime("ok");
              state.r1Match = { m0, m1, ok: true, msg: "✅ מדויק! ננעל (+20 נק׳)." };
            } else {
              state.team.streak = 0;
              playChime("bad");
              state.r1Match = { m0, m1, ok: false, msg: "❌ ננעל: \"r\" מחזיר שגיאה אם הקובץ חסר, ו-\"w\" יוצר קובץ חדש." };
            }
            renderStage();
          });
        }
        bindNavButtons();
      }

      function renderRound4(stage) {
        const locked = state.r4Locked;
        const defs = [
          ["f.read()", "מחזיר את כל תוכן הקובץ כמחרוזת אחת"],
          ["f.read(3)", "מחזיר 3 תווים ראשונים"],
          ["f.readline()", "מחזיר שורה אחת בכל קריאה"],
          ["f.readlines()", "מחזיר רשימה של כל השורות"]
        ];
        stage.innerHTML = `
          <div class="round-tag">סבב 5 • התאמת קריאה</div>
          <h2 class="stage-title">התאימו כל פקודת קריאה לתוצאה שלה</h2>
          <div class="question-card">
            ${defs.map(([cmd], i) => `
              <div class="match-row">
                <code>${cmd}</code>
                <select class="select-control r4-sel" data-i="${i}" ${locked ? "disabled" : ""}>
                  <option value="">-- בחרו --</option>
                  ${defs.map(([, desc], dIdx) => `
                    <option value="${dIdx}" ${state.r4Match["m" + i] === String(dIdx) ? "selected" : ""}>${desc}</option>
                  `).join("")}
                </select>
              </div>
            `).join("")}
            <button type="button" class="btn btn-primary" id="btn-check-r4" ${locked ? "disabled" : ""}>🔒 נעל ובדוק (20 נק׳)</button>
            ${locked ? `<div class="feedback-box ${state.r4Match.ok ? "ok" : "bad"}">${state.r4Match.msg}</div>` : ""}
          </div>
          <div class="footer-actions">
            <button type="button" class="btn btn-ghost" id="btn-prev">← סבב קודם</button>
            <button type="button" class="btn btn-primary" id="btn-next">סבב הבא →</button>
          </div>
        `;

        if (!locked) {
          document.getElementById("btn-check-r4").addEventListener("click", () => {
            const vals = Array.from(document.querySelectorAll(".r4-sel")).map((s) => s.value);
            if (vals.some((v) => v === "")) { toast("השלימו את כל 4 ההתאמות"); return; }
            const ok = vals[0] === "0" && vals[1] === "1" && vals[2] === "2" && vals[3] === "3";
            state.r4Locked = true;
            state.completed[4] = true;
            if (ok) {
              state.team.streak += 1;
              state.team.score += 20;
              playChime("ok");
              state.r4Match = { m0: vals[0], m1: vals[1], m2: vals[2], m3: vals[3], ok: true, msg: "✅ מצוין! כל ההתאמות ננעלו (+20 נק׳)." };
            } else {
              state.team.streak = 0;
              playChime("bad");
              state.r4Match = { m0: vals[0], m1: vals[1], m2: vals[2], m3: vals[3], ok: false, msg: "❌ ננעל: read() הכל, read(3) 3 תווים, readline() שורה אחת, readlines() רשימה." };
            }
            renderStage();
          });
        }
        bindNavButtons();
      }

      function renderSimulator(stage) {
        const currentContent = state.files[state.activeFile] || "";
        stage.innerHTML = `
          <div class="round-tag">סבב 6 • סימולטור קבצים חי</div>
          <h2 class="stage-title">הדגמת <code>\\n</code> ו-<code>print(line, end='')</code></h2>
          <p style="margin:0; color:var(--muted);">הריצו כתיבה עם <code>\\n</code>, הדפסה עם שורה ריקה, והדפסה מתוקנת עם <code>end=''</code>.</p>
          <div class="sim-grid">
            <div class="sim-panel">
              <div class="file-tabs">
                ${Object.keys(state.files).map((fn) => `
                  <button type="button" class="file-tab ${state.activeFile === fn ? "active" : ""}" data-fn="${fn}">${fn}</button>
                `).join("")}
              </div>
              <pre>${escapeHtml(currentContent || "(קובץ ריק)")}</pre>
              <div style="display:flex; gap:8px; flex-wrap:wrap; margin-top:10px;">
                <button type="button" class="btn btn-primary btn-sm" id="sim-write">write("Rome\\n")</button>
                <button type="button" class="btn btn-ghost btn-sm" id="sim-print-bug">for: print(line)</button>
                <button type="button" class="btn btn-indigo btn-sm" id="sim-print-fix">for: print(line, end='')</button>
              </div>
            </div>
            <div class="sim-panel">
              <strong>מסך פלט (Console)</strong>
              <pre style="margin-top:8px;">${escapeHtml(state.consoleLog)}</pre>
              <button type="button" class="btn btn-primary btn-sm" style="margin-top:10px;" id="sim-claim" ${state.simLocked ? "disabled" : ""}>
                🔒 נעל משימת סימולטור (15 נק׳)
              </button>
              ${state.simLocked ? `<div class="feedback-box ok">✅ הסימולטור ננעל והנקודות נרשמו!</div>` : ""}
            </div>
          </div>
          <div class="footer-actions">
            <button type="button" class="btn btn-ghost" id="btn-prev">← סבב קודם</button>
            <button type="button" class="btn btn-primary" id="btn-next">סבב הבא →</button>
          </div>
        `;

        stage.querySelectorAll(".file-tab").forEach((t) => {
          t.addEventListener("click", () => { state.activeFile = t.dataset.fn; renderStage(); });
        });

        document.getElementById("sim-write").addEventListener("click", () => {
          state.files[state.activeFile] = (state.files[state.activeFile] || "") + "Rome\n";
          state.consoleLog += `>>> f.write("Rome\\n") -> written to ${state.activeFile}\n`;
          state.simChecks.wroteLine = true;
          playChime("ok");
          renderStage();
        });

        document.getElementById("sim-print-bug").addEventListener("click", () => {
          const lines = (state.files[state.activeFile] || "").split("\n").filter(Boolean);
          state.consoleLog += ">>> print(line) [רווח כפול]:\n" + lines.map((l) => l + "\n").join("\n");
          state.simChecks.sawBug = true;
          playChime("bad");
          renderStage();
        });

        document.getElementById("sim-print-fix").addEventListener("click", () => {
          const lines = (state.files[state.activeFile] || "").split("\n").filter(Boolean);
          state.consoleLog += ">>> print(line, end='') [מתוקן]:\n" + lines.join("\n") + "\n";
          state.simChecks.fixedEnd = true;
          playChime("ok");
          renderStage();
        });

        document.getElementById("sim-claim").addEventListener("click", () => {
          if (!state.simChecks.wroteLine || !state.simChecks.fixedEnd) {
            toast("הריצו קודם write() וגם print(line, end='')");
            return;
          }
          state.simLocked = true;
          state.completed[5] = true;
          state.team.streak += 1;
          state.team.score += 15;
          playChime("ok");
          renderStage();
        });

        bindNavButtons();
      }

      function renderPodium(stage) {
        syncLeaderboard();
        launchConfetti();
        const sorted = state.leaderboard.slice().sort((a, b) => b.score - a.score);
        const topScore = sorted[0]?.score ?? 0;
        const winners = sorted.filter((x) => x.score === topScore);
        const resultCode = encodeResult();

        stage.innerHTML = `
          <div class="prize-banner">
            <div style="font-weight:800; color:var(--indigo);">🏆 פודיום הפרסים הכיתתי</div>
            <h2 class="stage-title" style="margin-top:6px;">
              ${winners.map((w) => escapeHtml(w.name)).join(" & ")}
            </h2>
            <p style="margin:4px 0 0; font-weight:700;">
              ${winners.length > 1
                ? `שוויון במקום הראשון (${topScore} נק׳) — שובר שוויון: מי שסיים מהר יותר או עם רצף ארוך יותר.`
                : `זוכי הפרס המובילים עם ${topScore} נקודות!`}
            </p>
          </div>

          <div class="code-box">
            <strong>📤 שלחו את קוד התוצאה שלכם למדריכה:</strong>
            <div class="code-value ltr-code">${escapeHtml(resultCode)}</div>
            <button type="button" class="btn btn-primary btn-sm" id="btn-copy-result">📋 העתק קוד תוצאה</button>
          </div>

          <h3 style="margin:14px 0 8px;">📊 טבלת המובילים</h3>
          ${sorted.map((item, i) => `
            <div class="lb-row ${i === 0 ? "first" : ""}">
              <div>
                <strong>${i === 0 ? "🥇 " : i === 1 ? "🥈 " : i === 2 ? "🥉 " : `${i + 1}. `}${escapeHtml(item.name)}</strong>
                ${item.members?.length ? `<span style="color:var(--muted); font-size:0.86em;">(${escapeHtml(item.members.join(", "))})</span>` : ""}
              </div>
              <div style="font-weight:800; color:var(--teal);">${item.score} נק׳</div>
            </div>
          `).join("")}

          <div class="footer-actions">
            <button type="button" class="btn btn-indigo" id="btn-copy-word">📝 העתק סיכום ל-Word</button>
            <button type="button" class="btn btn-ghost" id="btn-back-rounds">← חזרה לסבבים</button>
          </div>
        `;

        document.getElementById("btn-copy-result").addEventListener("click", () => {
          copyText(resultCode, "קוד התוצאה הועתק!");
        });

        document.getElementById("btn-copy-word").addEventListener("click", () => {
          const lines = [
            "המקרר החכם: משימת הקבצים בפייתון — סיכום וזוכים",
            ...sorted.map((x, i) => `${i + 1}. ${x.name} — ${x.score} נק׳`)
          ].join("\n");
          copyText(lines, "סיכום הזוכים הועתק ל-Word!");
        });

        document.getElementById("btn-back-rounds").addEventListener("click", () => {
          state.round = 0;
          renderStage();
        });
      }

      function bindNavButtons() {
        const prev = document.getElementById("btn-prev");
        const next = document.getElementById("btn-next");
        if (prev) prev.addEventListener("click", () => { state.round = Math.max(0, state.round - 1); renderStage(); });
        if (next) next.addEventListener("click", () => { state.round = Math.min(7, state.round + 1); renderStage(); });
      }

      // Bindings
      document.getElementById("btn-start-group").addEventListener("click", () => {
        const name = (document.getElementById("team-name-input").value || "").trim() || "קבוצת פייתון";
        const members = Array.from(document.querySelectorAll(".member-input"))
          .map((i) => i.value.trim())
          .filter(Boolean)
          .slice(0, 4);
        state.team.name = name;
        state.team.members = members;
        state.joined = true;
        syncLeaderboard();
        document.getElementById("join-screen").classList.add("hidden");
        document.getElementById("game-shell").classList.remove("hidden");
        playChime("ok");
        renderStage();
      });

      document.getElementById("btn-edit-team").addEventListener("click", () => {
        document.getElementById("join-screen").classList.remove("hidden");
        document.getElementById("game-shell").classList.add("hidden");
      });

      document.getElementById("btn-copy-link").addEventListener("click", () => {
        copyText(window.location.href, "הקישור לקבוצות הועתק!");
      });

      document.getElementById("btn-sound").addEventListener("click", (e) => {
        state.sound = !state.sound;
        e.target.textContent = state.sound ? "🔊 צלילים: פעיל" : "🔇 צלילים: כבוי";
      });

      document.getElementById("btn-podium-top").addEventListener("click", () => {
        state.joined = true;
        document.getElementById("join-screen").classList.add("hidden");
        document.getElementById("game-shell").classList.remove("hidden");
        state.round = 7;
        renderStage();
      });

      document.getElementById("btn-instructor").addEventListener("click", () => {
        document.getElementById("teacher-drawer").classList.toggle("open");
      });

      document.getElementById("btn-open-podium-drawer").addEventListener("click", () => {
        document.getElementById("btn-podium-top").click();
      });

      document.querySelectorAll(".fsize-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          document.documentElement.setAttribute("data-fsize", btn.dataset.size);
          toast(`גודל גופן: ${btn.textContent}`);
        });
      });

      document.getElementById("btn-import-code").addEventListener("click", () => {
        try {
          const entry = decodeResult(document.getElementById("import-code-input").value);
          const idx = state.leaderboard.findIndex((x) => x.name === entry.name);
          if (idx >= 0) state.leaderboard[idx] = { ...entry, updatedAt: Date.now() };
          else state.leaderboard.push({ ...entry, updatedAt: Date.now() });
          localStorage.setItem(LB_STORAGE_KEY, JSON.stringify(state.leaderboard));
          document.getElementById("import-code-input").value = "";
          toast(`נוספה ${entry.name} (${entry.score} נק׳)`);
          if (state.round === 7) renderStage();
        } catch (e) {
          toast("קוד תוצאה לא תקין");
        }
      });

      document.getElementById("btn-export-csv").addEventListener("click", () => {
        const sorted = state.leaderboard.slice().sort((a, b) => b.score - a.score);
        const csv = ["Rank,Team,Members,Score"].concat(
          sorted.map((x, i) => `${i + 1},"${x.name.replace(/"/g, '""')}","${(x.members || []).join("; ")}",${x.score}`)
        ).join("\n");
        copyText(csv, "CSV הועתק ללוח!");
      });

      document.getElementById("btn-clear-lb").addEventListener("click", () => {
        state.leaderboard = [];
        localStorage.removeItem(LB_STORAGE_KEY);
        toast("טבלת המובילים נוקתה");
        if (state.round === 7) renderStage();
      });

      loadLeaderboard();
      updateShell();
    })();
  </script>
</body>
</html>