<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Football Career</title>
<style>
:root{
  --bg:#0b1220;--panel:#111a2e;--panel2:#0e1628;--accent:#00d47e;--accent2:#00b8d4;
  --text:#e8ecf1;--muted:#8b95a6;--warn:#ffb300;--danger:#ff4757;--card:#151f33;
  --border:#1e2d4a;--shadow:0 4px 24px rgba(0,0,0,.4);
}
*{box-sizing:border-box;margin:0;padding:0;font-family:'Inter',system-ui,sans-serif}
html,body{height:100%;background:var(--bg);color:var(--text);overflow:hidden}
body{display:flex;flex-direction:column}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
@keyframes pulse{0%,100%{transform:scale(1)}50%{transform:scale(1.03)}}
@keyframes slideUp{from{opacity:0;transform:translateY(20px)}to{opacity:1;transform:none}}
@keyframes shimmer{0%{background-position:-200% 0}100%{background-position:200% 0}}

.screen{display:none;flex-direction:column;height:100vh;animation:fadeIn .3s ease}
.screen.active{display:flex}
header{display:flex;align-items:center;justify-content:space-between;padding:.8rem 1rem;background:rgba(11,18,32,.95);backdrop-filter:blur(8px);border-bottom:1px solid var(--border);z-index:10}
header h1{font-size:1.1rem;font-weight:700;background:linear-gradient(90deg,var(--accent),var(--accent2));-webkit-background-clip:text;background-clip:text;color:transparent}
.header-right{display:flex;gap:.5rem;align-items:center}
.btn{background:var(--panel);border:1px solid var(--border);color:var(--text);padding:.5rem .9rem;border-radius:8px;cursor:pointer;font-size:.85rem;transition:.15s;display:flex;align-items:center;gap:.4rem}
.btn:hover{border-color:var(--accent);background:var(--panel2)}
.btn.primary{background:linear-gradient(135deg,var(--accent),#00a86b);border:none;color:#051018;font-weight:600}
.btn.primary:hover{filter:brightness(1.1);transform:translateY(-1px)}
.btn:disabled{opacity:.4;cursor:not-allowed}
.btn.icon{padding:.5rem}
.btn.small{padding:.35rem .6rem;font-size:.75rem}

main{flex:1;overflow:auto;padding:1rem;display:flex;flex-direction:column;gap:1rem}
.panel{background:var(--panel);border:1px solid var(--border);border-radius:12px;padding:1rem;box-shadow:var(--shadow)}
.panel h2{font-size:.95rem;font-weight:600;margin-bottom:.8rem;display:flex;align-items:center;gap:.5rem;color:var(--accent)}
.row{display:flex;gap:.75rem;flex-wrap:wrap}
.col{flex:1;min-width:160px}
.col.full{flex:1 1 100%}
label{display:block;font-size:.75rem;color:var(--muted);margin-bottom:.35rem}
select,input[type=range],input[type=text],input[type=number]{width:100%;background:var(--panel2);border:1px solid var(--border);color:var(--text);padding:.55rem .7rem;border-radius:8px;font-size:.9rem;outline:none}
select:focus,input:focus{border-color:var(--accent)}
input[type=range]{appearance:none;height:6px;border-radius:3px;background:var(--border);padding:0}
input[type=range]::-webkit-slider-thumb{appearance:none;width:18px;height:18px;border-radius:50%;background:var(--accent);cursor:pointer;box-shadow:0 0 0 3px var(--bg)}
input[type=range]::-moz-range-thumb{width:18px;height:18px;border-radius:50%;background:var(--accent);border:none;cursor:pointer}
.toggle{display:flex;align-items:center;gap:.6rem;cursor:pointer}
.toggle input{display:none}
.toggle span{position:relative;width:44px;height:24px;background:var(--border);border-radius:12px;transition:.2s}
.toggle span::after{content:'';position:absolute;top:2px;left:2px;width:20px;height:20px;background:#fff;border-radius:50%;transition:.2s;box-shadow:0 2px 4px rgba(0,0,0,.3)}
.toggle input:checked+span{background:var(--accent)}
.toggle input:checked+span::after{left:22px}

.card{background:var(--card);border:1px solid var(--border);border-radius:10px;padding:.85rem;transition:.2s}
.card:hover{border-color:var(--accent);transform:translateY(-2px)}
.card h3{font-size:.9rem;margin-bottom:.4rem;display:flex;justify-content:space-between;align-items:center}
.badge{font-size:.65rem;padding:.15rem .45rem;border-radius:20px;background:rgba(0,212,126,.15);color:var(--accent);font-weight:600}
.badge.warn{background:rgba(255,179,0,.15);color:var(--warn)}
.badge.danger{background:rgba(255,71,87,.15);color:var(--danger)}
.stat-row{display:flex;justify-content:space-between;font-size:.8rem;margin:.25rem 0}
.stat-row span:first-child{color:var(--muted)}
.stat-row span:last-child{font-weight:600}
.progress{height:6px;background:var(--border);border-radius:3px;overflow:hidden;margin:.4rem 0}
.progress>div{height:100%;background:linear-gradient(90deg,var(--accent),var(--accent2));border-radius:3px;transition:width .4s ease}
.grid{display:grid;gap:.75rem}
.grid-2{grid-template-columns:repeat(2,1fr)}
.grid-3{grid-template-columns:repeat(3,1fr)}
.grid-4{grid-template-columns:repeat(4,1fr)}
@media(max-width:700px){.grid-2,.grid-3,.grid-4{grid-template-columns:1fr}}

.match-view{display:flex;flex-direction:column;gap:1rem;height:100%}
.match-header{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:.5rem}
.team-row{display:flex;align-items:center;gap:.75rem}
.team-row .crest{width:48px;height:48px;border-radius:50%;background:var(--panel2);display:flex;align-items:center;justify-content:center;font-weight:800;font-size:1.1rem;color:var(--accent);border:2px solid var(--border);flex-shrink:0}
.team-info{display:flex;flex-direction:column}
.team-name{font-weight:700;font-size:1rem}
.team-score{font-size:1.5rem;font-weight:800;color:var(--accent)}
.vs{color:var(--muted);font-weight:600;padding:0 .5rem}
.match-time{font-size:.8rem;color:var(--muted);background:var(--panel2);padding:.25rem .6rem;border-radius:20px}
.commentary{flex:1;background:var(--card);border:1px solid var(--border);border-radius:10px;padding:.75rem;overflow-y:auto;max-height:300px;display:flex;flex-direction:column;gap:.5rem;font-size:.8rem;line-height:1.5}
.commentary-entry{padding:.4rem .6rem;border-radius:6px;animation:slideUp .3s ease}
.commentary-entry.normal{background:transparent}
.commentary-entry.highlight{background:rgba(0,212,126,.1);border-left:3px solid var(--accent)}
.commentary-entry.goal{background:rgba(255,179,0,.15);border-left:3px solid var(--warn)}
.commentary-entry.danger{background:rgba(255,71,87,.15);border-left:3px solid var(--danger)}
.commentary-time{color:var(--muted);font-size:.7rem;margin-right:.5rem}
.match-actions{display:flex;gap:.5rem;flex-wrap:wrap}
.tabs{display:flex;gap:.25rem;background:var(--panel2);padding:.25rem;border-radius:8px;border:1px solid var(--border)}
.tab{padding:.5rem 1rem;border-radius:6px;cursor:pointer;font-size:.8rem;font-weight:500;color:var(--muted);transition:.15s;white-space:nowrap}
.tab.active{background:var(--accent);color:#051018}
.tab:not(.active):hover{color:var(--text)}
.tab-content{display:none}
.tab-content.active{display:block;animation:fadeIn .25s ease
