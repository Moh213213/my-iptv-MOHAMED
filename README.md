<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>MOH 8K IPTV</title>
  <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
  <style>
    :root {
      --bg-dark: #0b0f19;
      --panel-dark: #111827;
      --accent: #0066ff;
      --accent-glow: #00d4ff;
      --text-main: #f9fafb;
      --text-muted: #9ca3af;
      --border: rgba(255, 255, 255, 0.09);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      width: 100vw;
      height: 100vh;
      overflow: hidden;
      background: var(--bg-dark);
      color: var(--text-main);
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    }

    /* 1. شاشة الافتتاح */
    #splash-screen {
      position: fixed;
      inset: 0;
      z-index: 9999;
      display: flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at center, #162238 0%, #070b12 100%);
      transition: opacity 0.55s ease, visibility 0.55s ease;
    }
    #splash-screen.hide {
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }
    .splash-box {
      text-align: center;
    }
    .splash-logo {
      font-size: 38px;
      font-weight: 900;
      letter-spacing: 2px;
      color: #fff;
      margin-bottom: 14px;
    }
    .splash-logo span {
      color: var(--accent-glow);
    }
    .splash-sub {
      font-size: 13px;
      color: var(--text-muted);
      margin-bottom: 18px;
    }
    .splash-bar {
      width: 240px;
      height: 4px;
      margin: 0 auto;
      border-radius: 999px;
      overflow: hidden;
      background: rgba(255, 255, 255, 0.14);
    }
    .splash-progress {
      width: 0%;
      height: 100%;
      background: linear-gradient(90deg, var(--accent-glow), var(--accent));
      animation: splashFill 2.1s ease forwards;
    }
    @keyframes splashFill {
      to { width: 100%; }
    }

    /* 2. التخطيط الأفقي الرئيسي */
    .app-shell {
      display: flex;
      flex-direction: row;
      width: 100vw;
      height: 100vh;
      overflow: hidden;
    }

    /* القائمة الجانبية للقنوات (كتابة صغيرة ومرتبة) */
    .sidebar {
      width: 270px;
      min-width: 215px;
      max-width: 320px;
      height: 100%;
      background: var(--panel-dark);
      border-left: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }
    .sidebar-header {
      padding: 10px;
      border-bottom: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      gap: 8px;
    }
    .brand-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 13px;
      font-weight: 700;
    }
    .brand-row span {
      color: var(--accent-glow);
    }
    .list-switcher {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      gap: 4px;
    }
    .list-btn {
      padding: 5px 4px;
      font-size: 11px;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: rgba(255, 255, 255, 0.04);
      color: var(--text-main);
      cursor: pointer;
    }
    .list-btn.active {
      background: var(--accent);
      border-color: var(--accent);
      font-weight: 700;
    }
    .search-input {
      width: 100%;
      padding: 6px 8px;
      font-size: 12px;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: rgba(0, 0, 0, 0.35);
      color: #fff;
      outline: none;
    }
    .channel-list {
      flex: 1;
      overflow-y: auto;
      padding: 6px;
    }
    .channel-item {
      display: flex;
      align-items: center;
      gap: 6px;
      padding: 6px 8px;
      margin-bottom: 3px;
      border-radius: 6px;
      font-size: 12px;
      line-height: 1.25;
      cursor: pointer;
      background: rgba(255, 255, 255, 0.025);
      transition: background 0.15s ease;
    }
    .channel-item:hover {
      background: rgba(255, 255, 255, 0.09);
    }
    .channel-item.active {
      background: var(--accent);
      color: #fff;
      font-weight: 600;
    }
    .ch-num {
      min-width: 24px;
      font-size: 10px;
      color: var(--text-muted);
      text-align: center;
    }
    .channel-item.active .ch-num {
      color: #e0f2fe;
    }
    .ch-name {
      flex: 1;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .fav-btn {
      background: none;
      border: none;
      color: #fbbf24;
      font-size: 12px;
      cursor: pointer;
      padding: 0 2px;
    }

    /* 3. منطقة المشغّل الجانبي */
    .stage {
      flex: 1;
      height: 100%;
      padding: 10px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      background: var(--bg-dark);
    }
    .top-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      font-size: 12px;
      color: var(--text-muted);
    }
    .m3u-row {
      display: flex;
      gap: 6px;
      flex: 1;
    }
    .m3u-input {
      flex: 1;
      padding: 5px 8px;
      font-size: 11px;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: var(--panel-dark);
      color: #fff;
      outline: none;
    }
    .action-btn {
      padding: 5px 10px;
      font-size: 11px;
      border-radius: 6px;
      border: none;
      background: var(--accent);
      color: #fff;
      cursor: pointer;
      white-space: nowrap;
    }

    .player-frame {
      position: relative;
      flex: 1;
      width: 100%;
      background: #000;
      border-radius: 10px;
      overflow: hidden;
      border: 1px solid var(--border);
      cursor: pointer;
    }
    .player-frame video {
      width: 100%;
      height: 100%;
      object-fit: contain;
      background: #000;
    }
    .now-playing {
      position: absolute;
      top: 10px;
      right: 10px;
      background: rgba(0, 0, 0, 0.72);
      padding: 4px 10px;
      border-radius: 6px;
      font-size: 12px;
      pointer-events: none;
    }
    .fs-hint {
      position: absolute;
      bottom: 10px;
      left: 10px;
      background: rgba(0, 0, 0, 0.72);
      padding: 4px 9px;
      border-radius: 6px;
      font-size: 11px;
      color: #e5e7eb;
      pointer-events: none;
    }

    /* إجبار التخطيط الأفقي حتى على الشاشات الصغيرة عند عدم التدوير */
    @media (orientation: portrait) {
      .app-shell {
        transform: rotate(90deg);
        transform-origin: top left;
        width: 100vh;
        height: 100vw;
        position: fixed;
        top: 0;
        left: 100vw;
      }
    }
  </style>
