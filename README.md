<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Football Career - Debug</title>
<style>
:root{--bg:#0b1220;--panel:#111a2e;--accent:#00d47e;--text:#e8ecf1;--danger:#ff4757}
*{box-sizing:border-box;margin:0;padding:0;font-family:system-ui,sans-serif}
body{background:var(--bg);color:var(--text);min-height:100vh;padding:1rem}
#err{display:none;background:rgba(255,71,87,.15);border:2px solid var(--danger);color:var(--danger);padding:1rem;border-radius:8px;margin:1rem 0;font-family:monospace;font-size:.85rem;line-height:1.6;white-space:pre-wrap;overflow:auto;max-height:60vh}
#err h3{margin-bottom:.5rem;color:var(--danger)}
#game{opacity:1;transition:opacity .3s}
#game.hidden{opacity:0;pointer-events:none}
.btn{background:var(--accent);color:#051018;border:none;padding:.7rem 1.5rem;border-radius:8px;font-weight:700;font-size:1rem;cursor:pointer;margin:.5rem}
</style>
</head>
<body>
<div id="err"><h3>🚨 JavaScript Error Caught</h3><pre id="errMsg"></pre><button class="btn" onclick="location.reload()">🔄 Reload</button></div>
<div id="game"><!-- GAME INJECTED HERE --></div>

<script>
// Global error catcher
window.addEventListener('error', e => showErr(e.error || e.message + ' at ' + e.filename + ':' + e.lineno));
window.addEventListener('unhandledrejection', e => showErr(e.reason));

function showErr(err){
  const msg = err?.stack || err?.message || String(err);
  document.getElementById('errMsg').textContent = msg;
  document.getElementById('err').style.display = 'block';
  document.getElementById('game').classList.add('hidden');
  console.error(err);
}

// --- PASTE THE FULL GAME CODE BELOW THIS LINE ---
// (Everything from <!DOCTYPE html> to </html> of the game)
// But REMOVE the outer <html><head><body> tags — just the inner content

// FOR NOW: Minimal test to confirm rendering works
document.getElementById('game').innerHTML = `
  <div style="text-align:center;padding:2rem">
    <h1 style="color:var(--accent)">⚽ Football Career</h1>
    <p style="color:var(--muted);margin:1rem 0">Debug mode active — no errors caught yet.</p>
    <p style="font-size:.9rem">If you see this, the page structure works.<br>Now paste the full game code in the script section.</p>
    <button class="btn" onclick="testFeatures()">🧪 Test Browser Features</button>
    <div id="testResults" style="margin-top:1rem;text-align:left;font-size:.8rem;font-family:monospace"></div>
  </div>
`;

function testFeatures(){
  const r = [];
  r.push('localStorage: ' + (testLS() ? '✅' : '❌'));
  r.push('vibrate: ' + ('vibrate' in navigator ? '✅' : '❌'));
  r.push('AudioContext: ' + (window.AudioContext || window.webkitAudioContext ? '✅' : '❌'));
  r.push('matchMedia: ' + (window.matchMedia ? '✅' : '❌'));
  r.push('requestAnimationFrame: ' + (window.requestAnimationFrame ? '✅' : '❌'));
  r.push('UserAgent: ' + navigator.userAgent.slice(0,80));
  document.getElementById('testResults').textContent = r.join('\n');
}
function testLS(){try{localStorage.setItem('t','t');localStorage.removeItem('t');return true}catch(e){return false}}
</script>
</body>
</html>
