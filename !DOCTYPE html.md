<!DOCTYPE html>  
<html lang="fr">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>ProspectPro — CRM Terrain</title>  
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">  
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>  
<style>  
  :root {  
    --bg: #0f1117; --surface: #181c27; --surface2: #1f2435; --border: #2a3050;  
    --accent: #4f8ef7; --accent2: #7c5cfc; --green: #22c55e; --red: #ef4444;  
    --orange: #f97316; --yellow: #eab308; --purple: #a855f7;  
    --text: #e8ecf4; --muted: #6b7a9e; --card-shadow: 0 4px 24px rgba(0,0,0,0.4);  
  }  
  * { box-sizing: border-box; margin: 0; padding: 0; }  
  body { font-family: 'DM Sans', sans-serif; background: var(--bg); color: var(--text); min-height: 100vh; }  
  
  /* LAYOUT */  
  .app { display: flex; height: 100vh; overflow: hidden; }  
  .sidebar { width: 220px; background: var(--surface); border-right: 1px solid var(--border); display: flex; flex-direction: column; flex-shrink: 0; }  
  .main { flex: 1; display: flex; flex-direction: column; overflow: hidden; }  
  
  /* SIDEBAR */  
  .logo { padding: 24px 20px 20px; border-bottom: 1px solid var(--border); }  
  .logo h1 { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 18px; color: var(--accent); letter-spacing: -0.5px; }  
  .logo span { font-size: 11px; color: var(--muted); }  
  .nav { padding: 16px 0; flex: 1; }  
  .nav-item { display: flex; align-items: center; gap: 10px; padding: 10px 20px; cursor: pointer; font-size: 14px; color: var(--muted); transition: all 0.15s; border-left: 3px solid transparent; }  
  .nav-item:hover { color: var(--text); background: rgba(79,142,247,0.06); }  
  .nav-item.active { color: var(--accent); background: rgba(79,142,247,0.1); border-left-color: var(--accent); }  
  .nav-item .icon { font-size: 16px; width: 20px; text-align: center; }  
  .sidebar-footer { padding: 16px 20px; border-top: 1px solid var(--border); }  
  .user-badge { display: flex; align-items: center; gap: 10px; cursor: pointer; }  
  .avatar { width: 32px; height: 32px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-family: 'Syne', sans-serif; font-weight: 700; font-size: 13px; }  
  .user-info { font-size: 13px; font-weight: 500; }  
  .user-role-label { font-size: 11px; color: var(--muted); }  
  
  /* TOPBAR */  
  .topbar { padding: 16px 28px; border-bottom: 1px solid var(--border); display: flex; align-items: center; justify-content: space-between; background: var(--surface); }  
  .page-title { font-family: 'Syne', sans-serif; font-weight: 700; font-size: 20px; }  
  .topbar-actions { display: flex; gap: 10px; align-items: center; }  
  .btn { padding: 8px 16px; border-radius: 8px; border: none; cursor: pointer; font-family: 'DM Sans', sans-serif; font-size: 13px; font-weight: 500; transition: all 0.15s; }  
  .btn-primary { background: var(--accent); color: #fff; }  
  .btn-primary:hover { background: #3d7de8; }  
  .btn-ghost { background: transparent; color: var(--muted); border: 1px solid var(--border); }  
  .btn-ghost:hover { color: var(--text); border-color: var(--muted); }  
  .btn-sm { padding: 5px 12px; font-size: 12px; }  
  
  /* CONTENT */  
  .content { flex: 1; overflow-y: auto; padding: 24px 28px; }  
  
  /* STATS */  
  .stats-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 14px; margin-bottom: 24px; }  
  .stat-card { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; padding: 16px 18px; }  
  .stat-label { font-size: 11px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 6px; }  
  .stat-value { font-family: 'Syne', sans-serif; font-size: 26px; font-weight: 700; }  
  .stat-sub { font-size: 11px; color: var(--muted); margin-top: 4px; }  
  
  /* FILTERS */  
  .filters { display: flex; gap: 10px; margin-bottom: 18px; align-items: center; flex-wrap: wrap; }  
  .filter-select { background: var(--surface); border: 1px solid var(--border); color: var(--text); padding: 7px 12px; border-radius: 8px; font-size: 13px; font-family: 'DM Sans', sans-serif; cursor: pointer; }  
  .filter-select:focus { outline: none; border-color: var(--accent); }  
  .search-input { background: var(--surface); border: 1px solid var(--border); color: var(--text); padding: 7px 14px; border-radius: 8px; font-size: 13px; font-family: 'DM Sans', sans-serif; width: 200px; }  
  .search-input:focus { outline: none; border-color: var(--accent); }  
  .search-input::placeholder { color: var(--muted); }  
  
  /* TABLE */  
  .table-wrap { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; overflow: hidden; }  
  table { width: 100%; border-collapse: collapse; }  
  thead th { background: var(--surface2); padding: 11px 16px; text-align: left; font-size: 11px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; font-weight: 600; border-bottom: 1px solid var(--border); }  
  tbody tr { border-bottom: 1px solid var(--border); transition: background 0.1s; cursor: pointer; }  
  tbody tr:last-child { border-bottom: none; }  
  tbody tr:hover { background: rgba(79,142,247,0.04); }  
  tbody td { padding: 13px 16px; font-size: 13px; vertical-align: middle; }  
  
  /* BADGES */  
  .badge { display: inline-flex; align-items: center; gap: 5px; padding: 3px 10px; border-radius: 20px; font-size: 11px; font-weight: 600; white-space: nowrap; }  
  .badge-pending { background: rgba(234,179,8,0.15); color: var(--yellow); }  
  .badge-signed { background: rgba(34,197,94,0.15); color: var(--green); }  
  .badge-refus { background: rgba(239,68,68,0.15); color: var(--red); }  
  .badge-absent { background: rgba(249,115,22,0.15); color: var(--orange); }  
  .badge-report { background: rgba(168,85,247,0.15); color: var(--purple); }  
  .badge-porte { background: rgba(107,122,158,0.2); color: var(--muted); }  
  .chip { display: inline-flex; align-items: center; gap: 6px; padding: 3px 10px; border-radius: 20px; font-size: 12px; font-weight: 500; }  
  
  /* MODAL */  
  .modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.7); z-index: 100; display: flex; align-items: center; justify-content: center; backdrop-filter: blur(4px); }  
  .modal { background: var(--surface); border: 1px solid var(--border); border-radius: 16px; width: 560px; max-width: 95vw; max-height: 90vh; overflow-y: auto; box-shadow: var(--card-shadow); }  
  .modal-header { padding: 24px 28px 16px; border-bottom: 1px solid var(--border); display: flex; align-items: center; justify-content: space-between; }  
  .modal-title { font-family: 'Syne', sans-serif; font-weight: 700; font-size: 17px; }  
  .modal-close { background: none; border: none; color: var(--muted); cursor: pointer; font-size: 20px; padding: 4px; }  
  .modal-close:hover { color: var(--text); }  
  .modal-body { padding: 20px 28px 28px; }  
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 14px; }  
  .form-group { display: flex; flex-direction: column; gap: 6px; margin-bottom: 14px; }  
  label { font-size: 12px; color: var(--muted); font-weight: 500; text-transform: uppercase; letter-spacing: 0.4px; }  
  input, select, textarea { background: var(--surface2); border: 1px solid var(--border); color: var(--text); padding: 9px 12px; border-radius: 8px; font-size: 14px; font-family: 'DM Sans', sans-serif; width: 100%; }  
  input:focus, select:focus, textarea:focus { outline: none; border-color: var(--accent); }  
  textarea { resize: vertical; min-height: 72px; }  
  select option { background: var(--surface2); }  
  .form-actions { display: flex; gap: 10px; justify-content: flex-end; margin-top: 20px; }  
  .divider { height: 1px; background: var(--border); margin: 18px 0; }  
  
  /* DETAIL */  
  .detail-section { margin-bottom: 18px; }  
  .detail-section-title { font-size: 11px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 10px; font-weight: 600; }  
  .detail-row { display: flex; justify-content: space-between; align-items: center; padding: 6px 0; border-bottom: 1px solid rgba(42,48,80,0.5); font-size: 13px; }  
  .detail-row:last-child { border-bottom: none; }  
  .detail-key { color: var(--muted); }  
  .detail-val { font-weight: 500; }  
  
  /* STATUS BUTTONS */  
  .status-grid { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 8px; margin-top: 8px; }  
  .status-btn { padding: 9px 6px; border-radius: 8px; border: 2px solid transparent; cursor: pointer; font-family: 'DM Sans', sans-serif; font-size: 12px; font-weight: 600; text-align: center; transition: all 0.15s; background: var(--surface2); color: var(--muted); }  
  .status-btn:hover { border-color: currentColor; }  
  .status-btn.active { border-color: currentColor; }  
  .s-pending { color: var(--yellow); } .s-pending.active { background: rgba(234,179,8,0.12); }  
  .s-signed { color: var(--green); } .s-signed.active { background: rgba(34,197,94,0.12); }  
  .s-refus { color: var(--red); } .s-refus.active { background: rgba(239,68,68,0.12); }  
  .s-absent { color: var(--orange); } .s-absent.active { background: rgba(249,115,22,0.12); }  
  .s-report { color: var(--purple); } .s-report.active { background: rgba(168,85,247,0.12); }  
  .s-porte { color: var(--muted); } .s-porte.active { background: rgba(107,122,158,0.15); }  
  
  /* TEAM */  
  .team-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 16px; }  
  .team-card { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; padding: 20px; }  
  .team-card-header { display: flex; align-items: center; gap: 12px; margin-bottom: 14px; }  
  .team-avatar { width: 44px; height: 44px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-family: 'Syne', sans-serif; font-weight: 700; font-size: 16px; }  
  .team-name { font-weight: 600; font-size: 15px; }  
  .team-role-txt { font-size: 12px; color: var(--muted); }  
  .team-stats { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }  
  .team-stat { background: var(--surface2); border-radius: 8px; padding: 8px 10px; }  
  .team-stat-val { font-family: 'Syne', sans-serif; font-weight: 700; font-size: 18px; }  
  .team-stat-lbl { font-size: 10px; color: var(--muted); }  
  
  /* TOAST */  
  .toast { position: fixed; bottom: 24px; right: 24px; background: var(--surface2); border: 1px solid var(--border); border-radius: 10px; padding: 12px 20px; font-size: 13px; z-index: 999; display: flex; align-items: center; gap: 8px; box-shadow: var(--card-shadow); transform: translateY(80px); opacity: 0; transition: all 0.25s; }  
  .toast.show { transform: translateY(0); opacity: 1; }  
  .toast.success { border-color: var(--green); color: var(--green); }  
  .toast.info { border-color: var(--accent); color: var(--accent); }  
  .toast.error { border-color: var(--red); color: var(--red); }  
  
  /* LOGIN */  
  .login-screen { position: fixed; inset: 0; background: var(--bg); z-index: 200; display: flex; align-items: center; justify-content: center; }  
  .login-box { background: var(--surface); border: 1px solid var(--border); border-radius: 20px; padding: 40px 44px; width: 420px; max-width: 95vw; box-shadow: var(--card-shadow); }  
  .login-logo { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 26px; color: var(--accent); margin-bottom: 4px; }  
  .login-sub { font-size: 13px; color: var(--muted); margin-bottom: 28px; }  
  .login-tabs { display: flex; gap: 0; margin-bottom: 24px; background: var(--surface2); border-radius: 10px; padding: 4px; }  
  .login-tab { flex: 1; padding: 8px; text-align: center; border-radius: 8px; cursor: pointer; font-size: 13px; font-weight: 500; color: var(--muted); transition: all 0.15s; }  
  .login-tab.active { background: var(--surface); color: var(--text); box-shadow: 0 2px 8px rgba(0,0,0,0.3); }  
  
  /* INVITE */  
  .invite-box { background: var(--surface2); border: 1px solid var(--border); border-radius: 10px; padding: 14px 16px; display: flex; align-items: center; justify-content: space-between; gap: 10px; margin-bottom: 10px; }  
  .invite-link { font-size: 12px; color: var(--accent); word-break: break-all; flex: 1; }  
  .invite-name { font-weight: 600; font-size: 13px; margin-bottom: 2px; }  
  .invite-role-tag { font-size: 11px; color: var(--muted); }  
  
  /* ROLE TAG */  
  .role-tag { display: inline-flex; align-items: center; padding: 2px 8px; border-radius: 20px; font-size: 10px; font-weight: 700; letter-spacing: 0.3px; margin-left: 6px; }  
  .role-admin { background: rgba(79,142,247,0.2); color: var(--accent); }  
  .role-user { background: rgba(107,122,158,0.2); color: var(--muted); }  
  
  /* LOADING */  
  .loading { display: flex; align-items: center; justify-content: center; height: 200px; flex-direction: column; gap: 12px; color: var(--muted); }  
  .spinner { width: 28px; height: 28px; border: 3px solid var(--border); border-top-color: var(--accent); border-radius: 50%; animation: spin 0.7s linear infinite; }  
  @keyframes spin { to { transform: rotate(360deg); } }  
  
  .empty-state { text-align: center; padding: 48px 0; color: var(--muted); }  
  .empty-icon { font-size: 36px; margin-bottom: 10px; }  
  .lock-row { display: flex; align-items: center; gap: 8px; padding: 10px 14px; background: rgba(107,122,158,0.08); border: 1px solid var(--border); border-radius: 8px; font-size: 13px; color: var(--muted); }  
  
  ::-webkit-scrollbar { width: 5px; }  
  ::-webkit-scrollbar-track { background: transparent; }  
  ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 3px; }  
  .hidden { display: none !important; }  
