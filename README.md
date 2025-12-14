<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>NREGA Measurement Calculator – Documentation</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    :root {
      --bg: #0f172a;
      --card: #111827;
      --text: #e5e7eb;
      --muted: #9ca3af;
      --accent: #22c55e;
      --border: #1f2933;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Inter", system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      line-height: 1.7;
      padding: 20px;
    }

    .container {
      max-width: 900px;
      margin: auto;
    }

    header {
      text-align: center;
      margin-bottom: 40px;
    }

    header h1 {
      font-size: 2.4rem;
      color: var(--accent);
      margin-bottom: 10px;
    }

    header p {
      color: var(--muted);
      font-size: 1.05rem;
    }

    section {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 25px;
      margin-bottom: 25px;
    }

    h2 {
      font-size: 1.4rem;
      margin-bottom: 15px;
      color: var(--accent);
    }

    p {
      margin-bottom: 12px;
      color: var(--text);
    }

    ul {
      padding-left: 20px;
    }

    li {
      margin-bottom: 8px;
      color: var(--text);
    }

    code {
      background: #020617;
      padding: 3px 7px;
      border-radius: 6px;
      font-size: 0.95rem;
      color: #93c5fd;
    }

    pre {
      background: #020617;
      padding: 15px;
      border-radius: 10px;
      overflow-x: auto;
      margin-top: 10px;
      color: #93c5fd;
    }

    .tag {
      display: inline-block;
      background: #052e16;
      color: #4ade80;
      padding: 6px 12px;
      border-radius: 20px;
      font-size: 0.85rem;
      margin-right: 6px;
      margin-top: 6px;
    }

    footer {
      text-align: center;
      margin-top: 40px;
      font-size: 0.9rem;
      color: var(--muted);
    }

    @media (max-width: 600px) {
      header h1 {
        font-size: 1.9rem;
      }
    }
  </style>
</head>

<body>
  <div class="container">

    <header>
      <h1>📏 MNREGA Measurement Calculator</h1>
      <p>Mobile-first • Offline-friendly • Field-ready Web Application</p>
    </header>

    <section>
      <h2>📌 Overview</h2>
      <p>
        <strong>NREGA Measurement Calculator</strong> is a lightweight web application
        designed to calculate <strong>earthwork measurements and wage payments</strong>
        under the Mahatma Gandhi National Rural Employment Guarantee Act (NREGA).
      </p>
      <p>
        It helps field staff, mates, and supervisors calculate
        <strong>volume, total payment, mandays, and wage rate</strong>
        and export the calculation as an <strong>image report</strong>.
      </p>
    </section>

    <section>
      <h2>✨ Features</h2>
      <ul>
        <li>📱 Mobile-first UI (ideal for field usage)</li>
        <li>➕ Supports 1–10 measurements</li>
        <li>📐 Automatic Volume Calculation (L × B × H)</li>
        <li>💰 Total Payment calculation</li>
        <li>📅 Mandays & Wage Rate calculation</li>
        <li>🧮 Live calculation while typing</li>
        <li>🖼️ One-click PNG report export</li>
        <li>🌙 Dark theme for outdoor visibility</li>
        <li>⚡ Fully offline (no internet required)</li>
      </ul>
    </section>

    <section>
      <h2>🧑‍🏭 Use Cases</h2>
      <ul>
        <li>NREGA Field Measurements</li>
        <li>Earthwork & Excavation Calculations</li>
        <li>Wage Estimation per Gang</li>
        <li>Digital Measurement Book (MB) records</li>
      </ul>
    </section>

    <section>
      <h2>🛠️ Technologies Used</h2>
      <span class="tag">HTML5</span>
      <span class="tag">CSS3</span>
      <span class="tag">JavaScript</span>
      <span class="tag">html2canvas</span>
      <p style="margin-top: 10px;">
        No frameworks • No backend • No database
      </p>
    </section>

    <section>
      <h2>🚀 How to Use</h2>
      <ol>
        <li>Open <code>index.html</code> in any modern browser</li>
        <li>Enter Gang Number & Mate Name</li>
        <li>Enter Mandays & Rate per m³</li>
        <li>Select number of measurements</li>
        <li>Enter Length, Breadth, Height</li>
        <li>View automatic calculations</li>
        <li>Click <strong>Save</strong> to download report</li>
      </ol>
    </section>

    <section>
      <h2>📂 Project Structure</h2>
      <pre>
MNREGA-Measurement-Calculator/
│
├── index.html        # Main application
├── README.html       # Documentation
      </pre>
    </section>

    <section>
      <h2>👨‍💻 Developer</h2>
      <p><strong>Name:</strong> Aditya V. Dighore</p>
      <p><strong>Role:</strong> Frontend Developer</p>
      <p><strong>Focus:</strong> UI/UX, Mobile-first Web Apps, Utility Tools</p>
    </section>

    <section>
      <h2>📄 License</h2>
      <p>
        Free to use for educational and government field work purposes.
        Modification and redistribution are allowed with developer credit.
      </p>
    </section>

    <footer>
      © 2025 | Designed to simplify NREGA field measurements
    </footer>

  </div>
</body>
</html>
