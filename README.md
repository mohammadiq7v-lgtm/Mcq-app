<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MCQ — إعداد الطالب محمد رزاق حبيب شعبة C</title>
  <style>
    :root {
      --bg: #0c0d14;
      --surface: #141724;
      --surface-2: #1b2032;
      --border: #2b314a;
      --text: #f5f6fa;
      --muted: #9aa2be;
      --gold: #e5b84b;
      --gold-bg: rgba(229, 184, 75, 0.14);
      --ok: #22c55e;
      --bad: #ef4444;
      --hint: #38bdf8;
      --pill: #20253a;
    }

    body.light {
      --bg: #f4f5f9;
      --surface: #ffffff;
      --surface-2: #eef1f7;
      --border: #d8deec;
      --text: #121521;
      --muted: #5a627a;
      --gold: #9a6b00;
      --gold-bg: rgba(154, 107, 0, 0.11);
      --hint: #0284c7;
      --pill: #e6ebf5;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: "Segoe UI", Tahoma, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      padding-bottom: 108px;
    }

    .container { max-width: 780px; margin: 0 auto; padding: 18px 14px; }

    .brand-row {
      display: flex; align-items: center; justify-content: space-between;
      gap: 10px; flex-wrap: wrap; margin-bottom: 14px;
    }
    .brand-title { font-size: 1.5rem; font-weight: 900; letter-spacing: 0.4px; }
    .student-badge {
      background: var(--surface); border: 1px solid var(--border);
      border-radius: 999px; padding: 7px 14px; font-size: 0.88rem;
      font-weight: 700; color: var(--gold);
    }

    .top-actions { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 10px; }

    .mastery-board {
      background: linear-gradient(135deg, var(--surface), var(--gold-bg));
      border: 1px solid var(--gold);
      border-radius: 20px;
      padding: 14px 16px;
      margin-bottom: 14px;
    }
    .mastery-head {
      display: flex; justify-content: space-between; align-items: center;
      gap: 8px; margin-bottom: 10px; flex-wrap: wrap;
    }
    .mastery-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
    .mastery-card {
      background: var(--surface); border: 1px solid var(--border);
      border-radius: 14px; padding: 11px 12px;
    }
    .mastery-label { font-size: 0.82rem; color: var(--muted); font-weight: 700; }
    .mastery-pct { font-size: 1.35rem; font-weight: 900; color: var(--gold); margin: 2px 0 6px; }
    .mastery-bar { height: 7px; border-radius: 999px; background: var(--surface-2); overflow: hidden; }
    .mastery-bar > span { display: block; height: 100%; background: var(--gold); transition: width 0.25s ease; }
    .mastery-sub { font-size: 0.76rem; color: var(--muted); margin-top: 5px; }

    .btn {
      background: var(--surface); color: var(--text); border: 1px solid var(--border);
      border-radius: 14px; padding: 12px 14px; font-size: 0.92rem; font-weight: 700;
      cursor: pointer; transition: 0.16s ease;
    }
    .btn:hover { border-color: var(--gold); }
    .btn.active { background: var(--gold); color: #0c0d14; border-color: var(--gold); }

    .deck-card {
      background: var(--surface); border: 1px solid var(--border); border-radius: 22px;
      padding: 18px 16px; margin-bottom: 14px; transition: 0.16s ease;
    }
    .deck-card.selected {
      border-color: var(--gold);
      background: linear-gradient(135deg, var(--surface), var(--gold-bg));
    }
    .deck-top {
      display: flex; align-items: center; justify-content: space-between;
      gap: 12px; cursor: pointer;
    }
    .deck-num {
      min-width: 64px; height: 50px; border-radius: 15px; background: var(--pill);
      border: 1px solid var(--border); display: grid; place-items: center;
      font-weight: 900; color: var(--gold); font-size: 0.96rem;
    }
    .deck-body { flex: 1; text-align: center; }
    .deck-title { font-size: 1.15rem; font-weight: 900; margin-bottom: 4px; }
    .deck-sub { font-size: 0.85rem; color: var(--muted); line-height: 1.5; }
    .deck-meta { display: flex; flex-direction: column; align-items: flex-end; gap: 8px; }
    .q-count { font-size: 0.9rem; font-weight: 900; color: var(--gold); }
    .check-box {
      width: 26px; height: 26px; border-radius: 8px; border: 2px solid var(--border);
      display: grid; place-items: center; font-size: 0.9rem;
    }
    .deck-card.selected .check-box {
      background: var(--gold); border-color: var(--gold); color: #0c0d14; font-weight: 900;
    }

    .model-pills {
      display: flex; flex-wrap: wrap; gap: 8px; margin-top: 14px; justify-content: center;
    }
    .model-btn {
      font-size: 0.84rem; font-weight: 800; padding: 7px 14px; border-radius: 999px;
      background: var(--surface-2); border: 1px solid var(--border); color: var(--text);
      cursor: pointer;
    }
    .model-btn.active {
      background: var(--gold); color: #0c0d14; border-color: var(--gold);
    }

    .bottom-bar {
      position: fixed; inset-inline: 0; bottom: 0;
      background: rgba(12, 13, 20, 0.92); backdrop-filter: blur(12px);
      border-top: 1px solid var(--border); padding: 12px 14px; z-index: 20;
    }
    body.light .bottom-bar { background: rgba(244, 245, 249, 0.94); }
    .bottom-inner { max-width: 780px; margin: 0 auto; display: flex; align-items: center; gap: 12px; }
    .start-btn {
      flex: 1; background: var(--gold); color: #0c0d14; border: none; border-radius: 16px;
      padding: 14px 18px; font-size: 1rem; font-weight: 900; cursor: pointer;
    }
    .start-btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .shuffle-wrap { display: flex; align-items: center; gap: 8px; font-weight: 700; }
    .switch {
      width: 48px; height: 28px; border-radius: 999px; background: var(--border);
      position: relative; cursor: pointer; border: none;
    }
    .switch::after {
      content: ""; position: absolute; top: 3px; right: 3px; width: 22px; height: 22px;
      border-radius: 50%; background: #fff; transition: 0.18s;
    }
    .switch.on { background: var(--gold); }
    .switch.on::after { right: 23px; }

    .quiz-card {
      background: var(--surface); border: 1px solid var(--border);
      border-radius: 20px; padding: 18px; margin-bottom: 14px;
    }
    .q-top { display: flex; justify-content: space-between; align-items: center; gap: 8px; margin-bottom: 8px; flex-wrap: wrap; }
    .hint-btn {
      background: rgba(56, 189, 248, 0.12); color: var(--hint);
      border: 1px solid rgba(56, 189, 248, 0.4); border-radius: 10px;
      padding: 6px 12px; font-size: 0.84rem; font-weight: 800; cursor: pointer;
    }
    .hint-box {
      background: rgba(56, 189, 248, 0.1); border-right: 3px solid var(--hint);
      border-radius: 10px; padding: 10px 12px; margin: 10px 0; font-size: 0.9rem;
    }
    .diagram-box {
      background: var(--bg); border: 1px dashed var(--gold);
      border-radius: 14px; padding: 12px; margin: 12px 0; text-align: center;
    }
    .opt-btn {
      width: 100%; text-align: left; direction: ltr;
      background: var(--surface-2); color: var(--text); border: 1px solid var(--border);
      border-radius: 13px; padding: 12px 14px; margin-bottom: 8px; font-size: 0.96rem; cursor: pointer;
      display: flex; align-items: center; gap: 10px; transition: 0.14s ease;
    }
    .radio-dot {
      width: 16px; height: 16px; border-radius: 50%; border: 2px solid var(--muted); flex-shrink: 0;
    }
    .opt-btn.ok {
      border-color: var(--ok); background: rgba(34, 197, 94, 0.2); color: #dcfce7; font-weight: 800;
    }
    body.light .opt-btn.ok { color: #14532d; }
    .opt-btn.ok .radio-dot { border-color: var(--ok); background: var(--ok); }
    .opt-btn.bad {
      border-color: var(--bad); background: rgba(239, 68, 68, 0.22); color: #fee2e2; font-weight: 800;
    }
    body.light .opt-btn.bad { color: #7f1d1d; }
    .opt-btn.bad .radio-dot { border-color: var(--bad); background: var(--bad); }

    .feedback-tag {
      margin-top: 8px; font-size: 0.9rem; font-weight: 900;
      padding: 8px 12px; border-radius: 10px;
    }
    .feedback-tag.ok { background: rgba(34, 197, 94, 0.16); color: var(--ok); border: 1px solid var(--ok); }
    .feedback-tag.bad { background: rgba(239, 68, 68, 0.16); color: var(--bad); border: 1px solid var(--bad); }

    .score-banner { display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; }
    .score-big { font-size: 1.8rem; font-weight: 900; color: var(--gold); }
    .stats-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-top: 12px; }
    .stat-pill {
      background: var(--surface-2); border: 1px solid var(--border);
      border-radius: 12px; padding: 10px; text-align: center; font-size: 0.88rem;
    }

    textarea {
      width: 100%; min-height: 360px; border-radius: 14px; padding: 12px;
      background: var(--bg); color: var(--text); border: 1px solid var(--border);
      direction: ltr; text-align: left; font-family: Consolas, monospace; font-size: 0.85rem;
    }
    .hidden { display: none; }
  </style>
</head>
<body>
  <div class="container">
    <div class="brand-row">
      <div class="brand-title">MCQ</div>
      <div class="student-badge">إعداد الطالب محمد رزاق حبيب شعبة C</div>
    </div>

    <div class="top-actions">
      <button class="btn" id="btnManager">إدارة الأسئلة</button>
      <button class="btn" id="btnTheme">Light Mode</button>
    </div>

    <div id="lobbyView">
      <div class="mastery-board">
        <div class="mastery-head">
          <strong style="color:var(--gold)">سكور الإتقان الخارجي (2025 · 2026 · STP)</strong>
          <button class="hint-btn" id="btnResetMastery">تصفير السكور</button>
        </div>
        <div class="mastery-grid" id="masteryGrid"></div>
      </div>

      <div class="top-actions">
        <button class="btn" id="btnSelectAll">تحديد الكل</button>
        <button class="btn" id="btnClear">مسح</button>
      </div>

      <div id="decksList"></div>
    </div>

    <div id="quizView" class="hidden">
      <div class="top-actions">
        <button class="btn" id="btnBackLobby">العودة للمجموعات</button>
        <button class="btn active" id="btnRetryQuiz">إعادة الاختبار</button>
      </div>
      <div id="quizSummary" class="quiz-card"></div>
      <div id="questionsList"></div>
    </div>

    <div id="managerView" class="hidden">
      <div class="top-actions">
        <button class="btn" id="btnCloseManager">رجوع</button>
        <button class="btn active" id="btnSaveJson">حفظ وتطبيق JSON</button>
      </div>
      <div class="quiz-card">
        <div class="q-top">
          <span style="font-weight:700;color:var(--gold)">محرر JSON (decks / models + stp)</span>
          <button class="hint-btn" id="btnAutoHints">المصحح: توليد Hint تلقائي</button>
        </div>
        <textarea id="jsonArea"></textarea>
      </div>
    </div>
  </div>

  <div class="bottom-bar" id="bottomBar">
    <div class="bottom-inner">
      <div class="shuffle-wrap">
        <button class="switch on" id="shuffleSwitch" aria-label="خلط"></button>
        <span>خلط</span>
      </div>
      <button class="start-btn" id="startBtn" disabled>اختر وحدة حتى تبدأ</button>
    </div>
  </div>

  <script>
    const MASTERY_KEY = "ashur_cn_external_mastery_v7";

    function loadMastery() {
      try {
        const raw = JSON.parse(localStorage.getItem(MASTERY_KEY) || "{}");
        return {
          y2025: { correct: raw.y2025?.correct || 0, total: raw.y2025?.total || 0 },
          y2026: { correct: raw.y2026?.correct || 0, total: raw.y2026?.total || 0 },
          stp:   { correct: raw.stp?.correct || 0,   total: raw.stp?.total || 0 }
        };
      } catch {
        return { y2025: { correct: 0, total: 0 }, y2026: { correct: 0, total: 0 }, stp: { correct: 0, total: 0 } };
      }
    }

    function saveMastery(data) {
      localStorage.setItem(MASTERY_KEY, JSON.stringify(data));
    }

    function renderMasteryBoard() {
      const m = loadMastery();
      const cards = [
        { title: "أسئلة 2025", stat: m.y2025 },
        { title: "أسئلة 2026", stat: m.y2026 },
        { title: "STP (الرسم)", stat: m.stp }
      ];
      document.getElementById("masteryGrid").innerHTML = cards.map(c => {
        const pct = c.stat.total ? Math.round((c.stat.correct / c.stat.total) * 100) : 0;
        return `
          <div class="mastery-card">
            <div class="mastery-label">${c.title}</div>
            <div class="mastery-pct">${pct}%</div>
            <div class="mastery-bar"><span style="width:${pct}%"></span></div>
            <div class="mastery-sub">${c.stat.correct} / ${c.stat.total} صحيح</div>
          </div>
        `;
      }).join("");
    }

    function stpTopologySvg(rootBridge) {
      const labelColor = (sw) => (sw === rootBridge ? "#e5b84b" : "#38bdf8");
      return `
        <svg viewBox="0 0 500 230" width="100%" style="max-width:500px;height:auto">
          <line x1="140" y1="55" x2="360" y2="55" stroke="#9aa2be" stroke-width="2.2"/>
          <text x="250" y="45" text-anchor="middle" fill="#e5b84b" font-size="12" font-weight="bold">100Mb/s</text>
          <line x1="140" y1="55" x2="140" y2="175" stroke="#9aa2be" stroke-width="2.2"/>
          <text x="108" y="120" text-anchor="middle" fill="#e5b84b" font-size="12" font-weight="bold">1Gb/s</text>
          <line x1="360" y1="55" x2="360" y2="175" stroke="#9aa2be" stroke-width="2.2"/>
          <text x="394" y="120" text-anchor="middle" fill="#e5b84b" font-size="12" font-weight="bold">1Gb/s</text>
          <line x1="140" y1="175" x2="360" y2="175" stroke="#9aa2be" stroke-width="2.2"/>
          <text x="250" y="198" text-anchor="middle" fill="#e5b84b" font-size="12" font-weight="bold">1Gb/s</text>
          <line x1="140" y1="55" x2="360" y2="175" stroke="#ef4444" stroke-width="2" stroke-dasharray="6 4"/>
          <text x="292" y="108" text-anchor="middle" fill="#fca5a5" font-size="11">10Mb/s</text>
          <line x1="360" y1="55" x2="140" y2="175" stroke="#ef4444" stroke-width="2" stroke-dasharray="6 4"/>
          <text x="208" y="108" text-anchor="middle" fill="#fca5a5" font-size="11">10Mb/s</text>
          <rect x="105" y="34" width="70" height="42" rx="10" fill="#1b2032" stroke="${labelColor("SW4")}" stroke-width="2.5"/>
          <text x="140" y="60" text-anchor="middle" fill="#fff" font-size="13" font-weight="bold">SW4${rootBridge==="SW4"?" ★":""}</text>
          <rect x="325" y="34" width="70" height="42" rx="10" fill="#1b2032" stroke="${labelColor("SW3")}" stroke-width="2.5"/>
          <text x="360" y="60" text-anchor="middle" fill="#fff" font-size="13" font-weight="bold">SW3${rootBridge==="SW3"?" ★":""}</text>
          <rect x="105" y="154" width="70" height="42" rx="10" fill="#1b2032" stroke="${labelColor("SW1")}" stroke-width="2.5"/>
          <text x="140" y="180" text-anchor="middle" fill="#fff" font-size="13" font-weight="bold">SW1${rootBridge==="SW1"?" ★":""}</text>
          <rect x="325" y="154" width="70" height="42" rx="10" fill="#1b2032" stroke="${labelColor("SW2")}" stroke-width="2.5"/>
          <text x="360" y="180" text-anchor="middle" fill="#fff" font-size="13" font-weight="bold">SW2${rootBridge==="SW2"?" ★":""}</text>
          <text x="155" y="92" fill="#cbd5e1" font-size="10">Fa0/0</text>
          <text x="184" y="72" fill="#cbd5e1" font-size="10">Fa0/2</text>
          <text x="310" y="72" fill="#cbd5e1" font-size="10">Fa0/2</text>
          <text x="335" y="92" fill="#cbd5e1" font-size="10">Fa0/0</text>
          <text x="155" y="150" fill="#cbd5e1" font-size="10">Fa0/0</text>
          <text x="184" y="170" fill="#cbd5e1" font-size="10">Fa0/1</text>
          <text x="310" y="170" fill="#cbd5e1" font-size="10">Fa0/1</text>
          <text x="335" y="150" fill="#cbd5e1" font-size="10">Fa0/0</text>
          <text x="250" y="222" text-anchor="middle" fill="#e5b84b" font-size="11" font-weight="bold">Root Bridge: ${rootBridge}</text>
        </svg>
      `;
    }

    function buildSmartHint(q) {
      if (q.hint && q.hint.trim()) return q.hint;
      if (q.isDiagram) {
        return `تلميح المصحح (STP): Root Bridge هو ${q.rootBridge || "SW1"}. قارن Path Cost عبر روابط 1Gb/s مقابل 100Mb/s و10Mb/s.`;
      }
      const txt = q.q.toLowerCase();
      if (txt.includes("subnet") || txt.includes("mask") || txt.includes("cidr")) {
        return "تلميح المصحح: احسب حجم البلوك (256 - آخر خانة في Mask) لتحديد الشبكة والـ Broadcast.";
      }
      if (txt.includes("ipv6")) {
        return "تلميح المصحح: تحقق من البادئة (FE80:: Link-Local، FD00::/8 ULA، 2000::/3 Global، FF02:: Multicast).";
      }
      if (txt.includes("osi") || txt.includes("tcp/ip")) {
        return "تلميح المصحح: اربط الوظيفة بالطبقة (Physical/Bits، Data Link/MAC & FCS، Network/IP، Transport/Ports).";
      }
      return "تلميح المصحح: استبعد الخيارات غير المتوافقة مع المفهوم الشبكي في السؤال.";
    }

    let QUIZ_DATA = {
      decks: [
        {
          id: "2026",
          badge: "2026",
          title: "اسئلت mid 2026",
          subtitle: "تضم A · B · C · D (د. طريف الكلزلي · 24 سؤال نظري بدون تكرار STP)",
          selectedModel: "ALL",
          models: {
            A: [
              { q: "1. Which OSI layer provides logical addressing?", options: ["A. Transport", "B. Network", "C. Data Link", "D. Physical", "E. None of the above"], answer: 1, isDiagram: false },
              { q: "2. Which of the following IPv6 addresses is a valid global address?", options: ["a) FE80::1", "b) FD00::5", "c) FF02::1", "d) 2001:DB8::10", "e) None of the above"], answer: 3, isDiagram: false },
              { q: "3. What is the last IP address of the subnet 172.16.10.128 with mask 255.255.255.128?", options: ["a) 172.16.10.255", "b) 172.16.10.127", "c) 172.16.10.126", "d) 172.16.10.254", "e) None of the above"], answer: 3, isDiagram: false },
              { q: "4. Which of the following is an IPv4 private address from class B?", options: ["A. 10.0.0.5", "B. 172.33.50.10", "C. 192.168.1.1", "D. 192.169.0.1", "E. None of the above"], answer: 4, isDiagram: false },
              { q: "5. What is the main purpose of Network Address Translation (NAT) in IPv4 networks?", options: ["a) To convert domain names to IP addresses", "b) To conserve public IPv4 addresses", "c) To encrypt data for secure transmission", "d) To assign IP addresses automatically", "e) None of the above"], answer: 1, isDiagram: false },
              { q: "6. The CIDR notation for the subnet mask 255.255.255.128 is:", options: ["A. 24", "B. 25", "C. 17", "D. 28", "E. None of the above"], answer: 1, isDiagram: false }
            ],
            B: [
              { q: "1. Which is the first layer in the four-layer TCP/IP model?", options: ["A. Internet", "B. Transport", "C. Application", "D. Network Access", "E. None of the above"], answer: 3, isDiagram: false },
              { q: "2. Which of the following IPv6 addresses is a valid link local address?", options: ["a) FE80::1", "b) FC00::5", "c) FF02::1", "d) 2001:DB8::10", "e) None of the above"], answer: 0, isDiagram: false },
              { q: "3. What is the broadcast address of the subnet 172.16.10.64 with mask 255.255.255.224?", options: ["a) 172.16.10.223", "b) 172.16.10.255", "c) 172.16.10.128", "d) 172.16.10.127", "e) None of the above"], answer: 3, isDiagram: false },
              { q: "4. The CIDR notation for the subnet mask 255.255.255.248 is: (ورقة الامتحان تكرر 24)", options: ["A. 22", "B. 23", "C. 24", "D. 24", "E. None of the above"], answer: 4, isDiagram: false },
              { q: "5. What is the main purpose of (DNS) in IPv4 networks?", options: ["a) To convert domain names to IP addresses", "b) To conserve public IPv4 addresses", "c) To encrypt data for secure transmission", "d) To assign IP addresses automatically", "e) None of the above"], answer: 0, isDiagram: false },
              { q: "6. Which OSI layer uses the bit as its Protocol Data Unit (PDU)?", options: ["A. Data Link Layer (Layer 2)", "B. Network Layer (Layer 3)", "C. Transport Layer (Layer 4)", "D. Physical Layer (Layer 1)"], answer: 3, isDiagram: false }
            ],
            C: [
              { q: "1. Which layer of the OSI model provides reliable process-to-process message delivery and error recovery?", options: ["A. Application", "B. Presentation", "C. Transport", "D. Network", "E. None of the above"], answer: 2, isDiagram: false },
              { q: "2. What is the IPv6 equivalent of the IPv4 address 0.0.0.0?", options: ["A. ::1", "B. ::", "C. ff00::1", "D. 2001::1", "E. None of the above"], answer: 1, isDiagram: false },
              { q: "3. What is the broadcast address of the subnet 172.16.10.128 with mask 255.255.255.248?", options: ["a) 172.16.10.135", "b) 172.16.10.255", "c) 172.16.10.247", "d) 172.16.10.254", "e) None of the above"], answer: 0, isDiagram: false },
              { q: "4. You need to design a network that can support 100 hosts. Which subnet mask is appropriate?", options: ["A. 255.255.255.192", "B. 255.255.255.128", "C. 255.255.255.0", "D. 255.255.255.224", "E. None of the above"], answer: 1, isDiagram: false },
              { q: "5. Which OSI layer is responsible for converting data into signals suitable for transmission over a medium?", options: ["A. Physical", "B. Data Link", "C. Network", "D. Application", "E. None of the above"], answer: 0, isDiagram: false },
              { q: "6. Which of the following devices operates at the OSI Network layer?", options: ["A. Hub", "B. Repeater", "C. Router", "D. Bridge", "E. None of the above"], answer: 2, isDiagram: false }
            ],
            D: [
              { q: "1. At which OSI layer is the Frame Check Sequence (FCS) added during data transmission?", options: ["A. Application", "B. Presentation", "C. Network", "D. Data Link", "E. None of the above"], answer: 3, isDiagram: false },
              { q: "2. What is the IPv6 equivalent of the IPv4 address 127.0.0.1?", options: ["A. ::1", "B. ::", "C. ff00::1", "D. 2001::1", "E. None of the above"], answer: 0, isDiagram: false },
              { q: "3. What is the last IP address of the subnet 172.16.10.128 with mask 255.255.255.192?", options: ["a) 172.16.10.135", "b) 172.16.10.127", "c) 172.16.10.131", "d) 172.16.10.255", "e) None of the above"], answer: 4, isDiagram: false },
              { q: "4. Which of the following devices operates at the OSI Data Link layer?", options: ["A. Hub", "B. Repeater", "C. Router", "D. Bridge", "E. None of the above"], answer: 3, isDiagram: false },
              { q: "5. Which layer of the OSI model interacts directly with end-user applications?", options: ["A. Application", "B. Presentation", "C. Session", "D. Transport", "E. None of the above"], answer: 0, isDiagram: false },
              { q: "6. You need to design a network that can support 200 hosts. Which subnet mask is appropriate?", options: ["A. 255.255.255.192", "B. 255.255.255.128", "C. 255.255.255.0", "D. 255.255.255.224", "E. None of the above"], answer: 2, isDiagram: false }
            ]
          }
        },
        {
          id: "2025",
          badge: "2025",
          title: "اسئلت mid 2025",
          subtitle: "تضم A1 · A2 · A3 · B1 · B2 · B3 (36 سؤال نظري بدون تكرار STP)",
          selectedModel: "ALL",
          models: {
            A1: [
              { q: "1. In which OSI layer is data typically compressed before transmission?", options: ["a) Physical", "b) Data Link", "c) Presentation", "d) Network", "e) None of the above"], answer: 2, isDiagram: false },
              { q: "2. Which of the following is an IPv4 multicast address?", options: ["a) 10.0.0.5", "b) 172.16.50.10", "c) 192.168.1.1", "d) 224.0.0.5", "e) None of the above"], answer: 3, isDiagram: false },
              { q: "3. What is the broadcast address of the subnet 172.16.10.40 with mask 255.255.255.248?", options: ["a) 172.16.10.47", "b) 172.16.10.43", "c) 172.16.10.41", "d) 172.16.10.7", "e) None of the above"], answer: 0, isDiagram: false },
              { q: "4. APIPA in IPv4, What is the corresponding address type in IPv6?", options: ["a) Unique Local Address (ULA)", "b) Global Unicast Address", "c) Link-Local Address", "d) Multicast Address", "e) None of the above"], answer: 2, isDiagram: false },
              { q: "5. What information is typically added in the header at the Network layer?", options: ["a) Source and destination IP addresses", "b) Port numbers", "c) Physical MAC addresses", "d) Error detection codes for frames", "e) None of the above"], answer: 0, isDiagram: false },
              { q: "6. In which OSI layer is data typically compressed before transmission? (مكرر في الورقة)", options: ["a) Physical", "b) Data Link", "c) Presentation", "d) Network", "e) None of the above"], answer: 2, isDiagram: false }
            ],
            A2: [
              { q: "1. Which of the following is a public IPv4 addresses?", options: ["a) 192.168.5.1/24", "b) 172.16.1.1/16", "c) 10.0.1.100/8", "d) 172.30.17.220/16", "e) None of the above"], answer: 4, isDiagram: false },
              { q: "2. What is the purpose of flow control in the Transport layer?", options: ["a) To encrypt the data for secure transmission", "b) To detect and correct errors in the data", "c) To prevent the sender from sending too fast", "d) To determine the best path for data delivery", "e) None of the above"], answer: 2, isDiagram: false },
              { q: "3. What is the broadcast address of the subnet 172.16.10.32 with mask 255.255.255.240?", options: ["a) 172.16.10.47", "b) 172.16.10.63", "c) 172.16.10.32", "d) 172.16.10.31", "e) None of the above"], answer: 0, isDiagram: false },
              { q: "4. When receiving data, which is the correct order of data units from destination to transmission?", options: ["a) Bit -> Frame -> Packet -> Segment -> Data", "b) Data -> Segment -> Packet -> Frame -> Bit", "c) Segment -> Data -> Packet -> Frame -> Bit", "d) Frame -> Packet -> Segment -> Data -> Bit", "e) None of the above"], answer: 0, isDiagram: false },
              { q: "5. What is the correct compressed form of FE80:00ac:0000:0000:0000:1000:0000:fff0/64?", options: ["a) FE80:ac::1000::fff0/64", "b) FE80:ac::1000:0:0:fff0/64", "c) FE80::00AC:1000:0000:0000:fff0/64", "d) FE80:AC::1000:0:fff0/64", "e) None of the above"], answer: 3, isDiagram: false },
              { q: "6. An IPv6 address begins with the prefix FE80::/10. What type of IPv6 address is this?", options: ["a) Link-Local Address", "b) Unique Local Address", "c) Global Unicast Address", "d) Multicast Address", "e) None of the above"], answer: 0, isDiagram: false }
            ],
            A3: [
              { q: "1. Which protocol is commonly used to provide secure remote management of network devices?", options: ["a) DNS", "b) FTP", "c) SSH", "d) SMTP", "e) None of the above"], answer: 2, isDiagram: false },
              { q: "2. Which of the following is the primary function of the Transport Layer in the OSI model?", options: ["a. Determining the physical path", "b. Providing end-to-end communication and reliable data delivery", "c. Translating data formats", "d. Assigning MAC addresses", "e. None of the above"], answer: 1, isDiagram: false },
              { q: "3. What is the broadcast address of the subnet 172.16.10.32 with mask 255.255.255.240?", options: ["a) 172.16.10.47", "b) 172.16.10.63", "c) 172.16.10.32", "d) 172.16.10.31", "e) None of the above"], answer: 0, isDiagram: false },
              { q: "4. At which OSI layer is the Frame Check Sequence (FCS) added during data transmission?", options: ["a) Physical", "b) Data Link", "c) Presentation", "d) Network", "e) None of the above"], answer: 1, isDiagram: false },
              { q: "5. Which of the following IPv6 addresses is a valid multicast address?", options: ["a) FE80::1", "b) FC00::5", "c) FF02::1", "d) 2001:DB8::10"], answer: 2, isDiagram: false },
              { q: "6. An IPv6 address begins with the prefix FE80::/10. What type of IPv6 address is this?", options: ["a) Link-Local Address", "b) Unique Local Address", "c) Global Unicast Address", "d) Multicast Address", "e) None of the above"], answer: 0, isDiagram: false }
            ],
            B1: [
              { q: "1. In which OSI layer does routing occur?", options: ["a) Physical", "b) Data Link", "c) Presentation", "d) Network", "e) None of the above"], answer: 3, isDiagram: false },
              { q: "2. Which of the following is an IPv4 multicast address?", options: ["a) 10.0.0.5", "b) 172.16.50.10", "c) 192.168.1.1", "d) 224.0.0.5", "e) None of the above"], answer: 3, isDiagram: false },
              { q: "3. What is the broadcast address of the subnet 172.16.10.40 with mask 255.255.255.252?", options: ["a) 172.16.10.47", "b) 172.16.10.43", "c) 172.16.10.41", "d) 172.16.10.7", "e) None of the above"], answer: 1, isDiagram: false },
              { q: "4. Private in IPv4, What is the corresponding address type in IPv6?", options: ["a) Unique Local Address (ULA)", "b) Global Unicast Address", "c) Link-Local Address", "d) Multicast Address", "e) None of the above"], answer: 0, isDiagram: false },
              { q: "5. What information is typically added in the header at the Transport layer?", options: ["a) Source and destination IP addresses", "b) Port numbers", "c) Physical MAC addresses", "d) Error detection codes for frames", "e) None of the above"], answer: 1, isDiagram: false },
              { q: "6. In which OSI layer is data typically compressed before transmission?", options: ["a) Physical", "b) Data Link", "c) Presentation", "d) Network", "e) None of the above"], answer: 2, isDiagram: false }
            ],
            B2: [
              { q: "1. Which of the following is a public IPv4 addresses?", options: ["a) 192.168.5.1/24", "b) 172.16.1.1/16", "c) 10.0.1.100/8", "d) 172.32.17.220/16", "e) None of the above"], answer: 3, isDiagram: false },
              { q: "2. What is the primary function of the Data Link Layer in the OSI model?", options: ["a) Routing packets between networks", "b) Providing reliable node-to-node delivery and framing", "c) Converting data into signals", "d) End-to-end communication", "e) None of the above"], answer: 1, isDiagram: false },
              { q: "3. What is the broadcast address of the subnet 172.16.10.32 with mask 255.255.255.224?", options: ["a) 172.16.10.47", "b) 172.16.10.63", "c) 172.16.10.32", "d) 172.16.10.31", "e) None of the above"], answer: 1, isDiagram: false },
              { q: "4. When sending data, which is the correct order of data units from source to transmission?", options: ["a) Bit -> Frame -> Packet -> Segment -> Data", "b) Data -> Segment -> Packet -> Frame -> Bit", "c) Segment -> Data -> Packet -> Frame -> Bit", "d) Frame -> Packet -> Segment -> Data -> Bit", "e) None of the above"], answer: 1, isDiagram: false },
              { q: "5. What is the correct compressed form of FE80:00ac:0000:0000:1000:0000:0000:fff0/64?", options: ["a) FE80:ac::1000::fff0/64", "b) FE80:ac::1000:0:0:fff0/64", "c) FE80::00AC:1000:0000:0000:fff0/64", "d) FE80:AC:0000::1000:0000:fff0/64", "e) None of the above"], answer: 1, isDiagram: false },
              { q: "6. An IPv6 address begins with the prefix FF00::/8. What type of IPv6 address is this?", options: ["a) Link-Local Address", "b) Unique Local Address", "c) Global Unicast Address", "d) Multicast Address", "e) None of the above"], answer: 3, isDiagram: false }
            ],
            B3: [
              { q: "1. Which protocol is primarily used for transferring files between systems over a network?", options: ["a) DNS", "b) FTP", "c) SSH", "d) SMTP", "e) None of the above"], answer: 1, isDiagram: false },
              { q: "2. Which of the following is the primary function of the Transport Layer in the OSI model?", options: ["a. Determining the physical path", "b. Encrypt/Translate data", "c. Assigning MAC addresses", "d. None of the above"], answer: 3, isDiagram: false },
              { q: "3. What is the broadcast address of the subnet 172.16.10.32 with mask 255.255.255.252?", options: ["a) 172.16.10.47", "b) 172.16.10.63", "c) 172.16.10.32", "d) 172.16.10.31", "e) None of the above"], answer: 4, isDiagram: false },
              { q: "4. At which OSI layer is the sequence number added during data transmission?", options: ["a) Physical", "b) Data Link", "c) Presentation", "d) Network", "e) None of the above"], answer: 4, isDiagram: false },
              { q: "5. Which of the following IPv6 addresses is a valid global address?", options: ["a) FE80::1", "b) FC00::5", "c) FF02::1", "d) 2001:DB8::10", "e) None of the above"], answer: 3, isDiagram: false },
              { q: "6. An IPv6 address begins with the prefix FD00::/8. What type of IPv6 address is this?", options: ["a) Link-Local Address", "b) Unique Local Address", "c) Global Unicast Address", "d) Multicast Address", "e) None of the above"], answer: 1, isDiagram: false }
            ]
          }
        },
        {
          id: "stp",
          badge: "STP",
          title: "اسئلت STP",
          subtitle: "خانة مستقلة تضم كل أسئلة STP ذات الرسوم فقط (بدون تكرار في 2025/2026)",
          selectedModel: "ALL",
          models: {
            "2026-A": [
              { q: "7. [A - Root: SW2] STP port role of interface Fa0/1 on SW1?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 0, isDiagram: true, rootBridge: "SW2" },
              { q: "8. [A - Root: SW2] STP port role of interface Fa0/1 on SW4?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 2, isDiagram: true, rootBridge: "SW2" },
              { q: "9. [A - Root: SW2] STP port role of interface Fa0/2 on SW3?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 2, isDiagram: true, rootBridge: "SW2" },
              { q: "10. [A - Root: SW2] STP port role of interface Fa0/0 on SW1?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 1, isDiagram: true, rootBridge: "SW2" }
            ],
            "2026-B": [
              { q: "7. [B - Root: SW1] STP port role of interface Fa0/1 on SW2?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 0, isDiagram: true, rootBridge: "SW1" },
              { q: "8. [B - Root: SW1] STP port role of interface Fa0/1 on SW4?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 2, isDiagram: true, rootBridge: "SW1" },
              { q: "9. [B - Root: SW1] STP port role of interface Fa0/2 on SW3?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 2, isDiagram: true, rootBridge: "SW1" },
              { q: "10. [B - Root: SW1] STP port role of interface Fa0/0 on SW4?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 0, isDiagram: true, rootBridge: "SW1" }
            ],
            "2026-C": [
              { q: "7. [C - Root: SW3] STP port role of interface Fa0/1 on SW1?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 2, isDiagram: true, rootBridge: "SW3" },
              { q: "8. [C - Root: SW3] STP port role of interface Fa0/1 on SW4?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 2, isDiagram: true, rootBridge: "SW3" },
              { q: "9. [C - Root: SW3] STP port role of interface Fa0/2 on SW3?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 1, isDiagram: true, rootBridge: "SW3" },
              { q: "10. [C - Root: SW3] STP port role of interface Fa0/0 on SW1?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 0, isDiagram: true, rootBridge: "SW3" }
            ],
            "2026-D": [
              { q: "7. [D - Root: SW4] STP port role of interface Fa0/1 on SW1?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 2, isDiagram: true, rootBridge: "SW4" },
              { q: "8. [D - Root: SW4] STP port role of interface Fa0/1 on SW4?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 1, isDiagram: true, rootBridge: "SW4" },
              { q: "9. [D - Root: SW4] STP port role of interface Fa0/2 on SW3?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 2, isDiagram: true, rootBridge: "SW4" },
              { q: "10. [D - Root: SW4] STP port role of interface Fa0/0 on SW1?", options: ["a). Root Port", "b). Designated Port", "c). Non-Designated Port (Blocking)", "d). Alternate Port", "e) None of the above"], answer: 0, isDiagram: true, rootBridge: "SW4" }
            ],
            "2025-A1": [
              { q: "7. [A1 - Root: SW2] STP port role of interface Fa0/0 on SW2?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 1, isDiagram: true, rootBridge: "SW2" },
              { q: "8. [A1 - Root: SW2] STP port role of interface Fa0/1 on SW4?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 2, isDiagram: true, rootBridge: "SW2" },
              { q: "9. [A1 - Root: SW2] STP port role of interface Fa0/0 on SW1?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 1, isDiagram: true, rootBridge: "SW2" },
              { q: "10. [A1 - Root: SW2] STP port role of interface Fa0/0 on SW4?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 0, isDiagram: true, rootBridge: "SW2" }
            ],
            "2025-A2": [
              { q: "7. [A2 - Root: SW1] STP port role of interface Fa0/1 on SW2?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 0, isDiagram: true, rootBridge: "SW1" },
              { q: "8. [A2 - Root: SW1] STP port role of interface Fa0/2 on SW4?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 2, isDiagram: true, rootBridge: "SW1" },
              { q: "9. [A2 - Root: SW1] STP port role of interface Fa0/0 on SW3?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 1, isDiagram: true, rootBridge: "SW1" },
              { q: "10. [A2 - Root: SW1] STP port role of interface Fa0/1 on SW4?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 2, isDiagram: true, rootBridge: "SW1" }
            ],
            "2025-A3": [
              { q: "7. [A3 - Root: SW2] STP port role of interface Fa0/1 on SW3?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 0, isDiagram: true, rootBridge: "SW2" },
              { q: "8. [A3 - Root: SW2] STP port role of interface Fa0/2 on SW4?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 2, isDiagram: true, rootBridge: "SW2" },
              { q: "9. [A3 - Root: SW2] STP port role of interface Fa0/0 on SW1?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 1, isDiagram: true, rootBridge: "SW2" },
              { q: "10. [A3 - Root: SW2] STP port role of interface Fa0/1 on SW4?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 2, isDiagram: true, rootBridge: "SW2" }
            ],
            "2025-B1": [
              { q: "7. [B1 - Root: SW2] STP port role of interface Fa0/0 on SW3?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port", "E. None of the above"], answer: 0, isDiagram: true, rootBridge: "SW2" },
              { q: "8. [B1 - Root: SW2] STP port role of interface Fa0/2 on SW1?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port", "E. None of the above"], answer: 1, isDiagram: true, rootBridge: "SW2" },
              { q: "9. [B1 - Root: SW2] STP port role of interface Fa0/0 on SW1?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port", "E. None of the above"], answer: 1, isDiagram: true, rootBridge: "SW2" },
              { q: "10. [B1 - Root: SW2] STP port role of interface Fa0/1 on SW4?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port", "E. None of the above"], answer: 2, isDiagram: true, rootBridge: "SW2" }
            ],
            "2025-B2": [
              { q: "7. [B2 - Root: SW4] STP port role of interface Fa0/0 on SW2?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 0, isDiagram: true, rootBridge: "SW4" },
              { q: "8. [B2 - Root: SW4] STP port role of interface Fa0/1 on SW1?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 2, isDiagram: true, rootBridge: "SW4" },
              { q: "9. [B2 - Root: SW4] STP port role of interface Fa0/2 on SW3?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 1, isDiagram: true, rootBridge: "SW4" },
              { q: "10. [B2 - Root: SW4] STP port role of interface Fa0/0 on SW1?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 0, isDiagram: true, rootBridge: "SW4" }
            ],
            "2025-B3": [
              { q: "7. [B3 - Root: SW3] STP port role of interface Fa0/1 on SW1?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 0, isDiagram: true, rootBridge: "SW3" },
              { q: "8. [B3 - Root: SW3] STP port role of interface Fa0/2 on SW2?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 2, isDiagram: true, rootBridge: "SW3" },
              { q: "9. [B3 - Root: SW3] STP port role of interface Fa0/0 on SW4?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 1, isDiagram: true, rootBridge: "SW3" },
              { q: "10. [B3 - Root: SW3] STP port role of interface Fa0/1 on SW3?", options: ["A. Root Port", "B. Designated Port", "C. Non-Designated Port (Blocking)", "D. Alternate Port"], answer: 1, isDiagram: true, rootBridge: "SW3" }
            ]
          }
        }
      ]
    };

    let selectedDeckIds = new Set();
    let shuffleEnabled = true;
    let activeQuestions = [];
    let userAnswers = {};
    let openHints = new Set();

    function getDeckQuestionCount(deck) {
      const models = deck.models || {};
      if (deck.selectedModel && deck.selectedModel !== "ALL" && models[deck.selectedModel]) {
        return models[deck.selectedModel].length;
      }
      return Object.values(models).reduce((sum, arr) => sum + arr.length, 0);
    }

    function renderDecks() {
      const list = document.getElementById("decksList");
      list.innerHTML = "";

      QUIZ_DATA.decks.forEach(deck => {
        const isSel = selectedDeckIds.has(deck.id);
        const totalQ = getDeckQuestionCount(deck);
        const modelKeys = Object.keys(deck.models || {});
        const activeModel = deck.selectedModel || "ALL";

        const card = document.createElement("div");
        card.className = "deck-card" + (isSel ? " selected" : "");
        card.innerHTML = `
          <div class="deck-top">
            <div class="deck-num">${deck.badge}</div>
            <div class="deck-body">
              <div class="deck-title">${deck.title}</div>
              <div class="deck-sub">${deck.subtitle}</div>
            </div>
            <div class="deck-meta">
              <div class="q-count">q ${totalQ}</div>
              <div class="check-box">${isSel ? "✓" : ""}</div>
            </div>
          </div>
          <div class="model-pills">
            <button type="button" class="model-btn ${activeModel === "ALL" ? "active" : ""}" data-m="ALL">الكل</button>
            ${modelKeys.map(m => `<button type="button" class="model-btn ${activeModel === m ? "active" : ""}" data-m="${m}">${m}</button>`).join("")}
          </div>
        `;

        card.querySelector(".deck-top").onclick = () => {
          if (selectedDeckIds.has(deck.id)) selectedDeckIds.delete(deck.id);
          else selectedDeckIds.add(deck.id);
          renderDecks();
          updateStartBtn();
        };

        card.querySelectorAll(".model-btn").forEach(btn => {
          btn.onclick = (e) => {
            e.stopPropagation();
            deck.selectedModel = btn.dataset.m;
            selectedDeckIds.add(deck.id);
            renderDecks();
            updateStartBtn();
          };
        });

        list.appendChild(card);
      });
      updateStartBtn();
    }

    function updateStartBtn() {
      const btn = document.getElementById("startBtn");
      if (!selectedDeckIds.size) {
        btn.disabled = true;
        btn.textContent = "اختر وحدة حتى تبدأ";
      } else {
        btn.disabled = false;
        btn.textContent = `ابدأ الاختبار (${selectedDeckIds.size} وحدة محددة)`;
      }
    }

    function startQuiz() {
      userAnswers = {};
      openHints.clear();

      const pool = [];
      QUIZ_DATA.decks.filter(d => selectedDeckIds.has(d.id)).forEach(deck => {
        const models = deck.models || {};
        const entries = (deck.selectedModel && deck.selectedModel !== "ALL" && models[deck.selectedModel])
          ? [[deck.selectedModel, models[deck.selectedModel]]]
          : Object.entries(models);

        entries.forEach(([modelName, arr]) => {
          arr.forEach((q, idx) => {
            pool.push({
              ...q,
              uid: `${deck.id}_${modelName}_${idx}`,
              deckId: deck.id,
              modelName
            });
          });
        });
      });

      if (shuffleEnabled) pool.sort(() => Math.random() - 0.5);
      activeQuestions = pool;

      document.getElementById("lobbyView").classList.add("hidden");
      document.getElementById("managerView").classList.add("hidden");
      document.getElementById("bottomBar").classList.add("hidden");
      document.getElementById("quizView").classList.remove("hidden");
      renderQuiz();
    }

    function recordExternalMastery(q, isCorrect) {
      const m = loadMastery();
      const inc = isCorrect ? 1 : 0;
      if (q.isDiagram || q.deckId === "stp") {
        m.stp.total += 1;
        m.stp.correct += inc;
      } else if (q.deckId === "2025") {
        m.y2025.total += 1;
        m.y2025.correct += inc;
      } else {
        m.y2026.total += 1;
        m.y2026.correct += inc;
      }
      saveMastery(m);
      renderMasteryBoard();
    }

    function renderQuiz() {
      const box = document.getElementById("questionsList");
      box.innerHTML = "";

      activeQuestions.forEach((item, i) => {
        const picked = userAnswers[item.uid];
        const answered = picked !== undefined;
        const isCorrect = answered && picked === item.answer;
        const hintOpen = openHints.has(item.uid);

        const card = document.createElement("div");
        card.className = "quiz-card";
        card.innerHTML = `
          <div class="q-top">
            <span style="color:var(--gold);font-weight:800">
              ${item.isDiagram ? "سؤال رسم STP" : "سؤال " + (i + 1)} · ${item.deckId} (${item.modelName})
            </span>
            <button type="button" class="hint-btn" data-hint="${item.uid}">${hintOpen ? "إخفاء Hint" : "Hint"}</button>
          </div>
          <div style="font-weight:700;line-height:1.6;direction:ltr;text-align:left">${item.q}</div>
          ${hintOpen ? `<div class="hint-box">${buildSmartHint(item)}</div>` : ""}
          ${item.isDiagram ? `<div class="diagram-box">${stpTopologySvg(item.rootBridge || "SW1")}</div>` : ""}
          <div style="margin-top:10px" role="radiogroup">
            ${item.options.map((opt, oIdx) => {
              const cls = ["opt-btn"];
              if (answered) {
                if (oIdx === item.answer) cls.push("ok");
                else if (oIdx === picked) cls.push("bad");
              }
              return `<button type="button" class="${cls.join(" ")}" data-o="${oIdx}" aria-pressed="${picked === oIdx}"><span class="radio-dot"></span><span>${opt}</span></button>`;
            }).join("")}
          </div>
          ${answered ? `<div class="feedback-tag ${isCorrect ? "ok" : "bad"}">${isCorrect ? "صحيح ✓" : "خطأ ✗ — الصحيحة محددة بالأخضر"}</div>` : ""}
        `;

        card.querySelector(".hint-btn").onclick = () => {
          if (openHints.has(item.uid)) openHints.delete(item.uid);
          else openHints.add(item.uid);
          renderQuiz();
        };

        card.querySelectorAll(".opt-btn").forEach(btn => {
          btn.onclick = () => {
            if (userAnswers[item.uid] !== undefined) return;
            const choice = Number(btn.dataset.o);
            userAnswers[item.uid] = choice;
            recordExternalMastery(item, choice === item.answer);
            renderQuiz();
          };
        });
        box.appendChild(card);
      });
      updateSummary();
    }

    function updateSummary() {
      const total = activeQuestions.length;
      const answered = Object.keys(userAnswers).length;
      const correct = activeQuestions.reduce((s, q) => s + (userAnswers[q.uid] === q.answer ? 1 : 0), 0);
      const wrong = answered - correct;
      const pct = answered ? Math.round((correct / answered) * 100) : 0;

      document.getElementById("quizSummary").innerHTML = `
        <div class="score-banner">
          <div>
            <div style="font-weight:900;color:var(--gold);font-size:1.1rem">نتيجة الاختبار المباشرة</div>
            <div style="color:var(--muted);font-size:0.9rem">دقة المحلول: ${pct}% · الأخضر = صح · الأحمر = خطأ</div>
          </div>
          <div class="score-big">${correct} / ${total}</div>
        </div>
        <div class="stats-grid">
          <div class="stat-pill" style="color:var(--ok)">صح: <strong>${correct}</strong></div>
          <div class="stat-pill" style="color:var(--bad)">خطأ: <strong>${wrong}</strong></div>
          <div class="stat-pill">المُجاب: <strong>${answered} / ${total}</strong></div>
        </div>
      `;
    }

    document.getElementById("btnSelectAll").onclick = () => {
      QUIZ_DATA.decks.forEach(d => selectedDeckIds.add(d.id));
      renderDecks();
    };
    document.getElementById("btnClear").onclick = () => { selectedDeckIds.clear(); renderDecks(); };
    document.getElementById("shuffleSwitch").onclick = function () {
      shuffleEnabled = !shuffleEnabled;
      this.classList.toggle("on", shuffleEnabled);
    };
    document.getElementById("startBtn").onclick = startQuiz;
    document.getElementById("btnRetryQuiz").onclick = startQuiz;

    document.getElementById("btnResetMastery").onclick = () => {
      localStorage.removeItem(MASTERY_KEY);
      renderMasteryBoard();
    };

    document.getElementById("btnBackLobby").onclick = () => {
      document.getElementById("quizView").classList.add("hidden");
      document.getElementById("lobbyView").classList.remove("hidden");
      document.getElementById("bottomBar").classList.remove("hidden");
      renderMasteryBoard();
    };

    document.getElementById("btnTheme").onclick = function () {
      document.body.classList.toggle("light");
      this.textContent = document.body.classList.contains("light") ? "Dark Mode" : "Light Mode";
    };

    document.getElementById("btnManager").onclick = () => {
      document.getElementById("jsonArea").value = JSON.stringify(QUIZ_DATA, null, 2);
      document.getElementById("lobbyView").classList.add("hidden");
      document.getElementById("quizView").classList.add("hidden");
      document.getElementById("bottomBar").classList.add("hidden");
      document.getElementById("managerView").classList.remove("hidden");
    };

    document.getElementById("btnCloseManager").onclick = () => {
      document.getElementById("managerView").classList.add("hidden");
      document.getElementById("lobbyView").classList.remove("hidden");
      document.getElementById("bottomBar").classList.remove("hidden");
    };

    document.getElementById("btnAutoHints").onclick = () => {
      try {
        const parsed = JSON.parse(document.getElementById("jsonArea").value);
        (parsed.decks || []).forEach(deck => {
          Object.values(deck.models || {}).forEach(arr => {
            arr.forEach(q => { q.hint = buildSmartHint(q); });
          });
        });
        document.getElementById("jsonArea").value = JSON.stringify(parsed, null, 2);
      } catch (e) {
        alert("خطأ في JSON: " + e.message);
      }
    };

    document.getElementById("btnSaveJson").onclick = () => {
      try {
        const parsed = JSON.parse(document.getElementById("jsonArea").value);
        if (!Array.isArray(parsed.decks)) throw new Error("يجب أن يحتوي JSON على decks");
        QUIZ_DATA = parsed;
        selectedDeckIds.clear();
        document.getElementById("managerView").classList.add("hidden");
        document.getElementById("lobbyView").classList.remove("hidden");
        document.getElementById("bottomBar").classList.remove("hidden");
        renderDecks();
      } catch (e) {
        alert("خطأ في JSON: " + e.message);
      }
    };

    renderMasteryBoard();
    renderDecks();
  </script>
</body>
</html>