</style>  
</head>  
<body>  
  
<!-- LOGIN -->  
<div class="login-screen" id="loginScreen">  
  <div class="login-box" id="loginBox">  
    <div class="login-logo">ProspectPro</div>  
    <div class="login-sub">CRM Terrain — Connexion</div>  
    <div class="login-tabs">  
      <div class="login-tab active" id="tabLogin" onclick="switchTab('login')">Se connecter</div>  
      <div class="login-tab" id="tabRegister" onclick="switchTab('register')">Créer mon compte</div>  
    </div>  
    <div id="loginForm">  
      <div class="form-group">  
        <label>Votre prénom</label>  
        <input id="l_prenom" placeholder="ex: Joël" autocomplete="given-name">  
      </div>  
      <div class="form-group">  
        <label>Votre nom</label>  
        <input id="l_nom" placeholder="ex: Masson" autocomplete="family-name">  
      </div>  
      <button class="btn btn-primary" style="width:100%;padding:11px" onclick="handleLogin()">Se connecter</button>  
      <p style="font-size:12px;color:var(--muted);margin-top:12px;text-align:center">Première visite ? Allez sur "Créer mon compte"</p>  
    </div>  
    <div id="registerForm" class="hidden">  
      <div class="form-row">  
        <div class="form-group"><label>Prénom *</label><input id="r_prenom" placeholder="Joël"></div>  
        <div class="form-group"><label>Nom *</label><input id="r_nom" placeholder="Masson"></div>  
      </div>  
      <div class="form-group">  
        <label>Votre poste *</label>  
        <select id="r_role">  
          <option value="">— Choisir —</option>  
          <option value="prospecteur">Prospecteur</option>  
          <option value="commercial">Commercial</option>  
        </select>  
      </div>  
      <button class="btn btn-primary" style="width:100%;padding:11px" onclick="handleRegister()">Créer mon compte</button>  
      <p style="font-size:12px;color:var(--muted);margin-top:12px;text-align:center">Un compte admin doit vous valider si nécessaire.</p>  
    </div>  
  </div>  
