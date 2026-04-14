<!DOCTYPE html>
<html lang="fr" data-theme="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="theme-color" content="#0a0a0a">
  <title>JAOUAD TV & MOVIE</title>
  
  <!-- Plyr - Lecteur moderne et universel -->
  <link rel="stylesheet" href="https://cdn.plyr.io/3.7.8/plyr.css" />
  <script src="https://cdn.plyr.io/3.7.8/plyr.js"></script>
  
  <!-- HLS.js pour les flux .m3u8 -->
  <script src="https://cdn.jsdelivr.net/npm/hls.js@1.4.12/dist/hls.min.js"></script>
  
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  
  <style>
    [data-theme="dark"] {
      --bg:#0a0a0a;--bg2:#141414;--bg3:#1c1c1c;--card:rgba(20,20,20,0.85);
      --text:#f0f0f0;--muted:#888;--primary:#e53935;--primary-light:#ff5252;
      --primary-dark:#b71c1c;--border:rgba(255,255,255,0.08);
      --glass:rgba(229,57,53,0.08);--shadow:rgba(0,0,0,0.6);--input-bg:rgba(255,255,255,0.06);
      --player-bg:#000;--overlay:rgba(0,0,0,0.5);--badge-bg:#e53935;--badge-text:#fff;
      --fav-active:#e53935;--pagination-bg:rgba(255,255,255,0.06);--pagination-active:#e53935;
      --header-bg:rgba(10,10,10,0.92);
    }
    [data-theme="light"] {
      --bg:#ffffff;--bg2:#f5f5f5;--bg3:#eeeeee;--card:rgba(255,255,255,0.95);
      --text:#1a1a1a;--muted:#666;--primary:#d32f2f;--primary-light:#f44336;
      --primary-dark:#b71c1c;--border:rgba(0,0,0,0.1);
      --glass:rgba(211,47,47,0.06);--shadow:rgba(0,0,0,0.15);--input-bg:rgba(0,0,0,0.04);
      --player-bg:#111;--overlay:rgba(255,255,255,0.5);--badge-bg:#d32f2f;--badge-text:#fff;
      --fav-active:#d32f2f;--pagination-bg:rgba(0,0,0,0.06);--pagination-active:#d32f2f;
      --header-bg:rgba(255,255,255,0.92);
    }
    *{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
    body{font-family:'Inter',system-ui,-apple-system,sans-serif;background:var(--bg);color:var(--text);min-height:100vh;line-height:1.6;-webkit-overflow-scrolling:touch;overflow-x:hidden;touch-action:pan-y}
    a{color:inherit;text-decoration:none}
    input,textarea,select,button{font-family:inherit}
    ::selection{background:var(--primary);color:white}
    ::-webkit-scrollbar{width:4px;height:4px}
    ::-webkit-scrollbar-track{background:var(--bg)}
    ::-webkit-scrollbar-thumb{background:var(--primary);border-radius:2px}

    /* HEADER */
    header {position:sticky;top:0;z-index:200;background:var(--header-bg);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);border-bottom:1px solid var(--border);padding:0.7rem 1rem;box-shadow:0 2px 20px var(--shadow)}
    .header-top{display:flex;align-items:center;justify-content:space-between;gap:0.8rem;margin-bottom:0.6rem}
    .logo-wrapper{display:flex;flex-direction:column;gap:0.1rem}
    .logo{font-size:1.2rem;font-weight:900;letter-spacing:-.5px;display:flex;align-items:center;gap:.5rem;white-space:nowrap}
    .logo span{background:linear-gradient(135deg,var(--primary),var(--primary-light));-webkit-background-clip:text;-webkit-text-fill-color:transparent}
    .slogan{font-size:0.65rem;color:var(--muted);font-weight:500;letter-spacing:0.5px;text-transform:uppercase}
    .header-actions{display:flex;align-items:center;gap:0.6rem}
    .theme-toggle{width:44px;height:24px;border-radius:12px;border:1px solid var(--border);background:var(--input-bg);cursor:pointer;position:relative;transition:.3s;flex-shrink:0}
    .theme-toggle::after{content:'';position:absolute;top:2px;left:2px;width:18px;height:18px;border-radius:50%;background:var(--primary);transition:.3s}
    [data-theme="light"] .theme-toggle::after{left:22px;background:#f39c12}
    .contact-icon{width:40px;height:40px;border-radius:50%;border:1.5px solid var(--border);background:var(--card);display:flex;align-items:center;justify-content:center;cursor:pointer;color:var(--primary);font-size:1.1rem;transition:.25s;flex-shrink:0}
    .contact-icon:hover{background:var(--primary);color:white;border-color:var(--primary)}
    .status{display:flex;align-items:center;gap:0.4rem;font-size:0.75rem;color:var(--muted);white-space:nowrap}
    .status .dot{width:7px;height:7px;background:#4caf50;border-radius:50%;animation:blink 2s infinite}
    @keyframes blink{0%,100%{opacity:1}50%{opacity:.3}}
    .nav-tabs{display:flex;gap:0.4rem;overflow-x:auto;-webkit-overflow-scrolling:touch;scrollbar-width:none;padding-bottom:0.2rem}
    .nav-tabs::-webkit-scrollbar{display:none}
    .nav-btn{padding:0.45rem 0.9rem;border-radius:50px;border:1.5px solid var(--border);background:var(--card);cursor:pointer;transition:all .25s;font-weight:600;font-size:0.78rem;color:var(--text);white-space:nowrap;flex-shrink:0;display:flex;align-items:center;gap:0.3rem}
    .nav-btn:hover{border-color:var(--primary);color:var(--primary)}
    .nav-btn.active{background:var(--primary);border-color:var(--primary);color:white;box-shadow:0 3px 12px rgba(229,57,53,.35)}
    .nav-btn i{font-size:0.85rem}

    /* CONTAINER */
    .container{max-width:1440px;margin:0 auto;padding:1rem}

    /* ========================================
       📺 PLYR PLAYER - MP4 + HLS
       ======================================== */
    .player-box {
      position: relative;
      width: 100%;
      max-width: 900px;
      margin: 0 auto 1rem;
      background: var(--player-bg);
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
      box-shadow: 0 8px 30px var(--shadow);
      aspect-ratio: 16 / 9;
      max-height: min(45vh, 320px);
    }
    @media (max-width: 600px) {
      .player-box { max-height: min(35vh, 220px); }
    }
    
    /* Plyr customization */
    .plyr { width: 100%; height: 100%; }
    .plyr__video-wrapper { width: 100%; height: 100%; }
    .plyr video { width: 100%; height: 100%; object-fit: contain; }
    
    /* Dark theme for Plyr */
    [data-theme="dark"] .plyr { --plyr-color-main: #e53935; }
    [data-theme="light"] .plyr { --plyr-color-main: #d32f2f; }

    .player-info { padding:0.6rem 0.8rem; display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:0.5rem; }
    .player-title { font-size:0.9rem; font-weight:700; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; max-width:70%; }
    .player-meta { display:flex; gap:0.5rem; font-size:0.75rem; color:var(--muted); align-items:center; }
    .player-meta span { display:flex; align-items:center; gap:0.3rem; }
    .live-badge { background:var(--primary); color:white; padding:0.15rem 0.5rem; border-radius:20px; font-size:0.65rem; font-weight:700; animation:pulse 1.5s infinite; }
    @keyframes pulse{0%,100%{opacity:1}50%{opacity:.6}}
    .fav-big { background:var(--card); border:1.5px solid var(--border); color:var(--text); padding:0.4rem 0.8rem; border-radius:50px; font-weight:600; cursor:pointer; transition:.25s; display:flex; align-items:center; gap:0.3rem; font-size:0.75rem; }
    .fav-big:hover{border-color:var(--primary);color:var(--primary)}
    .fav-big.active{background:var(--primary);border-color:var(--primary);color:white}

    /* TOOLBAR */
    .toolbar{display:flex;gap:0.6rem;flex-wrap:wrap;margin-bottom:1rem;align-items:center}
    .search-box{flex:1;min-width:150px;position:relative}
    .search-box i{position:absolute;left:0.8rem;top:50%;transform:translateY(-50%);color:var(--muted);font-size:0.85rem}
    .search-box input{width:100%;padding:0.6rem 0.8rem 0.6rem 2.2rem;border-radius:50px;border:1.5px solid var(--border);background:var(--input-bg);color:var(--text);outline:none;font-size:0.85rem}
    .search-box input:focus{border-color:var(--primary)}
    .filter-select{padding:0.6rem 0.8rem;border-radius:50px;border:1.5px solid var(--border);background:var(--bg2);color:var(--text);outline:none;font-size:0.8rem;min-width:120px;-webkit-appearance:none;appearance:none;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' fill='%23888' viewBox='0 0 16 16'%3E%3Cpath d='M7.247 11.14 2.451 5.658C1.885 5.013 2.345 4 3.204 4h9.592a1 1 0 0 1 .753 1.659l-4.796 5.48a1 1 0 0 1-1.506 0z'/%3E%3C/svg%3E");background-repeat:no-repeat;background-position:right 10px center;padding-right:2rem}

    /* GRID */
    .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:1rem}
    .card{background:var(--card);border:1px solid var(--border);border-radius:14px;overflow:hidden;cursor:pointer;transition:all .25s;position:relative;-webkit-user-select:none;user-select:none}
    .card:active{transform:scale(0.97)}
    .card:hover{transform:translateY(-4px);box-shadow:0 10px 25px var(--shadow);border-color:var(--primary)}
    .card-img{height:100px;background:linear-gradient(135deg,var(--bg3),var(--bg2));display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden}
    .card-img img{width:100%;height:100%;object-fit:cover}
    .card-img img.logo-img{width:70%;height:70%;object-fit:contain;padding:0.3rem;background:transparent}
    .card-play{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;background:var(--overlay);opacity:0;transition:.25s}
    .card:hover .card-play,.card:active .card-play{opacity:1}
    .card-play i{font-size:1.8rem;color:white;background:var(--primary);width:42px;height:42px;border-radius:50%;display:flex;align-items:center;justify-content:center;box-shadow:0 4px 15px rgba(229,57,53,.5)}
    .card-badge{position:absolute;top:6px;right:6px;background:var(--badge-bg);color:var(--badge-text);padding:0.12rem 0.4rem;border-radius:20px;font-size:0.65rem;font-weight:700}
    .card-body{padding:0.7rem}
    .card-title{font-size:0.82rem;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
    .card-desc{font-size:0.72rem;color:var(--muted);margin-top:0.2rem;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}
    .card-footer{display:flex;justify-content:space-between;align-items:center;margin-top:0.5rem;font-size:0.7rem;color:var(--muted)}
    .fav-btn{cursor:pointer;transition:.2s;font-size:0.9rem;padding:0.2rem}
    .fav-btn:hover,.fav-btn.active{color:var(--fav-active)}

    /* PAGINATION */
    .pagination{display:flex;justify-content:center;align-items:center;gap:0.4rem;margin-top:1.8rem;flex-wrap:wrap}
    .page-btn{min-width:38px;height:38px;display:flex;align-items:center;justify-content:center;border:1.5px solid var(--border);background:var(--pagination-bg);color:var(--text);border-radius:10px;cursor:pointer;font-weight:600;font-size:0.85rem;transition:.25s}
    .page-btn:hover{border-color:var(--primary);color:var(--primary)}
    .page-btn.active{background:var(--pagination-active);border-color:var(--primary);color:white}
    .page-btn.disabled{opacity:.4;cursor:not-allowed;pointer-events:none}
    .page-info{color:var(--muted);font-size:0.78rem;margin:0 0.3rem}
    .page-dots{color:var(--muted);padding:0 0.2rem}

    /* CONTACT MODAL */
    .modal-overlay{display:none;position:fixed;inset:0;z-index:1000;background:rgba(0,0,0,0.7);backdrop-filter:blur(4px);-webkit-backdrop-filter:blur(4px);align-items:center;justify-content:center;padding:1rem}
    .modal-overlay.active{display:flex}
    .modal-box{background:var(--bg2);border:1px solid var(--border);border-radius:20px;width:100%;max-width:480px;max-height:90vh;overflow-y:auto;box-shadow:0 20px 60px rgba(0,0,0,.5);animation:modalIn .3s ease}
    @keyframes modalIn{from{opacity:0;transform:translateY(30px) scale(0.95)}to{opacity:1;transform:translateY(0) scale(1)}}
    .modal-header{display:flex;align-items:center;justify-content:space-between;padding:1.2rem 1.5rem;border-bottom:1px solid var(--border)}
    .modal-header h3{font-size:1.1rem;font-weight:700;display:flex;align-items:center;gap:0.5rem}
    .modal-header h3 i{color:var(--primary)}
    .modal-close{width:36px;height:36px;border-radius:50%;border:none;background:var(--input-bg);color:var(--muted);font-size:1.2rem;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:.2s}
    .modal-close:hover{background:var(--primary);color:white}
    .modal-body{padding:1.5rem}
    .modal-form .form-group{margin-bottom:1rem}
    .modal-form label{display:block;margin-bottom:0.3rem;font-size:0.85rem;color:var(--muted);font-weight:500}
    .modal-form input,.modal-form textarea{width:100%;padding:0.7rem 1rem;border-radius:12px;border:1.5px solid var(--border);background:var(--input-bg);color:var(--text);outline:none;font-size:0.9rem}
    .modal-form input:focus,.modal-form textarea:focus{border-color:var(--primary)}
    .modal-form textarea{min-height:100px;resize:vertical}
    .modal-form .btn{width:100%;justify-content:center;margin-top:0.5rem;background:var(--primary);color:white;border:none;padding:0.8rem 1.6rem;border-radius:12px;font-weight:700;cursor:pointer;transition:.25s;display:inline-flex;align-items:center;gap:0.5rem;font-size:0.9rem}
    .modal-form .btn:hover{background:var(--primary-dark);transform:translateY(-2px)}
    .modal-info{background:var(--glass);padding:1rem;border-radius:12px;border-left:4px solid var(--primary);margin-top:1rem}
    .modal-info h4{font-size:0.9rem;margin-bottom:0.4rem;display:flex;align-items:center;gap:0.4rem}
    .modal-info h4 i{color:var(--primary)}
    .modal-info p{font-size:0.8rem;color:var(--muted);line-height:1.5}
    .modal-info ul{list-style:none;margin-top:0.5rem}
    .modal-info li{font-size:0.78rem;color:var(--muted);padding:0.2rem 0;display:flex;align-items:center;gap:0.4rem}
    .modal-info li i{color:var(--primary);font-size:0.7rem}

    .hidden{display:none!important}
    .loading{text-align:center;padding:3rem 1rem;color:var(--muted)}
    .spinner{width:32px;height:32px;border:3px solid var(--border);border-top-color:var(--primary);border-radius:50%;animation:spin .8s linear infinite;margin:0 auto 0.8rem}
    @keyframes spin{to{transform:rotate(360deg)}}
    .empty{text-align:center;padding:3rem 1rem;color:var(--muted)}
    .empty i{font-size:2.5rem;margin-bottom:0.8rem;opacity:.5;display:block}
    footer{text-align:center;padding:1.5rem;color:var(--muted);font-size:0.78rem;border-top:1px solid var(--border);margin-top:2rem}

    .toast-container{position:fixed;top:80px;right:10px;z-index:9999;display:flex;flex-direction:column;gap:0.4rem}
    .toast{padding:0.8rem 1.2rem;border-radius:12px;color:white;font-size:0.82rem;font-weight:500;box-shadow:0 6px 20px rgba(0,0,0,.3);animation:slideIn .3s ease;display:flex;align-items:center;gap:0.4rem;max-width:300px}
    .toast.success{background:linear-gradient(135deg,#4caf50,#66bb6a)}
    .toast.error{background:linear-gradient(135deg,#e53935,#f44336)}
    .toast.info{background:linear-gradient(135deg,#1976d2,#42a5f5)}
    @keyframes slideIn{from{transform:translateX(100%);opacity:0}to{transform:translateX(0);opacity:1}}

    /* MOBILE */
    @media(max-width:480px) {
      .logo{font-size:1rem}.logo i{font-size:1.1rem}.nav-btn{padding:0.4rem 0.7rem;font-size:0.72rem}.nav-btn i{font-size:0.75rem}
      .grid{grid-template-columns:repeat(2,1fr);gap:0.6rem}.card-img{height:80px}.card-body{padding:0.5rem}.card-title{font-size:0.75rem}.card-desc{font-size:0.65rem}.card-footer{font-size:0.62rem}
      .player-title{font-size:0.85rem;max-width:55%}.player-info{padding:0.5rem 0.7rem}.fav-big{padding:0.35rem 0.7rem;font-size:0.7rem}
      .toolbar{gap:0.5rem}.search-box input{padding:0.55rem 0.7rem 0.55rem 2rem;font-size:0.8rem}.filter-select{padding:0.55rem 2rem 0.55rem 0.7rem;font-size:0.75rem;min-width:100px}
      .page-btn{min-width:34px;height:34px;font-size:0.78rem;border-radius:8px}.container{padding:0.7rem}.player-box{border-radius:10px}.card{border-radius:10px}
      .toast-container{top:70px;right:5px;left:5px}.toast{max-width:100%}
      .slogan{font-size:0.6rem}
    }
    @media(max-width:360px) { .grid{grid-template-columns:repeat(2,1fr);gap:0.5rem}.card-img{height:70px}.card-body{padding:0.4rem}.card-title{font-size:0.7rem}.header-top{gap:0.5rem}.status{display:none} }
    @media(min-width:481px) and (max-width:768px) { .grid{grid-template-columns:repeat(3,1fr)}.card-img{height:100px} }
    @media(max-height:500px) and (orientation:landscape) { .grid{grid-template-columns:repeat(4,1fr)}.card-img{height:70px}.player-box{margin-bottom:0.5rem}.toolbar{margin-bottom:0.5rem} }
    @supports(padding:max(0px)) { header{padding-top:max(0.7rem,env(safe-area-inset-top))}.container{padding-bottom:max(1rem,env(safe-area-inset-bottom))} }
  </style>
</head>
<body>

<header>
  <div class="header-top">
    <div class="logo-wrapper">
      <div class="logo"><span>JAOUAD TV & MOVIE</span></div>
      <div class="slogan">Free IPTV</div>
    </div>
    <div class="header-actions">
      <div class="status"><span class="dot"></span> <span id="exp-date">...</span></div>
      <div class="theme-toggle" id="themeToggle" title="Thème"></div>
      <div class="contact-icon" id="openContact" title="Contact"><i class="fas fa-envelope"></i></div>
    </div>
  </div>
  <div class="nav-tabs">
    <button class="nav-btn active" data-tab="live"><i class="fas fa-satellite-dish"></i> Live</button>
    <button class="nav-btn" data-tab="movies"><i class="fas fa-film"></i> Films</button>
    <button class="nav-btn" data-tab="series"><i class="fas fa-clapperboard"></i> Séries</button>
    <button class="nav-btn" data-tab="favorites"><i class="fas fa-heart"></i> Favoris</button>
  </div>
</header>

<div class="container">
  
  <!-- 📺 PLYR PLAYER - MP4 + HLS -->
  <div class="player-box">
    <video id="iptv-player" playsinline controls crossorigin>
      <p class="vjs-no-js">Activez JavaScript.</p>
    </video>
  </div>
  
  <div class="player-info">
    <div>
      <div class="player-title" id="now-playing">Sélectionnez un contenu</div>
      <div class="player-meta">
        <span id="meta-cat"><i class="fas fa-tag"></i> --</span>
        <span id="meta-live" class="hidden"><span class="live-badge">🔴 LIVE</span></span>
      </div>
    </div>
    <button class="fav-big" id="btn-fav"><i class="far fa-heart"></i> Favori</button>
  </div>

  <!-- TOOLBAR -->
  <div class="toolbar">
    <div class="search-box">
      <i class="fas fa-search"></i>
      <input type="text" id="search" placeholder="Rechercher...">
    </div>
    <select class="filter-select" id="cat-filter">
      <option value="all">📁 Toutes les catégories</option>
    </select>
    <select class="filter-select" id="sort">
      <option value="name">A-Z</option>
      <option value="date">📅 Récent</option>
    </select>
  </div>

  <!-- GRID -->
  <div class="grid" id="grid">
    <div class="loading"><div class="spinner"></div><p>Connexion au serveur...</p></div>
  </div>

  <!-- PAGINATION -->
  <div class="pagination" id="pagination"></div>

</div>

<footer>&copy; 2026 JAOUAD TV & MOVIE • Lecteur IPTV</footer>

<!-- CONTACT MODAL -->
<div class="modal-overlay" id="contactModal">
  <div class="modal-box">
    <div class="modal-header">
      <h3><i class="fas fa-envelope"></i> Contact & Support</h3>
      <button class="modal-close" id="closeContact"><i class="fas fa-times"></i></button>
    </div>
    <div class="modal-body">
      <form class="modal-form" action="mailto:votre-email@example.com" method="post" enctype="text/plain">
        <div class="form-group"><label>Nom</label><input type="text" name="nom" required placeholder="Votre nom"></div>
        <div class="form-group"><label>Email</label><input type="email" name="email" required placeholder="email@example.com"></div>
        <div class="form-group"><label>Message</label><textarea name="message" required placeholder="Décrivez votre problème..."></textarea></div>
        <button type="submit" class="btn"><i class="fas fa-paper-plane"></i> Envoyer</button>
      </form>
      <div class="modal-info">
        <h4><i class="fas fa-circle-info"></i> Lecteur Universel</h4>
        <p>Plyr.js + HLS.js pour une compatibilité maximale.</p>
        <ul>
          <li><i class="fas fa-check"></i> ✅ MP4 natif</li>
          <li><i class="fas fa-check"></i> ✅ HLS (.m3u8)</li>
          <li><i class="fas fa-check"></i> ✅ Mobile optimisé</li>
        </ul>
      </div>
    </div>
  </div>
</div>

<div class="toast-container" id="toastContainer"></div>

<script>
// ==========================================
// 🔐 CONFIGURATION IPTV - NOUVEAU SERVEUR
// ==========================================
const IPTV = {
  host: 'http://91792-sandra.tx-4kott.com:80',
  user: '287e1b4074',
  pass: '26f6a841a0e7',
  api: 'http://91792-sandra.tx-4kott.com:80/player_api.php',
  stream: 'http://91792-sandra.tx-4kott.com:80/live',
  vod: 'http://91792-sandra.tx-4kott.com:80/movie',
  series: 'http://91792-sandra.tx-4kott.com:80/series'
};

const ITEMS_PER_PAGE = 24;

const app = {
  tab:'live', allItems:[], allItemsRaw:[], currentPage:1, totalPages:1,
  cats:[], player:null, currentId:null, hls:null,
  favs: JSON.parse(localStorage.getItem('jaouad_favs')||'[]')
};

// ==========================================
// 🖼️ GESTION DES LOGOS - OPTIMISÉE
// ==========================================
function cleanName(raw) {
  if(!raw) return 'Chaîne Inconnue';
  let n = raw.replace(/[-\s]*NO EVENT STREAMING[-\s]*/gi,'').replace(/[-\s]*NO EVENT[-\s]*/gi,'').trim();
  n = n.replace(/^[-\s]+/,'').trim();
  return n ? (n.length>35 ? n.substring(0,33)+'…' : n) : 'Chaîne Inconnue';
}

function getLogo(item) {
  if(!item) return null;
  
  // Liste exhaustive des champs possibles pour le logo
  const logoFields = [
    item.stream_icon, item.icon, item.logo, item.channel_logo,
    item.cover, item.cover_big, item.thumbnail, item.poster,
    item.picon, item.tvg_logo, item.image
  ];
  
  for(const field of logoFields) {
    if(field && typeof field === 'string' && field.trim().length > 10 && field !== 'null' && field !== 'undefined') {
      let url = field.trim();
      
      // Corriger les URLs relatives
      if(url.startsWith('/')) {
        url = IPTV.host + url;
      } else if(!url.startsWith('http')) {
        // Si c'est juste un chemin relatif
        if(url.includes('image/') || url.includes('logo/') || url.includes('picon/')) {
          url = IPTV.host + '/' + url;
        }
      }
      
      // Ajouter un timestamp pour éviter le cache
      const separator = url.includes('?') ? '&' : '?';
      return url + separator + 'v=' + Date.now();
    }
  }
  return null;
}

function getCardColor(name) {
  const c=['linear-gradient(135deg,#e53935,#ff5252)','linear-gradient(135deg,#1e88e5,#42a5f5)','linear-gradient(135deg,#43a047,#66bb6a)','linear-gradient(135deg,#fb8c00,#ffa726)','linear-gradient(135deg,#8e24aa,#ab47bc)','linear-gradient(135deg,#00acc1,#26c6da)','linear-gradient(135deg,#d81b60,#ec407a)','linear-gradient(135deg,#3949ab,#5c6bc0)'];
  let h=0; for(let i=0;i<(name||'').length;i++) h=((h<<5)-h)+name.charCodeAt(i);
  return c[Math.abs(h)%c.length];
}

// ========================================
// 🎬 INITIALISATION PLYR + HLS
// ========================================
document.addEventListener('DOMContentLoaded', () => {
  app.player = new Plyr('#iptv-player', {
    controls: ['play-large', 'play', 'progress', 'current-time', 'mute', 'volume', 'captions', 'settings', 'pip', 'airplay', 'fullscreen'],
    settings: ['quality', 'speed'],
    speed: { selected: 1, options: [0.5, 0.75, 1, 1.25, 1.5, 2] },
    keyboard: { focused: true, global: true },
    tooltips: { controls: true, seek: true },
    storage: { enabled: true, key: 'jaouad_player' }
  });
  
  document.documentElement.setAttribute('data-theme', localStorage.getItem('jaouad_theme')||'dark');
  bindEvents();
  init();
});

function bindEvents() {
  document.querySelectorAll('.nav-btn[data-tab]').forEach(b => b.addEventListener('click', e => switchTab(e.target.dataset.tab)));
  document.getElementById('search').addEventListener('input', () => { app.currentPage=1; filterAndRender(); });
  document.getElementById('cat-filter').addEventListener('change', () => { app.currentPage=1; filterAndRender(); });
  document.getElementById('sort').addEventListener('change', () => { app.currentPage=1; filterAndRender(); });
  document.getElementById('btn-fav').addEventListener('click', toggleCurrentFav);
  document.getElementById('themeToggle').addEventListener('click', toggleTheme);
  document.getElementById('openContact').addEventListener('click', () => document.getElementById('contactModal').classList.add('active'));
  document.getElementById('closeContact').addEventListener('click', () => document.getElementById('contactModal').classList.remove('active'));
  document.getElementById('contactModal').addEventListener('click', e => { if(e.target.id==='contactModal') e.target.classList.remove('active'); });
  app.player.on('error', () => showToast('⚠️ Erreur de lecture','error'));
}

function toggleTheme() {
  const c = document.documentElement.getAttribute('data-theme');
  const n = c==='dark'?'light':'dark';
  document.documentElement.setAttribute('data-theme',n);
  localStorage.setItem('jaouad_theme',n);
  showToast(n==='dark'?'🌙 Sombre':'☀️ Clair','info');
}

async function init() {
  try {
    const r = await fetch(`${IPTV.api}?username=${IPTV.user}&password=${IPTV.pass}&action=get_user_info`);
    const u = await r.json();
    if(!u.user_info?.auth) throw new Error('Authentification échouée');
    document.getElementById('exp-date').textContent = new Date(u.user_info.exp_date*1000).toLocaleDateString('fr-FR');
    await loadCategories();
    await loadContent();
  } catch(e) {
    console.error('Init error:', e);
    document.getElementById('grid').innerHTML = `<div class="empty" style="grid-column:1/-1"><i class="fas fa-exclamation-triangle"></i><h3>Connexion impossible</h3><p style="margin-top:0.5rem">${e.message}</p><small style="color:var(--muted)">💡 Vérifiez vos identifiants ou votre connexion internet.</small></div>`;
  }
}

async function loadCategories() {
  const actions = {live:'get_live_categories',movies:'get_vod_categories',series:'get_series_categories'};
  try {
    const r = await fetch(`${IPTV.api}?username=${IPTV.user}&password=${IPTV.pass}&action=${actions[app.tab]}`);
    app.cats = await r.json();
    const s = document.getElementById('cat-filter');
    s.innerHTML = '<option value="all">📁 Toutes les catégories</option>';
    (app.cats||[]).forEach(c => {
      if(c.category_id && c.category_name) {
        s.innerHTML += `<option value="${c.category_id}">${c.category_name}</option>`;
      }
    });
  } catch(e) {
    console.warn('Erreur catégories:', e);
  }
}

async function loadContent() {
  const g = document.getElementById('grid');
  g.innerHTML = '<div class="loading"><div class="spinner"></div><p>Chargement du contenu...</p></div>';
  const actions = {live:'get_live_streams',movies:'get_vod_streams',series:'get_series'};
  try {
    const r = await fetch(`${IPTV.api}?username=${IPTV.user}&password=${IPTV.pass}&action=${actions[app.tab]}`);
    app.allItemsRaw = await r.json();
    app.currentPage = 1;
    filterAndRender();
  } catch(e) {
    console.error('Load content error:', e);
    g.innerHTML = `<div class="empty" style="grid-column:1/-1"><i class="fas fa-times-circle"></i><h3>Erreur de chargement</h3></div>`;
  }
}

function filterAndRender() {
  const s = document.getElementById('search').value.toLowerCase().trim();
  const cat = document.getElementById('cat-filter').value;
  const sort = document.getElementById('sort').value;
  let list = app.allItemsRaw||[];
  
  if(app.tab==='favorites') {
    list = list.filter(i => app.favs.includes(String(i.stream_id||i.id)));
  }
  
  list = list.filter(i => {
    const cn = cleanName(i.name||i.title||'').toLowerCase();
    const matchCat = cat==='all' || String(i.category_id)===cat;
    return (!s || cn.includes(s)) && matchCat;
  });
  
  if(sort==='name') list.sort((a,b)=>cleanName(a.name||a.title||'').localeCompare(cleanName(b.name||b.title||'')));
  else if(sort==='date') list.sort((a,b)=>(b.added||0)-(a.added||0));
  
  app.allItems = list;
  app.totalPages = Math.max(1, Math.ceil(list.length/ITEMS_PER_PAGE));
  if(app.currentPage>app.totalPages) app.currentPage = app.totalPages;
  renderGrid();
  renderPagination();
}

// ========================================
// 🎴 RENDU GRILLE AVEC LOGOS
// ========================================
function renderGrid() {
  const g = document.getElementById('grid');
  const st = (app.currentPage-1)*ITEMS_PER_PAGE, ed = st+ITEMS_PER_PAGE;
  const items = app.allItems.slice(st,ed);
  
  if(!items.length) {
    g.innerHTML=`<div class="empty" style="grid-column:1/-1"><i class="fas fa-search"></i><h3>Aucun contenu trouvé</h3><p>Essayez une autre catégorie ou recherche.</p></div>`;
    return;
  }
  
  g.innerHTML = items.map(i => {
    const id = i.stream_id||i.id;
    const cn = cleanName(i.name||i.title||'');
    const logoUrl = getLogo(i);
    const isFav = app.favs.includes(String(id));
    const plot = i.plot||i.description||i.info?.movie_plot||'';
    const year = i.year||(i.info?.releasedate||'').slice(0,4)||'';
    const rating = i.rating||i.info?.rating||'';
    const isLive = app.tab==='live';
    const color = getCardColor(cn);
    
    // Construction de l'image avec fallback robuste
    let imgHTML;
    if(logoUrl) {
      imgHTML = `<img src="${logoUrl}" alt="${cn}" class="${isLive?'logo-img':''}" 
        onerror="this.onerror=null;this.parentElement.style.background='${color}';this.outerHTML='<span style=font-size:2rem>📺</span>'" 
        loading="lazy" referrerpolicy="no-referrer">`;
    } else {
      imgHTML = `<div style="width:100%;height:100%;background:${color};display:flex;align-items:center;justify-content:center;font-size:2.5rem">📺</div>`;
    }
    
    return `
      <div class="card" onclick="play('${id}')">
        <div class="card-img">
          ${imgHTML}
          ${isLive ? '<span class="card-badge">🔴 LIVE</span>' : ''}
          ${rating && rating > 0 ? `<span class="card-badge" style="left:8px;right:auto;background:#f59e0b">⭐ ${rating}</span>` : ''}
          <div class="card-play"><i class="fas fa-play"></i></div>
        </div>
        <div class="card-body">
          <div class="card-title" title="${cn}">${cn}</div>
          <div class="card-desc">${plot.slice(0,60)}${plot.length>60?'...':''}</div>
          <div class="card-footer">
            <span>${year ? '📅 '+year : (isLive ? '📡 Live' : '')}</span>
            <i class="fav-btn ${isFav?'fas':'far'} fa-heart" onclick="event.stopPropagation();toggleFav('${id}')"></i>
          </div>
        </div>
      </div>
    `;
  }).join('');
}

function renderPagination() {
  const c = document.getElementById('pagination');
  if(app.totalPages<=1){c.innerHTML='';return;}
  let h='', cp=app.currentPage, tp=app.totalPages;
  h+=`<button class="page-btn ${cp===1?'disabled':''}" onclick="goToPage(${cp-1})"><i class="fas fa-chevron-left"></i></button>`;
  const pages = cp<=3 ? Array.from({length:Math.min(tp,5)},(_,i)=>i+1) : cp>=tp-2 ? Array.from({length:Math.min(tp,5)},(_,i)=>tp-4+i) : [1,'...',cp-1,cp,cp+1,'...',tp];
  pages.forEach(p => { p==='...' ? h+=`<span class="page-dots">…</span>` : h+=`<button class="page-btn ${p===cp?'active':''}" onclick="goToPage(${p})">${p}</button>`; });
  h+=`<button class="page-btn ${cp===tp?'disabled':''}" onclick="goToPage(${cp+1})"><i class="fas fa-chevron-right"></i></button>`;
  h+=`<span class="page-info">${cp}/${tp}</span>`;
  c.innerHTML = h;
}

function goToPage(p) { if(p<1||p>app.totalPages)return; app.currentPage=p; renderGrid(); renderPagination(); document.getElementById('grid').scrollIntoView({behavior:'smooth',block:'start'}); }

// ========================================
// 🎬 FONCTION PLAY - MP4 + HLS
// ========================================
function play(id) {
  id=String(id); 
  app.currentId=id;
  
  let url, isHLS = false;
  
  if(app.tab==='live') {
    url = `${IPTV.stream}/${IPTV.user}/${IPTV.pass}/${id}.m3u8`;
    isHLS = true;
    document.getElementById('meta-live').classList.remove('hidden');
  } else if(app.tab==='movies') {
    url = `${IPTV.vod}/${IPTV.user}/${IPTV.pass}/${id}.mp4`;
    isHLS = false;
    document.getElementById('meta-live').classList.add('hidden');
  } else {
    url = `${IPTV.series}/${IPTV.user}/${IPTV.pass}/${id}.m3u8`;
    isHLS = true;
    document.getElementById('meta-live').classList.add('hidden');
  }
  
  // Nettoyage instance HLS précédente
  if(app.hls) { app.hls.destroy(); app.hls = null; }
  
  const video = app.player.media;
  
  // Gestion HLS vs MP4
  if(isHLS && Hls.isSupported()) {
    app.hls = new Hls({
      debug: false, enableWorker: true, lowLatencyMode: true, backBufferLength: 90
    });
    app.hls.loadSource(url);
    app.hls.attachMedia(video);
    app.hls.on(Hls.Events.MANIFEST_PARSED, () => {
      video.play().catch(() => showToast('👆 Cliquez Play','info'));
    });
    app.hls.on(Hls.Events.ERROR, (event, data) => {
      if(data.fatal) { console.error('HLS Error:', data); showToast('⚠️ Erreur de flux','error'); }
    });
  } else if(isHLS && video.canPlayType('application/vnd.apple.mpegurl')) {
    video.src = url;
    video.addEventListener('loadedmetadata', () => {
      video.play().catch(() => showToast('👆 Cliquez Play','info'));
    });
  } else {
    video.src = url;
    video.addEventListener('loadedmetadata', () => {
      video.play().catch(() => showToast('👆 Cliquez Play','info'));
    });
  }
  
  // Mise à jour infos
  const item = app.allItems.find(i=>String(i.stream_id||i.id)===id);
  document.getElementById('now-playing').textContent = item ? cleanName(item.name||item.title||'') : 'Contenu';
  document.getElementById('meta-cat').innerHTML = `<i class="fas fa-tag"></i> ${item?.category_name||'--'}`;
  
  const isFav = app.favs.includes(id);
  const b = document.getElementById('btn-fav');
  b.innerHTML = `<i class="${isFav?'fas':'far'} fa-heart"></i> ${isFav?'Retirer':'Ajouter'}`;
  b.classList.toggle('active',isFav);
}

function toggleFav(id) {
  id=String(id); const idx=app.favs.indexOf(id);
  idx===-1?app.favs.push(id):app.favs.splice(idx,1);
  localStorage.setItem('jaouad_favs',JSON.stringify(app.favs));
  filterAndRender();
  showToast(idx===-1?'❤️ Favori ajouté':'💔 Retiré',idx===-1?'success':'info');
}

function toggleCurrentFav() {
  if(!app.currentId) return showToast('⚠️ Sélectionnez un contenu','error');
  toggleFav(app.currentId);
  const isFav=app.favs.includes(app.currentId);
  const b=document.getElementById('btn-fav');
  b.innerHTML=`<i class="${isFav?'fas':'far'} fa-heart"></i> ${isFav?'Retirer':'Ajouter'}`;
  b.classList.toggle('active',isFav);
}

function switchTab(tab) {
  app.tab=tab;
  document.querySelectorAll('.nav-btn[data-tab]').forEach(b=>b.classList.toggle('active',b.dataset.tab===tab));
  document.getElementById('cat-filter').value='all';
  document.getElementById('search').value='';
  loadCategories();
  loadContent();
}

function showToast(msg,type='info') {
  const c=document.getElementById('toastContainer'), t=document.createElement('div');
  t.className=`toast ${type}`;
  t.innerHTML=`<i class="fas fa-${type==='error'?'exclamation-circle':type==='success'?'check-circle':'info-circle'}"></i> ${msg}`;
  c.appendChild(t);
  setTimeout(()=>{t.style.opacity='0';t.style.transform='translateX(100%)';t.style.transition='.3s';setTimeout(()=>t.remove(),300);},2500);
}
</script>
</body>
</html>
