<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover, interactive-widget=resizes-content">
<title>MARCOX AI - Asisten Pintar</title>
<link rel="icon" href="https://cdn.phototourl.com/anon/2026-12-05-d0d081b6-8f8d-470a-b717-ca6871ff8807.jpg">
<style>
  :root{--bg:#0B0B0F;--card:#1E1E28;--border:#2A2A35;--primary:#00D4FF;--primary2:#7B2FF7;--text:#F2F2F5;--muted:#9A9AA8}
  *{margin:0;padding:0;box-sizing:border-box;font-family:'Inter','Segoe UI',system-ui,-apple-system,sans-serif}
  html,body{height:100%;touch-action:manipulation;overscroll-behavior:none}
  body{background:var(--bg);color:var(--text);height:100vh;height:100dvh;display:flex;flex-direction:column;overflow:hidden;-webkit-font-smoothing:antialiased}
  header{background:rgba(15,15,20,.95);backdrop-filter:blur(12px);padding:11px 14px;display:flex;align-items:center;gap:11px;border-bottom:1px solid var(--border);z-index:5}
  #btnMenu{width:40px;height:40px;border:1px solid var(--border);border-radius:10px;background:var(--card);color:#fff;cursor:pointer;flex-shrink:0;display:flex;align-items:center;justify-content:center}
  #btnMenu svg{width:20px;height:20px}
  .logo-wrap{width:42px;height:42px;border-radius:12px;overflow:hidden;flex-shrink:0;background:#fff;border:1px solid var(--border)}
  .logo-wrap img{width:100%;height:100%;object-fit:cover;display:block}
  .head-text{line-height:1.2}
  .head-text h1{font-size:17px;letter-spacing:.5px;font-weight:800}
  .head-text p{font-size:11px;color:var(--primary);font-weight:500;margin-top:2px}
  .online{margin-left:auto;font-size:11px;font-weight:700;background:rgba(34,197,94,.12);color:#4ADE80;padding:6px 11px;border-radius:100px;display:flex;align-items:center;gap:7px;border:1px solid rgba(34,197,94,.35);box-shadow:0 0 14px rgba(34,197,94,.25);animation:onlineGlow 2s ease-in-out infinite}
  .online span.txt{animation:onlineBlink 1.6s ease-in-out infinite;letter-spacing:.6px}
  .dot{width:8px;height:8px;background:#4ADE80;border-radius:50%;display:inline-block;position:relative;flex-shrink:0}
  .dot::after{content:"";position:absolute;inset:-4px;border:2px solid #4ADE80;border-radius:50%;animation:dotPing 1.4s cubic-bezier(0,0,.2,1) infinite}
  @keyframes dotPing{0%{transform:scale(.6);opacity:1}80%,100%{transform:scale(1.8);opacity:0}}
  @keyframes onlineBlink{0%,100%{opacity:1}50%{opacity:.55}}
  @keyframes onlineGlow{0%,100%{box-shadow:0 0 8px rgba(34,197,94,.18)}50%{box-shadow:0 0 18px rgba(34,197,94,.45)}}
  #overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,.65);z-index:20}
  #overlay.show{display:block}
  #sidebar{position:fixed;top:0;left:-300px;width:288px;height:100%;height:100dvh;background:#121218;border-right:1px solid var(--border);z-index:21;transition:.28s;display:flex;flex-direction:column;padding:16px}
  #sidebar.open{left:0}
  .side-top{display:flex;align-items:center;justify-content:space-between;margin-bottom:16px}
  .side-top h2{font-size:16px;font-weight:800}
  .side-top button{background:var(--card);border:1px solid var(--border);color:#fff;width:32px;height:32px;border-radius:9px;cursor:pointer;display:flex;align-items:center;justify-content:center}
  .btn-baru{width:100%;padding:12px;border:none;border-radius:12px;background:linear-gradient(135deg,var(--primary),var(--primary2));color:#fff;font-weight:700;font-size:14px;cursor:pointer;margin-bottom:16px;display:flex;align-items:center;justify-content:center;gap:8px}
  .side-label{font-size:10px;color:var(--muted);letter-spacing:1.2px;font-weight:700;margin:6px 0 10px}
  #listRiwayat{flex:1;overflow-y:auto;display:flex;flex-direction:column;gap:6px}
  .item-riwayat{background:var(--card);border:1px solid var(--border);padding:11px 12px;border-radius:11px;cursor:pointer;display:flex;justify-content:space-between;align-items:center;gap:8px}
  .item-riwayat span{flex:1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;font-size:13px;font-weight:500}
  .item-riwayat button{background:transparent;border:none;color:#777;cursor:pointer;display:flex;align-items:center}
  .side-bottom{border-top:1px solid var(--border);padding-top:14px;display:flex;flex-direction:column;gap:8px}
  .side-bottom button{background:var(--card);border:1px solid var(--border);color:#ddd;padding:11px 12px;border-radius:11px;text-align:left;cursor:pointer;font-size:13.5px;font-weight:500;display:flex;align-items:center;gap:10px}
  .side-bottom svg,.item-riwayat svg,.btn-baru svg{width:18px;height:18px;flex-shrink:0}
  .side-credit{text-align:center;font-size:11px;color:#666;margin-top:14px;line-height:1.6}
  #chat{flex:1;overflow-y:auto;padding:14px 12px;max-width:760px;width:100%;margin:0 auto;display:flex;flex-direction:column;gap:8px}
  #chat::-webkit-scrollbar{width:5px}
  #chat::-webkit-scrollbar-thumb{background:#2a2a35;border-radius:10px}
  .msg{max-width:78%;line-height:1.55;font-size:14.5px;white-space:pre-wrap;word-wrap:break-word;animation:masuk .2s ease}
  @keyframes masuk{from{opacity:0;transform:translateY(4px)}to{opacity:1;transform:translateY(0)}}
  .user{align-self:flex-end;background:linear-gradient(135deg,#00B8E6,#6A1FE6);padding:7px 10px;border-radius:12px;border-bottom-right-radius:2px;color:#fff;box-shadow:0 1px 2px rgba(0,0,0,.3);max-width:68%;font-size:14px}
  .user img{width:120px;height:120px;object-fit:cover;border-radius:10px;display:block;border:1px solid rgba(255,255,255,.2);cursor:zoom-in}
  .user .user-teks{margin-top:6px;display:block}
  .ai{align-self:flex-start;background:transparent;border:none;box-shadow:none;padding:0;display:flex;flex-direction:column;gap:2px}
  .ai-label{font-size:11px;color:var(--primary);font-weight:800;letter-spacing:.6px;padding-left:2px}
  .ai-bubble{background:var(--card);border:1px solid var(--border);padding:9px 12px;border-radius:12px;border-bottom-left-radius:2px;box-shadow:0 1px 2px rgba(0,0,0,.25);color:#EDEDEF}
  .ai-bubble img{width:100%;max-width:280px;object-fit:cover;border-radius:10px;margin-top:6px;display:block;cursor:zoom-in}
  .btn-download{display:inline-flex;align-items:center;gap:6px;margin-top:10px;background:linear-gradient(135deg,var(--primary),var(--primary2));color:#fff;border:none;padding:9px 16px;border-radius:100px;font-weight:700;font-size:13px;cursor:pointer}
  .ai-actions{display:flex;gap:2px;align-items:center;background:transparent !important;border:none !important;padding:2px 0 0 2px;margin:0;box-shadow:none}
  .act-btn{background:transparent !important;border:none;color:#8A8A98;width:30px;height:30px;border-radius:50%;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:.2s}
  .act-btn:hover{background:rgba(255,255,255,.08) !important;color:#fff}
  .act-btn svg{width:17px;height:17px}
  .act-btn.active-like{color:var(--primary);background:rgba(0,212,255,.12) !important}
  .act-btn.active-dislike{color:#FF6B6B;background:rgba(255,107,107,.12) !important}
  .act-btn.active-copy{color:#4ADE80}
  .typing{display:flex;gap:4px;align-items:center;padding:4px 0}
  .typing i{width:6px;height:6px;background:#888;border-radius:50%;display:inline-block;animation:blink 1.2s infinite}
  .typing i:nth-child(2){animation-delay:.2s}.typing i:nth-child(3){animation-delay:.4s}
  @keyframes blink{0%,80%,100%{opacity:.25}40%{opacity:1}}
  .welcome{text-align:center;margin-top:22px;color:var(--muted)}
  .welcome .big-logo{width:150px;height:150px;margin:0 auto;border-radius:30px;overflow:hidden;background:#fff;border:1px solid var(--border);box-shadow:0 12px 35px rgba(0,0,0,.4)}
  .welcome .big-logo img{width:100%;height:100%;object-fit:cover;display:block}
  .welcome h2{color:#fff;font-size:26px;margin:16px 0 5px;font-weight:800}
  .welcome .sub{font-size:13.5px;color:var(--muted)}
  .suggest{margin-top:20px;display:flex;gap:8px;justify-content:center;flex-wrap:wrap}
  .suggest button{background:var(--card);border:1px solid var(--border);color:#ddd;padding:9px 14px;border-radius:100px;cursor:pointer;font-size:13px;font-weight:500}
  .suggest button:hover{border-color:var(--primary);color:#fff}
  footer{padding:10px 10px 12px;background:var(--bg);border-top:1px solid var(--border);flex-shrink:0}
  .input-box{max-width:760px;margin:0 auto;display:flex;gap:6px;background:var(--card);border:1px solid var(--border);border-radius:24px;padding:6px 6px 6px 8px;align-items:flex-end}
  .input-box:focus-within{border-color:var(--primary)}
  #input{flex:1;background:transparent;border:none;outline:none;color:#fff;font-size:14.5px;padding:10px 6px;min-width:0;resize:none;overflow-y:auto;max-height:120px;min-height:42px;line-height:1.45;font-family:inherit}
  #input::placeholder{color:#777}
  .icon-btn{width:40px;height:40px;border:none;border-radius:50%;background:#2A2A35;color:#fff;cursor:pointer;flex-shrink:0;display:flex;align-items:center;justify-content:center}
  .icon-btn svg{width:19px;height:19px}
  #send{background:linear-gradient(135deg,var(--primary),var(--primary2))}
  #preview-box{display:none;max-width:760px;margin:0 auto 8px;position:relative;width:fit-content}
  #preview-box img{width:64px;height:64px;object-fit:cover;border-radius:12px;border:1px solid var(--border);display:block;cursor:zoom-in}
  #hapus-foto{position:absolute;top:-7px;right:-7px;background:#111;color:#fff;border:1px solid #444;width:20px;height:20px;border-radius:50%;cursor:pointer;display:flex;align-items:center;justify-content:center;box-shadow:0 2px 6px rgba(0,0,0,.5)}
  #hapus-foto svg{width:9px;height:9px}
  #modalTentang{display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:30;align-items:center;justify-content:center;padding:20px}
  #modalTentang.show{display:flex}
  .modal-card{background:#1A1A22;border:1px solid var(--border);border-radius:22px;padding:26px;max-width:380px;width:100%;text-align:center}
  .modal-card .big-logo{width:96px;height:96px;margin:0 auto 14px;border-radius:22px;overflow:hidden;background:#fff}
  .modal-card .big-logo img{width:100%;height:100%;object-fit:cover}
  .modal-card h3{font-size:21px;margin-bottom:10px;font-weight:800}
  .modal-card p{font-size:13px;color:#aaa;line-height:1.7;text-align:left}
  .modal-card .btn-tutup{margin-top:18px;width:100%;padding:12px;border:none;border-radius:12px;background:linear-gradient(135deg,var(--primary),var(--primary2));color:#fff;font-weight:700;cursor:pointer}
  #toast{position:fixed;bottom:92px;left:50%;transform:translateX(-50%) translateY(12px);background:#fff;color:#111;padding:10px 18px;border-radius:100px;font-size:13px;font-weight:700;opacity:0;pointer-events:none;transition:.3s;z-index:99;box-shadow:0 8px 25px rgba(0,0,0,.4)}
  #toast.show{opacity:1;transform:translateX(-50%) translateY(0)}
  /* ZOOM FOTO */
  #modalZoom{display:none;position:fixed;inset:0;background:rgba(0,0,0,.92);z-index:100;align-items:center;justify-content:center;padding:12px}
  #modalZoom.show{display:flex}
  #modalZoom img{max-width:100%;max-height:88vh;object-fit:contain;border-radius:12px;touch-action:pinch-zoom}
  #btnTutupZoom{position:absolute;top:14px;right:14px;width:40px;height:40px;border-radius:50%;background:#fff;color:#000;border:none;font-size:20px;font-weight:800;cursor:pointer}
  #labelZoom{position:absolute;bottom:18px;left:50%;transform:translateX(-50%);color:#aaa;font-size:12px;background:rgba(255,255,255,.1);padding:6px 14px;border-radius:100px;white-space:nowrap}
  @media(max-width:600px){.msg{max-width:85%;font-size:14px}.welcome h2{font-size:23px}.welcome .big-logo{width:135px;height:135px}.user{max-width:75%}.user img{width:110px;height:110px}}
</style>
</head>
<body>

<div id="toast">Tersalin</div>
<div id="overlay" onclick="tutupMenu()"></div>
<div id="modalZoom" onclick="if(event.target===this) tutupZoom()"><button id="btnTutupZoom" onclick="tutupZoom()">×</button><img id="zoom-img" src=""><div id="labelZoom">Cubit untuk zoom • Pencet X untuk tutup</div></div>
<div id="sidebar">
  <div class="side-top"><h2>MARCOX AI</h2><button onclick="tutupMenu()"><svg viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2"><path d="M6 6l12 12M18 6L6 18"/></svg></button></div>
  <button class="btn-baru" onclick="obrolanBaru()"><svg viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2"><path d="M12 5v14M5 12h14"/></svg> Obrolan Baru</button>
  <div class="side-label">RIWAYAT CHAT</div>
  <div id="listRiwayat"></div>
  <div class="side-bottom">
    <button onclick="tutupMenu();bukaTentang()"><svg viewBox="0 0 24 24" fill="none" stroke="#00d4ff" stroke-width="2"><circle cx="12" cy="12" r="10"/><path d="M12 16v-4M12 8h.01"/></svg> Tentang Aplikasi</button>
    <button onclick="hapusSemuaRiwayat()"><svg viewBox="0 0 24 24" fill="none" stroke="#ff5555" stroke-width="2"><path d="M3 6h18M8 6V4h8v2M6 6l1 14h10l1-14"/></svg> Hapus Semua Riwayat</button>
  </div>
  <div class="side-credit">Aplikasi dibuat oleh<br><b style="color:#00d4ff">MARCOX PRODUCTION</b><br>2026 All Rights Reserved</div>
</div>

<div id="modalTentang" onclick="if(event.target===this) tutupTentang()">
  <div class="modal-card">
    <div class="big-logo"><img src="https://cdn.phototourl.com/anon/2026-12-05-d0d081b6-8f8d-470a-b717-ca6871ff8807.jpg" alt="MARCOX AI"></div>
    <h3>MARCOX AI</h3>
    <p><b>Versi:</b> 1.7<br><b>Mesin:</b> MARCOX PRODUCTION<br><b>Fitur:</b> Chat AI, Edit Foto / Poster otomatis, Analisis Foto, Riwayat Tersimpan, Salin & Bagikan, Penilaian Respons.<br><br><b>Dibuat oleh:</b><br>MARCOX PRODUCTION<br>Asisten AI buatan Indonesia untuk bantu belajar, bekerja, dan mengembangkan ide.</p>
    <button class="btn-tutup" onclick="tutupTentang()">Tutup</button>
  </div>
</div>

<header>
  <button id="btnMenu" onclick="bukaMenu()"><svg viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" stroke-linecap="round"><path d="M4 6h16M4 12h16M4 18h16"/></svg></button>
  <div class="logo-wrap"><img src="https://cdn.phototourl.com/anon/2026-12-05-d0d081b6-8f8d-470a-b717-ca6871ff8807.jpg" alt="MARCOX AI"></div>
  <div class="head-text"><h1>MARCOX AI</h1><p>Powered by MARCOX PRODUCTION</p></div>
  <div class="online"><span class="dot"></span><span class="txt">Online</span></div>
</header>

<div id="chat">
  <div class="welcome" id="welcome">
    <div class="big-logo"><img src="https://cdn.phototourl.com/anon/2026-12-05-d0d081b6-8f8d-470a-b717-ca6871ff8807.jpg" alt="MARCOX AI"></div>
    <h2>Halo, Saya MARCOX AI</h2>
    <p class="sub">Asisten AI profesional buatan Indonesia</p>
    <div class="suggest">
      <button onclick="tanyaCepat(this)">Buatin cerita horor</button>
      <button onclick="tanyaCepat(this)">Jelaskan AI dengan simpel</button>
      <button onclick="tanyaCepat(this)">Kasih ide bisnis modal kecil</button>
    </div>
  </div>
</div>

<footer>
  <div id="preview-box"><img id="preview-img" onclick="bukaZoom(this.src)"><button id="hapus-foto" onclick="hapusFoto()"><svg viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="3"><path d="M6 6l12 12M18 6L6 18"/></svg></button></div>
  <div class="input-box">
    <button class="icon-btn" onclick="document.getElementById('fileInput').click()" title="Upload Foto"><svg viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5" stroke-linecap="round"><path d="M12 5v14M5 12h14"/></svg></button>
    <input type="file" id="fileInput" accept="image/*" hidden onchange="pilihFoto(event)">
    <textarea id="input" rows="1" placeholder="Tanya apa aja ke MARCOX AI..."></textarea>
    <button class="icon-btn" id="send" onclick="kirim()"><svg viewBox="0 0 24 24" fill="white"><path d="M2 21l21-9L2 3v7l15 2-15 2v7z"/></svg></button>
  </div>
  <p style="text-align:center;font-size:11px;color:#666;margin-top:9px">MARCOX AI • Dibuat oleh MARCOX PRODUCTION</p>
</footer>

<script>
const API_KEY = "AQ.Ab8RN6I_xjB4_uefi2Die-XghEHRE0YSfZiyuHlD2MdQl9fPjQ";
const LOGO_URL = "https://cdn.phototourl.com/anon/2026-12-05-d0d081b6-8f8d-470a-b717-ca6871ff8807.jpg";
const MODELS = ["gemini-3.5-flash-lite", "gemini-3.5-flash", "gemini-2.0-flash"];
const MODEL_GAMBAR = "gemini-2.5-flash-image";
const chat = document.getElementById('chat');
const input = document.getElementById('input');
let fotoBase64 = null, fotoType = "image/jpeg";
let idChatAktif = localStorage.getItem('marcox_aktif') || ('chat_' + Date.now());
function aturTinggiInput(){ input.style.height='auto'; input.style.height=Math.min(input.scrollHeight,120)+'px'; }
input.addEventListener('input', aturTinggiInput);
function fixKeyboard(){
  if(window.visualViewport){
    const vv = window.visualViewport;
    const onResize = () => {
      const keyboardHeight = window.innerHeight - vv.height - vv.offsetTop;
      if(keyboardHeight > 50){
        document.body.style.height = vv.height + 'px';
        chat.scrollTop = chat.scrollHeight;
      } else {
        document.body.style.height = '';
      }
    };
    vv.addEventListener('resize', onResize);
    vv.addEventListener('scroll', onResize);
  }
  input.addEventListener('focus', () => {
    setTimeout(() => {
      input.scrollIntoView({block:'end'});
      chat.scrollTop = chat.scrollHeight;
    }, 300);
  });
}
fixKeyboard();
function bukaZoom(src){ if(!src) return; document.getElementById('zoom-img').src = src; document.getElementById('modalZoom').classList.add('show'); }
function tutupZoom(){ document.getElementById('modalZoom').classList.remove('show'); document.getElementById('zoom-img').src=''; }
chat.addEventListener('click', function(e){ const img = e.target.closest('img'); if(img && (img.closest('.ai-bubble') || img.closest('.user'))){ bukaZoom(img.src); } });
function showToast(teks){ const t=document.getElementById('toast'); t.innerText=teks; t.classList.add('show'); setTimeout(()=>t.classList.remove('show'),1500); }
function bukaMenu(){ document.getElementById('sidebar').classList.add('open'); document.getElementById('overlay').classList.add('show'); tampilkanRiwayat(); }
function tutupMenu(){ document.getElementById('sidebar').classList.remove('open'); document.getElementById('overlay').classList.remove('show'); }
function bukaTentang(){ document.getElementById('modalTentang').classList.add('show'); }
function tutupTentang(){ document.getElementById('modalTentang').classList.remove('show'); }
function buatActionBar(teksJawaban){
  const aman = (teksJawaban||"").replace(/'/g,"\\'").replace(/\n/g," ").replace(/"/g,"&quot;");
  return `<div class="ai-actions">
    <button class="act-btn" title="Salin" onclick="salinJawaban(this,'${aman}')"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="9" y="9" width="12" height="12" rx="2"/><path d="M5 15V5a2 2 0 012-2h10"/></svg></button>
    <button class="act-btn" title="Bagikan" onclick="bagikanJawaban('${aman}')"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M4 12v8a2 2 0 002 2h12a2 2 0 002-2v-8"/><path d="M16 6l-4-4-4 4"/><path d="M12 2v13"/></svg></button>
    <button class="act-btn" title="Suka" onclick="likeJawaban(this)"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M14 9V5a3 3 0 00-3-3l-4 9v11h11.28a2 2 0 002-1.7l1.38-9a2 2 0 00-2-2.3z"/><path d="M7 22H4a2 2 0 01-2-2v-7a2 2 0 012-2h3"/></svg></button>
    <button class="act-btn" title="Tidak Suka" onclick="dislikeJawaban(this)"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M10 15v4a3 3 0 003 3l4-9V2H5.72a2 2 0 00-2 1.7l-1.38 9a2 2 0 002 2.3z"/><path d="M17 2h3a2 2 0 012 2v7a2 2 0 01-2 2h-3"/></svg></button>
  </div>`;
}
function salinJawaban(btn, teks){ navigator.clipboard.writeText(teks).then(()=>{ btn.classList.add('active-copy'); showToast('Tersalin'); setTimeout(()=>btn.classList.remove('active-copy'),1000); }); }
async function bagikanJawaban(teks){ if(navigator.share){ try{ await navigator.share({title:'MARCOX AI', text:teks}); }catch(e){} } else { navigator.clipboard.writeText(teks); showToast('Tersalin, tinggal paste'); } }
function likeJawaban(btn){ const bar=btn.parentElement; const dislike=bar.querySelectorAll('.act-btn')[3]; const aktif=btn.classList.contains('active-like'); btn.classList.toggle('active-like',!aktif); dislike.classList.remove('active-dislike'); if(!aktif) showToast('Terima kasih atas penilaianmu'); }
function dislikeJawaban(btn){ const bar=btn.parentElement; const like=bar.querySelectorAll('.act-btn')[2]; const aktif=btn.classList.contains('active-dislike'); btn.classList.toggle('active-dislike',!aktif); like.classList.remove('active-like'); if(!aktif) showToast('Siap, akan diperbaiki'); }
function ambilSemuaChat(){ try{ return JSON.parse(localStorage.getItem('marcox_chats')||'{}'); }catch(e){ return {}; } }
function simpanChatSaatIni(){ const semua=ambilSemuaChat(); const isi=chat.innerHTML.trim(); if(!isi || document.getElementById('welcome')) return; let judul=chat.querySelector('.user') ? chat.querySelector('.user').innerText.slice(0,30) : 'Obrolan Baru'; if(!judul) judul='Obrolan Baru'; semua[idChatAktif]={judul:judul,html:isi,waktu:Date.now()}; localStorage.setItem('marcox_chats',JSON.stringify(semua)); localStorage.setItem('marcox_aktif',idChatAktif); tampilkanRiwayat(); }
function tampilkanRiwayat(){ const semua=ambilSemuaChat(); const list=document.getElementById('listRiwayat'); const keys=Object.keys(semua).sort((a,b)=> semua[b].waktu - semua[a].waktu); if(keys.length===0){ list.innerHTML='<p style="font-size:13px;color:#666">Belum ada riwayat.<br>Mulai chat dulu ya.</p>'; return; } list.innerHTML=keys.map(k=> `<div class="item-riwayat" onclick="bukaChat('${k}')"><span>${semua[k].judul}</span><button onclick="event.stopPropagation();hapusChat('${k}')"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 6l12 12M18 6L6 18"/></svg></button></div>`).join(''); }
function bukaChat(id){ const semua=ambilSemuaChat(); if(!semua[id]) return; simpanChatSaatIni(); idChatAktif=id; localStorage.setItem('marcox_aktif',id); chat.innerHTML=semua[id].html; chat.scrollTop=chat.scrollHeight; tutupMenu(); }
function obrolanBaru(){ simpanChatSaatIni(); idChatAktif='chat_'+Date.now(); localStorage.setItem('marcox_aktif',idChatAktif); chat.innerHTML=`<div class="welcome" id="welcome"><div class="big-logo"><img src="${LOGO_URL}" alt="MARCOX AI"></div><h2>Obrolan Baru</h2><p class="sub">Asisten AI profesional buatan Indonesia</p><div class="suggest"><button onclick="tanyaCepat(this)">Buatin cerita horor</button><button onclick="tanyaCepat(this)">Jelaskan AI dengan simpel</button><button onclick="tanyaCepat(this)">Kasih ide bisnis modal kecil</button></div></div>`; tutupMenu(); }
function hapusChat(id){ const semua=ambilSemuaChat(); delete semua[id]; localStorage.setItem('marcox_chats',JSON.stringify(semua)); if(id===idChatAktif) obrolanBaru(); else tampilkanRiwayat(); }
function hapusSemuaRiwayat(){ if(!confirm('Hapus semua riwayat chat?')) return; localStorage.removeItem('marcox_chats'); tampilkanRiwayat(); obrolanBaru(); }
function tanyaCepat(btn){ input.value=btn.innerText; aturTinggiInput(); kirim(); }
function pilihFoto(e){ const file=e.target.files[0]; if(!file) return; const reader=new FileReader(); reader.onload=function(){ fotoBase64=reader.result.split(',')[1]; fotoType=file.type; document.getElementById('preview-img').src=reader.result; document.getElementById('preview-box').style.display='block'; input.placeholder="Foto udah kepilih, ketik perintahnya..."; input.focus(); }; reader.readAsDataURL(file); }
function hapusFoto(){ fotoBase64=null; document.getElementById('preview-box').style.display='none'; document.getElementById('fileInput').value=""; input.placeholder="Tanya apa aja ke MARCOX AI..."; }
function downloadGambar(dataUrl, nama){
  const a=document.createElement('a'); a.href=dataUrl; a.download=nama||'marcox-edit.png'; document.body.appendChild(a); a.click(); a.remove(); showToast('Foto berhasil di-download');
}
function tidur(ms){ return new Promise(r=>setTimeout(r,ms)); }
function isPerintahEdit(teks){
  const t = teks.toLowerCase();
  const kataEdit = ["edit","ganti","ubah","hapus","tambah","hilangkan","gantiin","ubahin","bikin","buatin","buat","jadikan","jadiin","perbaiki","percantik","filter","background","latar","warna","cerah","gelap","blur","crop","potong","poster","thumbnail","tambahin","ganti warna","ganti baju","ganti latar"];
  return kataEdit.some(k => t.includes(k));
}
async function panggilGemini(parts, el){ for(let m=0;m<MODELS.length;m++){ for(let coba=1;coba<=3;coba++){ try{ const res=await fetch(`https://generativelanguage.googleapis.com/v1beta/models/${MODELS[m]}:generateContent?key=${API_KEY}`,{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify({contents:[{parts:parts}]})}); const data=await res.json(); if(data.error) throw new Error(data.error.message); return data.candidates[0].content.parts[0].text; }catch(e){ const msg=e.message.toLowerCase(); if(msg.includes("high demand")||msg.includes("overloaded")||msg.includes("503")||msg.includes("429")){ el.innerHTML=`<div class="ai-label">MARCOX AI</div><div class="ai-bubble"><span class="typing"><i></i><i></i><i></i></span></div>`; await tidur(3000); continue; } throw e; } } } throw new Error("Semua server lagi penuh, coba lagi 1 menit ya."); }
async function panggilEditGambar(promptEdit, base64, mime){
  const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/${MODEL_GAMBAR}:generateContent?key=${API_KEY}`,{
    method:"POST", headers:{"Content-Type":"application/json"},
    body: JSON.stringify({
      contents:[{ parts:[ {text: "Edit foto ini sesuai perintah berikut, pertahankan wajah / objek utama agar tetap mirip aslinya, jangan ubah yang tidak diminta. Perintah: " + promptEdit}, {inline_data:{mime_type:mime, data:base64}} ] }],
      generationConfig:{ responseModalities:["TEXT","IMAGE"] }
    })
  });
  const data = await res.json();
  if(data.error) throw new Error(data.error.message);
  const parts = data.candidates?.[0]?.content?.parts || [];
  let teksHasil = "", gambarHasil = null;
  for(const p of parts){ if(p.text) teksHasil += p.text; if(p.inlineData?.data) gambarHasil = "data:"+(p.inlineData.mimeType||"image/png")+";base64,"+p.inlineData.data; if(p.inline_data?.data) gambarHasil = "data:"+(p.inline_data.mime_type||"image/png")+";base64,"+p.inline_data.data; }
  if(!gambarHasil) throw new Error("Gagal edit foto, coba perintah lain / foto lain ya.");
  return {teks: teksHasil, gambar: gambarHasil};
}
async function kirim(){
  const teks=input.value.trim();
  if(!teks && !fotoBase64) return;
  document.getElementById('welcome')?.remove();
  let htmlUser="";
  if(fotoBase64) htmlUser+=`<img src="data:${fotoType};base64,${fotoBase64}">`;
  if(teks) htmlUser+=`<span class="user-teks">${teks}</span>`;
  if(!htmlUser) htmlUser=" ";
  chat.innerHTML+=`<div class="msg user">${htmlUser}</div>`;
  const fotoKirim=fotoBase64,typeKirim=fotoType; hapusFoto(); input.value=""; aturTinggiInput();
  const id=Date.now();
  const mauEdit = fotoKirim && isPerintahEdit(teks);
  chat.innerHTML+=`<div class="msg ai" id="msg${id}"><div class="ai-label">MARCOX AI</div><div class="ai-bubble"><span class="typing"><i></i><i></i><i></i></span> ${mauEdit ? 'Lagi ngedit foto kamu...' : ''}</div></div>`;
  chat.scrollTop=chat.scrollHeight;
  try{
    if(mauEdit){
      const hasil = await panggilEditGambar(teks, fotoKirim, typeKirim);
      const teksTampil = hasil.teks ? hasil.teks : "Nih hasil editnya, gimana menurutmu?";
      document.getElementById(`msg${id}`).innerHTML=`<div class="ai-label">MARCOX AI</div><div class="ai-bubble">${teksTampil}<img src="${hasil.gambar}"><br><button class="btn-download" onclick="downloadGambar('${hasil.gambar}','marcox-edit-${Date.now()}.png')">⬇ Download Hasil Edit</button></div>`+buatActionBar(teksTampil);
    } else {
      let perintah="Kamu adalah MARCOX AI. ATURAN PENTING: 1. JANGAN pernah perkenalan diri, jangan bilang 'Halo juga, kenalin aku MARCOX AI' atau 'Sebagai AI' kecuali user secara jelas tanya 'kamu siapa / siapa namamu'. 2. Langsung jawab pertanyaan / pernyataan user dengan jawaban saja, tanpa pembuka basa-basi. 3. Kalau user bilang 'halo' jawab singkat 'Halo, mau tanya apa?' saja, jangan kenalin panjang. 4. Jawab Bahasa Indonesia santai, jelas, to the point, profesional. Pertanyaan user: "+(teks||"Jelaskan foto ini dengan detail");
      let parts=[{text:perintah}];
      if(fotoKirim) parts.push({inline_data:{mime_type:typeKirim,data:fotoKirim}});
      const jawaban=await panggilGemini(parts,document.getElementById(`msg${id}`));
      document.getElementById(`msg${id}`).innerHTML=`<div class="ai-label">MARCOX AI</div><div class="ai-bubble">${jawaban}</div>`+buatActionBar(jawaban);
    }
  }catch(e){
    const pesanError=`Maaf, error: ${e.message}`;
    document.getElementById(`msg${id}`).innerHTML=`<div class="ai-label">MARCOX AI</div><div class="ai-bubble">${pesanError}</div>`+buatActionBar(pesanError);
  }
  chat.scrollTop=chat.scrollHeight; simpanChatSaatIni();
}
(function(){ const semua=ambilSemuaChat(); if(semua[idChatAktif]){ chat.innerHTML=semua[idChatAktif].html; } tampilkanRiwayat(); })();
</script>
</body>
</html>