</div>  
  
<!-- APP -->  
<div class="app hidden" id="appScreen">  
  <aside class="sidebar">  
    <div class="logo">  
      <h1>ProspectPro</h1>  
      <span>CRM Terrain</span>  
    </div>  
    <nav class="nav">  
      <div class="nav-item active" onclick="showPage('rdv')"><span class="icon">📅</span> Rendez-vous</div>  
      <div class="nav-item" onclick="showPage('equipe')"><span class="icon">👥</span> Équipe</div>  
      <div class="nav-item" onclick="showPage('stats')"><span class="icon">📊</span> Statistiques</div>  
      <div class="nav-item admin-only hidden" onclick="showPage('invites')"><span class="icon">🔗</span> Invitations</div>  
    </nav>  
    <div class="sidebar-footer" id="sidebarUser"></div>  
  </aside>  
  <div class="main">  
    <div class="topbar">  
      <div class="page-title" id="pageTitle">Rendez-vous</div>  
      <div class="topbar-actions" id="topbarActions"></div>  
    </div>  
    <div class="content" id="content"></div>  
  </div>  
</div>  
  
<!-- MODAL -->  
<div class="modal-overlay hidden" id="modalOverlay">  
  <div class="modal">  
    <div class="modal-header">  
      <div class="modal-title" id="modalTitle"></div>  
      <button class="modal-close" onclick="closeModal()">✕</button>  
    </div>  
    <div class="modal-body" id="modalBody"></div>  
  </div>  
</div>  
  
<div class="toast" id="toast"></div>  
  
<script>  
// ===================== CONFIG SUPABASE =====================  
const SUPABASE_URL = 'https://mbcgwtedazrfxdyfaebc.supabase.co';  
const SUPABASE_KEY = 'sb_publishable_mgzvjg6QTe3vzcSieH8L-w_Yks3t1pS';  
const { createClient } = supabase;  
const db = createClient(SUPABASE_URL, SUPABASE_KEY);  
  
const STATUS_CONFIG = {  
  pending: { label: "En attente",        badge: "badge-pending", cls: "s-pending", icon: "🕐" },  
  signed:  { label: "RDV Signé",         badge: "badge-signed",  cls: "s-signed",  icon: "✅" },  
  refus:   { label: "Refus de contrôle", badge: "badge-refus",   cls: "s-refus",   icon: "❌" },  
  absent:  { label: "Client absent",     badge: "badge-absent",  cls: "s-absent",  icon: "🚪" },  
  report:  { label: "Reporté",           badge: "badge-report",  cls: "s-report",  icon: "📆" },  
  porte:   { label: "Porte",             badge: "badge-porte",   cls: "s-porte",   icon: "🔒" }  
};  
  
const COLORS = ['#4f8ef7','#22c55e','#f97316','#eab308','#7c5cfc','#ef4444','#06b6d4','#a855f7','#ec4899','#14b8a6'];  
  
let currentUser = null;  
let currentPage = 'rdv';  
let allMembers = [], allRdvs = [];  
let filterStatut = '', filterPros = '', filterComm = '', searchQ = '';  
let editingId = null;  
  
function isAdmin() { return currentUser?.role === 'admin'; }  
  
// ===================== AUTH =====================  
function switchTab(tab) {  
  document.getElementById('tabLogin').classList.toggle('active', tab === 'login');  
  document.getElementById('tabRegister').classList.toggle('active', tab === 'register');  
  document.getElementById('loginForm').classList.toggle('hidden', tab !== 'login');  
  document.getElementById('registerForm').classList.toggle('hidden', tab !== 'register');  
}  
  
async function handleLogin() {  
  const prenom = document.getElementById('l_prenom').value.trim();  
  const nom = document.getElementById('l_nom').value.trim();  
  if (!prenom || !nom) { toast('⚠️ Renseignez prénom et nom', 'error'); return; }  
  
  const { data, error } = await db.from('membres')  
    .select('*')  
    .ilike('prenom', prenom)  
    .ilike('nom', nom)  
    .single();  
  
  if (error || !data) {  
    toast('❌ Compte introuvable. Vérifiez votre nom ou créez un compte.', 'error');  
    return;  
  }  
  loginSuccess(data);  
}  
  
