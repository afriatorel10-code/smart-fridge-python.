# smart-fridge-python.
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
