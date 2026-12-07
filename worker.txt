var je=Object.defineProperty;var le=(t,e,n)=>()=>{if(n)throw n[0];try{return t&&(e=t(t=0)),e}catch(a){throw n=[a],a}};var Ve=(t,e)=>{for(var n in e)je(t,n,{get:e[n],enumerable:!0})};var ae={};Ve(ae,{clearCookie:()=>Q,createSession:()=>W,currentToken:()=>ee,destroySession:()=>te,hashPassword:()=>z,parseCookies:()=>q,sessionCookie:()=>B,setIterations:()=>K,userFromRequest:()=>Z,verifyPassword:()=>H});function Ie(t){let e="",n=new Uint8Array(t);for(let a=0;a<n.length;a+=1)e+=String.fromCharCode(n[a]);return btoa(e)}function Ae(t){let e=atob(String(t)),n=new Uint8Array(e.length);for(let a=0;a<e.length;a+=1)n[a]=e.charCodeAt(a);return n}function Ke(){let t=Number(globalThis.__PBKDF2_ITERATIONS__||0);return t>=1e3?t:5e4}function K(t){let e=Number(t);Number.isFinite(e)&&e>=1e3&&(globalThis.__PBKDF2_ITERATIONS__=Math.floor(e))}async function Ue(t,e,n){let a=await crypto.subtle.importKey("raw",Je.encode(String(t)),"PBKDF2",!1,["deriveBits"]),i=await crypto.subtle.deriveBits({name:"PBKDF2",salt:e,iterations:n,hash:"SHA-256"},a,256);return new Uint8Array(i)}async function z(t){let e=Ke(),n=crypto.getRandomValues(new Uint8Array(16)),a=await Ue(t,n,e);return`pbkdf2$${e}$${Ie(n)}$${Ie(a)}`}async function H(t,e){try{let n=String(e).split("$");if(n.length!==4||n[0]!=="pbkdf2")return!1;let a=Number(n[1]),i=Ae(n[2]),s=Ae(n[3]),l=await Ue(t,i,a);if(l.length!==s.length)return!1;let c=0;for(let u=0;u<l.length;u+=1)c|=l[u]^s[u];return c===0}catch{return!1}}function qe(){let t=crypto.getRandomValues(new Uint8Array(32));return Array.from(t).map(e=>e.toString(16).padStart(2,"0")).join("")}function q(t){let e={};if(!t)return e;for(let n of String(t).split(";")){let a=n.indexOf("=");if(a<0)continue;let i=n.slice(0,a).trim();i&&(e[i]=decodeURIComponent(n.slice(a+1).trim()))}return e}async function W(t,e){let n=qe(),a=new Date,i=new Date(a.getTime()+De*24*60*60*1e3);return await S(t,"INSERT INTO sessions(token, user_id, created_at, expires_at) VALUES(?,?,?,?)",n,e,a.toISOString(),i.toISOString()),n}async function Z(t,e){let n=q(t.headers.get("Cookie"))[P];if(!n)return null;let a=await h(e,"SELECT * FROM sessions WHERE token = ?",n);return a?new Date(a.expires_at).getTime()<Date.now()?(await y(e,"DELETE FROM sessions WHERE token = ?",n),null):h(e,"SELECT id, name, email, phone, role, created_at FROM users WHERE id = ?",a.user_id):null}function B(t){return`${P}=${t}; Path=/; HttpOnly; SameSite=Lax; Secure; Max-Age=${De*24*60*60}`}function Q(){return`${P}=; Path=/; HttpOnly; SameSite=Lax; Secure; Max-Age=0`}function ee(t){return q(t.headers.get("Cookie"))[P]||null}async function te(t,e){e&&await y(t,"DELETE FROM sessions WHERE token = ?",e)}var Je,De,P,ne=le(()=>{re();Je=new TextEncoder,De=30,P="sid"});async function Me(t){if(!Fe){for(let e of Ze)await t.DB.prepare(e).run();Fe=!0}}async function h(t,e,...n){return t.DB.prepare(e).bind(...n).first()}async function v(t,e,...n){let a=await t.DB.prepare(e).bind(...n).all();return a&&a.results||[]}async function y(t,e,...n){return t.DB.prepare(e).bind(...n).run()}async function S(t,e,...n){let a=await t.DB.prepare(e).bind(...n).run();return a&&a.meta?a.meta.last_row_id:null}async function se(t,e,n=null){let a=await h(t,"SELECT value FROM settings WHERE key = ?",e);return a?a.value:n}async function ie(t,e,n){await y(t,"INSERT INTO settings(key, value) VALUES(?, ?) ON CONFLICT(key) DO UPDATE SET value = excluded.value",e,String(n))}async function Pe(t){let e=await h(t,"SELECT id, email FROM users WHERE role = 'admin' ORDER BY id LIMIT 1");if(e)return{ok:!0,admin:e};let n=String(t.ADMIN_PASSWORD||"");if(n.length<8)return{ok:!1,needsPassword:!0};let{hashPassword:a}=await Promise.resolve().then(()=>(ne(),ae)),i=String(t.ADMIN_EMAIL||"admin@theengineer.local").trim().toLowerCase(),s=String(t.ADMIN_NAME||"\u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629").trim();return await S(t,"INSERT INTO users(name, email, phone, password_hash, role, created_at) VALUES(?,?,?,?, 'admin', ?)",s,i,"",await a(n),new Date().toISOString()),{ok:!0,created:!0,admin:{email:i}}}var Ze,Fe,re=le(()=>{Ze=[`CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    phone TEXT,
    password_hash TEXT NOT NULL,
    role TEXT NOT NULL DEFAULT 'student',
    created_at TEXT NOT NULL
  )`,`CREATE TABLE IF NOT EXISTS sessions (
    token TEXT PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at TEXT NOT NULL,
    expires_at TEXT NOT NULL
  )`,`CREATE TABLE IF NOT EXISTS courses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    summary TEXT NOT NULL DEFAULT '',
    description TEXT NOT NULL DEFAULT '',
    price INTEGER NOT NULL DEFAULT 0,
    cover_url TEXT,
    published INTEGER NOT NULL DEFAULT 1,
    created_at TEXT NOT NULL
  )`,`CREATE TABLE IF NOT EXISTS lessons (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    course_id INTEGER NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    title TEXT NOT NULL,
    description TEXT NOT NULL DEFAULT '',
    video_url TEXT NOT NULL DEFAULT '',
    is_free INTEGER NOT NULL DEFAULT 0,
    position INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL
  )`,`CREATE TABLE IF NOT EXISTS enrollments (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    course_id INTEGER NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    status TEXT NOT NULL DEFAULT 'pending',
    note TEXT NOT NULL DEFAULT '',
    created_at TEXT NOT NULL,
    decided_at TEXT,
    decided_by INTEGER,
    UNIQUE(user_id, course_id)
  )`,`CREATE TABLE IF NOT EXISTS threads (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    course_id INTEGER,
    title TEXT NOT NULL,
    body TEXT NOT NULL,
    created_at TEXT NOT NULL
  )`,`CREATE TABLE IF NOT EXISTS replies (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    thread_id INTEGER NOT NULL REFERENCES threads(id) ON DELETE CASCADE,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    body TEXT NOT NULL,
    created_at TEXT NOT NULL
  )`,`CREATE TABLE IF NOT EXISTS lesson_views (
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    lesson_id INTEGER NOT NULL REFERENCES lessons(id) ON DELETE CASCADE,
    created_at TEXT NOT NULL,
    PRIMARY KEY (user_id, lesson_id)
  )`,`CREATE TABLE IF NOT EXISTS settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL
  )`,"CREATE INDEX IF NOT EXISTS idx_lessons_course ON lessons(course_id, position)","CREATE INDEX IF NOT EXISTS idx_enrollments_user ON enrollments(user_id)","CREATE INDEX IF NOT EXISTS idx_replies_thread ON replies(thread_id)"],Fe=!1});var ce=["\u064A\u0646\u0627\u064A\u0631","\u0641\u0628\u0631\u0627\u064A\u0631","\u0645\u0627\u0631\u0633","\u0623\u0628\u0631\u064A\u0644","\u0645\u0627\u064A\u0648","\u064A\u0648\u0646\u064A\u0648","\u064A\u0648\u0644\u064A\u0648","\u0623\u063A\u0633\u0637\u0633","\u0633\u0628\u062A\u0645\u0628\u0631","\u0623\u0643\u062A\u0648\u0628\u0631","\u0646\u0648\u0641\u0645\u0628\u0631","\u062F\u064A\u0633\u0645\u0628\u0631"],pe="\u0627\u0644\u0645\u0647\u0646\u062F\u0633",ue="The Engineer";function X(t,e){t&&(pe=String(t)),e&&(ue=String(e))}function D(){return pe}function U(){return ue}function o(t){return String(t??"").replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;").replace(/'/g,"&#39;")}function G(t){let e=new Date(t);if(Number.isNaN(e.getTime()))return null;let n=new Intl.DateTimeFormat("en-GB",{timeZone:"Africa/Cairo",day:"numeric",month:"numeric",year:"numeric"}),a={};for(let i of n.formatToParts(e))a[i.type]=i.value;return{day:Number(a.day),month:Number(a.month),year:Number(a.year)}}function C(t){let e=G(t);return e?`${e.day} ${ce[e.month-1]} ${e.year}`:""}function F(t){let e=G(t);if(!e)return"";let n=new Date(t),a=new Intl.DateTimeFormat("en-GB",{timeZone:"Africa/Cairo",hour:"2-digit",minute:"2-digit",hour12:!0}).format(n);return`${e.day} ${ce[e.month-1]} ${e.year} - ${a.replace(/\s?am/i," \u0635").replace(/\s?pm/i," \u0645")}`}function I(t){let e=Number(t)||0;return e<=0?"\u0645\u062C\u0627\u0646\u064A":e.toLocaleString("en-US")+" \u062C.\u0645"}function V(t,e,n){return`<a class="nav-link${n===t?" is-active":""}" href="${t}">${o(e)}</a>`}function Xe(t){return t?`${t.role==="admin"?'<a class="badge badge-admin" href="/admin">\u0644\u0648\u062D\u0629 \u0627\u0644\u062A\u062D\u0643\u0645</a>':""}<a class="btn btn-quiet" href="/my-courses">${o(t.name.split(" ")[0])}</a>
  <form method="post" action="/logout" class="inline-form"><button class="btn btn-ghost" type="submit">\u062E\u0631\u0648\u062C</button></form>`:'<a class="btn btn-quiet" href="/login">\u062F\u062E\u0648\u0644</a><a class="btn" href="/register">\u062D\u0633\u0627\u0628 \u062C\u062F\u064A\u062F</a>'}function $({title:t,user:e=null,active:n="",body:a="",description:i=""}){let s=D(),l=U(),c=t?`${t} | ${s}`:`${s} \xB7 ${l} \u2014 \u0645\u0646\u0635\u0629 \u0643\u0648\u0631\u0633\u0627\u062A \u0639\u0631\u0628\u064A\u0629`,u=i||`${s} (${l}): \u0643\u0648\u0631\u0633\u0627\u062A \u0641\u064A\u062F\u064A\u0648 \u0639\u0631\u0628\u064A\u0629 \u062A\u062A\u0627\u0628\u0639\u0647\u0627 \u0645\u0646 \u0623\u064A \u062C\u0647\u0627\u0632\u060C \u0648\u0645\u0646\u062A\u062F\u0649 \u0644\u0644\u0623\u0633\u0626\u0644\u0629 \u0648\u0627\u0644\u0631\u062F\u0648\u062F.`,m=G(new Date().toISOString()).year;return`<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>${o(c)}</title>
<meta name="description" content="${o(u)}">
<meta property="og:title" content="${o(c)}">
<meta property="og:description" content="${o(u)}">
<meta property="og:type" content="website">
<meta name="theme-color" content="#0e7a45">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
<link rel="stylesheet" href="/style.css">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
</head>
<body>
<header class="site-header">
  <div class="wrap header-inner">
    <a class="brand" href="/"><span class="brand-mark">${o(s.slice(0,1))}</span><span class="brand-lock"><span class="brand-text">${o(s)}</span><span class="brand-text-en">${o(l)}</span></span></a>
    <nav class="nav">
      ${V("/courses","\u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A",n)}
      ${V("/forum","\u0627\u0644\u0645\u0646\u062A\u062F\u0649",n)}
      ${V("/my-courses","\u062A\u0627\u0628\u0639 \u0643\u0648\u0631\u0633\u0627\u062A\u0643",n)}
    </nav>
    <div class="header-actions">${Xe(e)}</div>
  </div>
</header>
<main class="site-main">
${a}
</main>
<footer class="site-footer">
  <div class="wrap footer-inner">
    <div class="footer-brand">
      <span class="brand-mark">\u0645</span>
      <div>
        <strong>${o(s)} <span class="brand-en">${o(l)}</span></strong>
        <p>\u0643\u0648\u0631\u0633\u0627\u062A \u0641\u064A\u062F\u064A\u0648 \u0639\u0631\u0628\u064A\u0629\u060C \u062A\u062A\u0627\u0628\u0639\u0647\u0627 \u0645\u0646 \u0623\u064A \u062C\u0647\u0627\u0632\u060C \u0648\u062A\u0633\u0623\u0644 \u0641\u064A \u0627\u0644\u0645\u0646\u062A\u062F\u0649.</p>
      </div>
    </div>
    <div class="footer-links">
      <a href="/courses">\u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A</a>
      <a href="/forum">\u0627\u0644\u0645\u0646\u062A\u062F\u0649</a>
      <a href="/my-courses">\u062A\u0627\u0628\u0639 \u0643\u0648\u0631\u0633\u0627\u062A\u0643</a>
      <a href="/login">\u062A\u0633\u062C\u064A\u0644 \u0627\u0644\u062F\u062E\u0648\u0644</a>
    </div>
    <div class="footer-admin">
      <a class="btn btn-outline-light" href="/admin">\u0644\u0648\u062D\u0629 \u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629</a>
    </div>
  </div>
  <div class="wrap footer-bottom">\xA9 ${m} ${o(s)} \u2014 ${o(l)} \u2014 \u0643\u0644 \u0627\u0644\u062D\u0642\u0648\u0642 \u0645\u062D\u0641\u0648\u0638\u0629.</div>
</footer>
</body>
</html>`}function N(t,e,n=""){return`<div class="empty-state"><div class="empty-icon">\u2726</div><h3>${o(t)}</h3><p class="muted">${o(e)}</p>${n}</div>`}function M(t,e){return`<div class="alert alert-${t}">${o(e)}</div>`}var me={registered:"\u062A\u0645 \u0625\u0646\u0634\u0627\u0621 \u062D\u0633\u0627\u0628\u0643\u060C \u0623\u0647\u0644\u0627\u064B \u0628\u064A\u0643.",login:"\u062A\u0645 \u062A\u0633\u062C\u064A\u0644 \u0627\u0644\u062F\u062E\u0648\u0644.",logout:"\u062A\u0645 \u062A\u0633\u062C\u064A\u0644 \u0627\u0644\u062E\u0631\u0648\u062C.",enroll:"\u0637\u0644\u0628\u0643 \u0648\u0635\u0644. \u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629 \u0647\u064A\u0631\u0627\u062C\u0639\u0647 \u0648\u064A\u0648\u0627\u0641\u0642 \u0639\u0644\u064A\u0647.",thread:"\u062A\u0645 \u0646\u0634\u0631 \u0627\u0644\u0633\u0624\u0627\u0644 \u0641\u064A \u0627\u0644\u0645\u0646\u062A\u062F\u0649.",reply:"\u062A\u0645 \u0625\u0636\u0627\u0641\u0629 \u0627\u0644\u0631\u062F.",course_created:"\u062A\u0645 \u0625\u0646\u0634\u0627\u0621 \u0627\u0644\u0643\u0648\u0631\u0633.",course_updated:"\u062A\u0645 \u062D\u0641\u0638 \u0627\u0644\u062A\u0639\u062F\u064A\u0644\u0627\u062A.",course_deleted:"\u062A\u0645 \u062D\u0630\u0641 \u0627\u0644\u0643\u0648\u0631\u0633.",lesson_added:"\u062A\u0645 \u0625\u0636\u0627\u0641\u0629 \u0627\u0644\u062F\u0631\u0633.",lesson_deleted:"\u062A\u0645 \u062D\u0630\u0641 \u0627\u0644\u062F\u0631\u0633.",approved:"\u062A\u0645 \u0642\u0628\u0648\u0644 \u0627\u0644\u0637\u0644\u0628 \u0648\u0641\u062A\u062D \u0627\u0644\u0643\u0648\u0631\u0633 \u0644\u0644\u0637\u0627\u0644\u0628.",rejected:"\u062A\u0645 \u0631\u0641\u0636 \u0627\u0644\u0637\u0644\u0628.",password:"\u062A\u0645 \u062A\u063A\u064A\u064A\u0631 \u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F.",thread_deleted:"\u062A\u0645 \u062D\u0630\u0641 \u0627\u0644\u0645\u0648\u0636\u0648\u0639.",reply_deleted:"\u062A\u0645 \u062D\u0630\u0641 \u0627\u0644\u0631\u062F.",site_name:"\u062A\u0645 \u062A\u063A\u064A\u064A\u0631 \u0627\u0633\u0645 \u0627\u0644\u0645\u0646\u0635\u0629."},fe={bad_request:"\u0641\u064A \u062D\u0627\u062C\u0629 \u0646\u0627\u0642\u0635\u0629 \u0623\u0648 \u063A\u064A\u0631 \u0635\u062D\u064A\u062D\u0629 \u0641\u064A \u0627\u0644\u0628\u064A\u0627\u0646\u0627\u062A.",bad_login:"\u0627\u0644\u0625\u064A\u0645\u064A\u0644 \u0623\u0648 \u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F \u063A\u0644\u0637.",email_taken:"\u0627\u0644\u0625\u064A\u0645\u064A\u0644 \u062F\u0647 \u0645\u0633\u062A\u062E\u062F\u0645 \u0628\u0627\u0644\u0641\u0639\u0644. \u062C\u0631\u0651\u0628 \u062A\u062F\u062E\u0644 \u0623\u0648 \u062A\u0633\u062A\u062E\u062F\u0645 \u0625\u064A\u0645\u064A\u0644 \u062A\u0627\u0646\u064A.",short_password:"\u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F \u0644\u0627\u0632\u0645 \u0666 \u062D\u0631\u0648\u0641 \u0639\u0644\u0649 \u0627\u0644\u0623\u0642\u0644.",bad_email:"\u0627\u0643\u062A\u0628 \u0625\u064A\u0645\u064A\u0644 \u0635\u062D\u064A\u062D.",need_login:"\u0644\u0627\u0632\u0645 \u062A\u0633\u062C\u0644 \u062F\u062E\u0648\u0644 \u0627\u0644\u0623\u0648\u0644.",need_admin:"\u0627\u0644\u0635\u0641\u062D\u0629 \u062F\u064A \u0644\u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629 \u0628\u0633.",not_allowed:"\u0645\u0634 \u0645\u0633\u0645\u0648\u062D \u0644\u0643 \u0628\u0627\u0644\u0625\u062C\u0631\u0627\u0621 \u062F\u0647.",already:"\u0627\u0644\u0637\u0644\u0628 \u0645\u0648\u062C\u0648\u062F \u0628\u0627\u0644\u0641\u0639\u0644.",not_found:"\u0627\u0644\u062D\u0627\u062C\u0629 \u0627\u0644\u0644\u064A \u0628\u062A\u062F\u0648\u0631 \u0639\u0644\u064A\u0647\u0627 \u0645\u0634 \u0645\u0648\u062C\u0648\u062F\u0629.",locked:"\u0627\u0644\u062F\u0631\u0633 \u062F\u0647 \u0645\u062A\u0627\u062D \u0644\u0644\u0645\u0634\u062A\u0631\u0643\u064A\u0646 \u0641\u064A \u0627\u0644\u0643\u0648\u0631\u0633 \u0628\u0633.",forbidden:"\u0645\u0634 \u0645\u0633\u0645\u0648\u062D.",too_many:"\u0645\u062D\u0627\u0648\u0644\u0627\u062A \u0643\u062A\u064A\u0631. \u0627\u0633\u062A\u0646\u0649 \u0634\u0648\u064A\u0629 \u0648\u062C\u0631\u0628 \u062A\u0627\u0646\u064A.",password_mismatch:"\u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F \u0627\u0644\u062C\u062F\u064A\u062F \u063A\u064A\u0631 \u0645\u062A\u0637\u0627\u0628\u0642.",wrong_password:"\u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F \u0627\u0644\u062D\u0627\u0644\u064A \u063A\u0644\u0637.",upload_failed:"\u0631\u0641\u0639 \u0627\u0644\u0641\u064A\u062F\u064A\u0648 \u0645\u0627\u0643\u0645\u0644\u0634. \u062C\u0631\u0628 \u062A\u0627\u0646\u064A \u0623\u0648 \u062D\u0637 \u0644\u064A\u0646\u0643.",login_needed_reply:"\u0633\u062C\u0644 \u062F\u062E\u0648\u0644 \u0639\u0634\u0627\u0646 \u062A\u0631\u062F."};function _(t,e){let n="";return t&&me[t]&&(n+=M("ok",me[t])),e&&fe[e]&&(n+=M("err",fe[e])),n}var Y={play:'<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M8 5v14l11-7z"/></svg>',chat:'<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M20 2H4a2 2 0 0 0-2 2v18l4-4h14a2 2 0 0 0 2-2V4a2 2 0 0 0-2-2z"/></svg>',chart:'<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 13h4v8H3zM10 3h4v18h-4zM17 9h4v12h-4z"/></svg>'};function ge(t){let e={pending:["\u0642\u064A\u062F \u0627\u0644\u0645\u0631\u0627\u062C\u0639\u0629","warn"],approved:["\u0645\u0634\u062A\u0631\u0643","ok"],rejected:["\u0645\u0631\u0641\u0648\u0636","err"]},[n,a]=e[t]||["\u2014","muted"];return`<span class="badge badge-${a}">${n}</span>`}function be(t){let e=t.cover_url?`<div class="card-cover"><img src="${o(t.cover_url)}" alt="${o(t.title)}" loading="lazy"></div>`:`<div class="card-cover card-cover-fallback"><span>${o(String(t.title||"\u0645").trim().slice(0,1))}</span></div>`;return`<a class="course-card" href="/courses/${t.id}">
    ${e}
    <div class="card-body">
      <h3>${o(t.title)}</h3>
      <p class="muted clamp">${o(t.summary||"\u0643\u0648\u0631\u0633 \u0641\u064A\u062F\u064A\u0648 \u0645\u0639 \u0645\u062A\u0627\u0628\u0639\u0629 \u0648\u062A\u0645\u0627\u0631\u064A\u0646.")}</p>
      <div class="card-meta">
        <span class="price">${I(t.price)}</span>
        <span class="sep">\u2022</span>
        <span>${Number(t.lesson_count||0)} \u062F\u0631\u0633</span>
      </div>
    </div>
  </a>`}function Ge(t){let e=String(t.video_url||"").trim();if(!e)return'<div class="player player-empty"><p>\u0627\u0644\u062F\u0631\u0633 \u062F\u0647 \u0644\u0633\u0647 \u0645\u0641\u064A\u0634 \u0641\u064A\u0647 \u0641\u064A\u062F\u064A\u0648.</p></div>';let n=e.match(/(?:youtube\.com\/(?:watch\?v=|embed\/|shorts\/|live\/)|youtu\.be\/)([A-Za-z0-9_-]{6,})/);if(n)return`<div class="player"><iframe src="https://www.youtube.com/embed/${o(n[1])}" title="${o(t.title)}" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>`;let a=e.match(/drive\.google\.com\/file\/d\/([A-Za-z0-9_-]+)/);return a?`<div class="player"><iframe src="https://drive.google.com/file/d/${o(a[1])}/preview" title="${o(t.title)}" allowfullscreen></iframe></div>`:`<div class="player"><video controls preload="metadata" playsinline src="${o(e)}"></video></div>`}function he(t,{href:e=null,locked:n=!1,active:a=!1,watched:i=!1,index:s=0}={}){let l=`
    <span class="lesson-index">${s}</span>
    <span class="lesson-main">
      <span class="lesson-title">${o(t.title)}</span>
      <span class="lesson-sub">${t.is_free?"\u0645\u0639\u0627\u064A\u0646\u0629 \u0645\u062C\u0627\u0646\u064A\u0629":n?"\u0644\u0644\u0645\u0634\u062A\u0631\u0643\u064A\u0646":"\u062F\u0631\u0633"}${i?" \u2022 \u0627\u062A\u0641\u0631\u062C\u062A \u0639\u0644\u064A\u0647":""}</span>
    </span>
    <span class="lesson-icon">${n?"\u{1F512}":i?"\u2713":"\u25B6"}</span>`;return e?`<a class="lesson-item${a?" is-active":""}${i?" is-watched":""}" href="${e}">${l}</a>`:`<div class="lesson-item is-locked">${l}</div>`}function Ee(t,{courses:e,stats:n,threads:a}){let i=t?t.role==="admin"?{head:"\u062C\u0627\u0647\u0632 \u062A\u0636\u064A\u0641 \u0623\u0648\u0644 \u0643\u0648\u0631\u0633\u061F",text:"\u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A \u0628\u062A\u0638\u0647\u0631 \u0644\u0644\u0637\u0644\u0628\u0629 \u0623\u0648\u0644 \u0645\u0627 \u062A\u0646\u0634\u0631\u0647\u0627. \u0627\u0628\u062F\u0623 \u0628\u0627\u0644\u0643\u0648\u0631\u0633 \u0627\u0644\u0623\u0648\u0644\u060C \u0648\u0628\u0639\u062F\u0647\u0627 \u0636\u064A\u0641 \u0627\u0644\u062F\u0631\u0648\u0633 \u0648\u0644\u064A\u0646\u0643\u0627\u062A \u0627\u0644\u0641\u064A\u062F\u064A\u0648.",label:"\u0623\u0636\u0641 \u0623\u0648\u0644 \u0643\u0648\u0631\u0633",href:"/admin/courses/new"}:{head:"\u0643\u0645\u0651\u0644 \u0645\u0646 \u062D\u064A\u062B \u0645\u0627 \u0648\u0642\u0641\u062A",text:"\u0643\u0648\u0631\u0633\u0627\u062A\u0643 \u0627\u0644\u0644\u064A \u0645\u0634\u062A\u0631\u0643 \u0641\u064A\u0647\u0627\u060C \u0648\u062A\u0642\u062F\u0645\u0643 \u0641\u064A \u0643\u0644 \u062F\u0631\u0633\u060C \u0645\u0648\u062C\u0648\u062F\u064A\u0646 \u0641\u064A \u0635\u0641\u062D\u0629 \u0648\u0627\u062D\u062F\u0629.",label:"\u0643\u0648\u0631\u0633\u0627\u062A\u064A",href:"/my-courses"}:{head:"\u062C\u0627\u0647\u0632 \u062A\u0628\u062F\u0623\u061F",text:"\u0627\u0639\u0645\u0644 \u062D\u0633\u0627\u0628\u060C \u0627\u062E\u062A\u0627\u0631 \u0643\u0648\u0631\u0633\u060C \u0648\u0627\u0628\u0639\u062A \u0637\u0644\u0628 \u0627\u0644\u0627\u0634\u062A\u0631\u0627\u0643. \u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629 \u064A\u0648\u0627\u0641\u0642 \u0648\u064A\u0641\u062A\u062D\u0647 \u0644\u0643.",label:"\u0627\u0639\u0645\u0644 \u062D\u0633\u0627\u0628",href:"/register"},s=t?'<a class="btn btn-lg" href="/courses">\u062A\u0635\u0641\u062D \u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A</a>':'<a class="btn btn-lg" href="/register">\u0627\u0639\u0645\u0644 \u062D\u0633\u0627\u0628 \u0648\u0627\u0628\u062F\u0623</a><a class="btn btn-lg btn-outline-light" href="/courses">\u0634\u0648\u0641 \u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A</a>',l=!!(t&&t.role==="admin"),c=e.length?`<div class="grid-cards">${e.map(be).join("")}</div>`:l?N("\u0627\u0644\u0645\u0646\u0635\u0629 \u0641\u0627\u0636\u064A\u0629 \u0648\u062C\u0627\u0647\u0632\u0629","\u0645\u0641\u064A\u0634 \u0643\u0648\u0631\u0633\u0627\u062A \u0644\u0633\u0647. \u0627\u0628\u062F\u0623 \u0628\u0623\u0648\u0644 \u0643\u0648\u0631\u0633: \u0627\u0644\u0627\u0633\u0645\u060C \u0648\u0635\u0641 \u0642\u0635\u064A\u0631\u060C \u0648\u0627\u0644\u0633\u0639\u0631 \u2014 \u0648\u0628\u0639\u062F\u0647\u0627 \u0636\u064A\u0641 \u0627\u0644\u062F\u0631\u0648\u0633 \u0645\u0646 \u0635\u0641\u062D\u0629 \u0627\u0644\u0643\u0648\u0631\u0633.",'<a class="btn btn-lg" href="/admin/courses/new">\u0623\u0636\u0641 \u0623\u0648\u0644 \u0643\u0648\u0631\u0633</a>'):N("\u0627\u0644\u0645\u0646\u0635\u0629 \u0644\u0633\u0647 \u0628\u062A\u062A\u062C\u0647\u0632","\u0623\u0648\u0644 \u0645\u0627 \u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629 \u064A\u0646\u0632\u0644 \u0623\u0648\u0644 \u0643\u0648\u0631\u0633 \u0647\u062A\u0644\u0627\u0642\u064A\u0647 \u0647\u0646\u0627.",""),u=a.length?`<div class="thread-list">${a.map(r=>`
        <a class="thread-row" href="/forum/${r.id}">
          <div>
            <strong>${o(r.title)}</strong>
            <span class="muted">${o(r.author_name)} \u2022 ${C(r.created_at)}</span>
          </div>
          <span class="pill">${Number(r.reply_count||0)} \u0631\u062F</span>
        </a>`).join("")}</div>`:N("\u0627\u0644\u0645\u0646\u062A\u062F\u0649 \u0645\u0633\u062A\u0646\u064A\u0643","\u0627\u0633\u0623\u0644 \u0623\u064A \u0633\u0624\u0627\u0644 \u0641\u064A \u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A \u0648\u0647\u062A\u0644\u0627\u0642\u064A \u0627\u0644\u0631\u062F \u0645\u0646 \u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629 \u0623\u0648 \u0645\u0646 \u0632\u0645\u0627\u064A\u0644\u0643.",""),m=`
  <section class="hero">
    <div class="wrap hero-inner">
      <div class="hero-text">
        <span class="eyebrow">\u0645\u0646\u0635\u0629 \u0643\u0648\u0631\u0633\u0627\u062A \u0639\u0631\u0628\u064A\u0629 \xB7 ${o(U())}</span>
        <h1>\u0627\u062A\u0639\u0644\u0645 \u0645\u0639 <span class="accent">${o(D())}</span><br>\u062E\u0637\u0648\u0629 \u0628\u062E\u0637\u0648\u0629</h1>
        <p>\u0643\u0648\u0631\u0633\u0627\u062A \u0641\u064A\u062F\u064A\u0648 \u0645\u0646\u0638\u0645\u0629 \u0641\u064A \u062F\u0631\u0648\u0633\u060C \u062A\u0641\u062A\u062D\u0647\u0627 \u0645\u0646 \u0623\u064A \u062C\u0647\u0627\u0632\u060C \u0648\u062A\u0641\u0636\u0644 \u0645\u062D\u0641\u0648\u0638\u0629 \u0641\u064A \u062D\u0633\u0627\u0628\u0643. \u0627\u0633\u0623\u0644 \u0641\u064A \u0627\u0644\u0645\u0646\u062A\u062F\u0649\u060C \u0648\u0643\u0645\u0651\u0644 \u0645\u0646 \u0627\u0644\u0645\u0643\u0627\u0646 \u0627\u0644\u0644\u064A \u0648\u0642\u0641\u062A \u0641\u064A\u0647.</p>
        <div class="hero-cta">${s}</div>
      </div>
      <div class="hero-card">
        <div class="hero-card-row"><span>\u0643\u0648\u0631\u0633\u0627\u062A</span><strong>${n.courses}</strong></div>
        <div class="hero-card-row"><span>\u062F\u0631\u0648\u0633</span><strong>${n.lessons}</strong></div>
        <div class="hero-card-row"><span>\u0637\u0644\u0628\u0629</span><strong>${n.students}</strong></div>
        <div class="hero-card-note">\u0643\u0644 \u062D\u0627\u062C\u0629 \u0641\u064A \u062D\u0633\u0627\u0628\u0643\u060C \u0645\u0641\u064A\u0634 \u062D\u0627\u062C\u0629 \u0628\u062A\u0636\u064A\u0639.</div>
      </div>
    </div>
  </section>

  <section class="wrap section">
    <div class="section-head">
      <h2>\u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A</h2>
      <a class="link-more" href="/courses">\u0643\u0644 \u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A \u2190</a>
    </div>
    ${c}
  </section>

  <section class="wrap section features">
    <div class="feature"><span class="feature-icon">${Y.play}</span><h3>\u062F\u0631\u0648\u0633 \u0641\u064A\u062F\u064A\u0648</h3><p>\u0643\u0644 \u0643\u0648\u0631\u0633 \u0645\u0642\u0633\u0648\u0645 \u062F\u0631\u0648\u0633 \u0635\u063A\u064A\u0631\u0629\u060C \u062A\u0641\u062A\u062D \u0627\u0644\u062F\u0631\u0633 \u0648\u062A\u0643\u0645\u0644 \u0645\u0646 \u0627\u0644\u0644\u064A \u0628\u0639\u062F\u0647.</p></div>
    <div class="feature"><span class="feature-icon">${Y.chat}</span><h3>\u0645\u0646\u062A\u062F\u0649 \u0623\u0633\u0626\u0644\u0629</h3><p>\u0633\u0624\u0627\u0644 \u0641\u064A \u0627\u0644\u062F\u0631\u0633\u061F \u0627\u0643\u062A\u0628\u0647 \u0641\u064A \u0627\u0644\u0645\u0646\u062A\u062F\u0649 \u0648\u062D\u062F \u064A\u0631\u062F \u0639\u0644\u064A\u0643.</p></div>
    <div class="feature"><span class="feature-icon">${Y.chart}</span><h3>\u062A\u0627\u0628\u0639 \u0643\u0648\u0631\u0633\u0627\u062A\u0643</h3><p>\u0635\u0641\u062D\u0629 \u0648\u0627\u062D\u062F\u0629 \u0641\u064A\u0647\u0627 \u0643\u0648\u0631\u0633\u0627\u062A\u0643 \u0648\u0646\u0633\u0628\u0629 \u0627\u0644\u0644\u064A \u062E\u0644\u0635\u062A\u0647 \u0648\u0637\u0644\u0628\u0627\u062A\u0643.</p></div>
  </section>

  <section class="wrap section">
    <div class="section-head">
      <h2>\u0622\u062E\u0631 \u0623\u0633\u0626\u0644\u0629 \u0627\u0644\u0645\u0646\u062A\u062F\u0649</h2>
      <a class="link-more" href="/forum">\u0627\u0644\u0645\u0646\u062A\u062F\u0649 \u2190</a>
    </div>
    ${u}
  </section>

  <section class="cta-band">
    <div class="wrap cta-inner">
      <div>
        <h2>${i.head}</h2>
        <p>${i.text}</p>
      </div>
      <a class="btn btn-lg" href="${i.href}">${i.label}</a>
    </div>
  </section>`;return $({title:"",user:t,active:"/",body:m})}function ve(t,{courses:e}){let n=`
  <section class="page-head">
    <div class="wrap">
      <h1>\u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A</h1>
      <p class="muted">\u0627\u062E\u062A\u0627\u0631 \u0627\u0644\u0643\u0648\u0631\u0633\u060C \u0627\u0628\u0639\u062A \u0637\u0644\u0628 \u0627\u0644\u0627\u0634\u062A\u0631\u0627\u0643\u060C \u0648\u0627\u0628\u062F\u0623 \u062A\u062A\u0641\u0631\u062C \u0639\u0644\u0649 \u0627\u0644\u062F\u0631\u0648\u0633.</p>
    </div>
  </section>
  <section class="wrap section">
    ${e.length?`<div class="grid-cards">${e.map(be).join("")}</div>`:t&&t.role==="admin"?N("\u0645\u0641\u064A\u0634 \u0643\u0648\u0631\u0633\u0627\u062A \u0644\u0633\u0647","\u0627\u0644\u0645\u0646\u0635\u0629 \u0641\u0627\u0636\u064A\u0629 \u0648\u062C\u0627\u0647\u0632\u0629. \u0627\u0628\u062F\u0623 \u0628\u0623\u0648\u0644 \u0643\u0648\u0631\u0633 \u0648\u062D\u062F\u062F \u0633\u0639\u0631\u0647\u060C \u0648\u0628\u0639\u062F\u0647\u0627 \u0636\u064A\u0641 \u0627\u0644\u062F\u0631\u0648\u0633.",'<a class="btn btn-lg" href="/admin/courses/new">\u0623\u0636\u0641 \u0623\u0648\u0644 \u0643\u0648\u0631\u0633</a>'):N("\u0645\u0641\u064A\u0634 \u0643\u0648\u0631\u0633\u0627\u062A \u0644\u0633\u0647","\u0623\u0648\u0644 \u0645\u0627 \u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629 \u064A\u0646\u0632\u0644 \u0643\u0648\u0631\u0633 \u0647\u064A\u0638\u0647\u0631 \u0647\u0646\u0627.","")}
  </section>`;return $({title:"\u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A",user:t,active:"/courses",body:n})}function we(t,{course:e,lessons:n,enrollment:a,ok:i,err:s}){let l=t&&(t.role==="admin"||a&&a.status==="approved"),c=n.length?`<div class="lesson-list">${n.map((r,d)=>{let p=l||r.is_free===1;return he(r,{href:p?`/lessons/${r.id}`:null,locked:!p,index:d+1})}).join("")}</div>`:'<p class="muted">\u0627\u0644\u0643\u0648\u0631\u0633 \u062F\u0647 \u0644\u0633\u0647 \u0645\u0641\u064A\u0634 \u0641\u064A\u0647 \u062F\u0631\u0648\u0633. \u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629 \u0647\u064A\u0646\u0632\u0644\u0647\u0627 \u0642\u0631\u064A\u0628.</p>',u="";if(!t)u=`<div class="panel enroll-box">
      <h3>\u0639\u0627\u064A\u0632 \u062A\u0634\u062A\u0631\u0643\u061F</h3>
      <p class="muted">\u0627\u0639\u0645\u0644 \u062D\u0633\u0627\u0628 \u0627\u0644\u0623\u0648\u0644 (\u0645\u062C\u0627\u0646\u0627\u064B)\u060C \u0648\u0628\u0639\u062F\u0647\u0627 \u062A\u0628\u0639\u062A \u0637\u0644\u0628 \u0627\u0634\u062A\u0631\u0627\u0643 \u0641\u064A \u0627\u0644\u0643\u0648\u0631\u0633.</p>
      <div class="row"><a class="btn" href="/login?next=/courses/${e.id}">\u062A\u0633\u062C\u064A\u0644 \u0627\u0644\u062F\u062E\u0648\u0644</a><a class="btn btn-outline" href="/register?next=/courses/${e.id}">\u062D\u0633\u0627\u0628 \u062C\u062F\u064A\u062F</a></div>
    </div>`;else if(t.role==="admin")u=`<div class="panel enroll-box">
      <h3>\u0623\u0646\u062A \u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629</h3>
      <p class="muted">\u0627\u0644\u0643\u0648\u0631\u0633 \u0645\u0641\u062A\u0648\u062D \u0644\u0643 \u0628\u0627\u0644\u0643\u0627\u0645\u0644\u060C \u0648\u062A\u0642\u062F\u0631 \u062A\u0639\u062F\u0644\u0647 \u0648\u062A\u0636\u064A\u0641 \u062F\u0631\u0648\u0633.</p>
      <a class="btn" href="/admin/courses/${e.id}">\u062A\u0639\u062F\u064A\u0644 \u0627\u0644\u0643\u0648\u0631\u0633</a>
    </div>`;else if(a&&a.status==="approved")u=`<div class="panel enroll-box enroll-ok">
      <h3>\u0623\u0646\u062A \u0645\u0634\u062A\u0631\u0643 \u2713</h3>
      <p class="muted">\u0627\u0644\u0643\u0648\u0631\u0633 \u0645\u0641\u062A\u0648\u062D \u0644\u0643. \u0643\u0645\u0651\u0644 \u0645\u0646 \u0623\u0648\u0644 \u062F\u0631\u0633 \u0623\u0648 \u0645\u0646 \u0627\u0644\u0645\u0643\u0627\u0646 \u0627\u0644\u0644\u064A \u0648\u0642\u0641\u062A \u0641\u064A\u0647.</p>
      <a class="btn" href="/my-courses">\u062A\u0627\u0628\u0639 \u0643\u0648\u0631\u0633\u0627\u062A\u0643</a>
    </div>`;else if(a&&a.status==="pending")u=`<div class="panel enroll-box enroll-pending">
      <h3>\u0637\u0644\u0628\u0643 \u062A\u062D\u062A \u0627\u0644\u0645\u0631\u0627\u062C\u0639\u0629</h3>
      <p class="muted">\u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629 \u0647\u064A\u062A\u0623\u0643\u062F \u0645\u0646 \u0627\u0644\u062F\u0641\u0639 \u0648\u064A\u0648\u0627\u0641\u0642\u060C \u0648\u0628\u0639\u062F\u0647\u0627 \u0627\u0644\u0643\u0648\u0631\u0633 \u0647\u064A\u062A\u0641\u062A\u062D \u0644\u0643 \u062A\u0644\u0642\u0627\u0626\u064A. \u0645\u0634 \u0645\u062D\u062A\u0627\u062C \u062A\u0639\u0645\u0644 \u062D\u0627\u062C\u0629.</p>
      ${a.note?`<p class="note">\u0645\u0644\u0627\u062D\u0638\u062A\u0643: ${o(a.note)}</p>`:""}
    </div>`;else{let r=a&&a.status==="rejected";u=`<div class="panel enroll-box">
      <h3>${r?"\u0627\u0628\u0639\u062A \u0627\u0644\u0637\u0644\u0628 \u062A\u0627\u0646\u064A":"\u0627\u0637\u0644\u0628 \u0627\u0644\u0627\u0634\u062A\u0631\u0627\u0643"}</h3>
      <p class="muted">\u0627\u0644\u0633\u0639\u0631: <strong>${I(e.price)}</strong>. \u0627\u0644\u062F\u0641\u0639 \u0628\u0627\u0644\u0627\u062A\u0641\u0627\u0642 \u0645\u0639 \u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629 (\u062A\u062D\u0648\u064A\u0644 \u0623\u0648 \u0645\u062D\u0641\u0638\u0629 \u0625\u0644\u0643\u062A\u0631\u0648\u0646\u064A\u0629). \u0627\u0643\u062A\u0628 \u0631\u0642\u0645 \u0627\u0644\u0639\u0645\u0644\u064A\u0629 \u0623\u0648 \u0623\u064A \u0645\u0644\u0627\u062D\u0638\u0629\u060C \u0648\u0628\u0639\u062F \u0645\u0627 \u064A\u062A\u0623\u0643\u062F \u0645\u0646 \u0627\u0644\u062A\u062D\u0648\u064A\u0644 \u0647\u064A\u0648\u0627\u0641\u0642 \u0639\u0644\u0649 \u0637\u0644\u0628\u0643.</p>
      ${r?M("warn","\u0637\u0644\u0628\u0643 \u0627\u0644\u0633\u0627\u0628\u0642 \u0627\u062A\u0631\u0641\u0636. \u0627\u062A\u0623\u0643\u062F \u0645\u0646 \u0627\u0644\u062A\u062D\u0648\u064A\u0644 \u0648\u0627\u0628\u0639\u062A \u062A\u0627\u0646\u064A."):""}
      <form method="post" action="/courses/${e.id}/enroll" class="stack">
        <label class="field"><span>\u0645\u0644\u0627\u062D\u0638\u0629 / \u0631\u0642\u0645 \u0627\u0644\u0639\u0645\u0644\u064A\u0629 (\u0627\u062E\u062A\u064A\u0627\u0631\u064A)</span>
          <input name="note" maxlength="300" placeholder="\u0645\u062B\u0627\u0644: \u062D\u0648\u0651\u0644\u062A \u064A\u0648\u0645 \u0665/\u0661\u0662 \u0645\u0646 \u0631\u0642\u0645 0100\u2026"></label>
        <button class="btn btn-lg" type="submit">${r?"\u0627\u0628\u0639\u062A \u0627\u0644\u0637\u0644\u0628 \u062A\u0627\u0646\u064A":"\u0627\u0637\u0644\u0628 \u0627\u0644\u0627\u0634\u062A\u0631\u0627\u0643"}</button>
      </form>
    </div>`}let m=`
  <section class="page-head">
    <div class="wrap">
      <nav class="crumbs"><a href="/courses">\u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A</a> <span>/</span> <span>${o(e.title)}</span></nav>
    </div>
  </section>
  <section class="wrap section">
    ${_(i,s)}
    <div class="course-layout">
      <div class="course-main">
        <div class="course-head">
          <h1>${o(e.title)}</h1>
          <p class="lead">${o(e.summary||"")}</p>
          <div class="meta-row">
            <span class="price-tag">${I(e.price)}</span>
            <span class="pill">${n.length} \u062F\u0631\u0633</span>
            <span class="pill">\u0641\u064A\u062F\u064A\u0648</span>
          </div>
        </div>
        ${e.description?`<div class="panel prose">${o(e.description)}</div>`:""}
        <div class="panel">
          <div class="panel-head"><h2>\u0645\u062D\u062A\u0648\u0649 \u0627\u0644\u0643\u0648\u0631\u0633</h2></div>
          ${c}
        </div>
      </div>
      <aside class="course-side">${u}</aside>
    </div>
  </section>`;return $({title:e.title,description:e.summary||e.title,user:t,active:"/courses",body:m})}function xe(t,{lesson:e,course:n,lessons:a,watched:i,next:s,prev:l}){let c=`
  <section class="wrap section lesson-page">
    <nav class="crumbs"><a href="/courses">\u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A</a> <span>/</span> <a href="/courses/${n.id}">${o(n.title)}</a> <span>/</span> <span>${o(e.title)}</span></nav>
    <div class="lesson-layout">
      <div class="lesson-main-col">
        ${Ge(e)}
        <div class="panel">
          <h1 class="lesson-h1">${o(e.title)}</h1>
          ${e.description?`<p class="prose-text">${o(e.description)}</p>`:""}
          <div class="lesson-nav">
            ${l?`<a class="btn btn-outline" href="/lessons/${l.id}">\u2190 ${o(l.title)}</a>`:"<span></span>"}
            ${s?`<a class="btn" href="/lessons/${s.id}">${o(s.title)} \u2192</a>`:"<span></span>"}
          </div>
        </div>
      </div>
      <aside class="lesson-side">
        <div class="panel">
          <div class="panel-head"><h3>\u062F\u0631\u0648\u0633 \u0627\u0644\u0643\u0648\u0631\u0633</h3></div>
          <div class="lesson-list compact">
            ${a.map((u,m)=>he(u,{href:`/lessons/${u.id}`,active:u.id===e.id,watched:u.watched===1,index:m+1})).join("")}
          </div>
        </div>
        <a class="btn btn-outline btn-block" href="/forum/new?course=${n.id}">\u0641\u064A \u0633\u0624\u0627\u0644\u061F \u0627\u0643\u062A\u0628\u0647 \u0641\u064A \u0627\u0644\u0645\u0646\u062A\u062F\u0649</a>
      </aside>
    </div>
  </section>`;return $({title:e.title,user:t,active:"/courses",body:c})}function Te(t,{mode:e,next:n,ok:a,err:i}){let s=e==="login",l=s?"/login":"/register",c=`
  <section class="auth-wrap">
    <div class="auth-card">
      <h1>${s?"\u062A\u0633\u062C\u064A\u0644 \u0627\u0644\u062F\u062E\u0648\u0644":"\u062D\u0633\u0627\u0628 \u062C\u062F\u064A\u062F"}</h1>
      <p class="muted">${s?"\u0627\u062F\u062E\u0644 \u0639\u0644\u0649 \u062D\u0633\u0627\u0628\u0643 \u0648\u0643\u0645\u0651\u0644 \u0643\u0648\u0631\u0633\u0627\u062A\u0643.":"\u0627\u0639\u0645\u0644 \u062D\u0633\u0627\u0628 \u0645\u062C\u0627\u0646\u064A \u0639\u0634\u0627\u0646 \u062A\u0637\u0644\u0628 \u0627\u0634\u062A\u0631\u0627\u0643 \u0648\u062A\u062A\u0627\u0628\u0639 \u0643\u0648\u0631\u0633\u0627\u062A\u0643."}</p>
      ${_(a,i)}
      <form method="post" action="${l}" class="stack">
        <input type="hidden" name="next" value="${o(n||"")}">
        ${s?"":`
        <label class="field"><span>\u0627\u0644\u0627\u0633\u0645</span><input name="name" required maxlength="80" placeholder="\u0627\u0633\u0645\u0643 \u0627\u0644\u0643\u0627\u0645\u0644" autocomplete="name"></label>
        <label class="field"><span>\u0631\u0642\u0645 \u0627\u0644\u0645\u0648\u0628\u0627\u064A\u0644 (\u0627\u062E\u062A\u064A\u0627\u0631\u064A)</span><input name="phone" maxlength="30" placeholder="01xxxxxxxxx" autocomplete="tel"></label>`}
        <label class="field"><span>\u0627\u0644\u0625\u064A\u0645\u064A\u0644</span><input type="email" name="email" required autocomplete="email" placeholder="you@example.com"></label>
        <label class="field"><span>\u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F</span><input type="password" name="password" required minlength="6" autocomplete="${s?"current-password":"new-password"}" placeholder="\u0666 \u062D\u0631\u0648\u0641 \u0639\u0644\u0649 \u0627\u0644\u0623\u0642\u0644"></label>
        <button class="btn btn-lg btn-block" type="submit">${s?"\u062F\u062E\u0648\u0644":"\u0625\u0646\u0634\u0627\u0621 \u0627\u0644\u062D\u0633\u0627\u0628"}</button>
      </form>
      <p class="auth-alt">${s?'\u0645\u0639\u0646\u062F\u0643\u0634 \u062D\u0633\u0627\u0628\u061F <a href="/register">\u0627\u0639\u0645\u0644 \u062D\u0633\u0627\u0628 \u062C\u062F\u064A\u062F</a>':'\u0639\u0646\u062F\u0643 \u062D\u0633\u0627\u0628\u061F <a href="/login">\u0627\u062F\u062E\u0644 \u0645\u0646 \u0647\u0646\u0627</a>'}</p>
    </div>
  </section>`;return $({title:s?"\u062A\u0633\u062C\u064A\u0644 \u0627\u0644\u062F\u062E\u0648\u0644":"\u062D\u0633\u0627\u0628 \u062C\u062F\u064A\u062F",user:t,body:c})}function ye(t,{approved:e,pending:n,stats:a}){let i=e.length?`<div class="grid-cards">${e.map(c=>{let u=c.lesson_count?Math.round(c.watched_count/c.lesson_count*100):0,m=c.cover_url?`<div class="card-cover"><img src="${o(c.cover_url)}" alt="${o(c.title)}" loading="lazy"></div>`:`<div class="card-cover card-cover-fallback"><span>${o(String(c.title).trim().slice(0,1))}</span></div>`;return`<a class="course-card" href="/courses/${c.id}">
          ${m}
          <div class="card-body">
            <h3>${o(c.title)}</h3>
            <div class="progress"><div class="progress-bar" style="width:${u}%"></div></div>
            <div class="card-meta"><span>${c.watched_count} \u0645\u0646 ${c.lesson_count} \u062F\u0631\u0648\u0633</span><span class="sep">\u2022</span><span>${u}%</span></div>
          </div>
        </a>`}).join("")}</div>`:N("\u0644\u0633\u0647 \u0645\u0634\u062A\u0631\u0643 \u0641\u064A \u0643\u0648\u0631\u0633","\u0627\u062E\u062A\u0627\u0631 \u0643\u0648\u0631\u0633 \u0645\u0646 \u0635\u0641\u062D\u0629 \u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A \u0648\u0627\u0628\u0639\u062A \u0637\u0644\u0628 \u0627\u0634\u062A\u0631\u0627\u0643\u060C \u0648\u0623\u0648\u0644 \u0645\u0627 \u064A\u062A\u0648\u0627\u0641\u0642 \u0639\u0644\u064A\u0647 \u0647\u064A\u0638\u0647\u0631 \u0647\u0646\u0627.",'<a class="btn" href="/courses">\u0634\u0648\u0641 \u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A</a>'),s=n.length?`<div class="panel"><div class="panel-head"><h2>\u0637\u0644\u0628\u0627\u062A\u0643</h2></div>
        <div class="table-wrap"><table class="table">
          <thead><tr><th>\u0627\u0644\u0643\u0648\u0631\u0633</th><th>\u0627\u0644\u062D\u0627\u0644\u0629</th><th>\u062A\u0627\u0631\u064A\u062E \u0627\u0644\u0637\u0644\u0628</th></tr></thead>
          <tbody>${n.map(c=>`<tr>
            <td><a href="/courses/${c.course_id}">${o(c.title)}</a></td>
            <td>${ge(c.status)}</td>
            <td class="muted">${C(c.created_at)}</td>
          </tr>`).join("")}</tbody>
        </table></div></div>`:"",l=`
  <section class="page-head">
    <div class="wrap">
      <h1>\u062A\u0627\u0628\u0639 \u0643\u0648\u0631\u0633\u0627\u062A\u0643</h1>
      <p class="muted">${a.courses?`\u0639\u0646\u062F\u0643 ${a.courses} \u0643\u0648\u0631\u0633 \u0645\u0641\u062A\u0648\u062D\u060C \u0648\u062E\u0644\u0635\u062A ${a.watched} \u062F\u0631\u0633.`:"\u0643\u0644 \u0643\u0648\u0631\u0633\u0627\u062A\u0643 \u0648\u0637\u0644\u0628\u0627\u062A\u0643 \u0641\u064A \u0645\u0643\u0627\u0646 \u0648\u0627\u062D\u062F."}</p>
    </div>
  </section>
  <section class="wrap section">
    <h2 class="sub-h">\u0643\u0648\u0631\u0633\u0627\u062A\u0643</h2>
    ${i}
    ${s}
  </section>`;return $({title:"\u062A\u0627\u0628\u0639 \u0643\u0648\u0631\u0633\u0627\u062A\u0643",user:t,active:"/my-courses",body:l})}function $e(t,{threads:e,ok:n,err:a}){let i=e.length?`<div class="thread-list">${e.map(l=>`
      <a class="thread-row" href="/forum/${l.id}">
        <div class="thread-main">
          <strong>${o(l.title)}</strong>
          <span class="muted">${o(l.author_name)} \u2022 ${F(l.created_at)}${l.course_title?" \u2022 "+o(l.course_title):""}</span>
        </div>
        <span class="pill">${Number(l.reply_count||0)} \u0631\u062F</span>
      </a>`).join("")}</div>`:N("\u0627\u0644\u0645\u0646\u062A\u062F\u0649 \u0641\u0627\u0636\u064A","\u0623\u0648\u0644 \u0633\u0624\u0627\u0644 \u0647\u064A\u0641\u062A\u062D \u0628\u0627\u0628 \u0627\u0644\u0623\u0633\u0626\u0644\u0629. \u0627\u0633\u0623\u0644 \u0623\u064A \u062D\u0627\u062C\u0629 \u0641\u064A \u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A.",""),s=`
  <section class="page-head">
    <div class="wrap page-head-row">
      <div><h1>\u0627\u0644\u0645\u0646\u062A\u062F\u0649</h1><p class="muted">\u0627\u0633\u0623\u0644\u060C \u0648\u0631\u062F \u0639\u0644\u0649 \u0632\u0645\u0627\u064A\u0644\u0643. \u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629 \u0628\u064A\u0631\u062F \u0643\u0630\u0644\u0643.</p></div>
      ${t?'<a class="btn" href="/forum/new">\u0627\u0633\u0623\u0644 \u0633\u0624\u0627\u0644</a>':'<a class="btn" href="/login?next=/forum/new">\u0633\u062C\u0644 \u062F\u062E\u0648\u0644 \u0639\u0634\u0627\u0646 \u062A\u0633\u0623\u0644</a>'}
    </div>
  </section>
  <section class="wrap section">
    ${_(n,a)}
    ${i}
  </section>`;return $({title:"\u0627\u0644\u0645\u0646\u062A\u062F\u0649",user:t,active:"/forum",body:s})}function _e(t,{courses:e,courseId:n,err:a}){let i=e.map(l=>`<option value="${l.id}"${Number(n)===l.id?" selected":""}>${o(l.title)}</option>`).join(""),s=`
  <section class="page-head"><div class="wrap"><h1>\u0633\u0624\u0627\u0644 \u062C\u062F\u064A\u062F</h1><p class="muted">\u0627\u0643\u062A\u0628 \u0633\u0624\u0627\u0644\u0643 \u0628\u0648\u0636\u0648\u062D\u060C \u0648\u0644\u0648 \u0645\u0631\u062A\u0628\u0637 \u0628\u0643\u0648\u0631\u0633 \u0627\u062E\u062A\u0627\u0631\u0647.</p></div></section>
  <section class="wrap section narrow">
    ${_("",a)}
    <form method="post" action="/forum/new" class="panel stack">
      <label class="field"><span>\u0627\u0644\u0643\u0648\u0631\u0633 (\u0627\u062E\u062A\u064A\u0627\u0631\u064A)</span>
        <select name="course_id"><option value="">\u2014 \u0639\u0627\u0645 \u2014</option>${i}</select></label>
      <label class="field"><span>\u0639\u0646\u0648\u0627\u0646 \u0627\u0644\u0633\u0624\u0627\u0644</span><input name="title" required maxlength="140" placeholder="\u0645\u062B\u0627\u0644: \u0645\u0634 \u0641\u0627\u0647\u0645 \u062E\u0637\u0648\u0629 \u0641\u064A \u0627\u0644\u062F\u0631\u0633 \u0627\u0644\u062A\u0627\u0646\u064A"></label>
      <label class="field"><span>\u0627\u0644\u062A\u0641\u0627\u0635\u064A\u0644</span><textarea name="body" required rows="7" maxlength="4000" placeholder="\u0627\u0643\u062A\u0628 \u062A\u0641\u0627\u0635\u064A\u0644 \u0633\u0624\u0627\u0644\u0643 \u0647\u0646\u0627\u2026"></textarea></label>
      <button class="btn btn-lg" type="submit">\u0627\u0646\u0634\u0631 \u0627\u0644\u0633\u0624\u0627\u0644</button>
    </form>
  </section>`;return $({title:"\u0633\u0624\u0627\u0644 \u062C\u062F\u064A\u062F",user:t,active:"/forum",body:s})}function Se(t,{thread:e,replies:n,ok:a,err:i}){let s=t?`<form method="post" action="/forum/${e.id}/reply" class="panel stack">
        <h3>\u0627\u0643\u062A\u0628 \u0631\u062F</h3>
        <textarea name="body" required rows="4" maxlength="4000" placeholder="\u0631\u062F\u0643\u2026"></textarea>
        <button class="btn" type="submit">\u0625\u0631\u0633\u0627\u0644 \u0627\u0644\u0631\u062F</button>
      </form>`:`<div class="panel"><p class="muted">\u0633\u062C\u0644 \u062F\u062E\u0648\u0644 \u0639\u0634\u0627\u0646 \u062A\u0631\u062F \u0639\u0644\u0649 \u0627\u0644\u0645\u0648\u0636\u0648\u0639.</p><a class="btn btn-outline" href="/login?next=/forum/${e.id}">\u062A\u0633\u062C\u064A\u0644 \u0627\u0644\u062F\u062E\u0648\u0644</a></div>`,l=`
  <section class="wrap section narrow">
    <nav class="crumbs"><a href="/forum">\u0627\u0644\u0645\u0646\u062A\u062F\u0649</a> <span>/</span> <span>${o(e.title)}</span></nav>
    ${_(a,i)}
    <article class="panel post">
      <div class="post-head">
        <h1>${o(e.title)}</h1>
        <div class="muted">${o(e.author_name)}${e.author_role==="admin"?' <span class="badge badge-admin">\u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629</span>':""} \u2022 ${F(e.created_at)}${e.course_title?" \u2022 "+o(e.course_title):""}</div>
      </div>
      <p class="prose-text">${o(e.body)}</p>
      ${t&&(t.role==="admin"||t.id===e.user_id)?`<form method="post" action="/forum/${e.id}/delete" onsubmit="return confirm('\u062A\u062D\u0630\u0641 \u0627\u0644\u0645\u0648\u0636\u0648\u0639\u061F')"><button class="btn btn-danger btn-sm" type="submit">\u062D\u0630\u0641 \u0627\u0644\u0645\u0648\u0636\u0648\u0639</button></form>`:""}
    </article>
    ${n.map(c=>`
      <article class="panel post reply">
        <div class="post-head">
          <div class="muted">${o(c.author_name)}${c.author_role==="admin"?' <span class="badge badge-admin">\u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629</span>':""} \u2022 ${F(c.created_at)}</div>
          ${t&&t.role==="admin"?`<form method="post" action="/forum/replies/${c.id}/delete" onsubmit="return confirm('\u062A\u062D\u0630\u0641 \u0627\u0644\u0631\u062F\u061F')"><button class="btn btn-danger btn-sm" type="submit">\u062D\u0630\u0641</button></form>`:""}
        </div>
        <p class="prose-text">${o(c.body)}</p>
      </article>`).join("")}
    ${s}
  </section>`;return $({title:e.title,user:t,active:"/forum",body:l})}function O(t,e,n){let a=(i,s,l)=>`<a class="side-link${e===l?" is-active":""}" href="${i}">${s}</a>`;return $({title:"\u0644\u0648\u062D\u0629 \u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629",user:t,active:"/admin",body:`<section class="wrap section admin-wrap">
      <div class="admin-head">
        <div><h1>\u0644\u0648\u062D\u0629 \u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629</h1><p class="muted">\u0643\u0644 \u062D\u0627\u062C\u0629 \u0641\u064A \u0627\u0644\u0645\u0646\u0635\u0629 \u0628\u062A\u062A\u062D\u0643\u0645 \u0641\u064A\u0647\u0627 \u0645\u0646 \u0647\u0646\u0627.</p></div>
        <a class="btn btn-outline" href="/" target="_blank" rel="noopener">\u0634\u0648\u0641 \u0627\u0644\u0645\u0646\u0635\u0629 \u2197</a>
      </div>
      <div class="admin-layout">
        <aside class="admin-side">
          ${a("/admin","\u0646\u0638\u0631\u0629 \u0639\u0627\u0645\u0629","home")}
          ${a("/admin/courses","\u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A \u0648\u0627\u0644\u062F\u0631\u0648\u0633","courses")}
          ${a("/admin/enrollments","\u0637\u0644\u0628\u0627\u062A \u0627\u0644\u0627\u0634\u062A\u0631\u0627\u0643","enrollments")}
          ${a("/admin/users","\u0627\u0644\u0637\u0644\u0628\u0629","users")}
          ${a("/admin/account","\u0627\u0644\u062D\u0633\u0627\u0628 \u0648\u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F","account")}
        </aside>
        <div class="admin-main">${n}</div>
      </div>
    </section>`})}function Re(t,{stats:e,pending:n,ok:a,err:i}){let s=n.length?`<div class="table-wrap"><table class="table">
        <thead><tr><th>\u0627\u0644\u0637\u0627\u0644\u0628</th><th>\u0627\u0644\u0643\u0648\u0631\u0633</th><th>\u0645\u0644\u0627\u062D\u0638\u0629</th><th>\u0627\u0644\u062A\u0627\u0631\u064A\u062E</th><th></th></tr></thead>
        <tbody>${n.map(c=>`<tr>
          <td>${o(c.student_name)}<br><span class="muted small">${o(c.student_email)}</span></td>
          <td>${o(c.course_title)}</td>
          <td class="muted small">${o(c.note||"\u2014")}</td>
          <td class="muted small">${C(c.created_at)}</td>
          <td class="row-actions">
            <form method="post" action="/admin/enrollments/${c.id}/approve"><button class="btn btn-sm" type="submit">\u0645\u0648\u0627\u0641\u0642\u0629</button></form>
            <form method="post" action="/admin/enrollments/${c.id}/reject"><button class="btn btn-sm btn-danger" type="submit">\u0631\u0641\u0636</button></form>
          </td>
        </tr>`).join("")}</tbody>
      </table></div>`:'<p class="muted">\u0645\u0641\u064A\u0634 \u0637\u0644\u0628\u0627\u062A \u062C\u062F\u064A\u062F\u0629 \u062F\u0644\u0648\u0642\u062A\u064A.</p>',l=`
    ${_(a,i)}
    <div class="stat-grid">
      <div class="stat"><span>\u0627\u0644\u0637\u0644\u0628\u0629</span><strong>${e.students}</strong></div>
      <div class="stat"><span>\u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A</span><strong>${e.courses}</strong></div>
      <div class="stat"><span>\u0627\u0644\u062F\u0631\u0648\u0633</span><strong>${e.lessons}</strong></div>
      <div class="stat stat-warn"><span>\u0637\u0644\u0628\u0627\u062A \u0645\u0639\u0644\u0642\u0629</span><strong>${e.pending}</strong></div>
    </div>
    <div class="panel">
      <div class="panel-head"><h2>\u0637\u0644\u0628\u0627\u062A \u0627\u0634\u062A\u0631\u0627\u0643 \u0645\u0633\u062A\u0646\u064A\u0629 \u0645\u0648\u0627\u0641\u0642\u062A\u0643</h2><a class="link-more" href="/admin/enrollments">\u0643\u0644 \u0627\u0644\u0637\u0644\u0628\u0627\u062A \u2190</a></div>
      ${s}
    </div>
    <div class="panel">
      <div class="panel-head"><h2>\u0627\u0628\u062F\u0623 \u0645\u0646 \u0647\u0646\u0627</h2></div>
      <div class="quick-grid">
        <a class="quick" href="/admin/courses/new"><strong>\u0623\u0636\u0641 \u0643\u0648\u0631\u0633 \u062C\u062F\u064A\u062F</strong><span>\u0627\u0633\u0645\u060C \u0648\u0635\u0641\u060C \u0633\u0639\u0631</span></a>
        <a class="quick" href="/admin/courses"><strong>\u0623\u0636\u0641 \u062F\u0631\u0633</strong><span>\u0644\u064A\u0646\u0643 \u0641\u064A\u062F\u064A\u0648 \u0623\u0648 \u0631\u0641\u0639 \u0645\u0646 \u062C\u0647\u0627\u0632\u0643</span></a>
        <a class="quick" href="/admin/enrollments"><strong>\u0631\u0627\u062C\u0639 \u0637\u0644\u0628\u0627\u062A \u0627\u0644\u0627\u0634\u062A\u0631\u0627\u0643</strong><span>\u0645\u0648\u0627\u0641\u0642\u0629 \u062A\u0641\u062A\u062D \u0627\u0644\u0643\u0648\u0631\u0633 \u0641\u0648\u0631\u0627\u064B</span></a>
        <a class="quick" href="/forum"><strong>\u0627\u0644\u0645\u0646\u062A\u062F\u0649</strong><span>\u0631\u062F \u0639\u0644\u0649 \u0623\u0633\u0626\u0644\u0629 \u0627\u0644\u0637\u0644\u0628\u0629</span></a>
      </div>
    </div>`;return O(t,"home",l)}function Ne(t,{courses:e,ok:n,err:a}){let i=e.length?`<div class="table-wrap"><table class="table">
        <thead><tr><th>\u0627\u0644\u0643\u0648\u0631\u0633</th><th>\u0627\u0644\u0633\u0639\u0631</th><th>\u0627\u0644\u062F\u0631\u0648\u0633</th><th>\u0627\u0644\u062D\u0627\u0644\u0629</th><th></th></tr></thead>
        <tbody>${e.map(l=>`<tr>
          <td><strong>${o(l.title)}</strong><br><span class="muted small">${o(l.summary||"")}</span></td>
          <td>${I(l.price)}</td>
          <td>${Number(l.lesson_count||0)}</td>
          <td>${l.published?'<span class="badge badge-ok">\u0645\u0646\u0634\u0648\u0631</span>':'<span class="badge badge-muted">\u0645\u062E\u0641\u064A</span>'}</td>
          <td class="row-actions">
            <a class="btn btn-sm btn-outline" href="/admin/courses/${l.id}">\u062A\u0639\u062F\u064A\u0644 \u0648\u062F\u0631\u0648\u0633</a>
            <form method="post" action="/admin/courses/${l.id}/delete" onsubmit="return confirm('\u062D\u0630\u0641 \u0627\u0644\u0643\u0648\u0631\u0633 \u0648\u062F\u0631\u0648\u0633\u0647\u061F')"><button class="btn btn-sm btn-danger" type="submit">\u062D\u0630\u0641</button></form>
          </td>
        </tr>`).join("")}</tbody>
      </table></div>`:N("\u0645\u0641\u064A\u0634 \u0643\u0648\u0631\u0633\u0627\u062A","\u0627\u0628\u062F\u0623 \u0628\u0623\u0648\u0644 \u0643\u0648\u0631\u0633: \u0627\u0633\u0645\u060C \u0648\u0635\u0641 \u0642\u0635\u064A\u0631\u060C \u0648\u0633\u0639\u0631.",'<a class="btn" href="/admin/courses/new">\u0623\u0636\u0641 \u0643\u0648\u0631\u0633</a>'),s=`
    ${_(n,a)}
    <div class="panel">
      <div class="panel-head"><h2>\u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A</h2><a class="btn btn-sm" href="/admin/courses/new">+ \u0643\u0648\u0631\u0633 \u062C\u062F\u064A\u062F</a></div>
      ${i}
    </div>`;return O(t,"courses",s)}function J(t,{course:e=null,ok:n,err:a}){let i=!e,s=e||{title:"",summary:"",description:"",price:0,cover_url:"",published:1},l=`
    ${_(n,a)}
    <div class="panel">
      <div class="panel-head"><h2>${i?"\u0643\u0648\u0631\u0633 \u062C\u062F\u064A\u062F":"\u062A\u0639\u062F\u064A\u0644 \u0627\u0644\u0643\u0648\u0631\u0633"}</h2></div>
      <form method="post" action="${i?"/admin/courses":`/admin/courses/${s.id}`}" class="stack">
        <label class="field"><span>\u0627\u0633\u0645 \u0627\u0644\u0643\u0648\u0631\u0633</span><input name="title" required maxlength="120" value="${o(s.title)}" placeholder="\u0645\u062B\u0627\u0644: \u0623\u0633\u0627\u0633\u064A\u0627\u062A \u0627\u0644\u0628\u0631\u0645\u062C\u0629 \u0645\u0646 \u0627\u0644\u0635\u0641\u0631"></label>
        <label class="field"><span>\u0648\u0635\u0641 \u0642\u0635\u064A\u0631 (\u0628\u064A\u0638\u0647\u0631 \u0641\u064A \u0627\u0644\u0643\u0627\u0631\u062A)</span><input name="summary" maxlength="180" value="${o(s.summary)}" placeholder="\u0633\u0637\u0631 \u0623\u0648 \u0627\u062A\u0646\u064A\u0646 \u064A\u0642\u0648\u0644 \u0627\u0644\u0643\u0648\u0631\u0633 \u0641\u064A\u0647 \u0625\u064A\u0647"></label>
        <label class="field"><span>\u0627\u0644\u0648\u0635\u0641 \u0627\u0644\u0643\u0627\u0645\u0644</span><textarea name="description" rows="8" maxlength="6000" placeholder="\u0627\u0643\u062A\u0628 \u0639\u0646 \u0627\u0644\u0643\u0648\u0631\u0633: \u0644\u0645\u064A\u0646\u060C \u0647\u062A\u062A\u0639\u0644\u0645 \u0625\u064A\u0647\u060C \u0648\u0645\u062D\u062A\u0627\u062C \u062A\u0639\u0631\u0641 \u0625\u064A\u0647 \u0642\u0628\u0644 \u0645\u0627 \u062A\u0628\u062F\u0623\u2026">${o(s.description)}</textarea></label>
        <div class="field-row">
          <label class="field"><span>\u0627\u0644\u0633\u0639\u0631 (\u062C.\u0645) \u2014 0 \u064A\u0639\u0646\u064A \u0645\u062C\u0627\u0646\u064A</span><input name="price" type="number" min="0" step="1" value="${Number(s.price)||0}"></label>
          <label class="field"><span>\u0631\u0627\u0628\u0637 \u0635\u0648\u0631\u0629 \u0627\u0644\u063A\u0644\u0627\u0641 (\u0627\u062E\u062A\u064A\u0627\u0631\u064A)</span><input name="cover_url" maxlength="500" value="${o(s.cover_url||"")}" placeholder="https://\u2026"></label>
        </div>
        <label class="check"><input type="checkbox" name="published" value="1"${s.published?" checked":""}> <span>\u0645\u0646\u0634\u0648\u0631 (\u064A\u0638\u0647\u0631 \u0644\u0644\u0637\u0644\u0628\u0629)</span></label>
        <div class="row">
          <button class="btn btn-lg" type="submit">${i?"\u0625\u0646\u0634\u0627\u0621 \u0627\u0644\u0643\u0648\u0631\u0633":"\u062D\u0641\u0638 \u0627\u0644\u062A\u0639\u062F\u064A\u0644\u0627\u062A"}</button>
          <a class="btn btn-outline" href="/admin/courses">\u0631\u062C\u0648\u0639</a>
        </div>
      </form>
    </div>`;return O(t,"courses",l)}function Oe(t,{course:e,lessons:n,ok:a,err:i,nextPosition:s}){let l=n.length?`<div class="lesson-list">${n.map((u,m)=>`
        <div class="lesson-item is-static">
          <span class="lesson-index">${m+1}</span>
          <span class="lesson-main">
            <span class="lesson-title">${o(u.title)}</span>
            <span class="lesson-sub">${u.video_url?u.video_url.startsWith("/media/")?"\u0641\u064A\u062F\u064A\u0648 \u0645\u0631\u0641\u0648\u0639":o(u.video_url.slice(0,60)):"\u0645\u0641\u064A\u0634 \u0641\u064A\u062F\u064A\u0648"}${u.is_free?" \u2022 \u0645\u0639\u0627\u064A\u0646\u0629 \u0645\u062C\u0627\u0646\u064A\u0629":""}</span>
          </span>
          <form method="post" action="/admin/lessons/${u.id}/delete" onsubmit="return confirm('\u062D\u0630\u0641 \u0627\u0644\u062F\u0631\u0633\u061F')"><button class="btn btn-sm btn-danger" type="submit">\u062D\u0630\u0641</button></form>
        </div>`).join("")}</div>`:'<p class="muted">\u0645\u0641\u064A\u0634 \u062F\u0631\u0648\u0633 \u0644\u0633\u0647. \u0636\u064A\u0641 \u0623\u0648\u0644 \u062F\u0631\u0633 \u0645\u0646 \u0627\u0644\u0641\u0648\u0631\u0645 \u062A\u062D\u062A.</p>',c=`
    ${_(a,i)}
    <div class="panel">
      <div class="panel-head">
        <h2>${o(e.title)}</h2>
        <div class="row"><a class="btn btn-sm btn-outline" href="/courses/${e.id}" target="_blank" rel="noopener">\u0634\u0648\u0641 \u0627\u0644\u0635\u0641\u062D\u0629 \u2197</a><a class="btn btn-sm btn-outline" href="/admin/courses/${e.id}/edit">\u062A\u0639\u062F\u064A\u0644 \u0628\u064A\u0627\u0646\u0627\u062A \u0627\u0644\u0643\u0648\u0631\u0633</a></div>
      </div>
      <div class="meta-row"><span class="price-tag">${I(e.price)}</span><span class="pill">${n.length} \u062F\u0631\u0633</span>${e.published?'<span class="badge badge-ok">\u0645\u0646\u0634\u0648\u0631</span>':'<span class="badge badge-muted">\u0645\u062E\u0641\u064A</span>'}</div>
    </div>
    <div class="panel">
      <div class="panel-head"><h3>\u0627\u0644\u062F\u0631\u0648\u0633</h3></div>
      ${l}
    </div>
    <div class="panel">
      <div class="panel-head"><h3>\u0623\u0636\u0641 \u062F\u0631\u0633</h3></div>
      <form method="post" action="/admin/courses/${e.id}/lessons" class="stack">
        <label class="field"><span>\u0639\u0646\u0648\u0627\u0646 \u0627\u0644\u062F\u0631\u0633</span><input name="title" required maxlength="140" placeholder="\u0645\u062B\u0627\u0644: \u0627\u0644\u062F\u0631\u0633 \u0661 \u2014 \u0645\u0642\u062F\u0645\u0629"></label>
        <label class="field"><span>\u0634\u0631\u062D \u0642\u0635\u064A\u0631 (\u0627\u062E\u062A\u064A\u0627\u0631\u064A)</span><textarea name="description" rows="3" maxlength="2000" placeholder="\u0627\u0644\u062F\u0631\u0633 \u0628\u064A\u063A\u0637\u064A \u0625\u064A\u0647\u2026"></textarea></label>
        <label class="field"><span>\u0644\u064A\u0646\u0643 \u0627\u0644\u0641\u064A\u062F\u064A\u0648 (\u064A\u0648\u062A\u064A\u0648\u0628 / \u062C\u0648\u062C\u0644 \u062F\u0631\u0627\u064A\u0641 / \u0631\u0627\u0628\u0637 \u0645\u0628\u0627\u0634\u0631)</span>
          <input name="video_url" maxlength="600" placeholder="https://youtube.com/watch?v=\u2026" dir="ltr">
        </label>
        <p class="muted small">\u0627\u0631\u0641\u0639 \u0627\u0644\u0641\u064A\u062F\u064A\u0648 \u0639\u0644\u0649 \u064A\u0648\u062A\u064A\u0648\u0628 (Unlisted) \u0623\u0648 \u062C\u0648\u062C\u0644 \u062F\u0631\u0627\u064A\u0641 \u0648\u0627\u0644\u0635\u0642 \u0627\u0644\u0644\u064A\u0646\u0643 \u0647\u0646\u0627. \u0627\u0644\u0646\u0633\u062E\u0629 \u062F\u064A \u0645\u0634 \u0628\u062A\u0631\u0641\u0639 \u0645\u0644\u0641\u0627\u062A\u060C \u0639\u0634\u0627\u0646 \u062A\u0641\u0636\u0644 \u0645\u062C\u0627\u0646\u064A\u0629 \u0628\u0627\u0644\u0643\u0627\u0645\u0644.</p>
        <label class="check"><input type="checkbox" name="is_free" value="1"> <span>\u062F\u0631\u0633 \u0645\u062C\u0627\u0646\u064A \u0644\u0644\u0645\u0639\u0627\u064A\u0646\u0629 (\u064A\u062A\u0641\u062A\u062D \u0644\u0623\u064A \u062D\u062F)</span></label>
        <input type="hidden" name="position" value="${s}">
        <button class="btn" type="submit">\u0623\u0636\u0641 \u0627\u0644\u062F\u0631\u0633</button>
      </form>
    </div>`;return O(t,"courses",c)}function ke(t,{rows:e,filter:n,ok:a,err:i}){let s=[["pending","\u0645\u0639\u0644\u0642\u0629"],["approved","\u0645\u0642\u0628\u0648\u0644\u0629"],["rejected","\u0645\u0631\u0641\u0648\u0636\u0629"],["all","\u0627\u0644\u0643\u0644"]].map(([u,m])=>`<a class="tab${n===u?" is-active":""}" href="/admin/enrollments?status=${u}">${m}</a>`).join(""),l=e.length?`<div class="table-wrap"><table class="table">
        <thead><tr><th>\u0627\u0644\u0637\u0627\u0644\u0628</th><th>\u0627\u0644\u0643\u0648\u0631\u0633</th><th>\u0645\u0644\u0627\u062D\u0638\u0629 \u0627\u0644\u062F\u0641\u0639</th><th>\u0627\u0644\u062D\u0627\u0644\u0629</th><th>\u0627\u0644\u062A\u0627\u0631\u064A\u062E</th><th></th></tr></thead>
        <tbody>${e.map(u=>`<tr>
          <td>${o(u.student_name)}<br><span class="muted small">${o(u.student_email)}</span></td>
          <td>${o(u.course_title)}</td>
          <td class="muted small">${o(u.note||"\u2014")}</td>
          <td>${ge(u.status)}</td>
          <td class="muted small">${C(u.created_at)}</td>
          <td class="row-actions">
            ${u.status!=="approved"?`<form method="post" action="/admin/enrollments/${u.id}/approve"><button class="btn btn-sm" type="submit">\u0645\u0648\u0627\u0641\u0642\u0629</button></form>`:""}
            ${u.status!=="rejected"?`<form method="post" action="/admin/enrollments/${u.id}/reject"><button class="btn btn-sm btn-danger" type="submit">\u0631\u0641\u0636</button></form>`:""}
          </td>
        </tr>`).join("")}</tbody>
      </table></div>`:'<p class="muted">\u0645\u0641\u064A\u0634 \u0637\u0644\u0628\u0627\u062A \u0641\u064A \u0627\u0644\u0642\u0633\u0645 \u062F\u0647.</p>',c=`
    ${_(a,i)}
    <div class="panel">
      <div class="panel-head"><h2>\u0637\u0644\u0628\u0627\u062A \u0627\u0644\u0627\u0634\u062A\u0631\u0627\u0643</h2></div>
      <div class="tabs">${s}</div>
      ${l}
    </div>`;return O(t,"enrollments",c)}function Le(t,{rows:e}){let a=`<div class="panel"><div class="panel-head"><h2>\u0627\u0644\u0637\u0644\u0628\u0629</h2></div>${e.length?`<div class="table-wrap"><table class="table">
        <thead><tr><th>\u0627\u0644\u0627\u0633\u0645</th><th>\u0627\u0644\u0625\u064A\u0645\u064A\u0644</th><th>\u0627\u0644\u0645\u0648\u0628\u0627\u064A\u0644</th><th>\u0627\u0644\u0646\u0648\u0639</th><th>\u0627\u0644\u062A\u0633\u062C\u064A\u0644</th><th>\u0643\u0648\u0631\u0633\u0627\u062A \u0645\u0641\u062A\u0648\u062D\u0629</th></tr></thead>
        <tbody>${e.map(i=>`<tr>
          <td>${o(i.name)}</td>
          <td class="muted small">${o(i.email)}</td>
          <td class="muted small">${o(i.phone||"\u2014")}</td>
          <td>${i.role==="admin"?'<span class="badge badge-admin">\u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629</span>':'<span class="badge badge-muted">\u0637\u0627\u0644\u0628</span>'}</td>
          <td class="muted small">${C(i.created_at)}</td>
          <td>${Number(i.active_courses||0)}</td>
        </tr>`).join("")}</tbody>
      </table></div>`:'<p class="muted">\u0645\u0641\u064A\u0634 \u0637\u0644\u0628\u0629 \u0645\u0633\u062C\u0644\u064A\u0646 \u0644\u0633\u0647.</p>'}</div>`;return O(t,"users",a)}function Ce(t,{ok:e,err:n}){let a=`
    ${_(e,n)}
    <div class="panel">
      <div class="panel-head"><h2>\u0627\u0633\u0645 \u0627\u0644\u0645\u0646\u0635\u0629</h2></div>
      <p class="muted small">\u0627\u0644\u0627\u0633\u0645\u064A\u0646 (\u0627\u0644\u0639\u0631\u0628\u064A \u0648\u0627\u0644\u0625\u0646\u062C\u0644\u064A\u0632\u064A) \u0628\u064A\u0638\u0647\u0631\u0648\u0627 \u0641\u064A \u0627\u0644\u0644\u0648\u062C\u0648 \u0648\u0639\u0646\u0648\u0627\u0646 \u0627\u0644\u0635\u0641\u062D\u0629 \u0648\u0627\u0644\u0641\u0648\u062A\u0631. \u063A\u064A\u0651\u0631\u0647\u0645 \u0645\u0646 \u0647\u0646\u0627 \u0648\u0628\u064A\u062A\u063A\u064A\u0631\u0648\u0627 \u0641\u064A \u0627\u0644\u0645\u0643\u0627\u0646 \u0643\u0644\u0647.</p>
      <form method="post" action="/admin/account/site" class="stack">
        <label class="field"><span>\u0627\u0644\u0627\u0633\u0645 \u0628\u0627\u0644\u0639\u0631\u0628\u064A</span><input name="site_name_ar" required maxlength="40" value="${o(D())}"></label>
        <label class="field"><span>\u0627\u0644\u0627\u0633\u0645 \u0628\u0627\u0644\u0625\u0646\u062C\u0644\u064A\u0632\u064A</span><input name="site_name_en" required maxlength="40" value="${o(U())}" dir="ltr"></label>
        <button class="btn" type="submit">\u0627\u062D\u0641\u0638 \u0627\u0644\u0627\u0633\u0645\u064A\u0646</button>
      </form>
    </div>
    <div class="panel">
      <div class="panel-head"><h2>\u062D\u0633\u0627\u0628 \u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629</h2></div>
      <div class="kv"><span>\u0627\u0644\u0625\u064A\u0645\u064A\u0644</span><strong>${o(t.email)}</strong></div>
      <div class="kv"><span>\u0627\u0644\u0627\u0633\u0645</span><strong>${o(t.name)}</strong></div>
      <p class="muted small">\u0627\u0644\u0625\u064A\u0645\u064A\u0644 \u0648\u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F \u062F\u0648\u0644 \u0627\u0644\u0644\u064A \u0628\u062A\u062F\u062E\u0644 \u0628\u064A\u0647\u0645 \u0639\u0644\u0649 \u0627\u0644\u0644\u0648\u062D\u0629 \u0645\u0646 \u0635\u0641\u062D\u0629 <a href="/login">\u062A\u0633\u062C\u064A\u0644 \u0627\u0644\u062F\u062E\u0648\u0644</a>. \u0645\u062A\u0634\u0627\u0631\u0643\u0647\u0645\u0634 \u0645\u0639 \u062D\u062F.</p>
    </div>
    <div class="panel">
      <div class="panel-head"><h2>\u0646\u0633\u062E\u0629 \u0627\u062D\u062A\u064A\u0627\u0637\u064A\u0629</h2></div>
      <p class="muted small">\u0646\u0632\u0651\u0644 \u0645\u0644\u0641 \u0641\u064A\u0647 \u0643\u0644 \u062D\u0627\u062C\u0629 (\u0627\u0644\u062D\u0633\u0627\u0628\u0627\u062A\u060C \u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A\u060C \u0627\u0644\u062F\u0631\u0648\u0633\u060C \u0627\u0644\u0637\u0644\u0628\u0627\u062A\u060C \u0627\u0644\u0645\u0646\u062A\u062F\u0649). \u0627\u062D\u0641\u0638\u0647 \u0639\u0646\u062F\u0643\u060C \u0648\u0644\u0648 \u0627\u0644\u0627\u0633\u062A\u0636\u0627\u0641\u0629 \u0645\u0633\u062D\u062A \u0627\u0644\u0628\u064A\u0627\u0646\u0627\u062A \u062A\u0631\u062C\u0639\u0647\u0627 \u0628\u0627\u0644\u0645\u0644\u0641 \u062F\u0647.</p>
      <a class="btn btn-outline" href="/admin/backup">\u062A\u062D\u0645\u064A\u0644 \u0646\u0633\u062E\u0629 \u0627\u062D\u062A\u064A\u0627\u0637\u064A\u0629</a>
      <p class="muted small" style="margin-top:12px">\u0627\u0644\u0627\u0633\u062A\u0639\u0627\u062F\u0629: <code>node tools/restore.js backup.json</code></p>
    </div>
    <div class="panel">
      <div class="panel-head"><h2>\u062A\u063A\u064A\u064A\u0631 \u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F</h2></div>
      <form method="post" action="/admin/account/password" class="stack">
        <label class="field"><span>\u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F \u0627\u0644\u062D\u0627\u0644\u064A</span><input type="password" name="current" required autocomplete="current-password"></label>
        <label class="field"><span>\u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F \u0627\u0644\u062C\u062F\u064A\u062F</span><input type="password" name="password" required minlength="8" autocomplete="new-password"></label>
        <label class="field"><span>\u062A\u0623\u0643\u064A\u062F \u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F \u0627\u0644\u062C\u062F\u064A\u062F</span><input type="password" name="confirm" required minlength="8" autocomplete="new-password"></label>
        <button class="btn" type="submit">\u0627\u062D\u0641\u0638 \u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F</button>
      </form>
    </div>`;return O(t,"account",a)}function T(t,{code:e,message:n}){let a=`
  <section class="wrap section narrow">
    <div class="panel center">
      <h1>${e===404?"\u0627\u0644\u0635\u0641\u062D\u0629 \u0645\u0634 \u0645\u0648\u062C\u0648\u062F\u0629":"\u062D\u0635\u0644\u062A \u0645\u0634\u0643\u0644\u0629"}</h1>
      <p class="muted">${o(n||"\u062C\u0631\u0628 \u062A\u0631\u062C\u0639 \u0644\u0644\u0635\u0641\u062D\u0629 \u0627\u0644\u0631\u0626\u064A\u0633\u064A\u0629.")}</p>
      <a class="btn" href="/">\u0627\u0644\u0631\u0626\u064A\u0633\u064A\u0629</a>
    </div>
  </section>`;return $({title:"\u062E\u0637\u0623",user:t,body:a})}re();ne();var ze=`/* \u0645\u0646\u0635\u0629 \u0627\u0644\u0645\u0647\u0646\u062F\u0633 \u2014 \u0627\u0644\u062A\u0635\u0645\u064A\u0645: \u0623\u062E\u0636\u0631 \u0648\u0623\u0628\u064A\u0636\u060C \u0639\u0631\u0628\u064A RTL */
:root {
  --green: #0e7a45;
  --green-700: #0a5c34;
  --green-900: #063f24;
  --green-050: #eaf6ef;
  --mint: #d8efe2;
  --ink: #0d1b14;
  --muted: #5d6f66;
  --line: #e3ece7;
  --bg: #f6faf7;
  --white: #ffffff;
  --warn: #a35a09;
  --warn-bg: #fff6e5;
  --err: #b42318;
  --err-bg: #fdeceb;
  --ok: #0e7a45;
  --ok-bg: #e9f7ee;
  --radius: 16px;
  --shadow: 0 10px 30px rgba(6, 63, 36, .08);
  --shadow-sm: 0 2px 8px rgba(6, 63, 36, .06);
}

* { box-sizing: border-box; }

html { -webkit-text-size-adjust: 100%; }

body {
  margin: 0;
  font-family: 'Tajawal', 'Segoe UI', Tahoma, 'Noto Naskh Arabic', system-ui, sans-serif;
  background: var(--bg);
  color: var(--ink);
  font-size: 16px;
  line-height: 1.7;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

a { color: var(--green); text-decoration: none; }
a:hover { color: var(--green-700); }
img { max-width: 100%; display: block; }
h1, h2, h3, h4 { line-height: 1.35; margin: 0 0 .5rem; font-weight: 800; }
h1 { font-size: clamp(1.7rem, 4vw, 2.5rem); }
h2 { font-size: clamp(1.25rem, 2.6vw, 1.6rem); }
h3 { font-size: 1.1rem; }
p { margin: 0 0 1rem; }
ul { padding-inline-start: 1.2rem; }

.wrap { width: 100%; max-width: 1140px; margin: 0 auto; padding: 0 20px; }
.site-main { flex: 1 0 auto; }
.section { padding: 34px 20px; }
.narrow { max-width: 760px; }
.muted { color: var(--muted); }
.small { font-size: .86rem; }
.center { text-align: center; }
.row { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; }
.inline-form { display: inline; margin: 0; }

/* ---------- \u0627\u0644\u0647\u064A\u062F\u0631 ---------- */
.site-header {
  background: rgba(255, 255, 255, .96);
  border-bottom: 1px solid var(--line);
  position: sticky; top: 0; z-index: 20;
  backdrop-filter: saturate(140%) blur(8px);
}
.header-inner { display: flex; align-items: center; gap: 18px; min-height: 68px; flex-wrap: wrap; padding-top: 8px; padding-bottom: 8px; }
.brand { display: flex; align-items: center; gap: 10px; color: var(--ink); font-weight: 800; font-size: 1.15rem; }
.brand:hover { color: var(--green-700); }
.brand-lock { display: flex; flex-direction: column; line-height: 1.15; }
.brand-text { font-weight: 800; font-size: 1.08rem; }
.brand-text-en { font-size: .64rem; letter-spacing: .14em; color: var(--muted); font-weight: 600; text-transform: uppercase; }
.brand-en { font-size: .78rem; letter-spacing: .08em; color: rgba(255, 255, 255, .6); font-weight: 600; text-transform: uppercase; }
.brand-mark {
  width: 38px; height: 38px; border-radius: 11px; flex: 0 0 auto;
  background: linear-gradient(150deg, var(--green) 0%, var(--green-700) 100%);
  color: #fff; display: grid; place-items: center; font-size: 1.15rem; font-weight: 800;
  box-shadow: var(--shadow-sm);
}
.nav { display: flex; gap: 4px; flex-wrap: wrap; }
.nav-link { padding: 8px 12px; border-radius: 10px; color: var(--ink); font-weight: 500; }
.nav-link:hover { background: var(--green-050); color: var(--green-700); }
.nav-link.is-active { background: var(--green-050); color: var(--green-700); font-weight: 700; }
.header-actions { margin-inline-start: auto; display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }

/* ---------- \u0627\u0644\u0623\u0632\u0631\u0627\u0631 ---------- */
.btn {
  display: inline-flex; align-items: center; justify-content: center; gap: 8px;
  background: var(--green); color: #fff; border: 1px solid var(--green);
  padding: 10px 18px; border-radius: 12px; font: inherit; font-weight: 700;
  cursor: pointer; transition: .16s ease; text-align: center; line-height: 1.4;
}
.btn:hover { background: var(--green-700); border-color: var(--green-700); color: #fff; transform: translateY(-1px); }
.btn:active { transform: none; }
.btn-lg { padding: 13px 26px; font-size: 1.05rem; border-radius: 14px; }
.btn-sm { padding: 6px 12px; font-size: .86rem; border-radius: 9px; }
.btn-block { width: 100%; }
.btn-outline { background: #fff; color: var(--green-700); border-color: var(--mint); }
.btn-outline:hover { background: var(--green-050); color: var(--green-700); }
.btn-ghost { background: transparent; color: var(--muted); border-color: var(--line); }
.btn-ghost:hover { background: #fff; color: var(--green-700); border-color: var(--mint); }
.btn-quiet { background: #fff; color: var(--ink); border-color: var(--line); }
.btn-quiet:hover { background: var(--green-050); color: var(--green-700); border-color: var(--mint); }
.btn-danger { background: #fff; color: var(--err); border-color: #f3cfcc; }
.btn-danger:hover { background: var(--err-bg); color: var(--err); border-color: #e7b4b0; }
.btn-outline-light { background: transparent; color: #fff; border-color: rgba(255, 255, 255, .5); }
.btn-outline-light:hover { background: rgba(255, 255, 255, .14); color: #fff; border-color: #fff; }
.btn[disabled] { opacity: .6; cursor: not-allowed; transform: none; }

/* ---------- \u0627\u0644\u0634\u0627\u0631\u0627\u062A ---------- */
.badge { display: inline-flex; align-items: center; padding: 3px 10px; border-radius: 999px; font-size: .78rem; font-weight: 700; line-height: 1.6; }
.badge-ok { background: var(--ok-bg); color: var(--ok); }
.badge-warn { background: var(--warn-bg); color: var(--warn); }
.badge-err { background: var(--err-bg); color: var(--err); }
.badge-muted { background: #eef2f0; color: var(--muted); }
.badge-admin { background: var(--green-900); color: #fff; }
.pill { background: var(--green-050); color: var(--green-700); border-radius: 999px; padding: 3px 11px; font-size: .82rem; font-weight: 700; white-space: nowrap; }

/* ---------- \u0627\u0644\u0647\u064A\u0631\u0648 ---------- */
.hero {
  background:
    radial-gradient(900px 400px at 90% -10%, rgba(255, 255, 255, .18), transparent 60%),
    linear-gradient(140deg, var(--green-900) 0%, var(--green-700) 45%, #0f8a4d 100%);
  color: #fff; padding: 54px 0 58px; position: relative; overflow: hidden;
}
.hero::after {
  content: ""; position: absolute; inset: 0;
  background-image: radial-gradient(rgba(255, 255, 255, .09) 1px, transparent 1px);
  background-size: 22px 22px; opacity: .55; pointer-events: none;
}
.hero-inner { display: grid; grid-template-columns: 1.4fr .8fr; gap: 34px; align-items: center; position: relative; z-index: 1; }
.hero-text h1 { color: #fff; font-size: clamp(1.9rem, 4.4vw, 3rem); margin-bottom: 14px; }
.hero-text .accent { color: #b9f2d2; }
.hero-text p { color: rgba(255, 255, 255, .88); font-size: 1.06rem; max-width: 46ch; }
.eyebrow {
  display: inline-block; background: rgba(255, 255, 255, .14); border: 1px solid rgba(255, 255, 255, .25);
  color: #fff; border-radius: 999px; padding: 4px 14px; font-size: .84rem; font-weight: 700; margin-bottom: 16px;
}
.hero-cta { display: flex; gap: 12px; flex-wrap: wrap; margin-top: 22px; }
.hero-cta .btn { background: #fff; color: var(--green-700); border-color: #fff; }
.hero-cta .btn:hover { background: #eafaf1; color: var(--green-900); }
.hero-cta .btn-outline-light { background: transparent; color: #fff; border-color: rgba(255, 255, 255, .55); }
.hero-cta .btn-outline-light:hover { background: rgba(255, 255, 255, .14); }
.hero-card {
  background: rgba(255, 255, 255, .1); border: 1px solid rgba(255, 255, 255, .22);
  border-radius: 20px; padding: 20px; backdrop-filter: blur(6px);
}
.hero-card-row { display: flex; justify-content: space-between; align-items: center; padding: 12px 4px; border-bottom: 1px dashed rgba(255, 255, 255, .22); }
.hero-card-row span { color: rgba(255, 255, 255, .82); }
.hero-card-row strong { font-size: 1.5rem; color: #fff; }
.hero-card-note { color: rgba(255, 255, 255, .78); font-size: .88rem; padding-top: 12px; }

/* ---------- \u0627\u0644\u0639\u0646\u0627\u0648\u064A\u0646 \u0648\u0627\u0644\u0623\u0642\u0633\u0627\u0645 ---------- */
.section-head { display: flex; align-items: baseline; justify-content: space-between; gap: 14px; margin-bottom: 18px; flex-wrap: wrap; }
.section-head h2 { margin: 0; }
.link-more { font-weight: 700; font-size: .92rem; }
.sub-h { margin: 0 0 14px; font-size: 1.2rem; }
.page-head { background: linear-gradient(180deg, var(--green-050), transparent); padding: 30px 0 10px; border-bottom: 1px solid var(--line); }
.page-head h1 { margin-bottom: 6px; }
.page-head-row { display: flex; align-items: center; justify-content: space-between; gap: 16px; flex-wrap: wrap; }
.crumbs { font-size: .88rem; color: var(--muted); margin-bottom: 16px; display: flex; gap: 6px; flex-wrap: wrap; }
.crumbs a { color: var(--muted); }
.crumbs a:hover { color: var(--green); }

/* ---------- \u0643\u0631\u0648\u062A \u0627\u0644\u0643\u0648\u0631\u0633\u0627\u062A ---------- */
.grid-cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(255px, 1fr)); gap: 20px; }
.course-card {
  background: #fff; border: 1px solid var(--line); border-radius: var(--radius);
  overflow: hidden; display: flex; flex-direction: column; color: var(--ink);
  transition: .18s ease; box-shadow: var(--shadow-sm);
}
.course-card:hover { transform: translateY(-3px); box-shadow: var(--shadow); border-color: var(--mint); color: var(--ink); }
.card-cover { aspect-ratio: 16 / 9; background: var(--green-050); overflow: hidden; }
.card-cover img { width: 100%; height: 100%; object-fit: cover; }
.card-cover-fallback {
  display: grid; place-items: center;
  background: linear-gradient(140deg, var(--green) 0%, var(--green-900) 100%);
}
.card-cover-fallback span { color: rgba(255, 255, 255, .92); font-size: 2.6rem; font-weight: 800; }
.card-body { padding: 16px 18px 18px; display: flex; flex-direction: column; gap: 6px; flex: 1; }
.card-body h3 { margin: 0; font-size: 1.06rem; }
.clamp { display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; margin: 0; font-size: .92rem; }
.card-meta { margin-top: auto; padding-top: 10px; display: flex; align-items: center; gap: 8px; font-size: .88rem; color: var(--muted); }
.card-meta .price { color: var(--green-700); font-weight: 800; font-size: 1rem; }
.sep { color: var(--line); }

/* ---------- \u0627\u0644\u0645\u0645\u064A\u0632\u0627\u062A ---------- */
.features { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 18px; }
.feature { background: #fff; border: 1px solid var(--line); border-radius: var(--radius); padding: 20px; box-shadow: var(--shadow-sm); }
.feature-icon { display: block; margin-bottom: 10px; }
.feature-icon svg { width: 26px; height: 26px; fill: var(--green); }
.feature p { margin: 0; color: var(--muted); font-size: .94rem; }

/* ---------- \u0627\u0644\u0645\u0646\u062A\u062F\u0649 ---------- */
.thread-list { display: flex; flex-direction: column; gap: 10px; }
.thread-row {
  display: flex; align-items: center; justify-content: space-between; gap: 14px;
  background: #fff; border: 1px solid var(--line); border-radius: 14px; padding: 14px 18px; color: var(--ink);
  transition: .15s ease;
}
.thread-row:hover { border-color: var(--mint); box-shadow: var(--shadow-sm); color: var(--ink); }
.thread-main { display: flex; flex-direction: column; gap: 2px; min-width: 0; }
.thread-main strong { font-size: 1rem; }
.thread-main .muted { font-size: .84rem; }
.post { margin-bottom: 14px; }
.post-head { display: flex; justify-content: space-between; align-items: flex-start; gap: 14px; margin-bottom: 10px; flex-wrap: wrap; }
.post-head h1 { font-size: 1.4rem; margin: 0 0 4px; }
.post.reply { background: #fbfdfb; }

/* ---------- \u0627\u0644\u0644\u0648\u062D\u0627\u062A ---------- */
.panel { background: #fff; border: 1px solid var(--line); border-radius: var(--radius); padding: 20px; box-shadow: var(--shadow-sm); margin-bottom: 18px; }
.panel-head { display: flex; align-items: center; justify-content: space-between; gap: 14px; margin-bottom: 14px; flex-wrap: wrap; }
.panel-head h2, .panel-head h3 { margin: 0; }
.prose { color: #253830; }
.prose-text { white-space: pre-line; }
.lead { font-size: 1.05rem; color: var(--muted); }

/* ---------- \u0635\u0641\u062D\u0629 \u0627\u0644\u0643\u0648\u0631\u0633 ---------- */
.course-layout { display: grid; grid-template-columns: 1.6fr .85fr; gap: 22px; align-items: start; }
.course-head { margin-bottom: 18px; }
.meta-row { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; margin-top: 8px; }
.price-tag { background: var(--green); color: #fff; border-radius: 999px; padding: 4px 16px; font-weight: 800; }
.course-side { position: sticky; top: 88px; }
.enroll-box h3 { margin-top: 0; }
.enroll-box .note { background: var(--green-050); border-radius: 10px; padding: 8px 12px; font-size: .9rem; }
.enroll-ok { border-color: #bfe6cd; background: linear-gradient(180deg, #f2fbf5, #fff); }
.enroll-pending { border-color: #f0dcb8; background: linear-gradient(180deg, #fffaf0, #fff); }

/* ---------- \u0627\u0644\u062F\u0631\u0648\u0633 ---------- */
.lesson-list { display: flex; flex-direction: column; gap: 8px; }
.lesson-item {
  display: flex; align-items: center; gap: 12px; padding: 12px 14px;
  border: 1px solid var(--line); border-radius: 12px; background: #fff; color: var(--ink);
  transition: .15s ease;
}
a.lesson-item:hover { border-color: var(--mint); background: #fbfefc; color: var(--ink); }
.lesson-item.is-active { border-color: var(--green); background: var(--green-050); }
.lesson-item.is-locked { opacity: .72; background: #fafbfa; }
.lesson-item.is-watched .lesson-icon { color: var(--green); }
.lesson-item.is-static { cursor: default; }
.lesson-index {
  width: 30px; height: 30px; flex: 0 0 auto; border-radius: 9px; display: grid; place-items: center;
  background: var(--green-050); color: var(--green-700); font-weight: 800; font-size: .88rem;
}
.lesson-main { display: flex; flex-direction: column; min-width: 0; flex: 1; }
.lesson-title { font-weight: 700; font-size: .97rem; }
.lesson-sub { font-size: .8rem; color: var(--muted); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.lesson-icon { color: var(--muted); font-size: .9rem; }
.lesson-list.compact .lesson-item { padding: 9px 11px; }
.lesson-page { padding-top: 26px; }
.lesson-layout { display: grid; grid-template-columns: 1.7fr .8fr; gap: 22px; align-items: start; }
.lesson-h1 { font-size: 1.45rem; }
.lesson-nav { display: flex; justify-content: space-between; gap: 10px; flex-wrap: wrap; margin-top: 16px; }

/* ---------- \u0627\u0644\u0641\u064A\u062F\u064A\u0648 ---------- */
.player { position: relative; background: #071a10; border-radius: var(--radius); overflow: hidden; margin-bottom: 18px; aspect-ratio: 16 / 9; }
.player video, .player iframe { width: 100%; height: 100%; display: block; border: 0; background: #071a10; }
.player-empty { display: grid; place-items: center; aspect-ratio: 16 / 9; color: rgba(255, 255, 255, .7); }

/* ---------- \u0627\u0644\u0641\u0648\u0631\u0645 ---------- */
.stack { display: flex; flex-direction: column; gap: 14px; }
.field { display: flex; flex-direction: column; gap: 6px; }
.field > span { font-weight: 700; font-size: .92rem; }
.field-row { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
input, select, textarea {
  font: inherit; color: var(--ink); background: #fff;
  border: 1px solid var(--line); border-radius: 12px; padding: 11px 13px; width: 100%;
  transition: .15s ease;
}
input:focus, select:focus, textarea:focus { outline: none; border-color: var(--green); box-shadow: 0 0 0 3px rgba(14, 122, 69, .12); }
textarea { resize: vertical; min-height: 90px; }
.check { display: flex; align-items: center; gap: 8px; font-size: .94rem; }
.check input { width: auto; }
.file-input { padding: 9px; background: #fbfdfb; }

/* ---------- \u0627\u0644\u062A\u0642\u062F\u0645 ---------- */
.progress { height: 8px; background: #eef2f0; border-radius: 999px; overflow: hidden; margin: 6px 0; }
.progress-bar { height: 100%; width: 0; background: linear-gradient(90deg, var(--green), #2fbf74); border-radius: 999px; transition: width .2s ease; }

/* ---------- \u0627\u0644\u062F\u062E\u0648\u0644 ---------- */
.auth-wrap { display: grid; place-items: center; padding: 44px 20px; }
.auth-card { background: #fff; border: 1px solid var(--line); border-radius: 20px; padding: 28px; width: 100%; max-width: 430px; box-shadow: var(--shadow); }
.auth-card h1 { font-size: 1.5rem; }
.auth-alt { text-align: center; margin: 16px 0 0; font-size: .92rem; color: var(--muted); }

/* ---------- \u0627\u0644\u062C\u062F\u0627\u0648\u0644 ---------- */
.table-wrap { overflow-x: auto; }
.table { width: 100%; border-collapse: collapse; font-size: .94rem; }
.table th, .table td { text-align: start; padding: 11px 12px; border-bottom: 1px solid var(--line); vertical-align: top; }
.table th { background: #fbfdfb; font-size: .84rem; color: var(--muted); font-weight: 700; white-space: nowrap; }
.table tr:last-child td { border-bottom: 0; }
.row-actions { display: flex; gap: 6px; flex-wrap: wrap; }
.tabs { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 14px; }
.tab { padding: 7px 14px; border-radius: 999px; border: 1px solid var(--line); background: #fff; color: var(--muted); font-size: .9rem; font-weight: 700; }
.tab.is-active { background: var(--green); border-color: var(--green); color: #fff; }

/* ---------- \u0627\u0644\u0644\u0648\u062D\u0629 ---------- */
.admin-wrap { padding-top: 26px; }
.admin-head { display: flex; align-items: center; justify-content: space-between; gap: 16px; flex-wrap: wrap; margin-bottom: 20px; }
.admin-head h1 { margin: 0 0 4px; font-size: 1.6rem; }
.admin-layout { display: grid; grid-template-columns: 230px 1fr; gap: 22px; align-items: start; }
.admin-side { background: #fff; border: 1px solid var(--line); border-radius: var(--radius); padding: 10px; box-shadow: var(--shadow-sm); position: sticky; top: 88px; }
.side-link { display: block; padding: 11px 14px; border-radius: 10px; color: var(--ink); font-weight: 500; font-size: .95rem; }
.side-link:hover { background: var(--green-050); color: var(--green-700); }
.side-link.is-active { background: var(--green); color: #fff; font-weight: 700; }
.stat-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 14px; margin-bottom: 18px; }
.stat { background: #fff; border: 1px solid var(--line); border-radius: 14px; padding: 16px 18px; box-shadow: var(--shadow-sm); }
.stat span { display: block; color: var(--muted); font-size: .86rem; }
.stat strong { font-size: 1.8rem; color: var(--green-700); line-height: 1.3; }
.stat-warn { background: var(--warn-bg); border-color: #f2dfbd; }
.stat-warn strong { color: var(--warn); }
.quick-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 12px; }
.quick { display: flex; flex-direction: column; gap: 2px; border: 1px solid var(--line); border-radius: 12px; padding: 14px; color: var(--ink); background: #fbfdfb; }
.quick:hover { border-color: var(--mint); background: var(--green-050); color: var(--ink); }
.quick span { font-size: .84rem; color: var(--muted); }
.kv { display: flex; justify-content: space-between; gap: 14px; padding: 10px 0; border-bottom: 1px dashed var(--line); }
.kv:last-of-type { border-bottom: 0; }
.kv span { color: var(--muted); }

/* ---------- \u062A\u0646\u0628\u064A\u0647\u0627\u062A ---------- */
.alert { border-radius: 12px; padding: 11px 15px; margin-bottom: 16px; font-size: .94rem; border: 1px solid transparent; }
.alert-ok { background: var(--ok-bg); color: #085c33; border-color: #bfe6cd; }
.alert-err { background: var(--err-bg); color: var(--err); border-color: #f3cfcc; }
.alert-warn { background: var(--warn-bg); color: var(--warn); border-color: #f2dfbd; }

/* ---------- \u0641\u0627\u0636\u064A ---------- */
.empty-state { background: #fff; border: 1px dashed var(--mint); border-radius: var(--radius); padding: 34px 22px; text-align: center; }
.empty-state h3 { margin-bottom: 6px; }
.empty-icon { font-size: 1.6rem; color: var(--green); margin-bottom: 8px; }

/* ---------- \u0634\u0631\u064A\u0637 \u0627\u0644\u062F\u0639\u0648\u0629 ---------- */
.cta-band { background: linear-gradient(140deg, var(--green-900), var(--green-700)); color: #fff; padding: 40px 0; margin-top: 10px; }
.cta-inner { display: flex; align-items: center; justify-content: space-between; gap: 20px; flex-wrap: wrap; }
.cta-inner h2 { color: #fff; margin-bottom: 4px; }
.cta-inner p { color: rgba(255, 255, 255, .85); margin: 0; }
.cta-inner .btn { background: #fff; color: var(--green-700); border-color: #fff; }
.cta-inner .btn:hover { background: #eafaf1; }

/* ---------- \u0627\u0644\u0641\u0648\u062A\u0631 ---------- */
.site-footer { background: var(--green-900); color: rgba(255, 255, 255, .82); padding: 34px 0 18px; margin-top: 30px; }
.footer-inner { display: grid; grid-template-columns: 1.3fr 1fr auto; gap: 24px; align-items: center; }
.footer-brand { display: flex; gap: 12px; align-items: flex-start; }
.footer-brand strong { color: #fff; font-size: 1.05rem; }
.footer-brand p { margin: 2px 0 0; font-size: .88rem; color: rgba(255, 255, 255, .7); }
.footer-links { display: flex; gap: 16px; flex-wrap: wrap; }
.footer-links a { color: rgba(255, 255, 255, .85); font-size: .92rem; }
.footer-links a:hover { color: #fff; }
.footer-bottom { border-top: 1px solid rgba(255, 255, 255, .14); margin-top: 24px; padding-top: 14px; font-size: .84rem; color: rgba(255, 255, 255, .6); }

/* ---------- \u0645\u0648\u0628\u0627\u064A\u0644 ---------- */
@media (max-width: 900px) {
  .hero-inner { grid-template-columns: 1fr; }
  .course-layout, .lesson-layout { grid-template-columns: 1fr; }
  .course-side { position: static; }
  .admin-layout { grid-template-columns: 1fr; }
  .admin-side { position: static; display: flex; gap: 6px; overflow-x: auto; }
  .side-link { white-space: nowrap; }
  .footer-inner { grid-template-columns: 1fr; text-align: start; }
  .field-row { grid-template-columns: 1fr; }
}
@media (max-width: 620px) {
  .header-inner { gap: 10px; }
  .nav { order: 3; width: 100%; overflow-x: auto; padding-bottom: 6px; }
  .header-actions { margin-inline-start: auto; }
  .hero { padding: 36px 0 40px; }
  .section { padding: 24px 20px; }
  .panel { padding: 16px; }
}
`,He=`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64" width="64" height="64">
  <rect width="64" height="64" rx="16" fill="#0e7a45"/>
  <text x="32" y="45" font-family="Tajawal, Segoe UI, Tahoma, sans-serif" font-size="36" font-weight="700" fill="#ffffff" text-anchor="middle">\u0645</text>
</svg>
`;var Qe={"content-type":"text/html; charset=utf-8","x-content-type-options":"nosniff","cache-control":"no-store"};function b(t,e=200,n={}){return new Response(t,{status:e,headers:{...Qe,...n}})}function f(t,e){let n={location:t,"cache-control":"no-store"};return e&&(n["set-cookie"]=e),new Response(null,{status:303,headers:n})}async function R(t){let e={};try{let n=await t.formData();for(let[a,i]of n.entries())typeof i=="string"&&(e[a]=i)}catch{}return e}function et(t){let e=t.headers.get("Origin")||t.headers.get("Referer");if(!e)return!0;try{return new URL(e).host===new URL(t.url).host}catch{return!1}}function j(t,e){let n=String(t||"");return!n.startsWith("/")||n.startsWith("//")?e:n}function w(t){let e=parseInt(String(t||""),10);return Number.isFinite(e)?e:0}var A={ar:"",en:"",at:0};async function tt(t){if(A.ar&&Date.now()-A.at<6e4){X(A.ar,A.en);return}let e=await se(t,"site_name_ar",t.SITE_NAME||"\u0627\u0644\u0645\u0647\u0646\u062F\u0633"),n=await se(t,"site_name_en",t.SITE_NAME_EN||"The Engineer");A={ar:e,en:n,at:Date.now()},X(e,n)}var We=!1;async function at(t){if(We)return{ok:!0};let e=await Pe(t);return e.ok&&(We=!0),e}async function oe(t,e,n){return h(t,"SELECT * FROM enrollments WHERE user_id = ? AND course_id = ?",e,n)}async function nt(t,e,n){if(!e)return!1;if(e.role==="admin")return!0;let a=await oe(t,e.id,n);return!!(a&&a.status==="approved")}function k(t,e){if(e)return null;let n=new URL(t.url).pathname;return f("/login?next="+encodeURIComponent(n))}function rt(t,e){if(e&&e.role==="admin")return null;if(!e){let n=new URL(t.url).pathname;return f("/login?next="+encodeURIComponent(n))}return b(T(e,{code:403,message:"\u0627\u0644\u0635\u0641\u062D\u0629 \u062F\u064A \u0644\u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629 \u0628\u0633."}),403)}function st(){return b(`<!doctype html>
<html lang="ar" dir="rtl"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>\u062E\u0637\u0648\u0629 \u0623\u062E\u064A\u0631\u0629 \u2014 \u0625\u0639\u062F\u0627\u062F \u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629</title>
<link rel="stylesheet" href="/style.css"></head>
<body><main class="site-main"><section class="auth-wrap"><div class="auth-card">
<h1>\u062E\u0637\u0648\u0629 \u0623\u062E\u064A\u0631\u0629 \u0642\u0628\u0644 \u0627\u0644\u062A\u0634\u063A\u064A\u0644</h1>
<p class="muted">\u0627\u0644\u0645\u0648\u0642\u0639 \u0634\u063A\u0627\u0644\u060C \u0628\u0633 \u0644\u0633\u0647 \u0645\u0641\u064A\u0634 \u062D\u0633\u0627\u0628 \u0644\u0635\u0627\u062D\u0628 \u0627\u0644\u0645\u0646\u0635\u0629. \u0636\u064A\u0641 \u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F \u0645\u0646 \u0644\u0648\u062D\u0629 Cloudflare \u0646\u0641\u0633\u0647\u0627\u060C \u0645\u0646 \u063A\u064A\u0631 \u0623\u064A Terminal:</p>
<ol style="line-height:1.9">
<li>\u0627\u0641\u062A\u062D <b>Workers &amp; Pages</b> \u062B\u0645 \u0627\u0633\u0645 \u0627\u0644\u0640 Worker \u062B\u0645 <b>Settings</b>.</li>
<li>\u0627\u062E\u062A\u0627\u0631 <b>Variables and Secrets</b> \u062B\u0645 <b>Add</b> \u062B\u0645 <b>Secret</b>.</li>
<li>\u0627\u0644\u0627\u0633\u0645: <code dir="ltr">ADMIN_PASSWORD</code> \u0648\u0627\u0644\u0642\u064A\u0645\u0629 \u0628\u0627\u0633\u0648\u0631\u062F \u0668 \u062D\u0631\u0648\u0641 \u0623\u0648 \u0623\u0643\u062A\u0631\u060C \u062B\u0645 <b>Save</b> \u062B\u0645 <b>Deploy</b>.</li>
</ol>
<p class="muted">\u0628\u0639\u062F \u0643\u062F\u0647 \u0627\u0639\u0645\u0644 \u062A\u062D\u062F\u064A\u062B \u0644\u0644\u0635\u0641\u062D\u0629 \u062F\u064A\u060C \u0648\u0627\u062F\u062E\u0644 \u0645\u0646 <code dir="ltr">/login</code> \u0628\u0627\u0644\u0625\u064A\u0645\u064A\u0644 <code dir="ltr">admin@theengineer.local</code> \u0648\u0627\u0644\u0628\u0627\u0633\u0648\u0631\u062F \u0627\u0644\u0644\u064A \u0627\u062E\u062A\u0631\u062A\u0647.</p>
<p class="muted small">\u0639\u0627\u064A\u0632 \u0625\u064A\u0645\u064A\u0644 \u062A\u0627\u0646\u064A\u061F \u0636\u064A\u0641 \u0645\u062A\u063A\u064A\u0631 <code dir="ltr">ADMIN_EMAIL</code> \u0628\u0646\u0641\u0633 \u0627\u0644\u0637\u0631\u064A\u0642\u0629 \u0642\u0628\u0644 \u0623\u0648\u0644 \u062A\u0634\u063A\u064A\u0644. \u0648\u0644\u0648 \u0628\u062A\u0633\u062A\u062E\u062F\u0645 Wrangler \u0645\u0646 Terminal\u060C \u0627\u0644\u0628\u062F\u064A\u0644 \u0647\u0648 <code dir="ltr">npx wrangler secret put ADMIN_PASSWORD</code>.</p>
</div></section></main></body></html>`,200)}async function it(t,e,n,a,i,s){let l=n.searchParams.get("ok")||"",c=n.searchParams.get("err")||"",u=n.searchParams.get("next")||"",m;if(i==="GET"&&a==="/"){let r=await v(e,`SELECT c.*, (SELECT COUNT(*) FROM lessons l WHERE l.course_id = c.id) AS lesson_count
      FROM courses c WHERE c.published = 1 ORDER BY c.created_at DESC LIMIT 6`),d={courses:(await h(e,"SELECT COUNT(*) AS n FROM courses WHERE published = 1")).n,lessons:(await h(e,"SELECT COUNT(*) AS n FROM lessons")).n,students:(await h(e,"SELECT COUNT(*) AS n FROM users WHERE role <> 'admin'")).n},p=await v(e,`SELECT t.*, u.name AS author_name,
        (SELECT COUNT(*) FROM replies r WHERE r.thread_id = t.id) AS reply_count
      FROM threads t JOIN users u ON u.id = t.user_id ORDER BY t.created_at DESC LIMIT 4`);return b(Ee(s,{courses:r,stats:d,threads:p}))}if(i==="GET"&&a==="/courses"){let r=await v(e,`SELECT c.*, (SELECT COUNT(*) FROM lessons l WHERE l.course_id = c.id) AS lesson_count
      FROM courses c WHERE c.published = 1 ORDER BY c.created_at DESC`);return b(ve(s,{courses:r}))}if((m=a.match(/^\/courses\/(\d+)$/))&&i==="GET"){let r=await h(e,"SELECT * FROM courses WHERE id = ?",w(m[1]));if(!r)return b(T(s,{code:404,message:"\u0627\u0644\u0643\u0648\u0631\u0633 \u062F\u0647 \u0645\u0634 \u0645\u0648\u062C\u0648\u062F."}),404);let d=await v(e,"SELECT * FROM lessons WHERE course_id = ? ORDER BY position, id",r.id),p=s?await oe(e,s.id,r.id):null;return b(we(s,{course:r,lessons:d,enrollment:p,ok:l,err:c}))}if((m=a.match(/^\/courses\/(\d+)\/enroll$/))&&i==="POST"){let r=k(t,s);if(r)return r;let d=w(m[1]);if(!await h(e,"SELECT * FROM courses WHERE id = ?",d))return b(T(s,{code:404,message:"\u0627\u0644\u0643\u0648\u0631\u0633 \u062F\u0647 \u0645\u0634 \u0645\u0648\u062C\u0648\u062F."}),404);let g=await R(t),E=String(g.note||"").trim().slice(0,300),x=new Date().toISOString(),L=await oe(e,s.id,d);if(L){if(L.status==="pending"||L.status==="approved")return f(`/courses/${d}?err=already`);await y(e,"UPDATE enrollments SET status = ?, note = ?, created_at = ?, decided_at = NULL, decided_by = NULL WHERE id = ?","pending",E,x,L.id)}else await S(e,"INSERT INTO enrollments(user_id, course_id, status, note, created_at) VALUES(?,?,?,?,?)",s.id,d,"pending",E,x);return f(`/courses/${d}?ok=enroll`)}if((m=a.match(/^\/lessons\/(\d+)$/))&&i==="GET"){let r=await h(e,"SELECT * FROM lessons WHERE id = ?",w(m[1]));if(!r)return b(T(s,{code:404,message:"\u0627\u0644\u062F\u0631\u0633 \u062F\u0647 \u0645\u0634 \u0645\u0648\u062C\u0648\u062F."}),404);let d=await h(e,"SELECT * FROM courses WHERE id = ?",r.course_id);if(!d)return b(T(s,{code:404,message:"\u0627\u0644\u0643\u0648\u0631\u0633 \u0628\u062A\u0627\u0639 \u0627\u0644\u062F\u0631\u0633 \u062F\u0647 \u0645\u0634 \u0645\u0648\u062C\u0648\u062F."}),404);if(!(r.is_free===1||await nt(e,s,d.id)))return f(s?`/courses/${d.id}?err=locked`:"/login?next="+encodeURIComponent(a));s&&await y(e,"INSERT INTO lesson_views(user_id, lesson_id, created_at) VALUES(?,?,?) ON CONFLICT(user_id, lesson_id) DO UPDATE SET created_at = excluded.created_at",s.id,r.id,new Date().toISOString());let g=await v(e,`SELECT l.*, (SELECT COUNT(*) FROM lesson_views v WHERE v.lesson_id = l.id AND v.user_id = ?) AS watched
      FROM lessons l WHERE l.course_id = ? ORDER BY l.position, l.id`,s?s.id:-1,d.id),E=g.findIndex(x=>x.id===r.id);return b(xe(s,{lesson:r,course:d,lessons:g,next:E>=0&&g[E+1]||null,prev:E>0?g[E-1]:null}))}if(i==="GET"&&(a==="/login"||a==="/register"))return s?f("/my-courses"):b(Te(s,{mode:a==="/login"?"login":"register",next:u,ok:l,err:c}));if(i==="POST"&&a==="/register"){let r=await R(t),d=String(r.name||"").trim().slice(0,80),p=String(r.email||"").trim().toLowerCase(),g=String(r.phone||"").trim().slice(0,30),E=String(r.password||""),x=`/register?next=${encodeURIComponent(j(r.next,""))}`;if(!d||d.length<2)return f(x+"&err=bad_request");if(!/^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(p))return f(x+"&err=bad_email");if(E.length<6)return f(x+"&err=short_password");if(await h(e,"SELECT id FROM users WHERE email = ?",p))return f(x+"&err=email_taken");let L=await S(e,"INSERT INTO users(name, email, phone, password_hash, role, created_at) VALUES(?,?,?,?,?,?)",d,p,g,await z(E),"student",new Date().toISOString()),Be=await W(e,L),de=j(r.next,"/my-courses");return f(de+(de.includes("?")?"&":"?")+"ok=registered",B(Be))}if(i==="POST"&&a==="/login"){let r=await R(t),d=String(r.email||"").trim().toLowerCase(),p=String(r.password||""),g=await h(e,"SELECT * FROM users WHERE email = ?",d);if(!g||!await H(p,g.password_hash))return f("/login?err=bad_login&next="+encodeURIComponent(j(r.next,"")));let E=await W(e,g.id),x=g.role==="admin"?"/admin":"/my-courses";return f(j(r.next,x),B(E))}if(i==="POST"&&a==="/logout")return await te(e,ee(t)),f("/",Q());if(i==="GET"&&a==="/my-courses"){let r=k(t,s);if(r)return r;let d=await v(e,`SELECT c.*,
        (SELECT COUNT(*) FROM lessons l WHERE l.course_id = c.id) AS lesson_count,
        (SELECT COUNT(*) FROM lesson_views v JOIN lessons l2 ON l2.id = v.lesson_id WHERE l2.course_id = c.id AND v.user_id = ?) AS watched_count
      FROM courses c JOIN enrollments e ON e.course_id = c.id
      WHERE e.user_id = ? AND e.status = 'approved' ORDER BY c.created_at DESC`,s.id,s.id),p=await v(e,`SELECT e.status, e.created_at, c.title, c.id AS course_id
      FROM enrollments e JOIN courses c ON c.id = e.course_id
      WHERE e.user_id = ? AND e.status <> 'approved' ORDER BY e.created_at DESC`,s.id),g={courses:d.length,watched:d.reduce((E,x)=>E+Number(x.watched_count||0),0)};return b(ye(s,{approved:d,pending:p,stats:g}))}if(i==="GET"&&a==="/forum"){let r=await v(e,`SELECT t.*, u.name AS author_name, c.title AS course_title,
        (SELECT COUNT(*) FROM replies r WHERE r.thread_id = t.id) AS reply_count
      FROM threads t JOIN users u ON u.id = t.user_id LEFT JOIN courses c ON c.id = t.course_id
      ORDER BY t.created_at DESC LIMIT 100`);return b($e(s,{threads:r,ok:l,err:c}))}if(i==="GET"&&a==="/forum/new"){let r=k(t,s);if(r)return r;let d=await v(e,"SELECT id, title FROM courses WHERE published = 1 ORDER BY created_at DESC");return b(_e(s,{courses:d,courseId:n.searchParams.get("course"),err:c}))}if(i==="POST"&&a==="/forum/new"){let r=k(t,s);if(r)return r;let d=await R(t),p=String(d.title||"").trim().slice(0,140),g=String(d.body||"").trim().slice(0,4e3),E=d.course_id?w(d.course_id):null;if(!p||!g)return f("/forum/new?err=bad_request");let x=await S(e,"INSERT INTO threads(user_id, course_id, title, body, created_at) VALUES(?,?,?,?,?)",s.id,E,p,g,new Date().toISOString());return f(`/forum/${x}?ok=thread`)}if((m=a.match(/^\/forum\/(\d+)$/))&&i==="GET"){let r=await h(e,`SELECT t.*, u.name AS author_name, u.role AS author_role, c.title AS course_title
      FROM threads t JOIN users u ON u.id = t.user_id LEFT JOIN courses c ON c.id = t.course_id WHERE t.id = ?`,w(m[1]));if(!r)return b(T(s,{code:404,message:"\u0627\u0644\u0645\u0648\u0636\u0648\u0639 \u062F\u0647 \u0645\u0634 \u0645\u0648\u062C\u0648\u062F."}),404);let d=await v(e,`SELECT r.*, u.name AS author_name, u.role AS author_role
      FROM replies r JOIN users u ON u.id = r.user_id WHERE r.thread_id = ? ORDER BY r.created_at`,r.id);return b(Se(s,{thread:r,replies:d,ok:l,err:c}))}if((m=a.match(/^\/forum\/(\d+)\/reply$/))&&i==="POST"){let r=k(t,s);if(r)return r;let d=w(m[1]);if(!await h(e,"SELECT id FROM threads WHERE id = ?",d))return b(T(s,{code:404,message:"\u0627\u0644\u0645\u0648\u0636\u0648\u0639 \u062F\u0647 \u0645\u0634 \u0645\u0648\u062C\u0648\u062F."}),404);let g=await R(t),E=String(g.body||"").trim().slice(0,4e3);return E?(await S(e,"INSERT INTO replies(thread_id, user_id, body, created_at) VALUES(?,?,?,?)",d,s.id,E,new Date().toISOString()),f(`/forum/${d}?ok=reply`)):f(`/forum/${d}?err=bad_request`)}if((m=a.match(/^\/forum\/(\d+)\/delete$/))&&i==="POST"){let r=k(t,s);if(r)return r;let d=await h(e,"SELECT * FROM threads WHERE id = ?",w(m[1]));return d?s.role!=="admin"&&s.id!==d.user_id?f(`/forum/${d.id}?err=forbidden`):(await y(e,"DELETE FROM threads WHERE id = ?",d.id),f("/forum?ok=thread_deleted")):f("/forum")}if((m=a.match(/^\/forum\/replies\/(\d+)\/delete$/))&&i==="POST"){let r=k(t,s);if(r)return r;let d=await h(e,"SELECT * FROM replies WHERE id = ?",w(m[1]));return d?s.role!=="admin"&&s.id!==d.user_id?f(`/forum/${d.thread_id}?err=forbidden`):(await y(e,"DELETE FROM replies WHERE id = ?",d.id),f(`/forum/${d.thread_id}?ok=reply_deleted`)):f("/forum")}if(a==="/admin"||a.startsWith("/admin/")){let r=rt(t,s);if(r)return r}if(i==="GET"&&a==="/admin"){let r={students:(await h(e,"SELECT COUNT(*) AS n FROM users WHERE role <> 'admin'")).n,courses:(await h(e,"SELECT COUNT(*) AS n FROM courses")).n,lessons:(await h(e,"SELECT COUNT(*) AS n FROM lessons")).n,pending:(await h(e,"SELECT COUNT(*) AS n FROM enrollments WHERE status = 'pending'")).n},d=await v(e,`SELECT e.*, u.name AS student_name, u.email AS student_email, c.title AS course_title
      FROM enrollments e JOIN users u ON u.id = e.user_id JOIN courses c ON c.id = e.course_id
      WHERE e.status = 'pending' ORDER BY e.created_at DESC LIMIT 20`);return b(Re(s,{stats:r,pending:d,ok:l,err:c}))}if(i==="GET"&&a==="/admin/courses"){let r=await v(e,`SELECT c.*, (SELECT COUNT(*) FROM lessons l WHERE l.course_id = c.id) AS lesson_count
      FROM courses c ORDER BY c.created_at DESC`);return b(Ne(s,{courses:r,ok:l,err:c}))}if(i==="GET"&&a==="/admin/courses/new")return b(J(s,{ok:l,err:c}));if(i==="POST"&&a==="/admin/courses"){let r=await R(t),d=String(r.title||"").trim().slice(0,120);if(!d)return f("/admin/courses/new?err=bad_request");let p=await S(e,"INSERT INTO courses(title, summary, description, price, cover_url, published, created_at) VALUES(?,?,?,?,?,?,?)",d,String(r.summary||"").trim().slice(0,180),String(r.description||"").trim().slice(0,6e3),Math.max(0,w(r.price)),String(r.cover_url||"").trim().slice(0,500),r.published?1:0,new Date().toISOString());return f(`/admin/courses/${p}?ok=course_created`)}if((m=a.match(/^\/admin\/courses\/(\d+)\/edit$/))&&i==="GET"){let r=await h(e,"SELECT * FROM courses WHERE id = ?",w(m[1]));return r?b(J(s,{course:r,ok:l,err:c})):b(T(s,{code:404,message:"\u0627\u0644\u0643\u0648\u0631\u0633 \u062F\u0647 \u0645\u0634 \u0645\u0648\u062C\u0648\u062F."}),404)}if((m=a.match(/^\/admin\/courses\/(\d+)$/))&&i==="GET"){let r=await h(e,"SELECT * FROM courses WHERE id = ?",w(m[1]));if(!r)return b(T(s,{code:404,message:"\u0627\u0644\u0643\u0648\u0631\u0633 \u062F\u0647 \u0645\u0634 \u0645\u0648\u062C\u0648\u062F."}),404);let d=await v(e,"SELECT * FROM lessons WHERE course_id = ? ORDER BY position, id",r.id),p=d.length?Math.max(...d.map(g=>Number(g.position)||0))+1:1;return b(Oe(s,{course:r,lessons:d,ok:l,err:c,nextPosition:p}))}if((m=a.match(/^\/admin\/courses\/(\d+)$/))&&i==="POST"){let r=w(m[1]);if(!await h(e,"SELECT * FROM courses WHERE id = ?",r))return b(T(s,{code:404,message:"\u0627\u0644\u0643\u0648\u0631\u0633 \u062F\u0647 \u0645\u0634 \u0645\u0648\u062C\u0648\u062F."}),404);let p=await R(t),g=String(p.title||"").trim().slice(0,120);return g?(await y(e,"UPDATE courses SET title = ?, summary = ?, description = ?, price = ?, cover_url = ?, published = ? WHERE id = ?",g,String(p.summary||"").trim().slice(0,180),String(p.description||"").trim().slice(0,6e3),Math.max(0,w(p.price)),String(p.cover_url||"").trim().slice(0,500),p.published?1:0,r),f(`/admin/courses/${r}?ok=course_updated`)):f(`/admin/courses/${r}/edit?err=bad_request`)}if((m=a.match(/^\/admin\/courses\/(\d+)\/delete$/))&&i==="POST")return await y(e,"DELETE FROM courses WHERE id = ?",w(m[1])),f("/admin/courses?ok=course_deleted");if((m=a.match(/^\/admin\/courses\/(\d+)\/lessons$/))&&i==="POST"){let r=w(m[1]);if(!await h(e,"SELECT id FROM courses WHERE id = ?",r))return b(T(s,{code:404,message:"\u0627\u0644\u0643\u0648\u0631\u0633 \u062F\u0647 \u0645\u0634 \u0645\u0648\u062C\u0648\u062F."}),404);let p=await R(t),g=String(p.title||"").trim().slice(0,140);return g?(await S(e,"INSERT INTO lessons(course_id, title, description, video_url, is_free, position, created_at) VALUES(?,?,?,?,?,?,?)",r,g,String(p.description||"").trim().slice(0,2e3),String(p.video_url||"").trim().slice(0,600),p.is_free?1:0,w(p.position)||0,new Date().toISOString()),f(`/admin/courses/${r}?ok=lesson_added`)):f(`/admin/courses/${r}?err=bad_request`)}if((m=a.match(/^\/admin\/lessons\/(\d+)\/delete$/))&&i==="POST"){let r=await h(e,"SELECT * FROM lessons WHERE id = ?",w(m[1]));return r?(await y(e,"DELETE FROM lessons WHERE id = ?",r.id),f(`/admin/courses/${r.course_id}?ok=lesson_deleted`)):f("/admin/courses")}if(i==="GET"&&a==="/admin/enrollments"){let r=n.searchParams.get("status"),d=["pending","approved","rejected","all"].includes(r)?r:"pending",p=d==="all"?await v(e,`SELECT e.*, u.name AS student_name, u.email AS student_email, c.title AS course_title
          FROM enrollments e JOIN users u ON u.id = e.user_id JOIN courses c ON c.id = e.course_id
          ORDER BY e.created_at DESC LIMIT 300`):await v(e,`SELECT e.*, u.name AS student_name, u.email AS student_email, c.title AS course_title
          FROM enrollments e JOIN users u ON u.id = e.user_id JOIN courses c ON c.id = e.course_id
          WHERE e.status = ? ORDER BY e.created_at DESC LIMIT 300`,d);return b(ke(s,{rows:p,filter:d,ok:l,err:c}))}if((m=a.match(/^\/admin\/enrollments\/(\d+)\/(approve|reject)$/))&&i==="POST"){let r=await h(e,"SELECT * FROM enrollments WHERE id = ?",w(m[1]));return r?(await y(e,"UPDATE enrollments SET status = ?, decided_at = ?, decided_by = ? WHERE id = ?",m[2]==="approve"?"approved":"rejected",new Date().toISOString(),s.id,r.id),f(`/admin/enrollments?ok=${m[2]==="approve"?"approved":"rejected"}`)):f("/admin/enrollments")}if(i==="GET"&&a==="/admin/users"){let r=await v(e,`SELECT u.*, (SELECT COUNT(*) FROM enrollments e WHERE e.user_id = u.id AND e.status = 'approved') AS active_courses
      FROM users u ORDER BY u.created_at DESC LIMIT 500`);return b(Le(s,{rows:r}))}if(i==="GET"&&a==="/admin/account")return b(Ce(s,{ok:l,err:c}));if(i==="POST"&&a==="/admin/account/site"){let r=await R(t),d=String(r.site_name_ar||"").trim().slice(0,40),p=String(r.site_name_en||"").trim().slice(0,40);return!d||!p?f("/admin/account?err=bad_request"):(await ie(e,"site_name_ar",d),await ie(e,"site_name_en",p),A={ar:"",en:"",at:0},f("/admin/account?ok=site_name"))}if(i==="POST"&&a==="/admin/account/password"){let r=await R(t),d=String(r.current||""),p=String(r.password||""),g=String(r.confirm||""),E=await h(e,"SELECT * FROM users WHERE id = ?",s.id);return await H(d,E.password_hash)?p.length<8?f("/admin/account?err=short_password"):p!==g?f("/admin/account?err=password_mismatch"):(await y(e,"UPDATE users SET password_hash = ? WHERE id = ?",await z(p),s.id),f("/admin/account?ok=password")):f("/admin/account?err=wrong_password")}if(i==="GET"&&a==="/admin/backup"){let r=["users","courses","lessons","enrollments","threads","replies","lesson_views","settings"],d={};for(let E of r)d[E]=await v(e,"SELECT * FROM "+E);let p={app:"mohandes",version:1,exported_at:new Date().toISOString(),tables:d},g=new Date().toISOString().slice(0,10);return new Response(JSON.stringify(p,null,2),{status:200,headers:{"content-type":"application/json; charset=utf-8","content-disposition":`attachment; filename="the-engineer-backup-${g}.json"`,"cache-control":"no-store"}})}if(a==="/robots.txt"){let r=(e.SITE_URL||n.origin).replace(/\/$/,"");return new Response(`User-agent: *
Allow: /
Disallow: /admin
Disallow: /my-courses

Sitemap: ${r}/sitemap.xml
`,{headers:{"content-type":"text/plain; charset=utf-8"}})}if(a==="/sitemap.xml"){let r=(e.SITE_URL||n.origin).replace(/\/$/,""),d=await v(e,"SELECT id, created_at FROM courses WHERE published = 1"),p=await v(e,"SELECT id, created_at FROM threads ORDER BY created_at DESC LIMIT 200"),g=[`<url><loc>${r}/</loc></url>`,`<url><loc>${r}/courses</loc></url>`,`<url><loc>${r}/forum</loc></url>`,...d.map(E=>`<url><loc>${r}/courses/${E.id}</loc><lastmod>${String(E.created_at).slice(0,10)}</lastmod></url>`),...p.map(E=>`<url><loc>${r}/forum/${E.id}</loc><lastmod>${String(E.created_at).slice(0,10)}</lastmod></url>`)];return new Response(`<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
${g.join(`
`)}
</urlset>`,{headers:{"content-type":"application/xml; charset=utf-8"}})}return b(T(s,{code:404,message:"\u0627\u0644\u0644\u064A\u0646\u0643 \u0627\u0644\u0644\u064A \u0641\u062A\u062D\u062A\u0647 \u0645\u0634 \u0645\u0648\u062C\u0648\u062F."}),404)}var bt={async fetch(t,e){let n=new URL(t.url),a=n.pathname,i=t.method.toUpperCase();if(a==="/favicon.ico")return new Response(null,{status:204});if(i==="GET"&&a==="/style.css")return new Response(ze,{headers:{"content-type":"text/css; charset=utf-8","cache-control":"public, max-age=300"}});if(i==="GET"&&a==="/favicon.svg")return new Response(He,{headers:{"content-type":"image/svg+xml","cache-control":"public, max-age=3600"}});try{if(await Me(e),K(e.PBKDF2_ITERATIONS),!(await at(e)).ok)return st();await tt(e);let l=await Z(t,e);return i==="POST"&&!et(t)?b(T(l,{code:403,message:"\u0627\u0644\u0637\u0644\u0628 \u062F\u0647 \u062C\u0627\u064A \u0645\u0646 \u0645\u0635\u062F\u0631 \u063A\u0631\u064A\u0628 \u0648\u0627\u062A\u0631\u0641\u0636."}),403):await it(t,e,n,a,i,l)}catch(s){return console.error("[error]",i,a,s&&s.stack?s.stack:s),b(T(null,{code:500,message:"\u062D\u0635\u0644\u062A \u0645\u0634\u0643\u0644\u0629 \u0641\u064A \u0627\u0644\u0633\u064A\u0631\u0641\u0631. \u062C\u0631\u0628 \u062A\u0627\u0646\u064A."}),500)}}};export{bt as default};