async function handleRegister() {  
  const prenom = document.getElementById('r_prenom').value.trim();  
  const nom = document.getElementById('r_nom').value.trim();  
  const role = document.getElementById('r_role').value;  
  if (!prenom || !nom || !role) { toast('⚠️ Remplissez tous les champs', 'error'); return; }  
  
  // Vérifier doublon  
  const { data: existing } = await db.from('membres')  
    .select('id').ilike('prenom', prenom).ilike('nom', nom).single();  
  if (existing) { toast('⚠️ Ce compte existe déjà, connectez-vous.', 'error'); switchTab('login'); return; }  
  
  const initiales = (prenom[0] + nom[0]).toUpperCase();  
  const couleur = COLORS[Math.floor(Math.random() * COLORS.length)];  
  const token = crypto.randomUUID();  
  
  const { data, error } = await db.from('membres').insert([  
    { prenom, nom, initiales, couleur, role, token }  
  ]).select().single();  
  
  if (error) { toast('❌ Erreur lors de la création du compte', 'error'); console.error(error); return; }  
  toast('✅ Compte créé ! Bienvenue ' + prenom, 'success');  
  loginSuccess(data);  
}  
  
function loginSuccess(user) {  
  currentUser = user;  
  localStorage.setItem('prospectpro_token', user.token);  
  document.getElementById('loginScreen').classList.add('hidden');  
  document.getElementById('appScreen').classList.remove('hidden');  
  if (isAdmin()) {  
    document.querySelectorAll('.admin-only').forEach(el => el.classList.remove('hidden'));  
  }  
  updateSidebarUser();  
  loadData();  
}  
  
async function autoLogin() {  
  const token = localStorage.getItem('prospectpro_token');  
  if (!token) return;  
  const { data } = await db.from('membres').select('*').eq('token', token).single();  
  if (data) loginSuccess(data);  
}  
  
function logout() {  
  localStorage.removeItem('prospectpro_token');  
  currentUser = null;  
  document.getElementById('loginScreen').classList.remove('hidden');  
  document.getElementById('appScreen').classList.add('hidden');  
}  
  
function updateSidebarUser() {  
  const u = currentUser;  
  document.getElementById('sidebarUser').innerHTML = `  
    <div class="user-badge" onclick="logout()" title="Se déconnecter">  
      <div class="avatar" style="background:${u.couleur}30;color:${u.couleur}">${u.initiales}</div>  
      <div>  
        <div class="user-info">${u.prenom}</div>  
        <div class="user-role-label">${isAdmin() ? '🔑 Admin' : u.role} · Déco.</div>  
      </div>  
    </div>`;  
}  
  
// ===================== DATA =====================  
async function loadData() {  
  showLoading();  
  const [{ data: membres }, { data: rdvs }] = await Promise.all([  
    db.from('membres').select('*').order('prenom'),  
    db.from('rdvs').select('*').order('date').order('heure')  
  ]);  
  allMembers = membres || [];  
  allRdvs = rdvs || [];  
  render();  
}  
  
function getProspecteurs() { return allMembers.filter(m => m.role === 'prospecteur'); }  
function getCommerciaux() { return allMembers.filter(m => m.role === 'commercial'); }  
function getMembre(id) { return allMembers.find(m => m.id === id); }  
  
// ===================== NAV =====================  
function showPage(page) {  
  currentPage = page;  
  document.querySelectorAll('.nav-item').forEach((n,i) => n.classList.toggle('active', i === ['rdv','equipe','stats','invites'].indexOf(page)));  
  const titles = { rdv: 'Rendez-vous', equipe: 'Équipe', stats: 'Statistiques', invites: 'Liens d\'invitation' };  
  document.getElementById('pageTitle').textContent = titles[page];  
  render();  
}  
  
function render() {  
  const actions = document.getElementById('topbarActions');  
  if (currentPage === 'rdv') {  
    actions.innerHTML = '<button class="btn btn-primary" onclick="openNewRdv()">+ Nouveau RDV</button>';  
    renderRdv();  
  } else if (currentPage === 'equipe') {  
    actions.innerHTML = isAdmin() ? '<button class="btn btn-primary" onclick="openNewMembre()">+ Ajouter membre</button>' : '';  
    renderEquipe();  
  } else if (currentPage === 'stats') {  
    actions.innerHTML = '';  
    renderStats();  
  } else if (currentPage === 'invites') {  
    actions.innerHTML = '';  
    renderInvites();  
  }  
}  
  
function showLoading() {  
  document.getElementById('content').innerHTML = `<div class="loading"><div class="spinner"></div><span>Chargement…</span></div>`;  
}  
  
// ===================== RDV PAGE =====================  
function renderRdv() {  
  const total = allRdvs.length;  
  const signed = allRdvs.filter(r => r.statut === 'signed').length;  
  const pending = allRdvs.filter(r => r.statut === 'pending').length;  
  const echecs = allRdvs.filter(r => ['refus','porte'].includes(r.statut)).length;  
  const tx = total ? Math.round(signed/total*100) : 0;  
  
  let filtered = allRdvs.filter(r => {  
    if (filterStatut && r.statut !== filterStatut) return false;  
    if (filterPros && r.prospecteur_id !== filterPros) return false;  
    if (filterComm && r.commercial_id !== filterComm) return false;  
    if (searchQ) { const q = searchQ.toLowerCase(); return r.client?.toLowerCase().includes(q) || r.adresse?.toLowerCase().includes(q); }  
    return true;  
  });  
  
  const prosOpts = getProspecteurs().map(p => `<option value="${p.id}" ${filterPros===p.id?'selected':''}>${p.prenom} ${p.nom}</option>`).join('');  
  const commOpts = getCommerciaux().map(c => `<option value="${c.id}" ${filterComm===c.id?'selected':''}>${c.prenom} ${c.nom}</option>`).join('');  
  
  document.getElementById('content').innerHTML = `  
    <div class="stats-grid">  
      <div class="stat-card"><div class="stat-label">Total RDV</div><div class="stat-value" style="color:var(--accent)">${total}</div></div>  
      <div class="stat-card"><div class="stat-label">En attente</div><div class="stat-value" style="color:var(--yellow)">${pending}</div></div>  
      <div class="stat-card"><div class="stat-label">Signés</div><div class="stat-value" style="color:var(--green)">${signed}</div></div>  
      <div class="stat-card"><div class="stat-label">Échecs</div><div class="stat-value" style="color:var(--red)">${echecs}</div></div>  
      <div class="stat-card"><div class="stat-label">Conversion</div><div class="stat-value" style="color:var(--accent2)">${tx}%</div></div>  
    </div>  
    <div class="filters">  
      <input class="search-input" placeholder="🔍 Rechercher client…" value="${searchQ}" oninput="searchQ=this.value;render()">  
      <select class="filter-select" onchange="filterStatut=this.value;render()">  
        <option value="">Tous statuts</option>  
        ${Object.entries(STATUS_CONFIG).map(([k,v]) => `<option value="${k}" ${filterStatut===k?'selected':''}>${v.label}</option>`).join('')}  
      </select>  
      <select class="filter-select" onchange="filterPros=this.value;render()">  
        <option value="">Tous prospecteurs</option>${prosOpts}  
      </select>  
      <select class="filter-select" onchange="filterComm=this.value;render()">  
        <option value="">Tous commerciaux</option>${commOpts}  
      </select>  
      ${(filterStatut||filterPros||filterComm||searchQ)?`<button class="btn btn-ghost" onclick="filterStatut='';filterPros='';filterComm='';searchQ='';render()">✕ Reset</button>`:''}  
    </div>  
    <div class="table-wrap">  
      <table>  
        <thead><tr>  
          <th>Client</th><th>Adresse</th><th>Date / Heure</th>  
          <th>Prospecteur</th><th>Commercial</th><th>Statut</th>  
          ${isAdmin()?'<th></th>':''}  
        </tr></thead>  
        <tbody>  
          ${filtered.length === 0  
            ? `<tr><td colspan="7"><div class="empty-state"><div class="empty-icon">📭</div>Aucun RDV ne correspond</div></td></tr>`  
            : filtered.map(r => rdvRow(r)).join('')}  
        </tbody>  
      </table>  
    </div>`;  
}  
  