</head>
<body>

  <!-- شاشة الافتتاح -->
  <div id="splash-screen">
    <div class="splash-box">
      <div class="splash-logo">MOH <span>8K</span> IPTV</div>
      <div class="splash-sub">جاري تجهيز القنوات والواجهة...</div>
      <div class="splash-bar"><div class="splash-progress"></div></div>
    </div>
  </div>

  <!-- واجهة التطبيق -->
  <div class="app-shell">
    <aside class="sidebar">
      <div class="sidebar-header">
        <div class="brand-row">
          <div>MOH <span>8K</span> IPTV</div>
          <div id="ch-count">0</div>
        </div>
        <div class="list-switcher">
          <button class="list-btn active" data-slot="m3u1">M3U 1</button>
          <button class="list-btn" data-slot="m3u2">M3U 2</button>
          <button class="list-btn" data-slot="favs">المفضلة</button>
        </div>
        <input id="search-input" class="search-input" type="text" placeholder="بحث عن قناة أو فيلم..." />
      </div>
      <div id="channel-list" class="channel-list"></div>
    </aside>

    <main class="stage">
      <div class="top-bar">
        <div class="m3u-row">
          <input id="m3u-url" class="m3u-input" type="url" placeholder="الصق رابط قائمة M3U / M3U8 هنا..." />
          <button id="load-m3u-btn" class="action-btn">تحميل القائمة</button>
        </div>
      </div>

      <div id="player-frame" class="player-frame" title="اضغط لملء الشاشة">
        <video id="video" controls autoplay playsinline></video>
        <div id="now-playing" class="now-playing">اختر قناة أو فيلماً</div>
        <div id="fs-hint" class="fs-hint">اضغط على الفيديو لملء الشاشة</div>
      </div>
    </main>
  </div>

  <script>
    const STORAGE_KEYS = {
      m3u1: "moh_iptv_m3u1_url",
      m3u2: "moh_iptv_m3u2_url",
      favs: "moh_iptv_favorites_v1"
    };

    const DEMO_CHANNELS = [
      { name: "Demo Stream 1 (HLS)", url: "https://test-streams.mux.dev/x36xhzz/x36xhzz.m3u8" },
      { name: "Demo Stream 2 (Big Buck Bunny)", url: "https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4" }
    ];

    let currentSlot = "m3u1";
    let channelsBySlot = { m3u1: [...DEMO_CHANNELS], m3u2: [...DEMO_CHANNELS] };
    let favorites = JSON.parse(localStorage.getItem(STORAGE_KEYS.favs) || "[]");
    let activeChannelUrl = "";
    let hlsInstance = null;

    const videoEl = document.getElementById("video");
    const playerFrame = document.getElementById("player-frame");
    const nowPlayingEl = document.getElementById("now-playing");
    const channelListEl = document.getElementById("channel-list");
    const searchInputEl = document.getElementById("search-input");
    const m3uUrlEl = document.getElementById("m3u-url");
    const chCountEl = document.getElementById("ch-count");

    // إخفاء شاشة الافتتاح
    window.addEventListener("load", () => {
      setTimeout(() => {
        document.getElementById("splash-screen")?.classList.add("hide");
      }, 2200);
      initSlotInputs();
      renderChannels();
    });

    function initSlotInputs() {
      const saved1 = localStorage.getItem(STORAGE_KEYS.m3u1) || "";
      const saved2 = localStorage.getItem(STORAGE_KEYS.m3u2) || "";
      if (saved1) loadM3U(saved1, "m3u1", false);
      if (saved2) loadM3U(saved2, "m3u2", false);
      m3uUrlEl.value = currentSlot === "m3u1" ? saved1 : saved2;
    }

    function parseM3U(text) {
      const lines = text.split(/\r?\n/);
      const items = [];
      let pendingName = "";
      for (const raw of lines) {
        const line = raw.trim();
        if (!line) continue;
        if (line.startsWith("#EXTINF:")) {
          const commaIdx = line.lastIndexOf(",");
          pendingName = commaIdx !== -1 ? line.slice(commaIdx + 1).trim() : "قناة بدون اسم";
        } else if (!line.startsWith("#")) {
          items.push({ name: pendingName || `قناة ${items.length + 1}`, url: line });
          pendingName = "";
        }
      }
      return items;
    }

    async function loadM3U(url, slot = currentSlot, showAlert = true) {
      if (!url) return;
      try {
        const res = await fetch(url);
        const text = await res.text();
        const parsed = parseM3U(text);
        if (parsed.length) {
          channelsBySlot[slot] = parsed;
          localStorage.setItem(STORAGE_KEYS[slot], url);
          if (slot === currentSlot) renderChannels();
        } else if (showAlert) {
          alert("لم يتم العثور على قنوات داخل الرابط.");
        }
      } catch {
        if (showAlert) {
          alert("تعذر جلب القائمة (قد يكون بسبب CORS أو رابط غير مباشر).");
        }
      }
    }

    function isFav(ch) {
      return favorites.some((f) => f.url === ch.url);
    }

    function toggleFav(ch, e) {
      e.stopPropagation();
      if (isFav(ch)) {
        favorites = favorites.filter((f) => f.url !== ch.url);
      } else {
        favorites.push(ch);
      }
      localStorage.setItem(STORAGE_KEYS.favs, JSON.stringify(favorites));
      renderChannels();
    }

    function playChannel(ch) {
      activeChannelUrl = ch.url;
      nowPlayingEl.textContent = ch.name;
      renderChannels();

      if (hlsInstance) {
        hlsInstance.destroy();
        hlsInstance = null;
      }

      if (ch.url.includes(".m3u8") && window.Hls && window.Hls.isSupported()) {
        hlsInstance = new window.Hls();
        hlsInstance.loadSource(ch.url);
        hlsInstance.attachMedia(videoEl);
        hlsInstance.on(window.Hls.Events.MANIFEST_PARSED, () => videoEl.play().catch(() => {}));
      } else {
        videoEl.src = ch.url;
        videoEl.play().catch(() => {});
      }
    }

    function renderChannels() {
      const q = (searchInputEl.value || "").trim().toLowerCase();
      const source = currentSlot === "favs" ? favorites : (channelsBySlot[currentSlot] || []);
      const filtered = source.filter((c) => c.name.toLowerCase().includes(q));

      chCountEl.textContent = filtered.length;
      channelListEl.innerHTML = "";

      filtered.forEach((ch, idx) => {
        const row = document.createElement("div");
        row.className = "channel-item" + (ch.url === activeChannelUrl ? " active" : "");
        row.innerHTML = `
          <span class="ch-num">${idx + 1}</span>
          <span class="ch-name">${ch.name}</span>
          <button class="fav-btn" title="مفضلة">${isFav(ch) ? "★" : "☆"}</button>
        `;
        row.querySelector(".fav-btn").addEventListener("click", (e) => toggleFav(ch, e));
        row.addEventListener("click", () => playChannel(ch));
        channelListEl.appendChild(row);
      });
    }

    // تبديل M3U 1 / M3U 2 / المفضلة
    document.querySelectorAll(".list-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".list-btn").forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");
        currentSlot = btn.dataset.slot;
        if (currentSlot === "m3u1") m3uUrlEl.value = localStorage.getItem(STORAGE_KEYS.m3u1) || "";
        if (currentSlot === "m3u2") m3uUrlEl.value = localStorage.getItem(STORAGE_KEYS.m3u2) || "";
        renderChannels();
      });
    });

    document.getElementById("load-m3u-btn").addEventListener("click", () => {
      const slot = currentSlot === "favs" ? "m3u1" : currentSlot;
      loadM3U(m3uUrlEl.value.trim(), slot, true);
    });

    searchInputEl.addEventListener("input", renderChannels);

    // الضغط على إطار الفيديو لملء الشاشة أو الرجوع
    playerFrame.addEventListener("click", async (e) => {
      if (e.target === videoEl && videoEl.paused && !activeChannelUrl) return;
      try {
        if (!document.fullscreenElement) {
          await playerFrame.requestFullscreen();
          if (screen.orientation?.lock) {
            await screen.orientation.lock("landscape").catch(() => {});
          }
        } else {
          await document.exitFullscreen();
        }
      } catch {}
    });
  </script>
</body>
</html>
