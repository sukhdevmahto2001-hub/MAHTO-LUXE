index.html

<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>JARVIS & माया - Mahto Minutes Pro</title>
  <style>
    :root {
      --bg-dark: #07090e;
      --card-bg: #101522;
      --jarvis-color: #00d4ff;
      --maya-color: #ff4da6;
      --gold-accent: #f5c542;
      --text-main: #f1f5f9;
      --text-muted: #94a3b8;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, sans-serif; }
    body { background-color: var(--bg-dark); color: var(--text-main); min-height: 100vh; padding: 16px; padding-bottom: 40px; }
    #lock-screen { position: fixed; inset: 0; background: var(--bg-dark); z-index: 99999; display: flex; flex-direction: column; justify-content: center; align-items: center; padding: 24px; text-align: center; transition: opacity 0.3s ease; }
    #lock-screen.unlocked { opacity: 0; pointer-events: none; }
    .lock-box { background: var(--card-bg); padding: 24px; border-radius: 20px; width: 100%; max-width: 340px; border: 1px solid rgba(245, 197, 66, 0.3); }
    .pin-dots { display: flex; justify-content: center; gap: 12px; margin: 20px 0; }
    .pin-dot { width: 16px; height: 16px; border-radius: 50%; border: 2px solid var(--gold-accent); }
    .pin-dot.filled { background: var(--gold-accent); }
    .keypad { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-top: 16px; }
    .key-btn { background: rgba(255, 255, 255, 0.06); border: 1px solid rgba(255, 255, 255, 0.1); color: var(--text-main); font-size: 20px; font-weight: 700; padding: 16px; border-radius: 14px; cursor: pointer; }
    #screen-border { position: fixed; inset: 0; pointer-events: none; z-index: 9999; transition: all 0.35s ease; }
    body.mode-jarvis #screen-border { border: 6px solid var(--jarvis-color); box-shadow: inset 0 0 28px rgba(0, 212, 255, 0.7); }
    body.mode-maya #screen-border { border: 6px solid var(--maya-color); box-shadow: inset 0 0 28px rgba(255, 77, 166, 0.7); }
    .header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; }
    .privacy-badge { font-size: 11px; background: rgba(16, 185, 129, 0.15); color: #34d399; padding: 4px 10px; border-radius: 999px; font-weight: 600; }
    .clock { font-size: 13px; color: var(--gold-accent); font-weight: 600; }
    .mode-switch { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 18px; }
    .mode-btn { padding: 12px; border-radius: 14px; border: 2px solid transparent; background: var(--card-bg); color: var(--text-main); font-weight: 700; cursor: pointer; }
    .mode-btn.jarvis.active { border-color: var(--jarvis-color); background: rgba(0, 212, 255, 0.14); color: var(--jarvis-color); }
    .mode-btn.maya.active { border-color: var(--maya-color); background: rgba(255, 77, 166, 0.14); color: var(--maya-color); }
    .core-card { background: var(--card-bg); border-radius: 20px; padding: 20px 16px; text-align: center; border: 1px solid rgba(255, 255, 255, 0.08); margin-bottom: 16px; }
    .avatar-ring { width: 124px; height: 124px; margin: 0 auto 12px; border-radius: 50%; padding: 4px; }
    body.mode-jarvis .avatar-ring { background: linear-gradient(135deg, #00d4ff, #0051ff); }
    body.mode-maya .avatar-ring { background: linear-gradient(135deg, #ff4da6, #a855f7); }
    .avatar-img { width: 100%; height: 100%; border-radius: 50%; object-fit: cover; background: #1e293b; display: block; }
    .assistant-title { font-size: 20px; font-weight: 800; }
    .status-text { font-size: 13px; color: var(--text-muted); margin: 6px 0 14px; min-height: 36px; }
    .mic-btn { width: 100%; padding: 14px; border-radius: 14px; border: none; font-size: 16px; font-weight: 700; cursor: pointer; color: #05070c; }
    body.mode-jarvis .mic-btn { background: var(--jarvis-color); }
    body.mode-maya .mic-btn { background: var(--maya-color); color: #fff; }
    .cmd-row { display: flex; gap: 8px; margin-top: 10px; }
    input { width: 100%; padding: 10px 12px; border-radius: 10px; border: 1px solid rgba(255, 255, 255, 0.14); background: #090d16; color: #fff; font-size: 14px; }
    .action-btn { padding: 10px 14px; border-radius: 10px; border: none; background: var(--gold-accent); color: #000; font-weight: 700; cursor: pointer; white-space: nowrap; }
    .section-card { background: var(--card-bg); border-radius: 16px; padding: 14px; margin-bottom: 14px; border: 1px solid rgba(255, 255, 255, 0.07); }
    .section-title { font-size: 14px; font-weight: 700; color: var(--gold-accent); margin-bottom: 10px; }
    .list-item { display: flex; justify-content: space-between; align-items: center; padding: 8px 10px; background: rgba(255, 255, 255, 0.04); border-radius: 10px; margin-top: 8px; font-size: 13px; }
    .del-btn { background: rgba(239, 68, 68, 0.2); color: #f87171; border: none; padding: 4px 8px; border-radius: 6px; cursor: pointer; }
    .calc-result, .ad-box-result { margin-top: 10px; padding: 10px; background: rgba(245, 197, 66, 0.08); border: 1px dashed var(--gold-accent); border-radius: 10px; font-size: 13px; line-height: 1.6; }
    .sub-box { background: linear-gradient(135deg, rgba(245, 197, 66, 0.15), rgba(16, 21, 34, 0.9)); border: 1px solid var(--gold-accent); border-radius: 14px; padding: 14px; text-align: center; margin-bottom: 14px; }
  </style>
</head>
<body class="mode-jarvis">

  <div id="lock-screen">
    <div class="lock-box">
      <h3 style="color:var(--gold-accent); margin-bottom: 6px;">🔐 प्राइवेसी लॉक</h3>
      <p style="font-size: 12px; color: var(--text-muted);">4-अंकों का गुप्त पिन (डिफ़ॉल्ट: <b>1234</b>)</p>
      <div class="pin-dots">
        <div class="pin-dot" id="d0"></div><div class="pin-dot" id="d1"></div><div class="pin-dot" id="d2"></div><div class="pin-dot" id="d3"></div>
      </div>
      <div class="keypad">
        <button class="key-btn" onclick="pressKey(1)">1</button><button class="key-btn" onclick="pressKey(2)">2</button><button class="key-btn" onclick="pressKey(3)">3</button>
        <button class="key-btn" onclick="pressKey(4)">4</button><button class="key-btn" onclick="pressKey(5)">5</button><button class="key-btn" onclick="pressKey(6)">6</button>
        <button class="key-btn" onclick="pressKey(7)">7</button><button class="key-btn" onclick="pressKey(8)">8</button><button class="key-btn" onclick="pressKey(9)">9</button>
        <button class="key-btn" onclick="clearPin()" style="font-size: 14px; color:#f87171;">रीसेट</button><button class="key-btn" onclick="pressKey(0)">0</button><button class="key-btn" onclick="deletePin()" style="font-size: 14px; color:var(--gold-accent);">⌫</button>
      </div>
    </div>
  </div>

  <div id="screen-border"></div>

  <div class="header">
    <span class="privacy-badge">🔒 100% Local & Private</span>
    <span class="clock" id="live-clock">--:--</span>
  </div>

  <div class="mode-switch">
    <button class="mode-btn jarvis active" id="btn-jarvis" onclick="setMode('jarvis')">🔵 JARVIS</button>
    <button class="mode-btn maya" id="btn-maya" onclick="setMode('maya')">🩷 माया (Maya)</button>
  </div>

  <div class="core-card">
    <div class="avatar-ring"><img id="avatar-display" class="avatar-img" alt="Face" /></div>
    <div class="assistant-title" id="assistant-name">JARVIS</div>
    <div class="status-text" id="assistant-reply">हुक्म दीजिए सुखदेव, जार्विस तैयार है।</div>
    <button class="mic-btn" onclick="startListening()">🎙️ बोलकर कमांड दें</button>
  </div>

  <div class="sub-box">
    <h4 style="color:var(--gold-accent); margin-bottom: 4px;">👑 Mahto Minutes मेंबरशिप</h4>
    <p style="font-size: 12px; color: var(--text-muted); margin-bottom: 10px;" id="sub-status">स्टेटस: एक्टिव</p>
    <button class="action-btn" style="width:100%; font-size:15px;" onclick="openRechargePortal()">💳 ₹299 का रिचार्ज करें</button>
  </div>

  <div class="section-card">
    <div class="section-title">🎬 वेंडर AI वीडियो ऐड (30 दिन)</div>
    <div class="cmd-row">
      <input type="text" id="vendor-name" placeholder="दुकान का नाम..." />
      <button class="action-btn" onclick="activateVendorAd()">चलाएं</button>
    </div>
    <div id="ad-output" class="ad-box-result" style="display:none;"></div>
  </div>

  <div class="section-card">
    <div class="section-title">💳 Mahto Minutes कैलकुलेटर (Min 20%)</div>
    <div class="cmd-row">
      <input type="number" id="order-amt" placeholder="ऑर्डर राशि (₹)..." />
      <button class="action-btn" onclick="calculateSplit()">हिसाब</button>
    </div>
    <div id="calc-output" class="calc-result" style="display:none;"></div>
  </div>

  <div class="section-card">
    <div class="section-title">🚀 टास्क बोर्ड</div>
    <div class="cmd-row">
      <input type="text" id="task-input" placeholder="नया टास्क..." />
      <button class="action-btn" onclick="addTask()">जोड़ें</button>
    </div>
    <div id="task-list"></div>
  </div>

  <script>
    let enteredPin = "";
    const correctPin = localStorage.getItem('ai_app_pin') || "1234";
    function updatePinDots() {
      for (let i = 0; i < 4; i++) {
        document.getElementById('d' + i).classList.toggle('filled', i < enteredPin.length);
      }
    }
    function pressKey(num) {
      if (enteredPin.length < 4) {
        enteredPin += num;
        updatePinDots();
        if (enteredPin.length === 4) setTimeout(verifyPin, 200);
      }
    }
    function deletePin() { if (enteredPin.length > 0) { enteredPin = enteredPin.slice(0, -1); updatePinDots(); } }
    function clearPin() { enteredPin = ""; updatePinDots(); }
    function verifyPin() {
      if (enteredPin === correctPin) {
        document.getElementById('lock-screen').classList.add('unlocked');
        respond("लॉक खुल गया है!");
      } else { alert("गलत पिन (1234 डालें)"); clearPin(); }
    }

    let currentMode = localStorage.getItem('ai_active_mode') || 'jarvis';
    function setMode(mode, silent = false) {
      currentMode = mode;
      localStorage.setItem('ai_active_mode', mode);
      document.body.className = 'mode-' + mode;
      document.getElementById('btn-jarvis').classList.toggle('active', mode === 'jarvis');
      document.getElementById('btn-maya').classList.toggle('active', mode === 'maya');
      document.getElementById('assistant-name').textContent = mode === 'jarvis' ? 'JARVIS' : 'माया';
      if (!silent) respond(mode === 'jarvis' ? "जार्विस एक्टिव है।" : "माया हाजिर है।");
    }
    function respond(text) {
      document.getElementById('assistant-reply').textContent = text;
      if ('speechSynthesis' in window) {
        window.speechSynthesis.cancel();
        const utter = new SpeechSynthesisUtterance(text);
        utter.lang = 'hi-IN';
        window.speechSynthesis.speak(utter);
      }
    }
    function openRechargePortal() {
      localStorage.setItem('sub_active', 'true');
      document.getElementById('sub-status').textContent = "स्टेटस: एक्टिव (₹299 सफल)";
      respond("₹299 का रिचार्ज सफल रहा!");
      alert("रिचार्ज सफल!");
    }
    function activateVendorAd() {
      const vName = document.getElementById('vendor-name').value.trim();
      const outBox = document.getElementById('ad-output');
      if (!vName) return;
      const expiry = new Date(); expiry.setDate(expiry.getDate() + 30);
      outBox.style.display = 'block';
      outBox.innerHTML = `🎬 <b>${vName}</b> का ऐड लाइव है!<br>⏳ वैधता: 30 दिन (${expiry.toLocaleDateString('hi-IN')})`;
      respond(`${vName} का वीडियो ऐड लाइव कर दिया गया है।`);
      document.getElementById('vendor-name').value = '';
    }
    function calculateSplit() {
      const amount = parseFloat(document.getElementById('order-amt').value);
      const outBox = document.getElementById('calc-output');
      if (!amount || amount <= 0) return;
      let rate = amount > 1000 ? 0.22 : 0.20;
      outBox.style.display = 'block';
      outBox.innerHTML = `📊 अमाउंट: ₹${amount}<br>🏢 Mahto Minutes (${rate*100}%): ₹${amount*rate}<br>🛵 राइडर Payout: ₹${amount*(1-rate)}`;
    }
    function addTask() {
      const val = document.getElementById('task-input').value.trim();
      if (!val) return;
      const tasks = JSON.parse(localStorage.getItem('ai_tasks') || '[]');
      tasks.push(val);
      localStorage.setItem('ai_tasks', JSON.stringify(tasks));
      document.getElementById('task-input').value = '';
      renderTasks();
    }
    function deleteTask(idx) {
      const tasks = JSON.parse(localStorage.getItem('ai_tasks') || '[]');
      tasks.splice(idx, 1);
      localStorage.setItem('ai_tasks', JSON.stringify(tasks));
      renderTasks();
    }
    function renderTasks() {
      const tasks = JSON.parse(localStorage.getItem('ai_tasks') || '[]');
      document.getElementById('task-list').innerHTML = tasks.map((t, i) => `
        <div class="list-item"><span>✅ ${t}</span><button class="del-btn" onclick="deleteTask(${i})">✕</button></div>
      `).join('');
    }
    setMode(currentMode, true);
    renderTasks();
  </script>
</body>
</html>