function rdvRow(r) {  
  const pros = getMembre(r.prospecteur_id);  
  const comm = r.commercial_id ? getMembre(r.commercial_id) : null;  
  const s = STATUS_CONFIG[r.statut] || STATUS_CONFIG.pending;  
  const dateF = r.date ? new Date(r.date+'T12:00:00').toLocaleDateString('fr-FR',{day:'2-digit',month:'2-digit',year:'numeric'}) : '—';  
  return `  
    <tr onclick="openDetail('${r.id}')">  
      <td><strong>${r.client}</strong>${r.telephone?`<br><span style="color:var(--muted);font-size:12px">${r.telephone}</span>`:''}</td>  
      <td style="color:var(--muted);font-size:12px;max-width:160px">${r.adresse}</td>  
      <td><strong>${dateF}</strong><br><span style="color:var(--muted);font-size:12px">${r.heure}</span></td>  
      <td>${pros?`<span class="chip" style="background:${pros.couleur}22;color:${pros.couleur}">${pros.initiales} ${pros.prenom}</span>`:'<span style="color:var(--muted)">—</span>'}</td>  
      <td>${comm?`<span class="chip" style="background:${comm.couleur}22;color:${comm.couleur}">${comm.initiales} ${comm.prenom}</span>`:`<span style="color:var(--muted);font-size:12px">Non attribué</span>`}</td>  
      <td><span class="badge ${s.badge}">${s.icon} ${s.label}</span></td>  
      ${isAdmin()?`<td><button class="btn btn-ghost btn-sm" onclick="event.stopPropagation();openEdit('${r.id}')">✏️</button></td>`:''}  
    </tr>`;  
}  
  
// ===================== DETAIL RDV =====================  
function openDetail(id) {  
  const r = allRdvs.find(x => x.id === id);  
  if (!r) return;  
  const pros = getMembre(r.prospecteur_id);  
  const comm = r.commercial_id ? getMembre(r.commercial_id) : null;  
  const s = STATUS_CONFIG[r.statut] || STATUS_CONFIG.pending;  
  const dateF = r.date ? new Date(r.date+'T12:00:00').toLocaleDateString('fr-FR',{weekday:'long',day:'numeric',month:'long',year:'numeric'}) : '—';  
  const commOpts = getCommerciaux().map(c => `<option value="${c.id}" ${r.commercial_id===c.id?'selected':''}>${c.prenom} ${c.nom}</option>`).join('');  
  
  document.getElementById('modalTitle').innerHTML = `<span class="badge ${s.badge}">${s.icon} ${s.label}</span> ${r.client}`;  
  document.getElementById('modalBody').innerHTML = `  
    <div class="detail-section">  
      <div class="detail-section-title">Informations client</div>  
      <div class="detail-row"><span class="detail-key">Nom</span><span class="detail-val">${r.client}</span></div>  
      <div class="detail-row"><span class="detail-key">Téléphone</span><span class="detail-val">${r.telephone||'—'}</span></div>  
      <div class="detail-row"><span class="detail-key">Adresse</span><span class="detail-val">${r.adresse}</span></div>  
    </div>  
    <div class="detail-section">  
      <div class="detail-section-title">RDV</div>  
      <div class="detail-row"><span class="detail-key">Date</span><span class="detail-val">${dateF}</span></div>  
      <div class="detail-row"><span class="detail-key">Heure</span><span class="detail-val">${r.heure}</span></div>  
      <div class="detail-row"><span class="detail-key">Prospecteur</span><span class="detail-val">${pros?`<span style="color:${pros.couleur}">${pros.prenom} ${pros.nom}</span>`:'—'}</span></div>  
      <div class="detail-row"><span class="detail-key">Commercial</span><span class="detail-val">${comm?`<span style="color:${comm.couleur}">${comm.prenom} ${comm.nom}</span>`:'⚠️ Non attribué'}</span></div>  
    </div>  
    ${r.notes?`<div class="detail-section"><div class="detail-section-title">Notes</div><div style="font-size:13px;padding:10px;background:var(--surface2);border-radius:8px;line-height:1.6">${r.notes}</div></div>`:''}  
    <div class="divider"></div>  
    ${isAdmin() ? `  
    <div class="detail-section">  
      <div class="detail-section-title">🔑 Attribuer un commercial <span class="role-tag role-admin">Admin</span></div>  
      <div style="display:flex;gap:8px">  
        <select id="d_comm" style="flex:1"><option value="">— Non attribué —</option>${commOpts}</select>  
        <button class="btn btn-primary" onclick="assignCommercial('${r.id}')">Attribuer</button>  
      </div>  
    </div>` : `  
    <div class="detail-section">  
      <div class="lock-row">🔒 L'attribution du commercial est réservée à l'administrateur.</div>  
    </div>`}  
    <div class="detail-section">  
      <div class="detail-section-title">Mettre à jour le statut</div>  
      <div class="status-grid">  
        ${Object.entries(STATUS_CONFIG).map(([k,v]) => `  
          <button class="status-btn ${v.cls} ${r.statut===k?'active':''}" onclick="updateStatut('${r.id}','${k}')">${v.icon}<br>${v.label}</button>  
        `).join('')}  
      </div>  
    </div>  
    <div class="form-actions">  
      ${isAdmin()?`<button class="btn btn-ghost" onclick="openEdit('${r.id}')">✏️ Modifier</button>`:''}  
      ${isAdmin()?`<button class="btn btn-ghost" style="color:var(--red);border-color:var(--red)" onclick="deleteRdv('${r.id}')">🗑️ Supprimer</button>`:''}  
      <button class="btn btn-ghost" onclick="closeModal()">Fermer</button>  
    </div>`;  
  document.getElementById('modalOverlay').classList.remove('hidden');  
}  
  
