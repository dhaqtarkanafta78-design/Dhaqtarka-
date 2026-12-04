# Dhaqtarka-
Welcome <!DOCTYPE html>
<html lang="so">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dhaqtarka Nafta — Mashruuc Tijaabo</title>
  <style>
    :root {
      --bg: #070b14;
      --card: #101828;
      --card-2: #162238;
      --text: #f3f6fc;
      --muted: #94a3b8;
      --accent: #22d3ee;
      --accent-2: #a855f7;
      --ok: #22c55e;
      --warn: #f59e0b;
      --border: rgba(255, 255, 255, 0.09);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
    }

    body {
      min-height: 100vh;
      background:
        radial-gradient(circle at 15% 15%, rgba(34, 211, 238, 0.14), transparent 35%),
        radial-gradient(circle at 85% 20%, rgba(168, 85, 247, 0.16), transparent 40%),
        var(--bg);
      color: var(--text);
      padding: 24px 16px;
      display: flex;
      justify-content: center;
      align-items: flex-start;
    }

    .app {
      width: 100%;
      max-width: 680px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 24px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.55);
    }

    .header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 20px;
      flex-wrap: wrap;
    }

    .badge {
      display: inline-block;
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 0.6px;
      text-transform: uppercase;
      color: var(--accent);
      background: rgba(34, 211, 238, 0.12);
      border: 1px solid rgba(34, 211, 238, 0.3);
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 6px;
    }

    h1 {
      font-size: 24px;
      line-height: 1.25;
    }

    .sub {
      color: var(--muted);
      font-size: 14px;
      margin-top: 4px;
    }

    .stats {
      display: flex;
      gap: 10px;
    }

    .stat-box {
      background: var(--card-2);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 10px 14px;
      text-align: center;
      min-width: 92px;
    }

    .stat-val {
      font-size: 20px;
      font-weight: 800;
      color: var(--accent);
    }

    .stat-lbl {
      font-size: 11px;
      color: var(--muted);
      margin-top: 2px;
    }

    .section {
      background: var(--card-2);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 18px;
      margin-bottom: 16px;
    }

    .section-title {
      font-size: 15px;
      font-weight: 700;
      margin-bottom: 12px;
      color: #e2e8f0;
    }

    .moods {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
      gap: 10px;
    }

    .mood-btn {
      background: var(--card);
      border: 1px solid var(--border);
      color: var(--text);
      border-radius: 12px;
      padding: 12px;
      cursor: pointer;
      font-size: 14px;
      font-weight: 600;
      transition: 0.2s ease;
    }

    .mood-btn:hover,
    .mood-btn.active {
      border-color: var(--accent);
      background: rgba(34, 211, 238, 0.14);
      transform: translateY(-1px);
    }

    .question-text {
      font-size: 17px;
      font-weight: 600;
      line-height: 1.45;
      margin-bottom: 14px;
    }

    .options {
      display: grid;
      gap: 10px;
    }

    .opt-btn {
      text-align: left;
      background: var(--card);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 13px 15px;
      border-radius: 12px;
      font-size: 14px;
      cursor: pointer;
      transition: 0.2s ease;
    }

    .opt-btn:hover {
      border-color: var(--accent-2);
      background: rgba(168, 85, 247, 0.14);
    }

    .actions {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-top: 8px;
    }

    .primary-btn {
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: #060911;
      font-weight: 800;
      border: none;
      border-radius: 12px;
      padding: 12px 18px;
      cursor: pointer;
      font-size: 14px;
    }

    .ghost-btn {
      background: transparent;
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 16px;
      cursor: pointer;
      font-size: 14px;
    }

    .result-box {
      display: none;
      background: rgba(34, 197, 94, 0.08);
      border: 1px solid rgba(34, 197, 94, 0.35);
      border-radius: 16px;
      padding: 18px;
      margin-top: 12px;
    }

    .result-box.show {
      display: block;
    }

    .result-title {
      font-size: 17px;
      font-weight: 800;
      color: #86efac;
      margin-bottom: 8px;
    }

    .result-msg {
      font-size: 14px;
      line-height: 1.6;
      color: #e2e8f0;
      margin-bottom: 12px;
    }

    .tip-pill {
      display: inline-block;
      background: rgba(245, 158, 11, 0.15);
      border: 1px solid rgba(245, 158, 11, 0.35);
      color: #fcd34d;
      padding: 8px 12px;
      border-radius: 10px;
      font-size: 13px;
    }
  </style>
