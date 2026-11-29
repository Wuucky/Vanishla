<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Vanishla — Minecraft Sunucusu</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: Arial, Helvetica, sans-serif;
      background: #0d0f14;
      color: #f3f4f6;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }
    header {
      max-width: 920px;
      margin: 60px auto 30px;
      padding: 0 20px;
      text-align: center;
    }
    .logo {
      font-size: 3rem;
      font-weight: 700;
      letter-spacing: 1px;
      background: linear-gradient(90deg, #b81d24, #e86b18, #f58814);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 12px;
    }
    p.sub {
      color: #9ca3af;
      font-size: 1.05rem;
      margin-bottom: 28px;
    }
    .actions {
      display: flex;
      gap: 14px;
      justify-content: center;
      flex-wrap: wrap;
    }
    button, a.btn {
      border: none;
      border-radius: 10px;
      padding: 14px 24px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      text-decoration: none;
      transition: transform 0.15s ease, opacity 0.15s ease;
    }
    button:hover, a.btn:hover { transform: translateY(-2px); opacity: 0.95; }
    .ip-btn {
      background: linear-gradient(90deg, #b81d24, #f58814);
      color: #fff;
    }
    .dc-btn {
      background: #5865f2;
      color: #fff;
    }
    .copied {
      margin-top: 12px;
      color: #34d399;
      font-size: 0.95rem;
      min-height: 22px;
    }
    .cards {
      max-width: 920px;
      margin: 20px auto 60px;
      padding: 0 20px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 18px;
    }
    .card {
      background: #161a23;
      border: 1px solid #242a38;
      border-radius: 14px;
      padding: 22px;
    }
    .card h3 { margin-bottom: 8px; color: #f58814; font-size: 1.1rem; }
    .card p { color: #cbd5e1; font-size: 0.95rem; line-height: 1.5; }
    footer {
      text-align: center;
      padding: 20px;
      color: #6b7280;
      font-size: 0.9rem;
      border-top: 1px solid #1b202c;
    }
  </style>
</head>
<body>
  <header>
    <div class="logo">Vanishla</div>
    <p class="sub">Özel sistemler, rekabetçi ortam ve aktif topluluk ile Vanishla seni bekliyor.</p>
    <div class="actions">
      <button class="ip-btn" onclick="copyIP()">IP Kopyala: play.vanishla.tr</button>
      <a class="btn dc-btn" href="https://discord.gg/w58eqdUHB" target="_blank" rel="noopener">Discord Sunucusu</a>
    </div>
    <div class="copied" id="copyStatus"></div>
  </header>

  <section class="cards">
    <div class="card">
      <h3>Özel Eşyalar &amp; Sistemler</h3>
      <p>Sunucuya özel geliştirilen komutlar, araçlar ve dengeli rütbe yapısıyla akıcı oyun deneyimi.</p>
    </div>
    <div class="card">
      <h3>Aktif Yetkili Kadrosu</h3>
      <p>Kurucu, Admin, Mod ve Rehber ekipleriyle düzenli etkinlikler ve hızlı destek.</p>
    </div>
    <div class="card">
      <h3>Discord Topluluğu</h3>
      <p>Duyurular, çekilişler ve oyuncu sohbeti için resmi Discord sunucumuza katıl.</p>
    </div>
  </section>

  <footer>Vanishla &copy; 2026 — Tüm hakları saklıdır.</footer>

  <script>
    function copyIP() {
      const ip = "play.vanishla.tr";
      navigator.clipboard.writeText(ip).then(() => {
        document.getElementById("copyStatus").textContent = "Sunucu IP adresi kopyalandı: " + ip;
      });
    }
  </script>
</body>
</html>