async function assignCommercial(id) {  
  const val = document.getElementById('d_comm').value || null;  
  const { error } = await db.from('rdvs').update({ commercial_id: val }).eq('id', id);  
  if (error) { toast('❌ Erreur lors de l\'attribution', 'error'); return; }  
  const comm = val ? getMembre(val) : null;  
  toast(comm ? `✅ ${comm.prenom} ${comm.nom} assigné` : '⚠️ Commercial retiré', 'success');  
  closeModal();  
  await loadData();  
}  
  
async function updateStatut(id, statut) {  
  const { error } = await db.from('rdvs').update({ statut }).eq('id', id);  
  if (error) { toast('❌ Erreur mise à jour', 'error'); return; }  
  const s = STATUS_CONFIG[statut];  
  toast(`${s.icon} Statut : ${s.label}`, 'success');  
  closeModal();  
  await loadData();  
}  
  
async function deleteRdv(id) {  
  if (!confirm('Supprimer ce RDV ?')) return;  
  await db.from('rdvs').delete().eq('id', id);  
  toast('🗑️ RDV supprimé', 'info');  
  closeModal();  
  await loadData();  
}  
  
// ===================== FORMULAIRES RDV =====================  
function openNewRdv() {  
  editingId = null;  
  document.getElementById('modalTitle').textContent = 'Nouveau RDV';  
  const prosOpts = getProspecteurs().map(p => `<option value="${p.id}">${p.prenom} ${p.nom}</option>`).join('');  
  const commOpts = getCommerciaux().map(c => `<option value="${c.id}">${c.prenom} ${c.nom}</option>`).join('');  
  // Pré-sélectionner le prospecteur si c'est lui qui est connecté  
  const isPros = currentUser.role === 'prospecteur';  
  document.getElementById('modalBody').innerHTML = `  
    <div class="form-row">  
      <div class="form-group"><label>Client *</label><input id="f_client" placeholder="Nom du client"></div>  
      <div class="form-group"><label>Téléphone</label><input id="f_tel" placeholder="06 XX XX XX XX"></div>  
    </div>  
    <div class="form-group"><label>Adresse *</label><input id="f_adresse" placeholder="Adresse complète"></div>  
    <div class="form-row">  
      <div class="form-group"><label>Date *</label><input id="f_date" type="date" value="${new Date().toISOString().split('T')[0]}"></div>  
      <div class="form-group"><label>Heure *</label><input id="f_heure" type="time" value="10:00"></div>  
    </div>  
    <div class="form-row">  
      <div class="form-group">  
        <label>Prospecteur *</label>  
        <select id="f_pros">  
          <option value="">— Choisir —</option>${prosOpts}  
        </select>  
      </div>  
      ${isAdmin() ? `  
      <div class="form-group"><label>Commercial <span class="role-tag role-admin">Admin</span></label>  
        <select id="f_comm"><option value="">— Non attribué —</option>${commOpts}</select>  
      </div>` : `  
      <div class="form-group"><label>Commercial</label>  
        <div class="lock-row" style="margin:0">🔒 Réservé à l'admin</div>  
      </div>`}  
    </div>  
    <div class="form-group"><label>Notes</label><textarea id="f_notes" placeholder="Observations…"></textarea></div>  
    <div class="form-actions">  
      <button class="btn btn-ghost" onclick="closeModal()">Annuler</button>  
      <button class="btn btn-primary" onclick="saveRdv()">Enregistrer</button>  
    </div>`;  
  // Auto-sélectionner le prospecteur connecté  
  if (isPros) {  
    const sel = document.getElementById('f_pros');  
    sel.value = currentUser.id;  
  }  
  document.getElementById('modalOverlay').classList.remove('hidden');  
}  
  
