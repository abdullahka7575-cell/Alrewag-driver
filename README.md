<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>الرواق العنابي — بوابة المندوب (فرع الصفا)</title>
  <style>
    :root {
      --bg: #f8f6f6;
      --surface: #ffffff;
      --surface-soft: #fcf8f8;
      --maroon: #6e1c22;
      --maroon-dark: #4f1217;
      --gold: #b88228;
      --gold-bright: #d49b35;
      --text: #221415;
      --muted: #6c585a;
      --border: #e6d8d8;
      --ok: #176637;
      --ok-bg: #e8f6ed;
      --warn: #8c5c12;
      --warn-bg: #fdf4e4;
      --bad: #9c2b2b;
      --bad-bg: #fdeaea;
    }
    * { box-sizing: border-box; font-family: Tahoma, Arial, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); padding-bottom: 40px; }
    .container { max-width: 980px; margin: 0 auto; padding: 14px; }
    h1, h2, h3 { margin: 0; color: var(--maroon); }

    .hero {
      background: linear-gradient(135deg, #ffffff 0%, #fbf3f3 100%);
      border: 1px solid var(--border);
      border-right: 5px solid var(--maroon);
      border-radius: 16px;
      padding: 16px;
      margin-bottom: 14px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      box-shadow: 0 6px 20px rgba(78, 18, 23, 0.06);
    }
    .brand { display: flex; align-items: center; gap: 14px; }
    .logo-wrap {
      width: 72px; height: 72px; border-radius: 50%;
      overflow: hidden; border: 3px solid var(--gold);
      background: var(--maroon); flex-shrink: 0;
      display: flex; align-items: center; justify-content: center;
    }
    .logo-wrap img { width: 72px; height: 72px; object-fit: contain; display: block; }

    .controls { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
    button, a.btn {
      border: none; border-radius: 10px; font-weight: bold;
      cursor: pointer; text-decoration: none; display: inline-flex;
      align-items: center; justify-content: center; gap: 6px;
      padding: 10px 14px; font-size: 13px;
    }
    .btn-primary { background: var(--maroon); color: #fff; }
    .btn-success { background: var(--ok); color: #fff; }
    .btn-gold { background: var(--gold); color: #fff; }
    .btn-secondary { background: #fff; color: var(--maroon); border: 1px solid var(--maroon); }
    button:disabled { opacity: 0.55; cursor: not-allowed; }

    .tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 14px; }
    .tab {
      background: var(--surface); border: 1px solid var(--border);
      color: var(--text); padding: 12px; border-radius: 12px; font-size: 14px;
    }
    .tab.active { background: var(--maroon); color: #fff; border-color: var(--maroon-dark); }

    .stats {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 10px; margin-bottom: 14px;
    }
    .stat {
      background: var(--surface); border: 1px solid var(--border);
      border-radius: 12px; padding: 12px 14px;
    }
    .stat small { color: var(--muted); display: block; font-size: 12px; }
    .stat strong { color: var(--maroon); font-size: 18px; }

    .card {
      background: var(--surface); border: 1px solid var(--border);
      border-radius: 14px; padding: 15px; margin-bottom: 12px;
      box-shadow: 0 3px 12px rgba(0,0,0,0.04);
    }
    .card.new-alert { border: 2px solid var(--gold-bright); box-shadow: 0 6px 22px rgba(184, 130, 40, 0.22); }
    .card-top {
      display: flex; flex-wrap: wrap; justify-content: space-between;
      align-items: center; gap: 8px; border-bottom: 1px solid #f0e6e6;
      padding-bottom: 10px; margin-bottom: 10px;
    }
    .badge {
      padding: 4px 10px; border-radius: 20px; font-size: 12px; font-weight: bold;
    }
    .b-warn { background: var(--warn-bg); color: var(--warn); border: 1px solid #ebd09e; }
    .b-ok { background: var(--ok-bg); color: var(--ok); border: 1px solid #9fd4b3; }
    .b-info { background: #eef3ff; color: #24478f; border: 1px solid #b9ccf5; }

    .info-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 8px; margin-bottom: 10px; font-size: 13px;
    }
    .info-box {
      background: var(--surface-soft); border: 1px solid var(--border);
      border-radius: 10px; padding: 10px;
    }
    .items-box {
      background: #fff; border: 1px solid var(--border);
      border-radius: 10px; padding: 10px 12px; white-space: pre-line;
      font-size: 13px; margin-bottom: 12px;
    }
    .actions { display: flex; flex-wrap: wrap; gap: 8px; }

    .alert-banner {
      display: none; background: var(--maroon); color: #fff;
      border: 2px solid var(--gold-bright); border-radius: 14px;
      padding: 14px 16px; margin-bottom: 14px;
      justify-content: space-between; align-items: center; gap: 10px;
      animation: pulse 1.2s infinite;
    }
    @keyframes pulse { 0%,100% { transform: scale(1); } 50% { transform: scale(1.01); } }

    .toast {
      position: fixed; top: 16px; left: 50%; transform: translateX(-50%);
      background: var(--maroon); color: #fff; border: 1px solid var(--gold-bright);
      padding: 10px 18px; border-radius: 10px; font-size: 13px; font-weight: bold;
      display: none; z-index: 999;
    }
    .empty {
      text-align: center; padding: 28px; color: var(--muted);
      background: var(--surface); border: 1px solid var(--border); border-radius: 14px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header class="hero">
      <div class="brand">
        <div class="logo-wrap">
          <img src="logo.png" alt="الرواق العنابي" onerror="this.style.display='none'" />
        </div>
        <div>
          <h1>الرواق العنابي — بوابة المندوب</h1>
          <div style="font-size:13px; color:var(--muted); margin-top:4px;">
            فرع الصفا • تحديث تلقائي كل 4 ثوانٍ • <span id="connStatus">جاري الاتصال...</span>
          </div>
        </div>
      </div>
      <div class="controls">
        <button id="soundToggleBtn" class="btn-gold" type="button" onclick="toggleSound()">🔊 الصوت مفعّل</button>
        <button class="btn-secondary" type="button" onclick="playLoudAlert(true)">🔔 اختبار الصوت</button>
        <button class="btn-primary" type="button" onclick="syncOrders(true)">↻ تحديث</button>
      </div>
    </header>

    <div id="newOrderBanner" class="alert-banner">
      <div>
        <strong style="font-size:15px;">🚨 وصل طلب توصيل جديد!</strong>
        <div id="newOrderBannerText" style="font-size:12px; opacity:0.95; margin-top:2px;"></div>
      </div>
      <button class="btn-gold" type="button" onclick="stopAlertLoop()">إيقاف التنبيه</button>
    </div>

    <section class="stats">
      <div class="stat"><small>طلبات التوصيل النشطة</small><strong id="statActive">0</strong></div>
      <div class="stat"><small>مُسلّم اليوم</small><strong id="statDoneToday">0</strong></div>
      <div class="stat"><small>إجمالي اليوم</small><strong id="statTotalToday">0 ر.س</strong></div>
      <div class="stat"><small>كاش / شبكة (اليوم)</small><strong id="statPaymentSplit">0 / 0</strong></div>
    </section>

    <div class="tabs">
      <button id="tabActive" class="tab active" type="button" onclick="switchTab('active')">الطلبات الحالية (<span id="tabActiveCount">0</span>)</button>
      <button id="tabHistory" class="tab" type="button" onclick="switchTab('history')">سجل طلبات اليوم (<span id="tabHistoryCount">0</span>)</button>
    </div>

    <main id="ordersList"></main>
  </div>

  <div id="toast" class="toast"></div>

  <script>
    const FIREBASE_DB_URL = 'https://alrewaq-alennaby-default-rtdb.asia-southeast1.firebasedatabase.app';
    const SEEN_ORDERS_KEY = 'ALREWAQ_DRIVER_SEEN_ORDERS_V1';
    const SOUND_ENABLED_KEY = 'ALREWAQ_DRIVER_SOUND_V1';

    let orders = [];
    let currentTab = 'active';
    let soundEnabled = localStorage.getItem(SOUND_ENABLED_KEY) !== 'false';
    let seenIds = new Set(JSON.parse(localStorage.getItem(SEEN_ORDERS_KEY) || '[]'));
    let firstLoad = true;
    let audioCtx = null;
    let alertTimer = null;

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.style.display = 'block';
      clearTimeout(window._t);
      window._t = setTimeout(() => { el.style.display = 'none'; }, 3000);
    }

    function escapeHtml(s) {
      return String(s ?? '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
    }

    function toggleSound() {
      soundEnabled = !soundEnabled;
      localStorage.setItem(SOUND_ENABLED_KEY, String(soundEnabled));
      updateSoundBtn();
      if (soundEnabled) playLoudAlert(true);
      else stopAlertLoop();
    }

    function updateSoundBtn() {
      const btn = document.getElementById('soundToggleBtn');
      btn.textContent = soundEnabled ? '🔊 الصوت مفعّل' : '🔇 الصوت مكتوم';
      btn.className = soundEnabled ? 'btn-gold' : 'btn-secondary';
    }

    function beepOnce() {
      if (!soundEnabled) return;
      try {
        const Ctx = window.AudioContext || window.webkitAudioContext;
        if (!Ctx) return;
        if (!audioCtx) audioCtx = new Ctx();
        if (audioCtx.state === 'suspended') audioCtx.resume();

        const now = audioCtx.currentTime;
        const notes = [880, 1174.66, 880, 1318.51];
        notes.forEach((freq, i) => {
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(freq, now + i * 0.14);
          gain.gain.setValueAtTime(0.001, now + i * 0.14);
          gain.gain.exponentialRampToValueAtTime(0.45, now + i * 0.14 + 0.02);
          gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.14 + 0.13);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(now + i * 0.14);
          osc.stop(now + i * 0.14 + 0.14);
        });
      } catch (e) {}
    }

    function playLoudAlert(singleOnly = false) {
      beepOnce();
      if (singleOnly) return;
      stopAlertLoop();
      let count = 0;
      alertTimer = setInterval(() => {
        count += 1;
        beepOnce();
        if (count >= 8) stopAlertLoop();
      }, 1500);
    }

    function stopAlertLoop() {
      clearInterval(alertTimer);
      alertTimer = null;
      document.getElementById('newOrderBanner').style.display = 'none';
    }

    function extractPhone(o) {
      if (o.phone) return String(o.phone).replace(/[^\d+]/g, '');
      const m = String(o.customer || '').match(/(05\d{8}|\+9665\d{8}|9665\d{8})/);
      return m ? m[1] : '';
    }

    function extractMapUrl(o) {
      if (o.mapLink && /^https?:\/\//i.test(o.mapLink.trim())) return o.mapLink.trim();
      const txt = String(o.customer || '') + ' ' + String(o.houseDetails || '');
      const m = txt.match(/https?:\/\/[^\s|]+/i);
      if (m) return m[0];
      const coord = txt.match(/(-?\d{1,2}\.\d+),\s*(-?\d{1,3}\.\d+)/);
      if (coord) return `https://maps.google.com/?q=${coord[1]},${coord[2]}`;
      return '';
    }

    function extractPayment(o) {
      if (o.payment) return String(o.payment);
      const m = String(o.customer || '').match(/الدفع:\s*([^|]+)/);
      if (m) return m[1].trim();
      const txt = String(o.customer || '');
      if (txt.includes('كاش')) return 'كاش عند الاستلام';
      if (txt.includes('شبكة') || txt.includes('مدى')) return 'شبكة / مدى';
      if (txt.includes('Apple')) return 'Apple Pay / تحويل';
      return 'غير محدد';
    }

    function extractCustomerName(o) {
      const raw = String(o.customer || '').split('(')[0].trim();
      return raw || 'عميل الرواق';
    }

    function isTodayOrder(o) {
      const d = o.createdDate || o.date;
      if (d) {
        const today = new Date().toISOString().slice(0, 10);
        return String(d).slice(0, 10) === today;
      }
      return true;
    }

    function statusLabel(st) {
      return ({
        NEW: 'طلب جديد',
        PREPARING: 'قيد التحضير',
        READY: 'جاهز',
        OUT: 'مع المندوب (جاري التوصيل)',
        DONE: 'تم تسليم الطلب',
        REJECTED: 'مرفوض'
      })[st] || st;
    }

    function switchTab(tab) {
      currentTab = tab;
      document.getElementById('tabActive').classList.toggle('active', tab === 'active');
      document.getElementById('tabHistory').classList.toggle('active', tab === 'history');
      render();
    }

    async function updateOrderStatus(orderId, status) {
      try {
        const res = await fetch(`${FIREBASE_DB_URL}/orders/${encodeURIComponent(orderId)}/status.json`, {
          method: 'PUT',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(status)
        });
        if (!res.ok) throw new Error('HTTP ' + res.status);
        await fetch(`${FIREBASE_DB_URL}/meta/rev.json`, {
          method: 'PUT',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(Date.now())
        });
        orders = orders.map(o => String(o.id) === String(orderId) ? { ...o, status } : o);
        render();
        showToast(status === 'DONE' ? `تم تحديث الطلب #${orderId} إلى: تم تسليم الطلب` : `تم تحديث حالة الطلب #${orderId}`);
      } catch (e) {
        showToast('تعذر تحديث حالة الطلب، تحقق من الصلاحيات أو الاتصال');
      }
    }

    async function syncOrders(manual = false) {
      try {
        const res = await fetch(`${FIREBASE_DB_URL}/orders.json`, { cache: 'no-store' });
        if (!res.ok) throw new Error('HTTP');
        const data = await res.json();
        const list = !data ? [] : (Array.isArray(data) ? data.filter(Boolean) : Object.entries(data).map(([k, v]) => ({ id: k, ...(v || {}) })));
        const deliveryOrders = list.filter(o => o && o.type === 'DELIVERY');

        const newArrivals = deliveryOrders.filter(o =>
          ['NEW', 'PREPARING', 'READY', 'OUT'].includes(o.status) && !seenIds.has(String(o.id))
        );

        deliveryOrders.forEach(o => seenIds.add(String(o.id)));
        localStorage.setItem(SEEN_ORDERS_KEY, JSON.stringify([...seenIds].slice(-300)));

        orders = deliveryOrders.sort((a, b) => Number(b.id) - Number(a.id));
        document.getElementById('connStatus').textContent = 'متصل مباشرة';

        if (!firstLoad && newArrivals.length > 0) {
          const first = newArrivals[0];
          document.getElementById('newOrderBannerText').textContent =
            `طلب #${first.id} — الحي: ${first.district || 'غير محدد'} — الإجمالي: ${Number(first.total || 0)} ر.س (${extractPayment(first)})`;
          document.getElementById('newOrderBanner').style.display = 'flex';
          playLoudAlert(false);
          if ('Notification' in window && Notification.permission === 'granted') {
            new Notification('الرواق العنابي — طلب توصيل جديد', {
              body: `طلب #${first.id} (${Number(first.total || 0)} ر.س)`
            });
          }
        }
        firstLoad = false;
        render();
        if (manual) showToast('تم تحديث الطلبات');
      } catch (e) {
        document.getElementById('connStatus').textContent = 'تعذر الاتصال (إعادة المحاولة...)';
      }
    }

    function render() {
      const activeList = orders.filter(o => ['NEW', 'PREPARING', 'READY', 'OUT'].includes(o.status));
      const todayDone = orders.filter(o => o.status === 'DONE' && isTodayOrder(o));

      const totalToday = todayDone.reduce((s, o) => s + (Number(o.total) || 0), 0);
      const cashCount = todayDone.filter(o => extractPayment(o).includes('كاش')).length;
      const cardCount = todayDone.length - cashCount;

      document.getElementById('statActive').textContent = String(activeList.length);
      document.getElementById('statDoneToday').textContent = String(todayDone.length);
      document.getElementById('statTotalToday').textContent = `${totalToday} ر.س`;
      document.getElementById('statPaymentSplit').textContent = `${cashCount} / ${cardCount}`;
      document.getElementById('tabActiveCount').textContent = String(activeList.length);
      document.getElementById('tabHistoryCount').textContent = String(todayDone.length);

      const list = currentTab === 'active' ? activeList : todayDone;
      const box = document.getElementById('ordersList');

      if (!list.length) {
        box.innerHTML = `<div class="empty">${currentTab === 'active' ? 'لا توجد طلبات توصيل نشطة حالياً.' : 'لا توجد طلبات مسلّمة في سجل اليوم حتى الآن.'}</div>`;
        return;
      }

      box.innerHTML = list.map(o => {
        const phone = extractPhone(o);
        const mapUrl = extractMapUrl(o);
        const payment = extractPayment(o);
        const name = extractCustomerName(o);
        const isDone = o.status === 'DONE';
        const isNew = o.status === 'NEW';

        return `
          <article class="card ${isNew ? 'new-alert' : ''}">
            <div class="card-top">
              <div>
                <strong>طلب توصيل #${escapeHtml(o.id)}</strong>
                <span style="color:var(--muted); font-size:12px; margin-right:8px;">${escapeHtml(o.createdAt || '')}</span>
              </div>
              <span class="badge ${isDone ? 'b-ok' : (isNew ? 'b-warn' : 'b-info')}">${escapeHtml(statusLabel(o.status))}</span>
            </div>

            <div class="info-grid">
              <div class="info-box"><strong>العميل:</strong> ${escapeHtml(name)}</div>
              <div class="info-box"><strong>الجوال:</strong> ${phone ? `<a href="tel:${escapeHtml(phone)}" style="color:var(--maroon); font-weight:bold;">${escapeHtml(phone)}</a>` : 'غير متوفر'}</div>
              <div class="info-box"><strong>الحساب / الدفع:</strong> <span style="color:var(--maroon); font-weight:bold;">${Number(o.total || 0)} ر.س</span> — ${escapeHtml(payment)}</div>
              <div class="info-box"><strong>الحي / التفاصيل:</strong> ${escapeHtml(o.district || '')} ${o.houseDetails ? '• ' + escapeHtml(o.houseDetails) : ''}</div>
            </div>

            <div class="items-box">${escapeHtml(o.itemsSummary || 'بدون تفاصيل أصناف')}</div>

            <div class="actions">
              ${mapUrl ? `<a class="btn btn-primary" href="${escapeHtml(mapUrl)}" target="_blank" rel="noopener">🗺️ فتح الموقع في قوقل ماب</a>` : ''}
              ${phone ? `<a class="btn btn-secondary" href="tel:${escapeHtml(phone)}">📞 اتصال بالعميل</a>` : ''}
              ${o.status !== 'OUT' && !isDone ? `<button class="btn btn-gold" type="button" onclick="updateOrderStatus('${escapeHtml(o.id)}', 'OUT')">🛵 خرجت بالطلب</button>` : ''}
              ${!isDone ? `<button class="btn btn-success" type="button" onclick="updateOrderStatus('${escapeHtml(o.id)}', 'DONE')">✅ تم تسليم الطلب</button>` : ''}
            </div>
          </article>
        `;
      }).join('');
    }

    updateSoundBtn();
    if ('Notification' in window && Notification.permission === 'default') {
      Notification.requestPermission().catch(() => {});
    }
    syncOrders(false);
    setInterval(() => syncOrders(false), 4000);
  </script>
</body>
</html>