</head>
<body>
  <main class="app">
    <div class="header">
      <div>
        <span class="badge">Mashruuc Cusub • Tijaabo</span>
        <h1>Dhaqtarka Nafta — Xoog &amp; Niyad</h1>
        <p class="sub">Dooro dareenkaaga maanta, ka jawaab su'aasha, oo qaado talada maanta.</p>
      </div>
      <div class="stats">
        <div class="stat-box">
          <div class="stat-val" id="score">0</div>
          <div class="stat-lbl">Dhibco</div>
        </div>
        <div class="stat-box">
          <div class="stat-val" id="streak">1</div>
          <div class="stat-lbl">Maalin Xiriir</div>
        </div>
      </div>
    </div>

    <section class="section">
      <div class="section-title">1. Sidee tahay maanta?</div>
      <div class="moods" id="moods">
        <button class="mood-btn active" data-mood="Diirran &amp; Diyaar">⚡ Diirran &amp; Diyaar</button>
        <button class="mood-btn" data-mood="Daallan">🔋 Daallan</button>
        <button class="mood-btn" data-mood="Mashquul">🧠 Mashquul</button>
        <button class="mood-btn" data-mood="Fikiraya">🌙 Fikiraya</button>
      </div>
    </section>

    <section class="section">
      <div class="section-title">2. Su'aasha Degdegga ah</div>
      <div class="question-text" id="questionText"></div>
      <div class="options" id="optionsBox"></div>

      <div class="result-box" id="resultBox">
        <div class="result-title" id="resultTitle"></div>
        <div class="result-msg" id="resultMsg"></div>
        <div class="tip-pill" id="tipPill"></div>
      </div>

      <div class="actions">
        <button class="primary-btn" id="nextBtn">Su'aal Cusub</button>
        <button class="ghost-btn" id="resetBtn">Dib u Ekeysii Dhibcaha</button>
      </div>
    </section>
  </main>

  <script>
    const questions = [
      {
        q: "Haddii ay kuu furanto fursad cusub oo aad u baahan tahay inaad degdeg go'aan uga gaarto, maxaad samaynaysaa?",
        opts: [
          { text: "Waxaan eegayaa khatarta iyo faa'iidada, kadibna tallaabo cad ayaan qaadayaa", pts: 25, tip: "Qoraal 3 qodob oo faa'iido ah iyo 2 khatarood ka hor intaadan go'aan gaarin." },
          { text: "Waxaan la tashanayaa qof khibrad leh ama aan waqti yar u siinayaa fikirka", pts: 20, tip: "Wadatashiga degdegga ah wuxuu kaa badbaadiyaa go'aamada degdegga khaldan." },
          { text: "Waan ka gaabsanayaa ilaa aan si buuxda u hubiyo", pts: 15, tip: "Deji waqti kama dambays ah (deadline) si uusan ka gaabsashadu u noqon dib-u-dhac." }
        ]
      },
      {
        q: "Marka mashruuc aad waddo uu ku yeesho caqabad ama gaabis, sidee ayaad uga falcelisaa?",
        opts: [
          { text: "Waxaan u qaybinayaa qaybo yaryar oo maalin walba la qaban karo", pts: 25, tip: "Guusha yar ee maalin kasta ahi waxay dhisaysaa awoodda dhammaystirka." },
          { text: "Waxaan isku dayaa hab cusub ama qalab kale oo fudud", pts: 20, tip: "Beddelka qaabka shaqada mararka qaar waa furaha xalka." },
          { text: "Waxaan yaraystaa cadaadiska nafta oo waan nastaa ka hor inta aanan ku laaban", pts: 15, tip: "Nasashada qorshaysan waxay soo celisaa feejignaanta maskaxda." }
        ]
      },
      {
        q: "Maxaa kugu dhiirrigeliya inaad sii waddo waxaad bilowday xitaa marka natiijadu aysan isla markiiba muuqan?",
        opts: [
          { text: "Himilada fog iyo isbeddelka ay ku yeelan karto mustaqbalkayga", pts: 25, tip: "Xusuuso sababta aad u bilowday marka ay yaraato xamaasaddu." },
          { text: "Nidaamka maalinlaha ah (habit) iyo xisaabtanka nafta", pts: 20, tip: "Nidaamku wuxuu shaqeeyaa xitaa marka dareenkaagu is beddelo." },
          { text: "Taageerada dadka igu xeeran iyo guulaha yaryar ee la gaaro", pts: 15, tip: "U dabbaaldeg guul kasta oo yar si aad u ilaaliso niyadda." }
        ]
      }
    ];

    let currentIdx = 0;
    let selectedMood = "Diirran & Diyaar";
    let score = Number(localStorage.getItem("dn_score") || 0);
    let streak = Number(localStorage.getItem("dn_streak") || 1);

    const scoreEl = document.getElementById("score");
    const streakEl = document.getElementById("streak");
    const questionTextEl = document.getElementById("questionText");
    const optionsBoxEl = document.getElementById("optionsBox");
    const resultBoxEl = document.getElementById("resultBox");
    const resultTitleEl = document.getElementById("resultTitle");
    const resultMsgEl = document.getElementById("resultMsg");
    const tipPillEl = document.getElementById("tipPill");

    function updateStats() {
      scoreEl.textContent = score;
      streakEl.textContent = streak;
      localStorage.setItem("dn_score", score);
      localStorage.setItem("dn_streak", streak);
    }

    function renderQuestion() {
      const item = questions[currentIdx];
      questionTextEl.textContent = item.q;
      optionsBoxEl.innerHTML = "";
      resultBoxEl.classList.remove("show");

      item.opts.forEach((opt) => {
        const btn = document.createElement("button");
        btn.className = "opt-btn";
        btn.textContent = opt.text;
        btn.addEventListener("click", () => {
          score += opt.pts;
          updateStats();

          resultTitleEl.textContent = `Waxaad heshay +${opt.pts} dhibco!`;
          resultMsgEl.textContent =
            `Xaaladdaada maanta waa "${selectedMood}". Jawaabtaadu waxay muujinaysaa inaad leedahay dareen wacyi leh oo kuu horseedi kara horumar joogto ah.`;
          tipPillEl.textContent = `💡 Talo: ${opt.tip}`;
          resultBoxEl.classList.add("show");
        });
        optionsBoxEl.appendChild(btn);
      });
    }

    document.querySelectorAll(".mood-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".mood-btn").forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");
        selectedMood = btn.dataset.mood;
      });
    });

    document.getElementById("nextBtn").addEventListener("click", () => {
      currentIdx = (currentIdx + 1) % questions.length;
      renderQuestion();
    });

    document.getElementById("resetBtn").addEventListener("click", () => {
      score = 0;
      streak = 1;
      updateStats();
      renderQuestion();
    });

    updateStats();
    renderQuestion();
  </script>
</body>
</html>