function openEdit(id) {  
  const r = allRdvs.find(x => x.id === id);  
  if (!r) return;  
  editingId = id;  
  document.getElementById('modalTitle').textContent = 'Modifier le RDV';  
  const prosOpts = getProspecteurs().map(p => `<option value="${p.id}" ${r.prospecteur_id===p.id?'selected':''}>${p.prenom} ${p.nom}</option>`).join('');  
  const commOpts = getCommerciaux().map(c => `<option value="${c.id}" ${r.commercial_id===c.id?'selected':''}>${c.prenom} ${c.nom}</option>`).join('');  
  document.getElementById('modalBody').innerHTML = `  
    <div class="form-row">  
      <div class="form-group"><label>Client</label><input id="f_client" value="${r.client}"></div>  
      <div class="form-group"><label>Téléphone</label><input id="f_tel" value="${r.telephone||''}"></div>  
    </div>  
    <div class="form-group"><label>Adresse</label><input id="f_adresse" value="${r.adresse}"></div>  
    <div class="form-row">  
      <div class="form-group"><label>Date</label><input id="f_date" type="date" value="${r.date}"></div>  
      <div class="form-group"><label>Heure</label><input id="f_heure" type="time" value="${r.heure}"></div>  
    </div>  
    <div class="form-row">  
      <div class="form-group"><label>Prospecteur</label><select id="f_pros">${prosOpts}</select></div>  
      ${isAdmin()?`<div class="form-group"><label>Commercial <span class="role-tag role-admin">Admin</span></label><select id="f_comm"><option value="">— Non attribué —</option>${commOpts}</select></div>`:`<div class="form-group"><label>Commercial</label><div class="lock-row" style="margin:0">🔒 Réservé à l'admin</div></div>`}  
    </div>  
    <div class="form-group"><label>Notes</label><textarea id="f_notes">${r.notes||''}</textarea></div>  
    <div class="form-actions">  
      <button class="btn btn-ghost" onclick="closeModal()">Annuler</button>  
      <button class="btn btn-primary" onclick="saveRdv()">Mettre à jour</button>  
    </div>`;  
  document.getElementById('modalOverlay').classList.remove('hidden');  
}  
  
async function saveRdv() {  
  const client = document.getElementById('f_client').value.trim();  
  const adresse = document.getElementById('f_adresse').value.trim();  
  const pros_id = document.getElementById('f_pros').value;  
  if (!client || !adresse || !pros_id) { toast('⚠️ Champs obligatoires manquants', 'error'); return; }  
  
  const commEl = document.getElementById('f_comm');  
  const rdv = {  
    client, adresse,  
    telephone: document.getElementById('f_tel').value.trim(),  
    date: document.getElementById('f_date').value,  
    heure: document.getElementById('f_heure').value,  
    prospecteur_id: pros_id,  
    commercial_id: (isAdmin() && commEl) ? (commEl.value || null) : (editingId ? allRdvs.find(r=>r.id===editingId)?.commercial_id : null),  
    notes: document.getElementById('f_notes').value.trim()  
  };  
  
  let error;  
  if (editingId) {  
    ({ error } = await db.from('rdvs').update(rdv).eq('id', editingId));  
  } else {  
    rdv.statut = 'pending';  
    ({ error } = await db.from('rdvs').insert([rdv]));  
  }  
  if (error) { toast('❌ Erreur lors de l\'enregistrement', 'error'); console.error(error); return; }  
  toast(editingId ? '✅ RDV mis à jour' : '✅ RDV enregistré', 'success');  
  closeModal();  
  await loadData();  
}  
  
// ===================== EQUIPE =====================  
function renderEquipe() {  
  const pros = getProspecteurs();  
  const comms = getCommerciaux();  
  
  const memberCard = (m) => {  
    const rdvs = allRdvs.filter(r => r.prospecteur_id === m.id || r.commercial_id === m.id);  
    const mine = m.role === 'prospecteur' ? allRdvs.filter(r => r.prospecteur_id === m.id) : allRdvs.filter(r => r.commercial_id === m.id);  
    const signed = mine.filter(r => r.statut === 'signed').length;  
    return `  
      <div class="team-card">  
        <div class="team-card-header">  
          <div class="team-avatar" style="background:${m.couleur}25;color:${m.couleur}">${m.initiales}</div>  
          <div><div class="team-name">${m.prenom} ${m.nom}</div><div class="team-role-txt" style="color:${m.couleur}">${m.role}</div></div>  
        </div>  
        <div class="team-stats">  
          <div class="team-stat"><div class="team-stat-val" style="color:var(--accent)">${mine.length}</div><div class="team-stat-lbl">${m.role==='prospecteur'?'RDV pris':'RDV assignés'}</div></div>  
          <div class="team-stat"><div class="team-stat-val" style="color:var(--green)">${signed}</div><div class="team-stat-lbl">Signés</div></div>  
          <div class="team-stat"><div class="team-stat-val" style="color:var(--accent2)">${mine.length?Math.round(signed/mine.length*100):0}%</div><div class="team-stat-lbl">Conversion</div></div>  
          <div class="team-stat"><div class="team-stat-val" style="color:var(--yellow)">${mine.filter(r=>r.statut==='pending').length}</div><div class="team-stat-lbl">En attente</div></div>  
        </div>  
      </div>`;  
  };  
  
  document.getElementById('content').innerHTML = `  
    <div style="margin-bottom:20px">  
      <div style="font-size:11px;color:var(--muted);text-transform:uppercase;letter-spacing:0.5px;margin-bottom:14px;font-weight:600">📍 Prospecteurs (${pros.length})</div>  
      <div class="team-grid">${pros.length ? pros.map(memberCard).join('') : '<p style="color:var(--muted);font-size:13px">Aucun prospecteur</p>'}</div>  
    </div>  
    <div>  
      <div style="font-size:11px;color:var(--muted);text-transform:uppercase;letter-spacing:0.5px;margin-bottom:14px;font-weight:600">💼 Commerciaux (${comms.length})</div>  
      <div class="team-grid">${comms.length ? comms.map(memberCard).join('') : '<p style="color:var(--muted);font-size:13px">Aucun commercial</p>'}</div>  
    </div>`;  
}  
  
async function openNewMembre() {  
  document.getElementById('modalTitle').textContent = 'Ajouter un membre';  
  document.getElementById('modalBody').innerHTML = `  
    <div class="form-row">  
      <div class="form-group"><label>Prénom *</label><input id="m_prenom" placeholder="Jean"></div>  
      <div class="form-group"><label>Nom *</label><input id="m_nom" placeholder="Dupont"></div>  
    </div>  
    <div class="form-group"><label>Rôle *</label>  
      <select id="m_role">  
        <option value="prospecteur">Prospecteur</option>  
        <option value="commercial">Commercial</option>  
        <option value="admin">Admin</option>  
      </select>  
    </div>  
    <div class="form-actions">  
      <button class="btn btn-ghost" onclick="closeModal()">Annuler</button>  
      <button class="btn btn-primary" onclick="saveMembre()">Ajouter</button>  
    </div>`;  
  document.getElementById('modalOverlay').classList.remove('hidden');  
}  
  
async function saveMembre() {  
  const prenom = document.getElementById('m_prenom').value.trim();  
  const nom = document.getElementById('m_nom').value.trim();  
  const role = document.getElementById('m_role').value;  
  if (!prenom || !nom) { toast('⚠️ Nom requis', 'error'); return; }  
  const initiales = (prenom[0]+nom[0]).toUpperCase();  
  const couleur = COLORS[Math.floor(Math.random()*COLORS.length)];  
  const token = crypto.randomUUID();  
  const { error } = await db.from('membres').insert([{ prenom, nom, initiales, couleur, role, token }]);  
  if (error) { toast('❌ Erreur', 'error'); return; }  
  toast(`✅ ${prenom} ajouté(e)`, 'success');  
  closeModal();  
  await loadData();  
}  
  
// ===================== STATS =====================  
function renderStats() {  
  const total = allRdvs.length;  
  const byS = {};  
  Object.keys(STATUS_CONFIG).forEach(k => byS[k] = allRdvs.filter(r=>r.statut===k).length);  
  const clrs = {pending:'var(--yellow)',signed:'var(--green)',refus:'var(--red)',absent:'var(--orange)',report:'var(--purple)',porte:'var(--muted)'};  
  
  document.getElementById('content').innerHTML = `  
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:20px">  
      <div style="background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:24px">  
        <div style="font-family:'Syne',sans-serif;font-weight:700;font-size:15px;margin-bottom:18px">Répartition par statut</div>  
        ${Object.entries(STATUS_CONFIG).map(([k,v]) => {  
          const n = byS[k]||0, pct = total?Math.round(n/total*100):0;  
          return `<div style="margin-bottom:12px">  
            <div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:5px"><span>${v.icon} ${v.label}</span><span style="font-weight:600">${n} (${pct}%)</span></div>  
            <div style="background:var(--surface2);border-radius:4px;height:6px"><div style="background:${clrs[k]};width:${pct}%;height:100%;border-radius:4px"></div></div>  
          </div>`;  
        }).join('')}  
      </div>  
      <div style="background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:24px">  
        <div style="font-family:'Syne',sans-serif;font-weight:700;font-size:15px;margin-bottom:18px">Performance prospecteurs</div>  
        ${getProspecteurs().map(p => {  
          const mine = allRdvs.filter(r=>r.prospecteur_id===p.id);  
          const signed = mine.filter(r=>r.statut==='signed').length;  
          const pct = mine.length?Math.round(signed/mine.length*100):0;  
          return `<div style="margin-bottom:14px">  
            <div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:5px;align-items:center">  
              <span style="display:flex;align-items:center;gap:8px"><span style="background:${p.couleur}25;color:${p.couleur};border-radius:50%;width:24px;height:24px;display:inline-flex;align-items:center;justify-content:center;font-size:11px;font-weight:700">${p.initiales}</span>${p.prenom} ${p.nom}</span>  
              <span style="color:var(--green);font-weight:600">${signed}/${mine.length}</span>  
            </div>  
            <div style="background:var(--surface2);border-radius:4px;height:6px"><div style="background:${p.couleur};width:${pct}%;height:100%;border-radius:4px"></div></div>  
          </div>`;  
        }).join('')}  
      </div>  
      <div style="background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:24px">  
        <div style="font-family:'Syne',sans-serif;font-weight:700;font-size:15px;margin-bottom:18px">Charge commerciaux</div>  
        ${getCommerciaux().map(c => {  
          const mine = allRdvs.filter(r=>r.commercial_id===c.id);  
          return `<div style="display:flex;align-items:center;gap:12px;margin-bottom:12px;padding:10px;background:var(--surface2);border-radius:8px">  
            <div style="background:${c.couleur}25;color:${c.couleur};border-radius:50%;width:36px;height:36px;display:flex;align-items:center;justify-content:center;font-weight:700;font-family:'Syne',sans-serif;flex-shrink:0">${c.initiales}</div>  
            <div style="flex:1"><div style="font-weight:600;font-size:13px">${c.prenom} ${c.nom}</div><div style="font-size:12px;color:var(--muted)">${mine.length} assignés</div></div>  
            <div style="text-align:right"><div style="color:var(--yellow);font-weight:700">${mine.filter(r=>r.statut==='pending').length}</div><div style="font-size:11px;color:var(--muted)">attente</div></div>  
            <div style="text-align:right"><div style="color:var(--green);font-weight:700">${mine.filter(r=>r.statut==='signed').length}</div><div style="font-size:11px;color:var(--muted)">signés</div></div>  
          </div>`;  
        }).join('')}  
      </div>  
      <div style="background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:24px">  
        <div style="font-family:'Syne',sans-serif;font-weight:700;font-size:15px;margin-bottom:18px">Résumé global</div>  
        ${[  
          ['Total RDV',''+total,'var(--accent)'],  
          ['RDV signés',''+byS.signed,'var(--green)'],  
          ['Taux conversion',(total?Math.round(byS.signed/total*100):0)+'%','var(--accent2)'],  
          ['En attente',''+byS.pending,'var(--yellow)'],  
          ['Refus',''+byS.refus,'var(--red)'],  
          ['Portes / Absences',''+(byS.porte+byS.absent),'var(--muted)'],  
        ].map(([l,v,c])=>`<div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span style="font-size:13px;color:var(--muted)">${l}</span><span style="font-weight:700;color:${c};font-family:'Syne',sans-serif;font-size:16px">${v}</span></div>`).join('')}  
      </div>  
    </div>`;  
}  
  
// ===================== INVITATIONS (ADMIN) =====================  
async function renderInvites() {  
  const members = allMembers.filter(m => m.role !== 'admin');  
  const baseUrl = window.location.href.split('?')[0];  
  
  document.getElementById('content').innerHTML = `  
    <div style="background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:24px;margin-bottom:20px">  
      <div style="font-family:'Syne',sans-serif;font-weight:700;font-size:15px;margin-bottom:8px">🔗 Liens de connexion uniques</div>  
      <p style="font-size:13px;color:var(--muted);margin-bottom:20px">Chaque membre a un lien unique. Envoyez-le par SMS ou email — en cliquant dessus, ils sont directement connectés à leur compte.</p>  
      ${members.length === 0 ? '<p style="color:var(--muted);font-size:13px">Aucun membre encore. Ajoutez-en depuis la page Équipe.</p>' : members.map(m => {  
        const link = `${baseUrl}?token=${m.token}`;  
        return `  
          <div style="background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:14px 16px;margin-bottom:10px">  
            <div style="display:flex;align-items:center;gap:10px;margin-bottom:10px">  
              <div style="background:${m.couleur}25;color:${m.couleur};border-radius:50%;width:36px;height:36px;display:flex;align-items:center;justify-content:center;font-weight:700;font-family:'Syne',sans-serif;flex-shrink:0">${m.initiales}</div>  
              <div>  
                <div style="font-weight:600;font-size:14px">${m.prenom} ${m.nom}</div>  
                <div style="font-size:12px;color:var(--muted)">${m.role}</div>  
              </div>  
            </div>  
            <div style="background:var(--bg);border:1px solid var(--border);border-radius:8px;padding:8px 12px;font-size:12px;color:var(--accent);word-break:break-all;margin-bottom:8px">${link}</div>  
            <button class="btn btn-ghost btn-sm" onclick="copyLink('${link}', this)">📋 Copier le lien</button>  
          </div>`;  
      }).join('')}  
    </div>`;  
}  
  
function copyLink(link, btn) {  
  navigator.clipboard.writeText(link).then(() => {  
    btn.textContent = '✅ Copié !';  
    setTimeout(() => btn.textContent = '📋 Copier le lien', 2000);  
  });  
}  
  
// ===================== UTILS =====================  
function closeModal() {  
  document.getElementById('modalOverlay').classList.add('hidden');  
  editingId = null;  
}  
document.getElementById('modalOverlay').addEventListener('click', e => { if (e.target === e.currentTarget) closeModal(); });  
  
function toast(msg, type='info') {  
  const t = document.getElementById('toast');  
  t.textContent = msg;  
  t.className = `toast ${type} show`;  
  setTimeout(() => t.classList.remove('show'), 3000);  
}  
  
// ===================== TOKEN LOGIN (lien direct) =====================  
async function checkTokenInUrl() {  
  const params = new URLSearchParams(window.location.search);  
  const token = params.get('token');  
  if (token) {  
    const { data } = await db.from('membres').select('*').eq('token', token).single();  
    if (data) {  
      loginSuccess(data);  
      return true;  
    }  
  }  
  return false;  
}  
  
// ===================== INIT =====================  
(async () => {  
  const fromUrl = await checkTokenInUrl();  
  if (!fromUrl) {  
    const fromStorage = await autoLogin();  
  }  
})();  
</script>  
</body>  
</html>  
