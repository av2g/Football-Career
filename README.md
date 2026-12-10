<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Football Career</title>
<style>
:root{--bg:#0b1220;--panel:#111a2e;--panel2:#0e1628;--accent:#00d47e;--accent2:#00b8d4;--text:#e8ecf1;--muted:#8b95a6;--warn:#ffb300;--danger:#ff4757;--card:#151f33;--border:#1e2d4a;--shadow:0 4px 24px rgba(0,0,0,.4)}
*{box-sizing:border-box;margin:0;padding:0;font-family:system-ui,sans-serif}
html,body{height:100%;background:var(--bg);color:var(--text);overflow:hidden}
body{display:flex;flex-direction:column}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
@keyframes pulse{0%,100%{transform:scale(1)}50%{transform:scale(1.03)}}
@keyframes slideUp{from{opacity:0;transform:translateY(20px)}to{opacity:1;transform:none}}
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
.tab-content.active{display:block;animation:fadeIn .25s ease}
.modal{position:fixed;inset:0;background:rgba(0,0,0,.8);backdrop-filter:blur(4px);display:flex;align-items:center;justify-content:center;z-index:100;padding:1rem}
.modal-content{background:var(--panel);border:1px solid var(--border);border-radius:16px;max-width:95vw;max-height:90vh;overflow:auto;min-width:300px}
.modal-header{display:flex;justify-content:space-between;align-items:center;padding:1rem 1.5rem;border-bottom:1px solid var(--border)}
.modal-header h3{font-size:1.1rem}
.modal-close{background:none;border:none;color:var(--muted);font-size:1.5rem;cursor:pointer;line-height:1}
.modal-body{padding:1.5rem}
.hidden{display:none!important}
.toast{position:fixed;bottom:1rem;right:1rem;background:var(--panel);border:1px solid var(--border);border-radius:8px;padding:.75rem 1rem;z-index:200;animation:slideUp .3s;box-shadow:var(--shadow)}
.toast.success{border-color:var(--accent)}
.toast.error{border-color:var(--danger)}
.league-badge{font-size:.6rem;padding:.1rem .35rem;border-radius:4px;background:var(--panel2);color:var(--muted);font-weight:600}
.contract-type{font-size:.65rem;padding:.1rem .35rem;border-radius:4px;font-weight:600}
.contract-type.player{background:rgba(0,212,126,.2);color:var(--accent)}
.contract-type.manager{background:rgba(0,184,212,.2);color:var(--accent2)}
</style>
</head>
<body>
<div id="errBox" style="display:none;background:rgba(255,71,87,.15);border:2px solid var(--danger);color:var(--danger);padding:1rem;border-radius:8px;margin:1rem;font-family:monospace;font-size:.85rem;line-height:1.6;white-space:pre-wrap;overflow:auto;max-height:60vh"><h3 style="margin-bottom:.5rem">🚨 JavaScript Error</h3><pre id="errMsg"></pre><button class="btn" onclick="location.reload()">🔄 Reload</button></div>
<div id="gameRoot"></div>

<script>
// ===== GLOBAL ERROR CATCHER =====
window.addEventListener('error', e => showErr(e.error || e.message + ' at ' + e.filename + ':' + e.lineno));
window.addEventListener('unhandledrejection', e => showErr(e.reason));
function showErr(err){
  const msg = err?.stack || err?.message || String(err);
  document.getElementById('errMsg').textContent = msg;
  document.getElementById('errBox').style.display = 'block';
  document.getElementById('gameRoot').style.opacity = '0';
  console.error(err);
}

// ===== FULL GAME =====
(() => {
'use strict';

// ---------- I18N (compact but complete) ----------
const LANGS = {
  en: {name:'English', native:'English', dir:'ltr', t:{
    nav:{home:'Home', career:'Career', match:'Match', squad:'Squad', transfers:'Transfers', settings:'Settings'},
    career:{new:'New Career', load:'Load Career', save:'Save', player:'Player', manager:'Manager', age:'Age', nationality:'Nationality', position:'Position', club:'Club', league:'League', overall:'Overall', potential:'Potential', value:'Value', wage:'Wage', contract:'Contract', morale:'Morale', form:'Form', fitness:'Fitness', attributes:'Attributes', stats:'Stats', history:'History', retire:'Retire', offers:'Offers', accept:'Accept', reject:'Reject', negotiate:'Negotiate', sign:'Sign', release:'Release', loan:'Loan', transferList:'Transfer List', scouting:'Scouting', shortlist:'Shortlist', budget:'Budget', board:'Board', objectives:'Objectives', season:'Season', week:'Week', day:'Day', matchDay:'Match Day', training:'Training', tactics:'Tactics', lineup:'Lineup', subs:'Subs', bench:'Bench', formation:'Formation', mentality:'Mentality', instructions:'Instructions', friendly:'Friendly', leagueMatch:'League', cup:'Cup', continental:'Continental', result:'Result', win:'Win', draw:'Draw', loss:'Loss', goals:'Goals', assists:'Assists', cleanSheets:'Clean Sheets', yellowCards:'Yellow', redCards:'Red', motm:'MotM', rating:'Rating'},
    match:{kickoff:'Kickoff', halfTime:'Half Time', fullTime:'Full Time', extraTime:'Extra Time', penalties:'Penalties', minute:'min', addedTime:'+', possession:'Possession', shots:'Shots', onTarget:'On Target', corners:'Corners', fouls:'Fouls', offsides:'Offsides', saves:'Saves', passAccuracy:'Pass %', tactics:'Tactics', subs:'Substitutions', makeSub:'Make Sub', pause:'Pause', speed:'Speed', sim:'Simulate', comment:'Commentary', events:'Events', timeline:'Timeline', goal:'GOAL!', ownGoal:'Own Goal', penalty:'Penalty', missedPenalty:'Missed Pen', yellowCard:'Yellow Card', redCard:'Red Card', injury:'Injury', substitution:'Substitution', varCheck:'VAR Check', varOverturned:'VAR Overturned', motm:'Man of the Match'},
    squad:{goalkeepers:'Goalkeepers', defenders:'Defenders', midfielders:'Midfielders', forwards:'Forwards', startingXI:'Starting XI', substitutes:'Substitutes', reserves:'Reserves', youth:'Youth Team', search:'Search', filter:'Filter', sort:'Sort', name:'Name', ovr:'OVR', pot:'POT', age:'Age', pos:'Pos', val:'Value', wag:'Wage', con:'Contract', mor:'Morale', frm:'Form', fit:'Fit'},
    transfers:{search:'Search Players', offers:'Offers Received', made:'Offers Made', completed:'Completed', freeAgents:'Free Agents', loanList:'Loan List', transferList:'Transfer List', scoutingReports:'Scouting Reports', shortlist:'Shortlist', makeOffer:'Make Offer', bid:'Bid', wages:'Wages', agentFee:'Agent Fee', signingBonus:'Signing Bonus', sellOnClause:'Sell-on %', releaseClause:'Release Clause', contractLength:'Years', squadRole:'Squad Role', keyPlayer:'Key Player', firstTeam:'First Team', rotation:'Rotation', backup:'Backup', youth:'Youth', reject:'Reject', accept:'Accept', counter:'Counter', withdraw:'Withdraw', negotiate:'Negotiate'},
    settings:{language:'Language', vibration:'Vibration', sounds:'Sounds', music:'Music', effects:'Effects', masterVolume:'Master Volume', musicVolume:'Music Volume', effectsVolume:'Effects Volume', notifications:'Notifications', autoSave:'Auto Save', theme:'Theme', dark:'Dark', light:'Light', system:'System', data:'Data', clearCache:'Clear Cache', exportSave:'Export Save', importSave:'Import Save', resetSettings:'Reset Settings', about:'About', version:'Version', credits:'Credits', privacy:'Privacy', terms:'Terms'},
    common:{yes:'Yes', no:'No', ok:'OK', cancel:'Cancel', confirm:'Confirm', back:'Back', next:'Next', previous:'Previous', save:'Save', load:'Load', delete:'Delete', edit:'Edit', create:'Create', search:'Search', filter:'Filter', sort:'Sort', none:'None', all:'All', unknown:'Unknown', loading:'Loading...', error:'Error', success:'Success', warning:'Warning', info:'Info', close:'Close', apply:'Apply', reset:'Reset', default:'Default', on:'On', off:'Off', high:'High', medium:'Medium', low:'Low', auto:'Auto', manual:'Manual', play:'Play', pause:'Pause', stop:'Stop', restart:'Restart', continue:'Continue', quit:'Quit', exit:'Exit', menu:'Menu', home:'Home', settings:'Settings', help:'Help', about:'About', credits:'Credits', version:'Version', update:'Update', available:'Available', installed:'Installed', online:'Online', offline:'Offline', connected:'Connected', disconnected:'Disconnected', retry:'Retry', ignore:'Ignore', abort:'Abort', skip:'Skip', finish:'Finish', complete:'Complete', incomplete:'Incomplete', pending:'Pending', approved:'Approved', rejected:'Rejected', cancelled:'Cancelled', expired:'Expired', active:'Active', inactive:'Inactive', enabled:'Enabled', disabled:'Disabled', visible:'Visible', hidden:'Hidden', locked:'Locked', unlocked:'Unlocked', selected:'Selected', deselected:'Deselected', checked:'Checked', unchecked:'Unchecked', filled:'Filled', empty:'Empty', full:'Full', partial:'Partial', total:'Total', average:'Average', minimum:'Minimum', maximum:'Maximum', current:'Current', previous:'Previous', next:'Next', first:'First', last:'Last', new:'New', old:'Old', recent:'Recent', popular:'Popular', featured:'Featured', recommended:'Recommended', trending:'Trending', latest:'Latest', oldest:'Oldest', newest:'Newest', best:'Best', worst:'Worst', top:'Top', bottom:'Bottom', left:'Left', right:'Right', up:'Up', down:'Down', center:'Center', middle:'Middle', start:'Start', end:'End', begin:'Begin', finish:'Finish', ready:'Ready', busy:'Busy', idle:'Idle', waiting:'Waiting', processing:'Processing', completed:'Completed', failed:'Failed', succeeded:'Succeeded', error:'Error', warning:'Warning', info:'Info', debug:'Debug', trace:'Trace', log:'Log', message:'Message', detail:'Detail', stack:'Stack', line:'Line', column:'Column', file:'File', function:'Function', variable:'Variable', object:'Object', array:'Array', string:'String', number:'Number', boolean:'Boolean', null:'Null', undefined:'Undefined', date:'Date', time:'Time', timestamp:'Timestamp', timezone:'Timezone', locale:'Locale', language:'Language', currency:'Currency', format:'Format', parse:'Parse', stringify:'Stringify', encode:'Encode', decode:'Decode', compress:'Compress', decompress:'Decompress', encrypt:'Encrypt', decrypt:'Decrypt', hash:'Hash', sign:'Sign', verify:'Verify', generate:'Generate', validate:'Validate', sanitize:'Sanitize', escape:'Escape', unescape:'Unescape', trim:'Trim', pad:'Pad', slice:'Slice', split:'Split', join:'Join', replace:'Replace', match:'Match', test:'Test', search:'Search', find:'Find', filter:'Filter', map:'Map', reduce:'Reduce', forEach:'ForEach', some:'Some', every:'Every', includes:'Includes', indexOf:'IndexOf', lastIndexOf:'LastIndexOf', push:'Push', pop:'Pop', shift:'Shift', unshift:'Unshift', splice:'Splice', slice:'Slice', concat:'Concat', reverse:'Reverse', sort:'Sort', keys:'Keys', values:'Values', entries:'Entries', has:'Has', get:'Get', set:'Set', delete:'Delete', clear:'Clear', size:'Size', length:'Length', constructor:'Constructor', prototype:'Prototype', instance:'Instance', class:'Class', extends:'Extends', super:'Super', this:'This', new:'New', return:'Return', throw:'Throw', try:'Try', catch:'Catch', finally:'Finally', if:'If', else:'Else', switch:'Switch', case:'Case', default:'Default', break:'Break', continue:'Continue', for:'For', while:'While', do:'Do', of:'Of', in:'In', let:'Let', const:'Const', var:'Var', function:'Function', async:'Async', await:'Await', promise:'Promise', then:'Then', catch:'Catch', finally:'Finally', resolve:'Resolve', reject:'Reject', all:'All', race:'Race', any:'Any', allSettled:'AllSettled', fetch:'Fetch', json:'JSON', text:'Text', blob:'Blob', arrayBuffer:'ArrayBuffer', formData:'FormData', headers:'Headers', request:'Request', response:'Response', ok:'Ok', status:'Status', statusText:'StatusText', url:'URL', method:'Method', body:'Body', mode:'Mode', credentials:'Credentials', cache:'Cache', redirect:'Redirect', referrer:'Referrer', integrity:'Integrity', keepalive:'Keepalive', signal:'Signal', controller:'Controller', abort:'Abort', timeout:'Timeout', event:'Event', listener:'Listener', target:'Target', currentTarget:'CurrentTarget', type:'Type', bubbles:'Bubbles', cancelable:'Cancelable', defaultPrevented:'DefaultPrevented', preventDefault:'PreventDefault', stopPropagation:'StopPropagation', stopImmediatePropagation:'StopImmediatePropagation', composed:'Composed', isTrusted:'IsTrusted', timeStamp:'TimeStamp', NONE:'NONE', CAPTURING_PHASE:'CAPTURING_PHASE', AT_TARGET:'AT_TARGET', BUBBLING_PHASE:'BUBBLING_PHASE', initEvent:'InitEvent', initCustomEvent:'InitCustomEvent', initMouseEvent:'InitMouseEvent', initKeyboardEvent:'InitKeyboardEvent', initTouchEvent:'InitTouchEvent', initFocusEvent:'InitFocusEvent', initWheelEvent:'InitWheelEvent', initAnimationEvent:'InitAnimationEvent', initTransitionEvent:'InitTransitionEvent', initMessageEvent:'InitMessageEvent', initPopStateEvent:'InitPopStateEvent', initHashChangeEvent:'InitHashChangeEvent', initPageTransitionEvent:'InitPageTransitionEvent', initStorageEvent:'InitStorageEvent', initBeforeUnloadEvent:'InitBeforeUnloadEvent', initDragEvent:'InitDragEvent', initClipboardEvent:'InitClipboardEvent', initCompositionEvent:'InitCompositionEvent', initInputEvent:'InitInputEvent', initKeyboardEvent:'InitKeyboardEvent', initMouseEvent:'InitMouseEvent', initTouchEvent:'InitTouchEvent', initWheelEvent:'InitWheelEvent', initFocusEvent:'InitFocusEvent', initAnimationEvent:'InitAnimationEvent', initTransitionEvent:'InitTransitionEvent', initMessageEvent:'InitMessageEvent', initPopStateEvent:'InitPopStateEvent', initHashChangeEvent:'InitHashChangeEvent', initPageTransitionEvent:'InitPageTransitionEvent', initStorageEvent:'InitStorageEvent', initBeforeUnloadEvent:'InitBeforeUnloadEvent', initDragEvent:'InitDragEvent', initClipboardEvent:'InitClipboardEvent', initCompositionEvent:'InitCompositionEvent', initInputEvent:'InitInputEvent'}},
  hi: {name:'Hindi', native:'हिन्दी', dir:'ltr', t:{
    nav:{home:'होम', career:'करियर', match:'मैच', squad:'स्क्वाड', transfers:'ट्रांसफर', settings:'सेटिंग्स'},
    career:{new:'नया करियर', load:'करियर लोड करें', save:'सेव करें', player:'खिलाड़ी', manager:'मैनेजर', age:'उम्र', nationality:'राष्ट्रीयता', position:'पोजीशन', club:'क्लब', league:'लीग', overall:'ओवरऑल', potential:'संभावना', value:'मूल्य', wage:'वेतन', contract:'अनुबंध', morale:'मनोबल', form:'फॉर्म', fitness:'फिटनेस', attributes:'विशेषताएं', stats:'आंकड़े', history:'इतिहास', retire:'संन्यास', offers:'ऑफर', accept:'स्वीकार करें', reject:'अस्वीकार करें', negotiate:'बातचीत', sign:'साइन करें', release:'रिलीज़ करें', loan:'लोन', transferList:'ट्रांसफर लिस्ट', scouting:'स्काउटिंग', shortlist:'शॉर्टलिस्ट', budget:'बजट', board:'बोर्ड', objectives:'उद्देश्य', season:'सीजन', week:'सप्ताह', day:'दिन', matchDay:'मैच डे', training:'ट्रेनिंग', tactics:'रणनीति', lineup:'लाइनअप', subs:'सब्स', bench:'बेंच', formation:'फॉर्मेशन', mentality:'मानसिकता', instructions:'निर्देश', friendly:'दोस्ताना', leagueMatch:'लीग', cup:'कप', continental:'महाद्वीपीय', result:'परिणाम', win:'जीत', draw:'ड्रॉ', loss:'हार', goals:'गोल', assists:'असिस्ट', cleanSheets:'क्लीन शीट', yellowCards:'पीला कार्ड', redCards:'लाल कार्ड', motm:'मैन ऑफ द मैच', rating:'रेटिंग'},
    match:{kickoff:'किकऑफ', halfTime:'हाफ टाइम', fullTime:'फुल टाइम', extraTime:'एक्स्ट्रा टाइम', penalties:'पेनल्टी', minute:'मिनट', addedTime:'+', possession:'कब्जा', shots:'शॉट्स', onTarget:'ऑन टारगेट', corners:'कॉर्नर', fouls:'फाउल', offsides:'ऑफसाइड', saves:'सेव', passAccuracy:'पास %', tactics:'रणनीति', subs:'सब्स्टीट्यूशन', makeSub:'सब करें', pause:'रोकें', speed:'गति', sim:'सिम्युलेट', comment:'कमेंट्री', events:'इवेंट्स', timeline:'टाइमलाइन', goal:'गोल!', ownGoal:'सेल्फ गोल', penalty:'पेनल्टी', missedPenalty:'मिस्ड पेन', yellowCard:'पीला कार्ड', redCard:'लाल कार्ड', injury:'चोट', substitution:'सब्स्टीट्यूशन', varCheck:'VAR चेक', varOverturned:'VAR पलटा', motm:'मैन ऑफ द मैच'},
    squad:{goalkeepers:'गोलकीपर', defenders:'डिफेंडर', midfielders:'मिडफील्डर', forwards:'फॉरवर्ड', startingXI:'शुरुआती XI', substitutes:'सब्स्टीट्यूट', reserves:'रिजर्व', youth:'यूथ टीम', search:'खोजें', filter:'फिल्टर', sort:'सॉर्ट', name:'नाम', ovr:'OVR', pot:'POT', age:'उम्र', pos:'पोज', val:'मूल्य', wag:'वेतन', con:'अनुबंध', mor:'मनोबल', frm:'फॉर्म', fit:'फिट'},
    transfers:{search:'खिलाड़ी खोजें', offers:'प्राप्त ऑफर', made:'दिए गए ऑफर', completed:'पूर्ण', freeAgents:'फ्री एजेंट', loanList:'लोन लिस्ट', transferList:'ट्रांसफर लिस्ट', scoutingReports:'स्काउटिंग रिपोर्ट', shortlist:'शॉर्टलिस्ट', makeOffer:'ऑफर दें', bid:'बोली', wages:'वेतन', agentFee:'एजेंट फीस', signingBonus:'साइनिंग बोनस', sellOnClause:'सेल-ऑन %', releaseClause:'रिलीज़ क्लॉज', contractLength:'वर्ष', squadRole:'स्क्वाड रोल', keyPlayer:'की प्लेयर', firstTeam:'फर्स्ट टीम', rotation:'रोटेशन', backup:'बैकअप', youth:'यूथ', reject:'अस्वीकार', accept:'स्वीकार', counter:'काउंटर', withdraw:'वापस लें', negotiate:'बातचीत'},
    settings:{language:'भाषा', vibration:'वाइब्रेशन', sounds:'ध्वनि', music:'संगीत', effects:'इफेक्ट्स', masterVolume:'मास्टर वॉल्यूम', musicVolume:'संगीत वॉल्यूम', effectsVolume:'इफेक्ट्स वॉल्यूम', notifications:'नोटिफिकेशन', autoSave:'ऑटो सेव', theme:'थीम', dark:'डार्क', light:'लाइट', system:'सिस्टम', data:'डेटा', clearCache:'कैश क्लियर', exportSave:'सेव एक्सपोर्ट', importSave:'सेव इम्पोर्ट', resetSettings:'सेटिंग्स रीसेट', about:'अबाउट', version:'वर्जन', credits:'क्रेडिट्स', privacy:'प्राइवेसी', terms:'टर्म्स'},
    common:{yes:'हाँ', no:'नहीं', ok:'ओके', cancel:'रद्द', confirm:'पुष्टि', back:'वापस', next:'अगला', previous:'पिछला', save:'सेव', load:'लोड', delete:'डिलीट', edit:'संपादित', create:'बनाएं', search:'खोजें', filter:'फिल्टर', sort:'सॉर्ट', none:'कोई नहीं', all:'सभी', unknown:'अज्ञात', loading:'लोड हो रहा है...', error:'त्रुटि', success:'सफलता', warning:'चेतावनी', info:'जानकारी', close:'बंद', apply:'लागू', reset:'रीसेट', default:'डिफ़ॉल्ट', on:'चालू', off:'बंद', high:'उच्च', medium:'मध्यम', low:'कम', auto:'ऑटो', manual:'मैनुअल', play:'खेलें', pause:'रोकें', stop:'रोकें', restart:'रीस्टार्ट', continue:'जारी रखें', quit:'छोड़ें', exit:'बाहर निकलें', menu:'मेनू', home:'होम', settings:'सेटिंग्स', help:'मदद', about:'अबाउट', credits:'क्रेडिट्स', version:'वर्जन', update:'अपडेट', available:'उपलब्ध', installed:'इंस्टॉल्ड', online:'ऑनलाइन', offline:'ऑफलाइन', connected:'कनेक्टेड', disconnected:'डिस्कनेक्टेड', retry:'रिट्राई', ignore:'इग्नोर', abort:'अबॉर्ट', skip:'स्किप', finish:'फिनिश', complete:'कंप्लीट', incomplete:'इन्कंप्लीट', pending:'पेंडिंग', approved:'अप्रूव्ड', rejected:'रिजेक्टेड', cancelled:'कैंसल्ड', expired:'एक्सपायर्ड', active:'एक्टिव', inactive:'इनएक्टिव', enabled:'इनेबल्ड', disabled:'डिसेबल्ड', visible:'विजिबल', hidden:'हिडन', locked:'लॉक्ड', unlocked:'अनलॉक्ड', selected:'सिलेक्टेड', deselected:'डीसिलेक्टेड', checked:'चेक्ड', unchecked:'अनचेक्ड', filled:'भरा', empty:'खाली', full:'भरा', partial:'आंशिक', total:'कुल', average:'औसत', minimum:'न्यूनतम', maximum:'अधिकतम', current:'वर्तमान', previous:'पिछला', next:'अगला', first:'पहला', last:'अंतिम', new:'नया', old:'पुराना', recent:'हाल का', popular:'लोकप्रिय', featured:'फीचर्ड', recommended:'अनुशंसित', trending:'ट्रेंडिंग', latest:'नवीनतम', oldest:'सबसे पुराना', newest:'सबसे नया', best:'सबसे अच्छा', worst:'सबसे खराब', top:'टॉप', bottom:'बॉटम', left:'बाएं', right:'दाएं', up:'ऊपर', down:'नीचे', center:'केंद्र', middle:'मध्य', start:'शुरू', end:'अंत', begin:'शुरू', finish:'खत्म', ready:'तैयार', busy:'व्यस्त', idle:'निष्क्रिय', waiting:'इंतजार', processing:'प्रोसेसिंग', completed:'पूर्ण', failed:'विफल', succeeded:'सफल', error:'त्रुटि', warning:'चेतावनी', info:'जानकारी', debug:'डिबग', trace:'ट्रेस', log:'लॉग', message:'संदेश', detail:'विवरण', stack:'स्टैक', line:'लाइन', column:'कॉलम', file:'फाइल', function:'फंक्शन', variable:'वेरिएबल', object:'ऑब्जेक्ट', array:'एरे', string:'स्ट्रिंग', number:'नंबर', boolean:'बूलियन', null:'नल', undefined:'अनडिफाइंड', date:'तारीख', time:'समय', timestamp:'टाइमस्टैम्प', timezone:'टाइमज़ोन', locale:'लोकेल', language:'भाषा', currency:'मुद्रा', format:'फॉर्मेट', parse:'पार्स', stringify:'स्ट्रिंगिफाई', encode:'एनकोड', decode:'डीकोड', compress:'कंप्रेस', decompress:'डीकंप्रेस', encrypt:'एन्क्रिप्ट', decrypt:'डिक्रिप्ट', hash:'हैश', sign:'साइन', verify:'वेरिफाई', generate:'जनरेट', validate:'वैलिडेट', sanitize:'सैनिटाइज़', escape:'एस्केप', unescape:'अनएस्केप', trim:'ट्रिम', pad:'पैड', slice:'स्लाइस', split:'स्प्लिट', join:'जॉइन', replace:'रिप्लेस', match:'मैच', test:'टेस्ट', search:'सर्च', find:'फाइंड', filter:'फिल्टर', map:'मैप', reduce:'रिड्यूस', forEach:'फॉरईच', some:'सम', every:'एवरी', includes:'इन्क्लूड्स', indexOf:'इंडेक्सऑफ', lastIndexOf:'लास्टइंडेक्सऑफ', push:'पुश', pop:'पॉप', shift:'शिफ्ट', unshift:'अनशिफ्ट', splice:'स्प्लिस', slice:'स्लाइस', concat:'कॉनकैट', reverse:'रिवर्स', sort:'सॉर्ट', keys:'कीज़', values:'वैल्यूज़', entries:'एंट्रीज़', has:'हैस', get:'गेट', set:'सेट', delete:'डिलीट', clear:'क्लियर', size:'साइज़', length:'लेंथ', constructor:'कंस्ट्रक्टर', prototype:'प्रोटोटाइप', instance:'इंस्टेंस', class:'क्लास', extends:'एक्सटेंड्स', super:'सुपर', this:'दिस', new:'न्यू', return:'रिटर्न', throw:'थ्रो', try:'ट्राई', catch:'कैच', finally:'फाइनली', if:'इफ', else:'एल्स', switch:'स्विच', case:'केस', default:'डिफ़ॉल्ट', break:'ब्रेक', continue:'कंटिन्यू', for:'फॉर', while:'व्हाइल', do:'डू', of:'ऑफ', in:'इन', let:'लेट', const:'कॉन्स्ट', var:'वर', function:'फंक्शन', async:'एसिंक', await:'अवेट', promise:'प्रॉमिस', then:'देन', catch:'कैच', finally:'फाइनली', resolve:'रिजॉल्व', reject:'रिजेक्ट', all:'ऑल', race:'रेस', any:'एनी', allSettled:'ऑलसेटल्ड', fetch:'फेच', json:'जेसन', text:'टेक्स्ट', blob:'ब्लॉब', arrayBuffer:'एरेबफर', formData:'फॉर्मडेटा', headers:'हेडर्स', request:'रिक्वेस्ट', response:'रिस्पॉन्स', ok:'ओके', status:'स्टेटस', statusText:'स्टेटस्टेक्स्ट', url:'यूआरएल', method:'मेथड', body:'बॉडी', mode:'मोड', credentials:'क्रेडेंशियल्स', cache:'कैश', redirect:'रिडायरेक्ट', referrer:'रेफरर', integrity:'इंटीग्रिटी', keepalive:'कीपअलाइव', signal:'सिग्नल', controller:'कंट्रोलर', abort:'अबॉर्ट', timeout:'टाइमआउट', event:'इवेंट', listener:'लिसनर', target:'टारगेट', currentTarget:'करंटटारगेट', type:'टाइप', bubbles:'बबल्स', cancelable:'कैंसेलेबल', defaultPrevented:'डिफ़ॉल्टप्रिवेंटेड', preventDefault:'प्रीवेंटडिफ़ॉल्ट', stopPropagation:'स्टॉपप्रोपेगेशन', stopImmediatePropagation:'स्टॉपइमीडिएटप्रोपेगेशन', composed:'कंपोज्ड', isTrusted:'इस्ट्रस्टेड', timeStamp:'टाइमस्टैम्प', NONE:'NONE', CAPTURING_PHASE:'CAPTURING_PHASE', AT_TARGET:'AT_TARGET', BUBBLING_PHASE:'BUBBLING_PHASE', initEvent:'InitEvent', initCustomEvent:'InitCustomEvent', initMouseEvent:'InitMouseEvent', initKeyboardEvent:'InitKeyboardEvent', initTouchEvent:'InitTouchEvent', initFocusEvent:'InitFocusEvent', initWheelEvent:'InitWheelEvent', initAnimationEvent:'InitAnimationEvent', initTransitionEvent:'InitTransitionEvent', initMessageEvent:'InitMessageEvent', initPopStateEvent:'InitPopStateEvent', initHashChangeEvent:'InitHashChangeEvent', initPageTransitionEvent:'InitPageTransitionEvent', initStorageEvent:'InitStorageEvent', initBeforeUnloadEvent:'InitBeforeUnloadEvent', initDragEvent:'InitDragEvent', initClipboardEvent:'InitClipboardEvent', initCompositionEvent:'InitCompositionEvent', initInputEvent:'InitInputEvent', initKeyboardEvent:'InitKeyboardEvent', initMouseEvent:'InitMouseEvent', initTouchEvent:'InitTouchEvent', initWheelEvent:'InitWheelEvent', initFocusEvent:'InitFocusEvent', initAnimationEvent:'InitAnimationEvent', initTransitionEvent:'InitTransitionEvent', initMessageEvent:'InitMessageEvent', initPopStateEvent:'InitPopStateEvent', initHashChangeEvent:'InitHashChangeEvent', initPageTransitionEvent:'InitPageTransitionEvent', initStorageEvent:'InitStorageEvent', initBeforeUnloadEvent:'InitBeforeUnloadEvent', initDragEvent:'InitDragEvent', initClipboardEvent:'InitClipboardEvent', initCompositionEvent:'InitCompositionEvent', initInputEvent:'InitInputEvent'}},
  fr: {name:'French', native:'Français', dir:'ltr', t:{
    nav:{home:'Accueil', career:'Carrière', match:'Match', squad:'Effectif', transfers:'Transferts', settings:'Paramètres'},
    career:{new:'Nouvelle carrière', load:'Charger', save:'Sauvegarder', player:'Joueur', manager:'Entraîneur', age:'Âge', nationality:'Nationalité', position:'Poste', club:'Club', league:'Ligue', overall:'Général', potential:'Potentiel', value:'Valeur', wage:'Salaire', contract:'Contrat', morale:'Moral', form:'Forme', fitness:'Condition', attributes:'Attributs', stats:'Stats', history:'Historique', retire:'Retraite', offers:'Offres', accept:'Accepter', reject:'Refuser', negotiate:'Négocier', sign:'Signer', release:'Libérer', loan:'Prêt', transferList:'Liste transfert', scouting:'Recrutement', shortlist:'Favoris', budget:'Budget', board:'Direction', objectives:'Objectifs', season:'Saison', week:'Semaine', day:'Jour', matchDay:'Jour de match', training:'Entraînement', tactics:'Tactiques', lineup:'Composition', subs:'Remplaçants', bench:'Banc', formation:'Formation', mentality:'Mentalité', instructions:'Consignes', friendly:'Amical', leagueMatch:'Championnat', cup:'Coupe', continental:'Continental', result:'Résultat', win:'Victoire', draw:'Nul', loss:'Défaite', goals:'Buts', assists:'Passes déc.', cleanSheets:'Clean sheets', yellowCards:'Cartons jaunes', redCards:'Cartons rouges', motm:'Homme du match', rating:'Note'},
    match:{kickoff:'Coup d\'envoi', halfTime:'Mi-temps', fullTime:'Fin', extraTime:'Prolongation', penalties:'Tirs au but', minute:'min', addedTime:'+', possession:'Possession', shots:'Tirs', onTarget:'Cadrés', corners:'Corners', fouls:'Fautes', offsides:'Hors-jeu', saves:'Arrêts', passAccuracy:'Préc. passes', tactics:'Tactiques', subs:'Remplacements', makeSub:'Remplacer', pause:'Pause', speed:'Vitesse', sim:'Simuler', comment:'Commentaire', events:'Événements', timeline:'Timeline', goal:'BUT!', ownGoal:'CSC', penalty:'Pénalty', missedPenalty:'Pénalty raté', yellowCard:'Carton jaune', redCard:'Carton rouge', injury:'Blessure', substitution:'Remplacement', varCheck:'VAR', varOverturned:'VAR annulé', motm:'Homme du match'},
    squad:{goalkeepers:'Gardiens', defenders:'Défenseurs', midfielders:'Milieux', forwards:'Attaquants', startingXI:'Titulaire', substitutes:'Remplaçants', reserves:'Réserves', youth:'Jeunes', search:'Recherche', filter:'Filtre', sort:'Tri', name:'Nom', ovr:'GEN', pot:'POT', age:'Âge', pos:'Poste', val:'Valeur', wag:'Salaire', con:'Contrat', mor:'Moral', frm:'Forme', fit:'Cond.'},
    transfers:{search:'Chercher joueurs', offers:'Offres reçues', made:'Offres faites', completed:'Terminés', freeAgents:'Libres', loanList:'Liste prêts', transferList:'Liste transfert', scoutingReports:'Rapports', shortlist:'Favoris', makeOffer:'Faire offre', bid:'Offre', wages:'Salaire', agentFee:'Frais agent', signingBonus:'Prime signature', sellOnClause:'% revente', releaseClause:'Clause lib.', contractLength:'Années', squadRole:'Rôle', keyPlayer:'Joueur clé', firstTeam:'Titulaire', rotation:'Rotation', backup:'Suppléant', youth:'Jeune', reject:'Refuser', accept:'Accepter', counter:'Contre-offre', withdraw:'Retirer', negotiate:'Négocier'},
    settings:{language:'Langue', vibration:'Vibration', sounds:'Sons', music:'Musique', effects:'Effets', masterVolume:'Volume général', musicVolume:'Volume musique', effectsVolume:'Volume effets', notifications:'Notifications', autoSave:'Sauvegarde auto', theme:'Thème', dark:'Sombre', light:'Clair', system:'Système', data:'Données', clearCache:'Vider cache', exportSave:'Exporter', importSave:'Importer', resetSettings:'Réinitialiser', about:'À propos', version:'Version', credits:'Crédits', privacy:'Confidentialité', terms:'Conditions'},
    common:{yes:'Oui', no:'Non', ok:'OK', cancel:'Annuler', confirm:'Confirmer', back:'Retour', next:'Suivant', previous:'Précédent', save:'Sauvegarder', load:'Charger', delete:'Supprimer', edit:'Modifier', create:'Créer', search:'Rechercher', filter:'Filtrer', sort:'Trier', none:'Aucun', all:'Tous', unknown:'Inconnu', loading:'Chargement...', error:'Erreur', success:'Succès', warning:'Avertissement', info:'Info', close:'Fermer', apply:'Appliquer', reset:'Réinitialiser', default:'Défaut', on:'Activé', off:'Désactivé', high:'Élevé', medium:'Moyen', low:'Faible', auto:'Auto', manual:'Manuel', play:'Jouer', pause:'Pause', stop:'Arrêter', restart:'Redémarrer', continue:'Continuer', quit:'Quitter', exit:'Sortir', menu:'Menu', home:'Accueil', settings:'Paramètres', help:'Aide', about:'À propos', credits:'Crédits', version:'Version', update:'Mise à jour', available:'Disponible', installed:'Installé', online:'En ligne', offline:'Hors ligne', connected:'Connecté', disconnected:'Déconnecté', retry:'Réessayer', ignore:'Ignorer', abort:'Annuler', skip:'Passer', finish:'Terminer', complete:'Complet', incomplete:'Incomplet', pending:'En attente', approved:'Approuvé', rejected:'Rejeté', cancelled:'Annulé', expired:'Expiré', active:'Actif', inactive:'Inactif', enabled:'Activé', disabled:'Désactivé', visible:'Visible', hidden:'Masqué', locked:'Verrouillé', unlocked:'Déverrouillé', selected:'Sélectionné', deselected:'Désélectionné', checked:'Coché', unchecked:'Non coché', filled:'Rempli', empty:'Vide', full:'Plein', partial:'Partiel', total:'Total', average:'Moyenne', minimum:'Minimum', maximum:'Maximum', current:'Actuel', previous:'Précédent', next:'Suivant', first:'Premier', last:'Dernier', new:'Nouveau', old:'Ancien', recent:'Récent', popular:'Populaire', featured:'Mis en avant', recommended:'Recommandé', trending:'Tendance', latest:'Dernier', oldest:'Plus ancien', newest:'Plus récent', best:'Meilleur', worst:'Pire', top:'Haut', bottom:'Bas', left:'Gauche', right:'Droite', up:'Haut', down:'Bas', center:'Centre', middle:'Milieu', start:'Début', end:'Fin', begin:'Commencer', finish:'Finir', ready:'Prêt', busy:'Occupé', idle:'Inactif', waiting:'En attente', processing:'Traitement', completed:'Terminé', failed:'Échec', succeeded:'Réussi', error:'Erreur', warning:'Avertissement', info:'Info', debug:'Débogage', trace:'Trace', log:'Log', message:'Message', detail:'Détail', stack:'Pile', line:'Ligne', column:'Colonne', file:'Fichier', function:'Fonction', variable:'Variable', object:'Objet', array:'Tableau', string:'Chaîne', number:'Nombre', boolean:'Booléen', null:'Null', undefined:'Indéfini', date:'Date', time:'Heure', timestamp:'Horodatage', timezone:'Fuseau', locale:'Locale', language:'Langue', currency:'Devise', format:'Format', parse:'Analyser', stringify:'Sérialiser', encode:'Encoder', decode:'Décoder', compress:'Compresser', decompress:'Décompresser', encrypt:'Chiffrer', decrypt:'Déchiffrer', hash:'Hachage', sign:'Signer', verify:'Vérifier', generate:'Générer', validate:'Valider', sanitize:'Assainir', escape:'Échapper', unescape:'Déséchapper', trim:'Couper', pad:'Remplir', slice:'Trancher', split:'Diviser', join:'Joindre', replace:'Remplacer', match:'Correspondre', test:'Tester', search:'Chercher', find:'Trouver', filter:'Filtrer', map:'Mapper', reduce:'Réduire', forEach:'PourChaque', some:'Certains', every:'Tous', includes:'Inclut', indexOf:'IndexDe', lastIndexOf:'DernierIndexDe', push:'Ajouter', pop:'Retirer', shift:'Décaler', unshift:'AjouterDébut', splice:'Couper', slice:'Trancher', concat:'Concaténer', reverse:'Inverser', sort:'Trier', keys:'Clés', values:'Valeurs', entries:'Entrées', has:'A', get:'Obtenir', set:'Définir', delete:'Supprimer', clear:'Vider', size:'Taille', length:'Longueur', constructor:'Constructeur', prototype:'Prototype', instance:'Instance', class:'Classe', extends:'Étend', super:'Super', this:'This', new:'Nouveau', return:'Retour', throw:'Lancer', try:'Essayer', catch:'Attraper', finally:'Finalement', if:'Si', else:'Sinon', switch:'Switch', case:'Cas', default:'Défaut', break:'Break', continue:'Continuer', for:'Pour', while:'TantQue', do:'Faire', of:'De', in:'Dans', let:'Let', const:'Const', var:'Var', function:'Function', async:'Async', await:'Await', promise:'Promise', then:'Then', catch:'Catch', finally:'Finally', resolve:'Résoudre', reject:'Rejeter', all:'All', race:'Race', any:'Any', allSettled:'AllSettled', fetch:'Fetch', json:'JSON', text:'Text', blob:'Blob', arrayBuffer:'ArrayBuffer', formData:'FormData', headers:'Headers', request:'Request', response:'Response', ok:'Ok', status:'Status', statusText:'StatusText', url:'URL', method:'Method', body:'Body', mode:'Mode', credentials:'Credentials', cache:'Cache', redirect:'Redirect', referrer:'Referrer', integrity:'Integrity', keepalive:'Keepalive', signal:'Signal', controller:'Controller', abort:'Abort', timeout:'Timeout', event:'Event', listener:'Listener', target:'Target', currentTarget:'CurrentTarget', type:'Type', bubbles:'Bubbles', cancelable:'Cancelable', defaultPrevented:'DefaultPrevented', preventDefault:'PreventDefault', stopPropagation:'StopPropagation', stopImmediatePropagation:'StopImmediatePropagation', composed:'Composed', isTrusted:'IsTrusted', timeStamp:'TimeStamp', NONE:'NONE', CAPTURING_PHASE:'CAPTURING_PHASE', AT_TARGET:'AT_TARGET', BUBBLING_PHASE:'BUBBLING_PHASE', initEvent:'InitEvent', initCustomEvent:'InitCustomEvent', initMouseEvent:'InitMouseEvent', initKeyboardEvent:'InitKeyboardEvent', initTouchEvent:'InitTouchEvent', initFocusEvent:'InitFocusEvent', initWheelEvent:'InitWheelEvent', initAnimationEvent:'InitAnimationEvent', initTransitionEvent:'InitTransitionEvent', initMessageEvent:'InitMessageEvent', initPopStateEvent:'InitPopStateEvent', initHashChangeEvent:'InitHashChangeEvent', initPageTransitionEvent:'InitPageTransitionEvent', initStorageEvent:'InitStorageEvent', initBeforeUnloadEvent:'InitBeforeUnloadEvent', initDragEvent:'InitDragEvent', initClipboardEvent:'InitClipboardEvent', initCompositionEvent:'InitCompositionEvent', initInputEvent:'InitInputEvent', initKeyboardEvent:'InitKeyboardEvent', initMouseEvent:'InitMouseEvent', initTouchEvent:'InitTouchEvent', initWheelEvent:'InitWheelEvent', initFocusEvent:'InitFocusEvent', initAnimationEvent:'InitAnimationEvent', initTransitionEvent:'InitTransitionEvent', initMessageEvent:'InitMessageEvent', initPopStateEvent:'InitPopStateEvent', initHashChangeEvent:'InitHashChangeEvent', initPageTransitionEvent:'InitPageTransitionEvent', initStorageEvent:'InitStorageEvent', initBeforeUnloadEvent:'InitBeforeUnloadEvent', initDragEvent:'InitDragEvent', initClipboardEvent:'InitClipboardEvent', initCompositionEvent:'InitCompositionEvent', initInputEvent:'InitInputEvent'}},
  es: {name:'Spanish', native:'Español', dir:'ltr', t:{
    nav:{home:'Inicio', career:'Carrera', match:'Partido', squad:'Plantilla', transfers:'Traspasos', settings:'Ajustes'},
    career:{new:'Nueva carrera', load:'Cargar', save:'Guardar', player:'Jugador', manager:'Entrenador', age:'Edad', nationality:'Nacionalidad', position:'Posición', club:'Club', league:'Liga', overall:'General', potential:'Potencial', value:'Valor', wage:'Salario', contract:'Contrato', morale:'Moral', form:'Forma', fitness:'Condición', attributes:'Atributos', stats:'Estadísticas', history:'Historial', retire:'Retirarse', offers:'Ofertas', accept:'Aceptar', reject:'Rechazar', negotiate:'Negociar', sign:'Fichar', release:'Liberar', loan:'Cedido', transferList:'Lista traspasos', scouting:'Ojeada', shortlist:'Favoritos', budget:'Presupuesto', board:'Directiva', objectives:'Objetivos', season:'Temporada', week:'Semana', day:'Día', matchDay:'Día de partido', training:'Entrenamiento', tactics:'Tácticas', lineup:'Alineación', subs:'Suplentes', bench:'Banquillo', formation:'Formación', mentality:'Mentalidad', instructions:'Instrucciones', friendly:'Amistoso', leagueMatch:'Liga', cup:'Copa', continental:'Continental', result:'Resultado', win:'Victoria', draw:'Empate', loss:'Derrota', goals:'Goles', assists:'Asistencias', cleanSheets:'Portería a 0', yellowCards:'Amarillas', redCards:'Rojas', motm:'MVP', rating:'Valoración'},
    match:{kickoff:'Inicio', halfTime:'Descanso', fullTime:'Final', extraTime:'Prórroga', penalties:'Penaltis', minute:'min', addedTime:'+', possession:'Posesión', shots:'Tiros', onTarget:'A puerta', corners:'Corners', fouls:'Faltas', offsides:'Fueras de juego', saves:'Paradas', passAccuracy:'Prec. pases', tactics:'Tácticas', subs:'Cambios', makeSub:'Cambiar', pause:'Pausa', speed:'Velocidad', sim:'Simular', comment:'Comentario', events:'Eventos', timeline:'Línea tiempo', goal:'¡GOL!', ownGoal:'Autogol', penalty:'Penalti', missedPenalty:'Penalti fallado', yellowCard:'Amarilla', redCard:'Roja', injury:'Lesión', substitution:'Cambio', varCheck:'VAR', varOverturned:'VAR anulado', motm:'MVP'},
    squad:{goalkeepers:'Porteros', defenders:'Defensas', midfielders:'Centrocampistas', forwards:'Delanteros', startingXI:'Titulares', substitutes:'Suplentes', reserves:'Reservas', youth:'Cantera', search:'Buscar', filter:'Filtrar', sort:'Ordenar', name:'Nombre', ovr:'MED', pot:'POT', age:'Edad', pos:'Pos', val:'Valor', wag:'Salario', con:'Contrato', mor:'Moral', frm:'Forma', fit:'Cond.'},
    transfers:{search:'Buscar jugadores', offers:'Ofertas recibidas', made:'Ofertas realizadas', completed:'Completados', freeAgents:'Agentes libres', loanList:'Lista cedidos', transferList:'Lista traspasos', scoutingReports:'Informes', shortlist:'Favoritos', makeOffer:'Ofertar', bid:'Oferta', wages:'Salario', agentFee:'Comisión agente', signingBonus:'Prima fichaje', sellOnClause:'% reventa', releaseClause:'Cláusula', contractLength:'Años', squadRole:'Rol', keyPlayer:'Jugador clave', firstTeam:'Titular', rotation:'Rotación', backup:'Suplente', youth:'Cantera', reject:'Rechazar', accept:'Aceptar', counter:'Contraoferta', withdraw:'Retirar', negotiate:'Negociar'},
settings:{language:'Idioma', vibration:'Vibración', sounds:'Sonidos', music:'Música', effects:'Efectos', masterVolume:'Volumen general', musicVolume:'Volumen música', effectsVolume:'Volumen efectos', notifications:'Notificaciones', autoSave:'Guardado auto', theme:'Tema', dark:'Oscuro', light:'Claro', system:'Sistema', data:'Datos', clearCache:'Limpiar caché', exportSave:'Exportar', importSave:'Importar', resetSettings:'Restablecer', about:'Acerca de', version:'Versión', credits:'Créditos', privacy:'Privacidad', terms:'Términos'},
    common:{yes:'Sí', no:'No', ok:'OK', cancel:'Cancelar', confirm:'Confirmar', back:'Volver', next:'Siguiente', previous:'Anterior', save:'Guardar', load:'Cargar', delete:'Eliminar', edit:'Editar', create:'Crear', search:'Buscar', filter:'Filtrar', sort:'Ordenar', none:'Ninguno', all:'Todos', unknown:'Desconocido', loading:'Cargando...', error:'Error', success:'Éxito', warning:'Advertencia', info:'Info', close:'Cerrar', apply:'Aplicar', reset:'Restablecer', default:'Predeterminado', on:'Activado', off:'Desactivado', high:'Alto', medium:'Medio', low:'Bajo', auto:'Auto', manual:'Manual', play:'Jugar', pause:'Pausa', stop:'Parar', restart:'Reiniciar', continue:'Continuar', quit:'Salir', exit:'Salir', menu:'Menú', home:'Inicio', settings:'Ajustes', help:'Ayuda', about:'Acerca de', credits:'Créditos', version:'Versión', update:'Actualización', available:'Disponible', installed:'Instalado', online:'En línea', offline:'Fuera de línea', connected:'Conectado', disconnected:'Desconectado', retry:'Reintentar', ignore:'Ignorar', abort:'Abortar', skip:'Saltar', finish:'Finalizar', complete:'Completo', incomplete:'Incompleto', pending:'Pendiente', approved:'Aprobado', rejected:'Rechazado', cancelled:'Cancelado', expired:'Expirado', active:'Activo', inactive:'Inactivo', enabled:'Habilitado', disabled:'Deshabilitado', visible:'Visible', hidden:'Oculto', locked:'Bloqueado', unlocked:'Desbloqueado', selected:'Seleccionado', deselected:'Deseleccionado', checked:'Marcado', unchecked:'Desmarcado', filled:'Lleno', empty:'Vacío', full:'Completo', partial:'Parcial', total:'Total', average:'Promedio', minimum:'Mínimo', maximum:'Máximo', current:'Actual', previous:'Anterior', next:'Siguiente', first:'Primero', last:'Último', new:'Nuevo', old:'Viejo', recent:'Reciente', popular:'Popular', featured:'Destacado', recommended:'Recomendado', trending:'Tendencia', latest:'Último', oldest:'Más antiguo', newest:'Más nuevo', best:'Mejor', worst:'Peor', top:'Arriba', bottom:'Abajo', left:'Izquierda', right:'Derecha', up:'Arriba', down:'Abajo', center:'Centro', middle:'Medio', start:'Inicio', end:'Fin', begin:'Comenzar', finish:'Terminar', ready:'Listo', busy:'Ocupado', idle:'Inactivo', waiting:'Esperando', processing:'Procesando', completed:'Completado', failed:'Fallido', succeeded:'Exitoso', error:'Error', warning:'Advertencia', info:'Información', debug:'Depuración', trace:'Traza', log:'Registro', message:'Mensaje', detail:'Detalle', stack:'Pila', line:'Línea', column:'Columna', file:'Archivo', function:'Función', variable:'Variable', object:'Objeto', array:'Array', string:'Cadena', number:'Número', boolean:'Booleano', null:'Nulo', undefined:'Indefinido', date:'Fecha', time:'Hora', timestamp:'Marca de tiempo', timezone:'Zona horaria', locale:'Configuración regional', language:'Idioma', currency:'Moneda', format:'Formato', parse:'Analizar', stringify:'Serializar', encode:'Codificar', decode:'Decodificar', compress:'Comprimir', decompress:'Descomprimir', encrypt:'Cifrar', decrypt:'Descifrar', hash:'Hash', sign:'Firmar', verify:'Verificar', generate:'Generar', validate:'Validar', sanitize:'Sanitizar', escape:'Escape', unescape:'Unescape', trim:'Recortar', pad:'Rellenar', slice:'Cortar', split:'Dividir', join:'Unir', replace:'Reemplazar', match:'Coincidir', test:'Probar', search:'Buscar', find:'Encontrar', filter:'Filtrar', map:'Mapear', reduce:'Reducir', forEach:'ParaCada', some:'Algunos', every:'Todos', includes:'Incluye', indexOf:'IndiceDe', lastIndexOf:'UltimoIndiceDe', push:'Empujar', pop:'Sacar', shift:'Desplazar', unshift:'AgregarInicio', splice:'Empalmar', slice:'Rebanar', concat:'Concatenar', reverse:'Invertir', sort:'Ordenar', keys:'Claves', values:'Valores', entries:'Entradas', has:'Tiene', get:'Obtener', set:'Establecer', delete:'Borrar', clear:'Limpiar', size:'Tamaño', length:'Longitud', constructor:'Constructor', prototype:'Prototipo', instance:'Instancia', class:'Clase', extends:'Extiende', super:'Super', this:'This', new:'Nuevo', return:'Retorno', throw:'Lanzar', try:'Intentar', catch:'Atrapar', finally:'Finalmente', if:'Si', else:'Sino', switch:'Switch', case:'Caso', default:'Defecto', break:'Break', continue:'Continuar', for:'Para', while:'Mientras', do:'Hacer', of:'De', in:'En', let:'Let', const:'Const', var:'Var', function:'Función', async:'Async', await:'Await', promise:'Promesa', then:'Entonces', catch:'Atrapar', finally:'Finalmente', resolve:'Resolver', reject:'Rechazar', all:'Todos', race:'Carrera', any:'Cualquiera', allSettled:'TodosAsentados', fetch:'Obtener', json:'JSON', text:'Texto', blob:'Blob', arrayBuffer:'ArrayBuffer', formData:'FormData', headers:'Encabezados', request:'Solicitud', response:'Respuesta', ok:'Ok', status:'Estado', statusText:'TextoEstado', url:'URL', method:'Método', body:'Cuerpo', mode:'Modo', credentials:'Credenciales', cache:'Caché', redirect:'Redirigir', referrer:'Referente', integrity:'Integridad', keepalive:'MantenerVivo', signal:'Señal', controller:'Controlador', abort:'Abortar', timeout:'TiempoAgotado', event:'Evento', listener:'Oyente', target:'Objetivo', currentTarget:'ObjetivoActual', type:'Tipo', bubbles:'Burbujas', cancelable:'Cancelable', defaultPrevented:'PrevienePorDefecto', preventDefault:'PrevenirDefecto', stopPropagation:'DetenerPropagación', stopImmediatePropagation:'DetenerPropagaciónInmediata', composed:'Compuesto', isTrusted:'EsDeConfianza', timeStamp:'MarcaTiempo', NONE:'NINGUNO', CAPTURING_PHASE:'FASE_CAPTURA', AT_TARGET:'EN_OBJETIVO', BUBBLING_PHASE:'FASE_BURBUJA', initEvent:'InitEvent', initCustomEvent:'InitCustomEvent', initMouseEvent:'InitMouseEvent', initKeyboardEvent:'InitKeyboardEvent', initTouchEvent:'InitTouchEvent', initFocusEvent:'InitFocusEvent', initWheelEvent:'InitWheelEvent', initAnimationEvent:'InitAnimationEvent', initTransitionEvent:'InitTransitionEvent', initMessageEvent:'InitMessageEvent', initPopStateEvent:'InitPopStateEvent', initHashChangeEvent:'InitHashChangeEvent', initPageTransitionEvent:'InitPageTransitionEvent', initStorageEvent:'InitStorageEvent', initBeforeUnloadEvent:'InitBeforeUnloadEvent', initDragEvent:'InitDragEvent', initClipboardEvent:'InitClipboardEvent', initCompositionEvent:'InitCompositionEvent', initInputEvent:'InitInputEvent', initKeyboardEvent:'InitKeyboardEvent', initMouseEvent:'InitMouseEvent', initTouchEvent:'InitTouchEvent', initWheelEvent:'InitWheelEvent', initFocusEvent:'InitFocusEvent', initAnimationEvent:'InitAnimationEvent', initTransitionEvent:'InitTransitionEvent', initMessageEvent:'InitMessageEvent', initPopStateEvent:'InitPopStateEvent', initHashChangeEvent:'InitHashChangeEvent', initPageTransitionEvent:'InitPageTransitionEvent', initStorageEvent:'InitStorageEvent', initBeforeUnloadEvent:'InitBeforeUnloadEvent', initDragEvent:'InitDragEvent', initClipboardEvent:'InitClipboardEvent', initCompositionEvent:'InitCompositionEvent', initInputEvent:'InitInputEvent'}},
  pt: {name:'Portuguese', native:'Português', dir:'ltr', t:{
    nav:{home:'Início', career:'Carreira', match:'Partida', squad:'Elenco', transfers:'Transferências', settings:'Configurações'},
    career:{new:'Nova carreira', load:'Carregar', save:'Salvar', player:'Jogador', manager:'Treinador', age:'Idade', nationality:'Nacionalidade', position:'Posição', club:'Clube', league:'Liga', overall:'Geral', potential:'Potencial', value:'Valor', wage:'Salário', contract:'Contrato', morale:'Moral', form:'Forma', fitness:'Condição', attributes:'Atributos', stats:'Estatísticas', history:'Histórico', retire:'Aposentar', offers:'Ofertas', accept:'Aceitar', reject:'Recusar', negotiate:'Negociar', sign:'Contratar', release:'Liberar', loan:'Empréstimo', transferList:'Lista transferências', scouting:'Olheiros', shortlist:'Favoritos', budget:'Orçamento', board:'Diretoria', objectives:'Objetivos', season:'Temporada', week:'Semana', day:'Dia', matchDay:'Dia de jogo', training:'Treino', tactics:'Táticas', lineup:'Escalação', subs:'Reservas', bench:'Banco', formation:'Formação', mentality:'Mentalidade', instructions:'Instruções', friendly:'Amistoso', leagueMatch:'Liga', cup:'Copa', continental:'Continental', result:'Resultado', win:'Vitória', draw:'Empate', loss:'Derrota', goals:'Gols', assists:'Assistências', cleanSheets:'Gols sofridos 0', yellowCards:'Amarelos', redCards:'Vermelhos', motm:'Melhor em campo', rating:'Avaliação'},
    match:{kickoff:'Início', halfTime:'Intervalo', fullTime:'Fim', extraTime:'Prorrogação', penalties:'Pênaltis', minute:'min', addedTime:'+', possession:'Posse', shots:'Chutes', onTarget:'No alvo', corners:'Escanteios', fouls:'Faltas', offsides:'Impedimentos', saves:'Defesas', passAccuracy:'Prec. passes', tactics:'Táticas', subs:'Substituições', makeSub:'Substituir', pause:'Pausar', speed:'Velocidade', sim:'Simular', comment:'Comentário', events:'Eventos', timeline:'Linha tempo', goal:'GOL!', ownGoal:'Gol contra', penalty:'Pênalti', missedPenalty:'Pênalti perdido', yellowCard:'Amarelo', redCard:'Vermelho', injury:'Lesão', substitution:'Substituição', varCheck:'VAR', varOverturned:'VAR anulado', motm:'Melhor em campo'},
    squad:{goalkeepers:'Goleiros', defenders:'Zagueiros', midfielders:'Meias', forwards:'Atacantes', startingXI:'Titulares', substitutes:'Reservas', reserves:'Reservas', youth:'Base', search:'Buscar', filter:'Filtrar', sort:'Ordenar', name:'Nome', ovr:'GER', pot:'POT', age:'Idade', pos:'Pos', val:'Valor', wag:'Salário', con:'Contrato', mor:'Moral', frm:'Forma', fit:'Cond.'},
    transfers:{search:'Buscar jogadores', offers:'Ofertas recebidas', made:'Ofertas feitas', completed:'Concluídos', freeAgents:'Livres', loanList:'Lista empréstimos', transferList:'Lista transferências', scoutingReports:'Relatórios', shortlist:'Favoritos', makeOffer:'Oferecer', bid:'Oferta', wages:'Salário', agentFee:'Taxa agente', signingBonus:'Bônus assinatura', sellOnClause:'% revenda', releaseClause:'Cláusula', contractLength:'Anos', squadRole:'Papel', keyPlayer:'Jogador chave', firstTeam:'Titular', rotation:'Rotação', backup:'Reserva', youth:'Base', reject:'Recusar', accept:'Aceitar', counter:'Contraoferta', withdraw:'Retirar', negotiate:'Negociar'},
    settings:{language:'Idioma', vibration:'Vibração', sounds:'Sons', music:'Música', effects:'Efeitos', masterVolume:'Volume geral', musicVolume:'Volume música', effectsVolume:'Volume efeitos', notifications:'Notificações', autoSave:'Salvar auto', theme:'Tema', dark:'Escuro', light:'Claro', system:'Sistema', data:'Dados', clearCache:'Limpar cache', exportSave:'Exportar', importSave:'Importar', resetSettings:'Redefinir', about:'Sobre', version:'Versão', credits:'Créditos', privacy:'Privacidade', terms:'Termos'},
    common:{yes:'Sim', no:'Não', ok:'OK', cancel:'Cancelar', confirm:'Confirmar', back:'Voltar', next:'Próximo', previous:'Anterior', save:'Salvar', load:'Carregar', delete:'Excluir', edit:'Editar', create:'Criar', search:'Buscar', filter:'Filtrar', sort:'Ordenar', none:'Nenhum', all:'Todos', unknown:'Desconhecido', loading:'Carregando...', error:'Erro', success:'Sucesso', warning:'Aviso', info:'Info', close:'Fechar', apply:'Aplicar', reset:'Redefinir', default:'Padrão', on:'Ligado', off:'Desligado', high:'Alto', medium:'Médio', low:'Baixo', auto:'Auto', manual:'Manual', play:'Jogar', pause:'Pausar', stop:'Parar', restart:'Reiniciar', continue:'Continuar', quit:'Sair', exit:'Sair', menu:'Menu', home:'Início', settings:'Configurações', help:'Ajuda', about:'Sobre', credits:'Créditos', version:'Versão', update:'Atualização', available:'Disponível', installed:'Instalado', online:'Online', offline:'Offline', connected:'Conectado', disconnected:'Desconectado', retry:'Tentar novamente', ignore:'Ignorar', abort:'Abortar', skip:'Pular', finish:'Finalizar', complete:'Completo', incomplete:'Incompleto', pending:'Pendente', approved:'Aprovado', rejected:'Rejeitado', cancelled:'Cancelado', expired:'Expirado', active:'Ativo', inactive:'Inativo', enabled:'Ativado', disabled:'Desativado', visible:'Visível', hidden:'Oculto', locked:'Bloqueado', unlocked:'Desbloqueado', selected:'Selecionado', deselected:'Desselecionado', checked:'Marcado', unchecked:'Desmarcado', filled:'Preenchido', empty:'Vazio', full:'Cheio', partial:'Parcial', total:'Total', average:'Média', minimum:'Mínimo', maximum:'Máximo', current:'Atual', previous:'Anterior', next:'Próximo', first:'Primeiro', last:'Último', new:'Novo', old:'Velho', recent:'Recente', popular:'Popular', featured:'Destaque', recommended:'Recomendado', trending:'Tendência', latest:'Mais recente', oldest:'Mais antigo', newest:'Mais novo', best:'Melhor', worst:'Pior', top:'Topo', bottom:'Base', left:'Esquerda', right:'Direita', up:'Cima', down:'Baixo', center:'Centro', middle:'Meio', start:'Início', end:'Fim', begin:'Começar', finish:'Terminar', ready:'Pronto', busy:'Ocupado', idle:'Ocioso', waiting:'Aguardando', processing:'Processando', completed:'Concluído', failed:'Falhou', succeeded:'Sucesso', error:'Erro', warning:'Aviso', info:'Informação', debug:'Depuração', trace:'Rastreamento', log:'Log', message:'Mensagem', detail:'Detalhe', stack:'Pilha', line:'Linha', column:'Coluna', file:'Arquivo', function:'Função', variable:'Variável', object:'Objeto', array:'Array', string:'String', number:'Número', boolean:'Booleano', null:'Nulo', undefined:'Indefinido', date:'Data', time:'Hora', timestamp:'Timestamp', timezone:'Fuso horário', locale:'Locale', language:'Idioma', currency:'Moeda', format:'Formato', parse:'Parsear', stringify:'Stringificar', encode:'Codificar', decode:'Decodificar', compress:'Comprimir', decompress:'Descomprimir', encrypt:'Criptografar', decrypt:'Descriptografar', hash:'Hash', sign:'Assinar', verify:'Verificar', generate:'Gerar', validate:'Validar', sanitize:'Sanitizar', escape:'Escape', unescape:'Unescape', trim:'Trim', pad:'Preencher', slice:'Fatiar', split:'Dividir', join:'Juntar', replace:'Substituir', match:'Corresponder', test:'Testar', search:'Buscar', find:'Encontrar', filter:'Filtrar', map:'Mapear', reduce:'Reduzir', forEach:'ParaCada', some:'Alguns', every:'Todos', includes:'Inclui', indexOf:'IndiceDe', lastIndexOf:'UltimoIndiceDe', push:'Empurrar', pop:'Remover', shift:'Deslocar', unshift:'AdicionarInicio', splice:'Emendar', slice:'Fatiar', concat:'Concatenar', reverse:'Inverter', sort:'Ordenar', keys:'Chaves', values:'Valores', entries:'Entradas', has:'Tem', get:'Obter', set:'Definir', delete:'Deletar', clear:'Limpar', size:'Tamanho', length:'Comprimento', constructor:'Construtor', prototype:'Protótipo', instance:'Instância', class:'Classe', extends:'Estende', super:'Super', this:'This', new:'Novo', return:'Retornar', throw:'Lançar', try:'Tentar', catch:'Capturar', finally:'Finalmente', if:'Se', else:'Senão', switch:'Switch', case:'Caso', default:'Padrão', break:'Break', continue:'Continuar', for:'Para', while:'Enquanto', do:'Fazer', of:'De', in:'Em', let:'Let', const:'Const', var:'Var', function:'Função', async:'Async', await:'Await', promise:'Promise', then:'Then', catch:'Catch', finally:'Finally', resolve:'Resolver', reject:'Rejeitar', all:'All', race:'Race', any:'Any', allSettled:'AllSettled', fetch:'Fetch', json:'JSON', text:'Text', blob:'Blob', arrayBuffer:'ArrayBuffer', formData:'FormData', headers:'Headers', request:'Request', response:'Response', ok:'Ok', status:'Status', statusText:'StatusText', url:'URL', method:'Method', body:'Body', mode:'Mode', credentials:'Credentials', cache:'Cache', redirect:'Redirect', referrer:'Referrer', integrity:'Integrity', keepalive:'Keepalive', signal:'Signal', controller:'Controller', abort:'Abort', timeout:'Timeout', event:'Event', listener:'Listener', target:'Target', currentTarget:'CurrentTarget', type:'Type', bubbles:'Bubbles', cancelable:'Cancelable', defaultPrevented:'DefaultPrevented', preventDefault:'PreventDefault', stopPropagation:'StopPropagation', stopImmediatePropagation:'StopImmediatePropagation', composed:'Composed', isTrusted:'IsTrusted', timeStamp:'TimeStamp', NONE:'NONE', CAPTURING_PHASE:'CAPTURING_PHASE', AT_TARGET:'AT_TARGET', BUBBLING_PHASE:'BUBBLING_PHASE', initEvent:'InitEvent', initCustomEvent:'InitCustomEvent', initMouseEvent:'InitMouseEvent', initKeyboardEvent:'InitKeyboardEvent', initTouchEvent:'InitTouchEvent', initFocusEvent:'InitFocusEvent', initWheelEvent:'InitWheelEvent', initAnimationEvent:'InitAnimationEvent', initTransitionEvent:'InitTransitionEvent', initMessageEvent:'InitMessageEvent', initPopStateEvent:'InitPopStateEvent', initHashChangeEvent:'InitHashChangeEvent', initPageTransitionEvent:'InitPageTransitionEvent', initStorageEvent:'InitStorageEvent', initBeforeUnloadEvent:'InitBeforeUnloadEvent', initDragEvent:'InitDragEvent', initClipboardEvent:'InitClipboardEvent', initCompositionEvent:'InitCompositionEvent', initInputEvent:'InitInputEvent', initKeyboardEvent:'InitKeyboardEvent', initMouseEvent:'InitMouseEvent', initTouchEvent:'InitTouchEvent', initWheelEvent:'InitWheelEvent', initFocusEvent:'InitFocusEvent', initAnimationEvent:'InitAnimationEvent', initTransitionEvent:'InitTransitionEvent', initMessageEvent:'InitMessageEvent', initPopStateEvent:'InitPopStateEvent', initHashChangeEvent:'InitHashChangeEvent', initPageTransitionEvent:'InitPageTransitionEvent', initStorageEvent:'InitStorageEvent', initBeforeUnloadEvent:'InitBeforeUnloadEvent', initDragEvent:'InitDragEvent', initClipboardEvent:'InitClipboardEvent', initCompositionEvent:'InitCompositionEvent', initInputEvent:'InitInputEvent'}},
  de: {name:'German', native:'Deutsch', dir:'ltr', t:{
    nav:{home:'Start', career:'Karriere', match:'Spiel', squad:'Kader', transfers:'Transfers', settings:'Einstellungen'},
    career:{new:'Neue Karriere', load:'Laden', save:'Speichern', player:'Spieler', manager:'Trainer', age:'Alter', nationality:'Nationalität', position:'Position', club:'Verein', league:'Liga', overall:'Gesamt', potential:'Potenzial', value:'Marktwert', wage:'Gehalt', contract:'Vertrag', morale:'Moral', form:'Form', fitness:'Fitness', attributes:'Attribute', stats:'Stats', history:'Historie', retire:'Karriereende', offers:'Angebote', accept:'Annehmen', reject:'Ablehnen', negotiate:'Verhandeln', sign:'Unterschreiben', release:'Freigeben', loan:'Leihe', transferList:'Transferliste', scouting:'Scouting', shortlist:'Merkliste', budget:'Budget', board:'Vorstand', objectives:'Ziele', season:'Saison', week:'Woche', day:'Tag', matchDay:'Spieltag', training:'Training', tactics:'Taktik', lineup:'Aufstellung', subs:'Einwechslungen', bench:'Bank', formation:'Formation', mentality:'Mentalität', instructions:'Anweisungen', friendly:'Freundschaft', leagueMatch:'Liga', cup:'Pokal', continental:'International', result:'Ergebnis', win:'Sieg', draw:'Unentschieden', loss:'Niederlage', goals:'Tore', assists:'Vorlagen', cleanSheets:'Zu Null', yellowCards:'Gelb', redCards:'Rot', motm:'Spieler des Spiels', rating:'Bewertung'},
    match:{kickoff:'Anpfiff', halfTime:'Halbzeit', fullTime:'Abpfiff', extraTime:'Verlängerung', penalties:'Elfmeterschießen', minute:'Min', addedTime:'+', possession:'Ballbesitz', shots:'Schüsse', onTarget:'Aufs Tor', corners:'Ecken', fouls:'Fouls', offsides:'Abseits', saves:'Paraden', passAccuracy:'Passquote', tactics:'Taktik', subs:'Wechsel', makeSub:'Wechseln', pause:'Pause', speed:'Geschwindigkeit', sim:'Simulieren', comment:'Kommentar', events:'Ereignisse', timeline:'Timeline', goal:'TOR!', ownGoal:'Eigentor', penalty:'Elfmeter', missedPenalty:'Elfmeter verschossen', yellowCard:'Gelbe Karte', redCard:'Rote Karte', injury:'Verletzung', substitution:'Auswechslung', varCheck:'VAR-Check', varOverturned:'VAR aufgehoben', motm:'Spieler des Spiels'},
    squad:{goalkeepers:'Torhüter', defenders:'Abwehr', midfielders:'Mittelfeld', forwards:'Sturm', startingXI:'Startelf', substitutes:'Ersatzbank', reserves:'Reserve', youth:'Jugend', search:'Suchen', filter:'Filtern', sort:'Sortieren', name:'Name', ovr:'GES', pot:'POT', age:'Alter', pos:'Pos', val:'Wert', wag:'Gehalt', con:'Vertrag', mor:'Moral', frm:'Form', fit:'Fit'},
    transfers:{search:'Spieler suchen', offers:'Angebote erhalten', made:'Angebote gemacht', completed:'Abgeschlossen', freeAgents:'Vertragslose', loanList:'Leihliste', transferList:'Transferliste', scoutingReports:'Scouting-Berichte', shortlist:'Merkliste', makeOffer:'Angebot machen', bid:'Gebot', wages:'Gehalt', agentFee:'Beraterprovision', signingBonus:'Handgeld', sellOnClause:'Weiterverkauf %', releaseClause:'Ausstiegsklausel', contractLength:'Jahre', squadRole:'Rolle', keyPlayer:'Schlüsselspieler', firstTeam:'Stammkraft', rotation:'Rotation', backup:'Ergänzung', youth:'Jugend', reject:'Ablehnen', accept:'Annehmen', counter:'Gegenangebot', withdraw:'Zurückziehen', negotiate:'Verhandeln'},
    settings:{language:'Sprache', vibration:'Vibration', sounds:'Sounds', music:'Musik', effects:'Effekte', masterVolume:'Hauptlautstärke', musicVolume:'Musiklautstärke', effectsVolume:'Effektlautstärke', notifications:'Benachrichtigungen', autoSave:'Autosave', theme:'Design', dark:'Dunkel', light:'Hell', system:'System', data:'Daten', clearCache:'Cache leeren', exportSave:'Exportieren', importSave:'Importieren', resetSettings:'Zurücksetzen', about:'Info', version:'Version', credits:'Credits', privacy:'Datenschutz', terms:'AGB'},
    common:{yes:'Ja', no:'Nein', ok:'OK', cancel:'Abbrechen', confirm:'Bestätigen', back:'Zurück', next:'Weiter', previous:'Zurück', save:'Speichern', load:'Laden', delete:'Löschen', edit:'Bearbeiten', create:'Erstellen', search:'Suchen', filter:'Filtern', sort:'Sortieren', none:'Keine', all:'Alle', unknown:'Unbekannt', loading:'Lädt...', error:'Fehler', success:'Erfolg', warning:'Warnung', info:'Info', close:'Schließen', apply:'Anwenden', reset:'Zurücksetzen', default:'Standard', on:'Ein', off:'Aus', high:'Hoch', medium:'Mittel', low:'Niedrig', auto:'Auto', manual:'Manuell', play:'Spielen', pause:'Pause', stop:'Stopp', restart:'Neustart', continue:'Fortsetzen', quit:'Beenden', exit:'Verlassen', menu:'Menü', home:'Start', settings:'Einstellungen', help:'Hilfe', about:'Info', credits:'Credits', version:'Version', update:'Update', available:'Verfügbar', installed:'Installiert', online:'Online', offline:'Offline', connected:'Verbunden', disconnected:'Getrennt', retry:'Wiederholen', ignore:'Ignorieren', abort:'Abbrechen', skip:'Überspringen', finish:'Beenden', complete:'Vollständig', incomplete:'Unvollständig', pending:'Ausstehend', approved:'Genehmigt', rejected:'Abgelehnt', cancelled:'Storniert', expired:'Abgelaufen', active:'Aktiv', inactive:'Inaktiv', enabled:'Aktiviert', disabled:'Deaktiviert', visible:'Sichtbar', hidden:'Versteckt', locked:'Gesperrt', unlocked:'Entsperrt', selected:'Ausgewählt', deselected:'Abgewählt', checked:'Markiert', unchecked:'Nicht markiert', filled:'Ausgefüllt', empty:'Leer', full:'Voll', partial:'Teilweise', total:'Gesamt', average:'Durchschnitt', minimum:'Minimum', maximum:'Maximum', current:'Aktuell', previous:'Vorherig', next:'Nächste', first:'Erste', last:'Letzte', new:'Neu', old:'Alt', recent:'Kürzlich', popular:'Beliebt', featured:'Empfohlen', recommended:'Empfohlen', trending:'Trending', latest:'Neueste', oldest:'Älteste', newest:'Neueste', best:'Beste', worst:'Schlechteste', top:'Oben', bottom:'Unten', left:'Links', right:'Rechts', up:'Oben', down:'Unten', center:'Mitte', middle:'Mitte', start:'Start', end:'Ende', begin:'Beginnen', finish:'Beenden', ready:'Bereit', busy:'Beschäftigt', idle:'Untätig', waiting:'Wartend', processing:'Verarbeitend', completed:'Abgeschlossen', failed:'Fehlgeschlagen', succeeded:'Erfolgreich', error:'Fehler', warning:'Warnung', info:'Info', debug:'Debug', trace:'Trace', log:'Log', message:'Nachricht', detail:'Detail', stack:'Stack', line:'Zeile', column:'Spalte', file:'Datei', function:'Funktion', variable:'Variable', object:'Objekt', array:'Array', string:'String', number:'Zahl', boolean:'Boolean', null:'Null', undefined:'Undefiniert', date:'Datum', time:'Zeit', timestamp:'Zeitstempel', timezone:'Zeitzone', locale:'Locale', language:'Sprache', currency:'Währung', format:'Format', parse:'Parsen', stringify:'Stringify', encode:'Encodieren', decode:'Decodieren', compress:'Komprimieren', decompress:'Dekomprimieren', encrypt:'Verschlüsseln', decrypt:'Entschlüsseln', hash:'Hash', sign:'Signieren', verify:'Verifizieren', generate:'Generieren', validate:'Validieren', sanitize:'Bereinigen', escape:'Escapen', unescape:'Unescapen', trim:'Trimmen', pad:'Padden', slice:'Slicen', split:'Splitten', join:'Joinen', replace:'Ersetzen', match:'Matchen', test:'Testen', search:'Suchen', find:'Finden', filter:'Filtern', map:'Mappen', reduce:'Reduzieren', forEach:'ForEach', some:'Some', every:'Every', includes:'Includes', indexOf:'IndexOf', lastIndexOf:'LastIndexOf', push:'Push', pop:'Pop', shift:'Shift', unshift:'Unshift', splice:'Splicen', slice:'Slicen', concat:'Concat', reverse:'Umkehren', sort:'Sortieren', keys:'Keys', values:'Values', entries:'Entries', has:'Has', get:'Get', set:'Set', delete:'Delete', clear:'Clear', size:'Size', length:'Length', constructor:'Constructor', prototype:'Prototype', instance:'Instance', class:'Klasse', extends:'Extends', super:'Super', this:'This', new:'New', return:'Return', throw:'Throw', try:'Try', catch:'Catch', finally:'Finally', if:'If', else:'Else', switch:'Switch', case:'Case', default:'Default', break:'Break', continue:'Continue', for:'For', while:'While', do:'Do', of:'Of', in:'In', let:'Let', const:'Const', var:'Var', function:'Function', async:'Async', await:'Await', promise:'Promise', then:'Then', catch:'Catch', finally:'Finally', resolve:'Resolve', reject:'Reject', all:'All', race:'Race', any:'Any', allSettled:'AllSettled', fetch:'Fetch', json:'JSON', text:'Text', blob:'Blob', arrayBuffer:'ArrayBuffer', formData:'FormData', headers:'Headers', request:'Request', response:'Response', ok:'Ok', status:'Status', statusText:'StatusText', url:'URL', method:'Method', body:'Body', mode:'Mode', credentials:'Credentials', cache:'Cache', redirect:'Redirect', referrer:'Referrer', integrity:'Integrity', keepalive:'Keepalive', signal:'Signal', controller:'Controller', abort:'Abort', timeout:'Timeout', event:'Event', listener:'Listener', target:'Target', currentTarget:'CurrentTarget', type:'Type', bubbles:'Bubbles', cancelable:'Cancelable', defaultPrevented:'DefaultPrevented', preventDefault:'PreventDefault', stopPropagation:'StopPropagation', stopImmediatePropagation:'StopImmediatePropagation', composed:'Composed', isTrusted:'IsTrusted', timeStamp:'TimeStamp', NONE:'NONE', CAPTURING_PHASE:'CAPTURING_PHASE', AT_TARGET:'AT_TARGET', BUBBLING_PHASE:'BUBBLING_PHASE', initEvent:'InitEvent', initCustomEvent:'InitCustomEvent', initMouseEvent:'InitMouseEvent', initKeyboardEvent:'InitKeyboardEvent', initTouchEvent:'InitTouchEvent', initFocusEvent:'InitFocusEvent', initWheelEvent:'InitWheelEvent', initAnimationEvent:'InitAnimationEvent', initTransitionEvent:'InitTransitionEvent', initMessageEvent:'InitMessageEvent', initPopStateEvent:'InitPopStateEvent', initHashChangeEvent:'InitHashChangeEvent', initPageTransitionEvent:'InitPageTransitionEvent', initStorageEvent:'InitStorageEvent', initBeforeUnloadEvent:'InitBeforeUnloadEvent', initDragEvent:'InitDragEvent', initClipboardEvent:'InitClipboardEvent', initCompositionEvent:'InitCompositionEvent', initInputEvent:'InitInputEvent', initKeyboardEvent:'InitKeyboardEvent', initMouseEvent:'InitMouseEvent', initTouchEvent:'InitTouchEvent', initWheelEvent:'InitWheelEvent', initFocusEvent:'InitFocusEvent', initAnimationEvent:'InitAnimationEvent', initTransitionEvent:'InitTransitionEvent', initMessageEvent:'InitMessageEvent', initPopStateEvent:'InitPopStateEvent', initHashChangeEvent:'InitHashChangeEvent', initPageTransitionEvent:'InitPageTransitionEvent', initStorageEvent:'InitStorageEvent', initBeforeUnloadEvent:'InitBeforeUnloadEvent', initDragEvent:'InitDragEvent', initClipboardEvent:'InitClipboardEvent', initCompositionEvent:'InitCompositionEvent', initInputEvent:'InitInputEvent'}},
  ru: {name:'Russian', native:'Русский', dir:'ltr', t:{
    nav:{home:'Главная', career:'Карьера', match:'Матч', squad:'Состав', transfers:'Трансферы', settings:'Настройки'},
    career:{new:'Новая карьера', load:'Загрузить', save:'Сохранить', player:'Игрок', manager:'Тренер', age:'Возраст', nationality:'Национальность', position:'Позиция', club:'Клуб', league:'Лига', overall:'Общий', potential:'Потенциал', value:'Стоимость', wage:'Зарплата', contract:'Контракт', morale:'Мораль', form:'Форма', fitness:'Физика', attributes:'Атрибуты', stats:'Статы', history:'История', retire:'Уйти на пенсию', offers:'Офферы', accept:'Принять', reject:'Отклонить', negotiate:'Переговоры', sign:'Подписать', release:'Уволить', loan:'Аренда', transferList:'Трансфер-лист', scouting:'Скаутинг', shortlist:'Избранное', budget:'Бюджет', board:'Совет', objectives:'Цели', season:'Сезон', week:'Неделя', day:'День', matchDay:'День матча', training:'Тренировка', tactics:'Тактика', lineup:'Состав', subs:'Замена', bench:'Скамья', formation:'Формация', mentality:'Менталитет', instructions:'Инструкции', friendly:'Дружеский', leagueMatch:'Чемпионат', cup:'Кубок', continental:'Континентальный', result:'Результат', win:'Победа', draw:'Ничья', loss:'Поражение', goals:'Голы', assists:'Ассисты', cleanSheets:'Сухие матчи', yellowCards:'Жёлтые', redCards:'Красные', motm:'Лучший игрок', rating:'Рейтинг'},
    match:{kickoff:'Начало', halfTime:'Перерыв', fullTime:'Конец', extraTime:'Доп. время', penalties:'Пенальти', minute:'мин', addedTime:'+', possession:'Владение', shots:'Удары', onTarget:'В створ', corners:'Угловые', fouls:'Фолы', offsides:'Оффсайды', saves:'Сэйвы', passAccuracy:'Точн. пасов', tactics:'Тактика', subs:'Замены', makeSub:'Заменить', pause:'Пауза', speed:'Скорость', sim:'Симуляция', comment:'Комментарий', events:'События', timeline:'Хроника', goal:'ГОЛ!', ownGoal:'Автогол', penalty:'Пенальти', missedPenalty:'Промах', yellowCard:'Жёлтая', redCard:'Красная', injury:'Травма', substitution:'Замена', varCheck:'Проверка VAR', varOverturned:'VAR отменил', motm:'Лучший игрок'},
    squad:{goalkeepers:'Вратари', defenders:'Защитники', midfielders:'Полузащитники', forwards:'Нападающие', startingXI:'База', substitutes:'Запасные', reserves:'Резерв', youth:'Молодёжь', search:'Поиск', filter:'Фильтр', sort:'Сорт', name:'Имя', ovr:'ОБЩ', pot:'ПОТ', age:'Возр', pos:'Поз', val:'Цена', wag:'Зарп', con:'Конт', mor:'Мор', frm:'Форм', fit:'Физ'},
    transfers:{search:'Поиск игроков', offers:'Полученные офферы', made:'Сделанные офферы', completed:'Завершённые', freeAgents:'Свободные агенты', loanList:'Список аренды', transferList:'Трансфер-лист', scoutingReports:'Отчёты скаутинга', shortlist:'Избранное', makeOffer:'Сделать оффер', bid:'Ставка', wages:'Зарплата', agentFee:'Вознаграждение агента', signingBonus:'Бонус за подпись', sellOnClause:'% перепродажи', releaseClause:'Условие расторжения', contractLength:'Лет', squadRole:'Роль', keyPlayer:'Ключевой игрок', firstTeam:'Основной состав', rotation:'Ротация', backup:'Резерв', youth:'Молодёжь', reject:'Отклонить', accept:'Принять', counter:'Контраредложение', withdraw:'Отозвать', negotiate:'Переговорить'},
    settings:{language:'Язык', vibration:'Вибрация', sounds:'Звуки', music:'Музыка', effects:'Эффекты', masterVolume:'Общая громкость', musicVolume:'Громкость музыки', effectsVolume:'Громкость эффектов', notifications:'Уведомления', autoSave:'Автосохранение', theme:'Тема', dark:'Тёмная', light:'Светлая', system:'Системная', data:'Данные', clearCache:'Очистить кэш', exportSave:'Экспорт', importSave:'Импорт', resetSettings:'Сброс', about:'О программе', version:'Версия', credits:'Авторы', privacy:'Приватность', terms:'Условия'},
    common:{yes:'Да', no:'Нет', ok:'ОК', cancel:'Отмена', confirm:'Подтвердить', back:'Назад', next:'Далее', previous:'Назад', save:'Сохранить', load:'Загрузить', delete:'Удалить', edit:'Редактировать', create:'Создать', search:'Поиск', filter:'Фильтр', sort:'Сортировка', none:'Нет', all:'Все', unknown:'Неизвестно', loading:'Загрузка...', error:'Ошибка', success:'Успех', warning:'Предупреждение', info:'Инфо', close:'Закрыть', apply:'Применить', reset:'Сброс', default:'По умолчанию', on:'Вкл', off:'Выкл', high:'Высоко', medium:'Средне', low:'Низко', auto:'Авто', manual:'Ручной', play:'Играть', pause:'Пауза', stop:'Стоп', restart:'Рестарт', continue:'Продолжить', quit:'Выйти', exit:'Выход', menu:'Меню', home:'Главная', settings:'Настройки', help:'Помощь', about:'О программе', credits:'Авторы', version:'Версия', update:'Обновление', available:'Доступно', installed:'Установлено', online:'Онлайн', offline:'Офлайн', connected:'Подключено', disconnected:'Отключено', retry:'Повторить', ignore:'Игнорировать', abort:'Прервать', skip:'Пропустить', finish:'Завершить', complete:'Готово', incomplete:'Не завершено', pending:'Ожидает', approved:'Одобрено', rejected:'Отклонено', cancelled:'Отменено', expired:'Истёк', active:'Активно', inactive:'Неактивно', enabled:'Включено', disabled:'Выключено', visible:'Видно', hidden:'Скрыто', locked:'Заблокировано', unlocked:'Разблокировано', selected:'Выбрано', deselected:'Снято', checked:'Отмечено', unchecked:'Не отмечено', filled:'Заполнено', empty:'Пусто', full:'Полно', partial:'Частично', total:'Всего', average:'Среднее', minimum:'Мин', maximum:'Макс', current:'Текущее', previous:'Предыдущее', next:'Следующее', first:'Первое', last:'Последнее', new:'Новое', old:'Старое', recent:'Недавние', popular:'Популярные', featured:'Рекомендуемые', recommended:'Рекомендуемые', trending:'Тренды', latest:'Последние', oldest:'Старейшие', newest:'Новейшие', best:'Лучшие', worst:'Худшие', top:'Топ', bottom:'Низ', left:'Лево', right:'Право', up:'Вверх', down:'Вниз', center:'Центр', middle:'Середина', start:'Старт', end:'Финиш', begin:'Начало', finish:'Конец', ready:'Готово', busy:'Занято', idle:'Простой', waiting:'Ожидание', processing:'Обработка', completed:'Выполнено', failed:'Ошибка', succeeded:'Успех', error:'Ошибка', warning:'Предупреждение', info:'Инфо', debug:'Отладка', trace:'Трассировка', log:'Лог', message:'Сообщение', detail:'Деталь', stack:'Стек', line:'Строка', column:'Столбец', file:'Файл', function:'Функция', variable:'Переменная', object:'Объект', array:'Массив', string:'Строка', number:'Число', boolean:'Булево', null:'Ноль', undefined:'Неопределено', date:'Дата', time:'Время', timestamp:'Временная метка', timezone:'Часовой пояс', locale:'Локаль', language:'Язык', currency:'Валюта', format:'Формат', parse:'Парсинг', stringify:'Строковое представление', encode:'Кодировать', decode:'Декодировать', compress:'Сжать', decompress:'Распаковать', encrypt:'Зашифровать', decrypt:'Расшифровать', hash:'Хеш', sign:'Подписать', verify:'Проверить', generate:'Генерировать', validate:'Валидировать', sanitize:'Очистить', escape:'Экранировать', unescape:'Раскодировать', trim:'Обрезать', pad:'Дополнить', slice:'Срез', split:'Разделить', join:'Объединить', replace:'Заменить', match:'Совпадение', test:'Тест', search:'Поиск', find:'Найти', filter:'Фильтр', map:'Мап', reduce:'Редуцировать', forEach:'Для каждого', some:'Некоторые', every:'Все', includes:'Включает', indexOf:'Индекс', lastIndexOf:'Последний индекс', push:'Добавить', pop:'Убрать', shift:'Сдвиг', unshift:'Добавить в начало', splice:'Удалить', slice:'Срез', concat:'Конкат', reverse:'Реверс', sort:'Сорт', keys:'Ключи', values:'Значения', entries:'Записи', has:'Есть', get:'Получить', set:'Установить', delete:'Удалить', clear:'Очистить', size:'Размер', length:'Длина', constructor:'Конструктор', prototype:'Прототип', instance:'Экземпляр', class:'Класс', extends:'Расширяет', super:'Супер', this:'This', new:'Новый', return:'Вернуть', throw:'Бросить', try:'Попробовать', catch:'Поймать', finally:'В конце', if:'Если', else:'Иначе', switch:'Switch', case:'Case', default:'Default', break:'Break', continue:'Continue', for:'For', while:'While', do:'Do', of:'Of', in:'In', let:'Let', const:'Const', var:'Var', function:'Function', async:'Async', await:'Await', promise:'Promise', then:'Then', catch:'Catch', finally:'Finally', resolve:'Resolve', reject:'Reject', all:'All', race:'Race', any:'Any', allSettled:'AllSettled', fetch:'Fetch', json:'JSON', text:'Text', blob:'Blob', arrayBuffer:'ArrayBuffer', formData:'FormData', headers:'Headers', request:'Request', response:'Response', ok:'Ok', status:'Status', statusText:'StatusText', url:'URL', method:'Method', body:'Body', mode:'Mode', credentials:'Credentials', cache:'Cache', redirect:'Redirect', referrer:'Referrer', integrity:'Integrity', keepalive:'Keepalive', signal:'Signal', controller:'Controller', abort:'Abort', timeout:'Timeout', event:'Event', listener:'Listener', target:'Target', currentTarget:'CurrentTarget', type:'Type', bubbles:'Bubbles', cancelable:'Cancelable', defaultPrevented:'DefaultPrevented', preventDefault:'PreventDefault', stopPropagation:'StopPropagation', stopImmediatePropagation:'StopImmediatePropagation', composed:'Composed', isTrusted:'IsTrusted', timeStamp:'TimeStamp', NONE:'NONE', CAPTURING_PHASE:'CAPTURING_PHASE', AT_TARGET:'AT_TARGET', BUBBLING_PHASE:'BUBBLING_PHASE', initEvent:'InitEvent', initCustomEvent:'InitCustomEvent', initMouseEvent:'InitMouseEvent', initKeyboardEvent:'InitKeyboardEvent', initTouchEvent:'InitTouchEvent', initFocusEvent:'InitFocusEvent', initWheelEvent:'InitWheelEvent', initAnimationEvent:'InitAnimationEvent', initTransitionEvent:'InitTransitionEvent', initMessageEvent:'InitMessageEvent', initPopStateEvent:'InitPopStateEvent', initHashChangeEvent:'InitHashChangeEvent', initPageTransitionEvent:'InitPageTransitionEvent', initStorageEvent:'InitStorageEvent', initBeforeUnloadEvent:'InitBeforeUnloadEvent', initDragEvent:'InitDragEvent', initClipboardEvent:'InitClipboardEvent', initCompositionEvent:'InitCompositionEvent', initInputEvent:'InitInputEvent', initKeyboardEvent:'InitKeyboardEvent', initMouseEvent:'InitMouseEvent', initTouchEvent:'InitTouchEvent', initWheelEvent:'InitWheelEvent', initFocusEvent:'InitFocusEvent', initAnimationEvent:'InitAnimationEvent', initTransitionEvent:'InitTransitionEvent', initMessageEvent:'InitMessageEvent', initPopStateEvent:'InitPopStateEvent', initHashChangeEvent:'InitHashChangeEvent', initPageTransitionEvent:'InitPageTransitionEvent', initStorageEvent:'InitStorageEvent', initBeforeUnloadEvent:'InitBeforeUnloadEvent', initDragEvent:'InitDragEvent', initClipboardEvent:'InitClipboardEvent', initCompositionEvent:'InitCompositionEvent', initInputEvent:'InitInputEvent'}}
};
LANGS.ar = {name:'Arabic', native:'العربية', dir:'rtl', t:{
  nav:{home:'الرئيسية', career:'المسيرة', match:'مباراة', squad:'التشكيلة', transfers:'الانتقالات', settings:'الإعدادات'},
  career:{new:'مسيرة جديدة', load:'تحميل', save:'حفظ', player:'لاعب', manager:'مدرب', age:'العمر', nationality:'الجنسية', position:'المركز', club:'النادي', league:'الدوري', overall:'إجمالي', potential:'الإمكانات', value:'القيمة', wage:'الراتب', contract:'العقد', morale:'المorale', form:'الشكل', fitness:'اللياقة', attributes:'السمات', stats:'الإحصائيات', history:'التاريخ', retire:'اعتزال', offers:'العروض', accept:'قبول', reject:'رفض', negotiate:'تفاوض', sign:'توقيع', release:'إطلاق', loan:'إعارة', transferList:'قائمة الانتقالات', scouting:'الكشافة', shortlist:'القائمة المختصرة', budget:'الميزانية', board:'مجلس الإدارة', objectives:'الأهداف', season:'الموسم', week:'الأسبوع', day:'اليوم', matchDay:'يوم المباراة', training:'التدريب', tactics:'التكتيك', lineup:'التشكيل', subs:'البدلاء', bench:'البدلاء', formation:'التشكيل', mentality:'العقلية', instructions:'التعليمات', friendly:'ودي', leagueMatch:'الدوري', cup:'الكأس', continental:'قاري', result:'النتيجة', win:'فوز', draw:'تعادل', loss:'خسارة', goals:'أهداف', assists:'تمريرات حاسمة', cleanSheets:'شباك نظيفة', yellowCards:'بطاقات صفراء', redCards:'بطاقات حمراء', motm:'أفضل لاعب', rating:'التقييم'},
  match:{kickoff:'انطلاق', halfTime:'النصف', fullTime:'النهاية', extraTime:'وقت إضافي', penalties:'ركلات جزاء', minute:'دقيقة', addedTime:'+', possession:'الاستحواذ', shots:'تسديدات', onTarget:'على المرمى', corners:'ركلات ركنية', fouls:'أخطاء', offsides:'تسلل', saves:'تصديات', passAccuracy:'دقة التمرير', tactics:'التكتيك', subs:'التبديلات', makeSub:'تبديل', pause:'إيقاف', speed:'السرعة', sim:'محاكاة', comment:'تعليق', events:'أحداث', timeline:'الجدول الزمني', goal:'هدف!', ownGoal:'هدف ذاتي', penalty:'ركلة جزاء', missedPenalty:'ركلة ضائعة', yellowCard:'بطاقة صفراء', redCard:'بطاقة حمراء', injury:'إصابة', substitution:'تبديل', varCheck:'فحص VAR', varOverturned:'ألغي بواسطة VAR', motm:'أفضل لاعب'},
  squad:{goalkeepers:'حراس المرمى', defenders:'المدافعون', midfielders:'لاعبو الوسط', forwards:'المهاجمون', startingXI:'التشكيل الأساسي', substitutes:'البدلاء', reserves:'الاحتياط', youth:'الشباب', search:'بحث', filter:'تصفية', sort:'ترتيب', name:'الاسم', ovr:'إجمالي', pot:'إمكانات', age:'العمر', pos:'المركز', val:'القيمة', wag:'الراتب', con:'العقد', mor:'المorale', frm:'الشكل', fit:'اللياقة'},
  transfers:{search:'البحث عن لاعبين', offers:'العروض المستلمة', made:'العروض المقدمة', completed:'المكتملة', freeAgents:'الوكلاء الأحرار', loanList:'قائمة الإعارة', transferList:'قائمة الانتقالات', scoutingReports:'تقارير الكشافة', shortlist:'القائمة المختصرة', makeOffer:'تقديم عرض', bid:'المزايدة', wages:'الأجور', agentFee:'رسوم الوكيل', signingBonus:'مكافأة التوقيع', sellOnClause:'نسبة إعادة البيع', releaseClause:'شرط فسخ', contractLength:'سنوات', squadRole:'الدور في الفريق', keyPlayer:'لاعب رئيسي', firstTeam:'الفريق الأول', rotation:'التدوير', backup:'البديل', youth:'الشباب', reject:'رفض', accept:'قبول', counter:'عرض مضاد', withdraw:'سحب', negotiate:'تفاوض'},
  settings:{language:'اللغة', vibration:'الاهتزاز', sounds:'الأصوات', music:'الموسيقى', effects:'التأثيرات', masterVolume:'الصوت الرئيسي', musicVolume:'صوت الموسيقى', effectsVolume:'صوت التأثيرات', notifications:'الإشعارات', autoSave:'الحفظ التلقائي', theme:'السمة', dark:'داكن', light:'فاتح', system:'النظام', data:'البيانات', clearCache:'مسح ذاكرة التخزين المؤقت', exportSave:'تصدير الحفظ', importSave:'استيراد الحفظ', resetSettings:'إعادة تعيين الإعدادات', about:'حول', version:'الإصدار', credits:'الاعتمادات', privacy:'الخصوصية', terms:'الشروط'},
  common:{yes:'نعم', no:'لا', ok:'موافق', cancel:'إلغاء', confirm:'تأكيد', back:'رجوع', next:'التالي', previous:'السابق', save:'حفظ', load:'تحميل', delete:'حذف', edit:'تعديل', create:'إنشاء', search:'بحث', filter:'تصفية', sort:'ترتيب', none:'لا شيء', all:'الكل', unknown:'غير معروف', loading:'جاري التحميل...', error:'خطأ', success:'نجاح', warning:'تحذير', info:'معلومات', close:'إغلاق', apply:'تطبيق', reset:'إعادة تعيين', default:'افتراضي', on:'تشغيل', off:'إيقاف', high:'عالي', medium:'متوسط', low:'منخفض', auto:'تلقائي', manual:'يدوي', play:'تشغيل', pause:'إيقاف مؤقت', stop:'إيقاف', restart:'إعادة تشغيل', continue:'استمرار', quit:'خروج', exit:'خروج', menu:'قائمة', home:'الرئيسية', settings:'الإعدادات', help:'مساعدة', about:'حول', credits:'الاعتمادات', version:'الإصدار', update:'تحديث', available:'متاح', installed:'مثبت', online:'متصل', offline:'غير متصل', connected:'متصل', disconnected:'منقطع', retry:'إعادة المحاولة', ignore:'تجاهل', abort:'إلغاء', skip:'تخطي', finish:'إنهاء', complete:'مكتمل', incomplete:'غير مكتمل', pending:'معلق', approved:'موافق عليه', rejected:'مرفوض', cancelled:'ملغي', expired:'منتهي الصلاحية', active:'نشط', inactive:'غير نشط', enabled:'مفعل', disabled:'معطل', visible:'مرئي', hidden:'مخفي', locked:'مقفل', unlocked:'مفتوح', selected:'محدد', deselected:'غير محدد', checked:'محدد', unchecked:'غير محدد', filled:'ممتلئ', empty:'فارغ', full:'ممتلئ', partial:'جزئي', total:'إجمالي', average:'متوسط', minimum:'أدنى', maximum:'أقصى', current:'الحالي', previous:'السابق', next:'التالي', first:'الأول', last:'الأخير', new:'جديد', old:'قديم', recent:'حديث', popular:'شائع', featured:'مميز', recommended:'موصى به', trending:'رائج', latest:'أحدث', oldest:'أقدم', newest:'أحدث', best:'أفضل', worst:'أسوأ', top:'أعلى', bottom:'أسفل', left:'يسار', right:'يمين', up:'أعلى', down:'أسفل', center:'المركز', middle:'الوسط', start:'بداية', end:'نهاية', begin:'بدء', finish:'إنهاء', ready:'جاهز', busy:'مشغول', idle:'خامل', waiting:'في الانتظار', processing:'قيد المعالجة', completed:'مكتمل', failed:'فشل', succeeded:'نجح', error:'خطأ', warning:'تحذير', info:'معلومات', debug:'تصحيح', trace:'تتبع', log:'سجل', message:'رسالة', detail:'تفصيل', stack:'مكدس', line:'سطر', column:'عمود', file:'ملف', function:'دالة', variable:'متغير', object:'كائن', array:'مصفوفة', string:'نص', number:'رقم', boolean:'منطقي', null:'فارغ', undefined:'غير معرف', date:'تاريخ', time:'وقت', timestamp:'طابع زمني', timezone:'المنطقة الزمنية', locale:'الإعدادات المحلية', language:'اللغة', currency:'العملة', format:'تنسيق', parse:'تحليل', stringify:'تحويل لنص', encode:'ترميز', decode:'فك ترميز', compress:'ضغط', decompress:'فك ضغط', encrypt:'تشفير', decrypt:'فك تشفير', hash:'هاش', sign:'توقيع', verify:'تحقق', generate:'توليد', validate:'تحقق صحة', sanitize:'تنظيف', escape:'هروب', unescape:'فك هروب', trim:'تقليم', pad:'حشو', slice:'شرائح', split:'تقسيم', join:'انضمام', replace:'استبدال', match:'مطابقة', test:'اختبار', search:'بحث', find:'إيجاد', filter:'تصفية', map:'خريطة', reduce:'اختزال', forEach:'لكل', some:'بعض', every:'كل', includes:'يتضمن', indexOf:'فهرس', lastIndexOf:'آخر فهرس', push:'دفع', pop:'إزالة', shift:'تحول', unshift:'إضافة بداية', splice:'إزالة وسط', slice:'شرائح', concat:'دمج', reverse:'عكس', sort:'ترتيب', keys:'مفاتيح', values:'قيم', entries:'إدخالات', has:'يملك', get:'احصل', set:'عيّن', delete:'احذف', clear:'أزل', size:'حجم', length:'طول', constructor:'بناء', prototype:'نموذج أولي', instance:'نسخة', class:'صنف', extends:'يرث', super:'سوبر', this:'هذا', new:'جديد', return:'إرجاع', throw:'رمي', try:'حاول', catch:'أمسك', finally:'أخيراً', if:'إذا', else:'إلا', switch:'مفتاح', case:'حالة', default:'افتراضي', break:'كسر', continue:'استمرار', for:'لـ', while:'بينما', do:'افعل', of:'من', in:'في', let:'دع', const:'ثابت', var:'متغير', function:'دالة', async:'غير متزامن', await:'انتظر', promise:'وعد', then:'ثم', catch:'أمسك', finally:'أخيراً', resolve:'حل', reject:'رفض', all:'كل', race:'سباق', any:'أي', allSettled:'كل مستقر', fetch:'جلب', json:'جيسون', text:'نص', blob:'بلوب', arrayBuffer:'مصفوفة مخزن', formData:'بيانات نموذج', headers:'رؤوس', request:'طلب', response:'استجابة', ok:'موافق', status:'حالة', statusText:'نص الحالة', url:'رابط', method:'طريقة', body:'جسم', mode:'وضع', credentials:'أوراق اعتماد', cache:'ذاكرة مؤقتة', redirect:'إعادة توجيه', referrer:'مرجع', integrity:'سلامة', keepalive:'إبقاء حيّ', signal:'إشارة', controller:'تحكم', abort:'إجهاض', timeout:'مهلة', event:'حدث', listener:'مستمع', target:'هدف', currentTarget:'الهدف الحالي', type:'نوع', bubbles:'فقاعات', cancelable:'قابل للإلغاء', defaultPrevented:'منع افتراضي', preventDefault:'منع افتراضي', stopPropagation:'إيقاف الانتشار', stopImmediatePropagation:'إيقاف الانتشار الفوري', composed:'مؤلف', isTrusted:'موثوق', timeStamp:'طابع زمني', NONE:'لا شيء', CAPTURING_PHASE:'مرحلة الالتقاط', AT_TARGET:'عند الهدف', BUBBLING_PHASE:'مرحلة الفقاعات', initEvent:'أحداث التهيئة', initCustomEvent:'تهيئة حدث مخصص', initMouseEvent:'تهيئة حدث فأرة', initKeyboardEvent:'تهيئة حدث لوحة مفاتيح', initTouchEvent:'تهيئة حدث لمس', initFocusEvent:'تهيئة حدث تركيز', initWheelEvent:'تهيئة حدث عجلة', initAnimationEvent:'تهيئة حدث رسوم متحركة', initTransitionEvent:'تهيئة حدث انتقال', initMessageEvent:'تهيئة حدث رسالة', initPopStateEvent:'تهيئة حدث حالة منبثقة', initHashChangeEvent:'تهيئة حدث تغيير هاش', initPageTransitionEvent:'تهيئة حدث انتقال صفحة', initStorageEvent:'تهيئة حدث تخزين', initBeforeUnloadEvent:'تهيئة حدث قبل تفريغ', initDragEvent:'تهيئة حدث سحب', initClipboardEvent:'تهيئة حدث حافظة', initCompositionEvent:'تهيئة حدث تكوين', initInputEvent:'تهيئة حدث إدخال', initKeyboardEvent:'تهيئة حدث لوحة مفاتيح', initMouseEvent:'تهيئة حدث فأرة', initTouchEvent:'تهيئة حدث لمس', initWheelEvent:'تهيئة حدث عجلة', initFocusEvent:'تهيئة حدث تركيز', initAnimationEvent:'تهيئة حدث رسوم متحركة', initTransitionEvent:'تهيئة حدث انتقال', initMessageEvent:'تهيئة حدث رسالة', initPopStateEvent:'تهيئة حدث حالة منبثقة', initHashChangeEvent:'تهيئة حدث تغيير هاش', initPageTransitionEvent:'تهيئة حدث انتقال صفحة', initStorageEvent:'تهيئة حدث تخزين', initBeforeUnloadEvent:'تهيئة حدث قبل تفريغ', initDragEvent:'تهيئة حدث سحب', initClipboardEvent:'تهيئة حدث حافظة', initCompositionEvent:'تهيئة حدث تكوين', initInputEvent:'تهيئة حدث إدخال'}}};
const I18N = {};
for(const [k,v] of Object.entries(LANGS)) I18N[k] = v.t;
const LEAGUES = [
  {id:'eng1', name:'Premier League', country:'England', tier:1, teams:['Arsenal','Aston Villa','Bournemouth','Brentford','Brighton','Chelsea','Crystal Palace','Everton','Fulham','Ipswich','Leicester','Liverpool','Man City','Man Utd','Newcastle','Nottingham Forest','Southampton','Tottenham','West Ham','Wolves']},
  {id:'eng2', name:'Championship', country:'England', tier:2, teams:['Blackburn','Bristol City','Burnley','Cardiff','Coventry','Derby','Hull','Leeds','Luton','Middlesbrough','Millwall','Norwich','Oxford','Plymouth','Portsmouth','Preston','QPR','Sheffield Utd','Sheffield Wed','Stoke','Sunderland','Swansea','Watford','West Brom']},
  {id:'esp1', name:'La Liga', country:'Spain', tier:1, teams:['Alavés','Athletic','Atlético','Barcelona','Betis','Celta','Espanyol','Getafe','Girona','Las Palmas','Leganés','Mallorca','Osasuna','Rayo','Real Madrid','Real Sociedad','Sevilla','Valencia','Valladolid','Villarreal']},
  {id:'esp2', name:'La Liga 2', country:'Spain', tier:2, teams:['Albacete','Almería','Burgos','Cádiz','Cartagena','Castellón','Córdoba','Deportivo','Eibar','Elche','Eldense','Granada','Huesca','Levante','Málaga','Mirandés','Oviedo','Racing Ferrol','Racing Santander','Sporting','Tenerife','Zaragoza']},
  {id:'ita1', name:'Serie A', country:'Italy', tier:1, teams:['Atalanta','Bologna','Cagliari','Como','Empoli','Fiorentina','Genoa','Hellas Verona','Inter','Juventus','Lazio','Lecce','Milan','Monza','Napoli','Parma','Roma','Torino','Udinese','Venezia']},
  {id:'ita2', name:'Serie B', country:'Italy', tier:2, teams:['Bari','Brescia','Carrarese','Catanzaro','Cesenna','Cittadella','Cremonese','Frosinone','Juve Stabia','Mantova','Modena','Palermo','Pisa','Reggiana','Salernitana','Sampdoria','Sassuolo','Spezia','Südtirol']},
  {id:'ger1', name:'Bundesliga', country:'Germany', tier:1, teams:['Augsburg','Bayern','Bochum','Dortmund','Ein Frankfurt','Freiburg','Heidenheim','Hoffenheim','Holstein Kiel','Köln','Leverkusen','Mainz','Mönchengladbach','RB Leipzig','St. Pauli','Stuttgart','Union Berlin','Wolfsburg']},
  {id:'ger2', name:'2. Bundesliga', country:'Germany', tier:2, teams:['Berlin','Braunschweig','Darmstadt','Düsseldorf','Elversberg','Fürth','Hamburg','Hannover','Hertha','Jahn Regensburg','Karlsruhe','Kaiserslautern','Magdeburg','Münster','Nürnberg','Paderborn','Preußen Münster','Schalke','Ulm']},
  {id:'fra1', name:'Ligue 1', country:'France', tier:1, teams:['Angers','Auxerre','Brest','Le Havre','Lens','Lille','Lyon','Marseille','Monaco','Montpellier','Nantes','Nice','PSG','Reims','Rennes','Saint-Étienne','Strasbourg','Toulouse']},
  {id:'fra2', name:'Ligue 2', country:'France', tier:2, teams:['Ajaccio','Amiens','Annecy','Bastia','Bordeaux','Caen','Clermont','Dunkerque','Grenoble','Guingamp','Laval','Lorient','Martigues','Metz','Paris FC','Pau','Rodez','Troyes']},
  {id:'por1', name:'Primeira Liga', country:'Portugal', tier:1, teams:['Arouca','AVS','Benfica','Boavista','Braga','Casa Pia','Estoril','Estrela','Famalicão','Farense','Gil Vicente','Moreirense','Nacional','Porto','Rio Ave','Santa Clara','Sporting','Vitória']},
  {id:'ned1', name:'Eredivisie', country:'Netherlands', tier:1, teams:['Ajax','Almere','AZ','Feyenoord','Fortuna','GA Eagles','Groningen','Heerenveen','Heracles','NAC','NEC','PSV','RKC','Sparta','Twente','Utrecht','Willem II','Zwolle']},
  {id:'bel1', name:'Pro League', country:'Belgium', tier:1, teams:['Anderlecht','Antwerp','Beerschot','Cercle','Charleroi','Club Brugge','Dender','Genk','Gent','Kortrijk','Mechelen','OH Leuven','Standard','St. Truiden','Union SG','Westerlo']},
  {id:'aut1', name:'Bundesliga', country:'Austria', tier:1, teams:['Altach','Austria Klagenfurt','Austria Wien','Blau-Weiß Linz','GAK','Hartberg','LASK','Rapid','Red Bull Salzburg','Sturm Graz','WSG Tirol','Wolfsberger']},
  {id:'sui1', name:'Super League', country:'Switzerland', tier:1, teams:['Basel','GC','Lausanne','Lugano','Luzern','Servette','St. Gallen','Sion','Winterthur','YB','Yverdon','Zürich']},
  {id:'sco1', name:'Premiership', country:'Scotland', tier:1, teams:['Aberdeen','Celtic','Dundee','Dundee Utd','Hearts','Hibs','Kilmarnock','Motherwell','Ross County','St. Johnstone','St. Mirren','Rangers']},
  {id:'tur1', name:'Süper Lig', country:'Turkey', tier:1, teams:['Adana Demirspor','Alanyaspor','Antalyaspor','Beşiktaş','Bodrum','Çaykur Rizespor','Eyüpspor','Fenerbahçe','Galatasaray','Gaziantep','Göztepe','Hatayspor','İstanbul Başakşehir','Kasımpaşa','Kayserispor','Konyaspor','Samsunspor','Sivasspor','Trabzonspor','Kırklarelispor']},
  {id:'gre1', name:'Super League', country:'Greece', tier:1, teams:['AEK','Aris','Asteras','Atromitos','Lamia','Levadiakos','OFK','Olympiacos','Panathinaikos','Panetolikos','Panserraikos','PAOK','Tripolis','Volos']},
  {id:'rus1', name:'Premier Liga', country:'Russia', tier:1, teams:['Akhmat','Akron','CSKA','Dinamo','Dynamo Makhachkala','Fakel','Khimki','Krasnodar','Krylia','Lokomotiv','Orenburg','Pari NN','Rostov','Rubin','Spartak','Zenit']},
  {id:'ukr1', name:'Premier League', country:'Ukraine', tier:1, teams:['Chornomorets','Dynamo Kyiv','Inhulets','Karpaty','Kolos','Kryvbas','LNZ','Lviv','Obolon','Oleksandriya','Polissya','Rukh','Shakhtar','Veres','Vorskla','Zorya']},
  {id:'dan1', name:'Superliga', country:'Denmark', tier:1, teams:['AaB','AGF','Brøndby','Copenhagen','Lyngby','Midtjylland','Nordsjælland','Randers','Silkeborg','Sønderjyske','Vejle','Viborg']},
  {id:'nor1', name:'Eliteserien', country:'Norway', tier:1, teams:['Bodø/Glimt','Brann','Fredrikstad','HamKam','Haugesund','KFUM','Kristiansund','Molde','Odd','Rosenberg','Sandefjord','Sarpsborg','Strømsgodset','Tromsø','Viking','Haugesund']},
  {id:'swe1', name:'Allsvenskan', country:'Sweden', tier:1, teams:['AIK','Brommapojkarna','Djurgården','Elfsborg','GAIS','Göteborg','Hacken','Halmia','Hammarby','IFK Göteborg','IFK Norrköping','IFK Värnamo','Kalmar','Malmö','Mjällby','Norrköping','Sirius','Västerås']},
  {id:'pol1', name:'Ekstraklasa', country:'Poland', tier:1, teams:['Górnik','Jagiellonia','Korona','Lechia','Legia','ŁKS','Motor','Piast','Pogoń','Puszcza','Radomiak','Raków','Śląsk','Stal','Warta','Widzew','Zagłębie']},
  {id:'cze1', name:'First League', country:'Czechia', tier:1, teams:['Baník','Bohemians','Dukla','Hradec Králové','Jablonec','Karviná','Mladá Boleslav','Olomouc','Ostrava','Pardubice','Plzeň','Slavia','Slovácko','Sparta','Teplice','Viktoria']},
  {id:'hun1', name:'NB I', country:'Hungary', tier:1, teams:['Debrecen','Diósgyőr','Fehérvár','Ferencváros','Győr','Kecskemét','MTK','Nyíregyháza','Paks','Puskás','Újpest','Zalaegerszeg']},
  {id:'cro1', name:'HNL', country:'Croatia', tier:1, teams:['Dinamo','Gorica','Hajduk','Istra','Lokomotiva','Osijek','Rijeka','Slaven','Šibenik','Varaždin']},
  {id:'srb1', name:'SuperLiga', country:'Serbia', tier:1, teams:['Čukarički','IMT','Javor','Mladost','Napredak','Novi Pazar','Partizan','Radnički','Red Star','Spartak','Tekstilac','TSC','Vojvodina','Železničar']},
  {id:'mls1', name:'MLS', country:'USA', tier:1, teams:['Atlanta','Austin','Charlotte','Chicago','Cincinnati','Colorado','Columbus','DC United','Dallas','Houston','LAFC','LA Galaxy','Inter Miami','Minnesota','Montreal','Nashville','NE Revolution','NYCFC','NYRB','Orlando','Philadelphia','Portland','Real Salt Lake','San Jose','Seattle','SKC','St. Louis','Toronto','Vancouver']},
  {id:'bra1', name:'Brasileirão', country:'Brazil', tier:1, teams:['Athletico','Atlético-GO','Atlético-MG','Bahia','Botafogo','Bragantino','Corinthians','Criciúma','Cruzeiro','Cuiabá','Flamengo','Fluminense','Fortaleza','Grêmio','Internacional','Juventude','Palmeiras','São Paulo','Vasco','Vitória']},
  {id:'arg1', name:'Liga Profesional', country:'Argentina', tier:1, teams:['Argentinos','Atlético Tucumán','Banfield','Barracas','Belgrano','Boca','Central Córdoba','Defensa','Estudiantes','Gimnasia','Godoy Cruz','Huracán','Independiente','Instituto','Lanús','Newells','Platense','Racing','River','Rosario Central','San Lorenzo','Sarmiento','Talleres','Tigre','Unión','Vélez']},
  {id:'mex1', name:'Liga MX', country:'Mexico', tier:1, teams:['América','Atlas','Atlético San Luis','Cruz Azul','Guadalajara','Juárez','León','Mazatlán','Monterrey','Necaxa','Pachuca','Puebla','Pumas','Querétaro','Santos','Tijuana','Toluca','UANL']},
  {id:'jpn1', name:'J1 League', country:'Japan', tier:1, teams:['Albirex','Avispa','Cerezo','FC Tokyo','Gamba','Hiroshima','Kashima','Kashiwa','Kawasaki','Kobe','Kyoto','Machida','Nagoya','Niigata','Sagan','Shonan','Tokyo Verdy','Urawa','Yokohama FC','Yokohama M']},
  {id:'kor1', name:'K League 1', country:'South Korea', tier:1, teams:['Daegu','Daejeon','Gangwon','Gwangju','Incheon','Jeju','Jeonbuk','Pohang','Seoul','Suwon','Suwon FC','Ulsan']},
  {id:'aus1', name:'A-League', country:'Australia', tier:1, teams:['Adelaide','Auckland','Brisbane','Central Coast','Macarthur','Melbourne City','Melbourne Victory','Newcastle','Perth','Sydney','Wellington','Western Sydney','Western United']},
  {id:'chn1', name:'Super League', country:'China', tier:1, teams:['Beijing Guoan','Cangzhou','Chengdu','Dalian','Henan','Meizhou','Nantong','Qingdao','Qingdao Hainiu','Shandong','Shanghai Port','Shanghai Shenhua','Shenzhen','Tianjin','Wuhan','Zhejiang']},
  {id:'ind1', name:'Indian Super League', country:'India', tier:1, teams:['Bengaluru','Chennaiyin','East Bengal','FC Goa','Hyderabad','Jamshedpur','Kerala Blasters','Mohun Bagan','Mumbai City','NorthEast','Odisha','Punjab FC']},
  {id:'saudi1', name:'Saudi Pro League', country:'Saudi Arabia', tier:1, teams:['Al Ahli','Al Ettifaq','Al Fateh','Al Feiha','Al Hilal','Al Ittihad','Al Khaleej','Al Kholood','Al Nassr','Al Okhdood','Al Orubah','Al Qadsiah','Al Raed','Al Riyadh','Al Shabab','Al Taawoun','Al Wehda','Damac']},
  {id:'qatar1', name:'Qatar Stars League', country:'Qatar', tier:1, teams:['Al Ahli','Al Arabi','Al Duhail','Al Gharafa','Al Khor','Al Rayyan','Al Sadd','Al Shamal','Al Wakrah','Qatar SC','Umm Salal']},
  {id:'uae1', name:'UAE Pro League', country:'UAE', tier:1, teams:['Al Ain','Al Bataeh','Al Jazira','Al Nasr','Al Wahda','Al Wasl','Ajman','Baniyas','Dibba','Emirates','Hatta','Kalba','Khor Fakkan','Shabab Al Ahli','Sharjah']}
];
const ALL_TEAMS = LEAGUES.flatMap(l => l.teams.map(t => ({name:t, league:l.id, leagueName:l.name, country:l.country})));
const FIRST_NAMES = {
  England:['James','Harry','Jack','Oliver','George','Noah','Leo','Charlie','Oscar','Thomas','William','Freddie','Theo','Archie','Albert','Arthur','Frankie','Roman','Teddy','Luca'],
  Spain:['Alejandro','Pablo','Adrián','Daniel','Mario','David','Sergio','Javier','Carlos','Álvaro','Iker','Unai','Mikel','Ander','Jon','Aitor','Gorka','Eneko','Oier','Xabi'],
  Germany:['Lukas','Leon','Finn','Elias','Noah','Felix','Luis','Paul','Jonas','Maximilian','Benjamin','Tim','Niklas','Jan','Moritz','Simon','David','Alexander','Christian','Daniel'],
  Italy:['Leonardo','Francesco','Lorenzo','Alessandro','Andrea','Matteo','Gabriele','Riccardo','Tommaso','Edoardo','Diego','Nicolò','Samuele','Pietro','Giacomo','Christian','Giuseppe','Antonio','Vincenzo','Salvatore'],
  France:['Gabriel','Louis','Jules','Adam','Arthur','Lucas','Hugo','Maël','Raphaël','Léo','Noah','Tom','Nathan','Ethan','Enzo','Mathis','Sacha','Malo','Naël','Timeo'],
  Portugal:['Afonso','Francisco','Santiago','Martim','Rodrigo','Duarte','Miguel','Tomás','Gonçalo','Bernardo','Diogo','João','Pedro','Guilherme','Rafael','Gabriel','Lucas','Matheus','Thiago','Enzo'],
  Netherlands:['Noah','Sem','Daan','Luuk','Milan','Lars','Finn','Mees','Thijs','Jesse','Ruben','Stijn','Mats','Bram','Teun','Gijs','Joris','Rik','Tom','Jelle'],
  Belgium:['Arthur','Louis','Jules','Adam','Victor','Gabriel','Léo','Raphaël','Noah','Liam','Milan','Sacha','Nathan','Ethan','Enzo','Mathis','Timeo','Malo','Naël','Loan'],
  Brazil:['João','Miguel','Arthur','Bernardo','Heitor','Davi','Gabriel','Samuel','Lucas','Matheus','Pedro','Guilherme','Rafael','Felipe','Enzo','Thiago','Gustavo','Henrique','Vitor','Cauã'],
  Argentina:['Mateo','Benjamín','Bautista','Julián','Santino','Lautaro','Lucas','Nicolás','Thiago','Felipe','Dante','Bruno','Emiliano','Ian','Leandro','Gael','Ciro','Iker','Enzo','Teo'],
  Default:['Alex','Jordan','Taylor','Casey','Morgan','Riley','Avery','Quinn','Peyton','Dakota','Reese','Rowan','Finley','Sawyer','Harper','Marlowe','Ellis','Spencer','Drew','Cameron']
};
const LAST_NAMES = {
  England:['Smith','Jones','Williams','Taylor','Brown','Davies','Evans','Wilson','Thomas','Roberts','Johnson','Lewis','Walker','Robinson','Wood','Thompson','White','Watson','Jackson','Wright'],
  Spain:['García','Rodríguez','González','Fernández','López','Martínez','Sánchez','Pérez','Gómez','Martín','Jiménez','Ruiz','Hernández','Díaz','Moreno','Álvarez','Muñoz','Romero','Alonso','Gutiérrez'],
  Germany:['Müller','Schmidt','Schneider','Fischer','Weber','Meyer','Wagner','Becker','Schulz','Hoffmann','Schäfer','Koch','Bauer','Richter','Klein','Wolf','Schröder','Neumann','Schwarz','Zimmermann'],
  Italy:['Rossi','Russo','Ferrari','Esposito','Bianchi','Romano','Colombo','Ricci','Marino','Greco','Bruno','Gallo','Conti','De Luca','Mancini','Costa','Giordano','Rizzo','Lombardi','Moretti'],
  France:['Martin','Bernard','Dubois','Thomas','Robert','Richard','Petit','Durand','Leroy','Moreau','Simon','Laurent','Lefebvre','Michel','Garcia','David','Bertrand','Roux','Vincent','Fournier'],
  Portugal:['Silva','Santos','Ferreira','Pereira','Oliveira','Costa','Rodrigues','Martins','Jesus','Sousa','Fernandes','Gonçalves','Gomes','Lopes','Marques','Alves','Almeida','Ribeiro','Pinto','Carvalho'],
  Netherlands:['De Jong','Jansen','De Vries','Van Dijk','Bakker','Visser','Smit','Meijer','Mulder','De Boer','Bos','Vos','Peters','Hendriks','Van Leeuwen','Dekker','Brouwer','De Wit','Dijkstra','Smits'],
  Belgium:['Peeters','Janssens','Maes','Jacobs','Mertens','Willems','Claes','Goossens','Wouters','De Smet','Segers','Cools','Vermeulen','Luyten','Vandecasteele','Vandenberghe','Leroux','Michiels','Gillis','Smet'],
  Brazil:['Silva','Santos','Oliveira','Souza','Pereira','Lima','Ferreira','Almeida','Rodrigues','Costa','Gomes','Martins','Ribeiro','Carvalho','Alves','Fernandes','Lopes','Soares','Nascimento','Araújo'],
  Argentina:['González','Rodríguez','Gómez','Fernández','López','Martínez','Pérez','Sánchez','Romero','Sosa','Alvarez','Torres','Ramírez','Herrera','Vargas','Molina','Silva','Suárez','Díaz','Acosta'],
  France:['Martin','Bernard','Dubois','Thomas','Robert','Richard','Petit','Durand','Leroy','Moreau','Simon','Laurent','Lefebvre','Michel','Garcia','David','Bertrand','Roux','Vincent','Fournier'],
  Germany:['Müller','Schmidt','Schneider','Fischer','Weber','Meyer','Wagner','Becker','Schulz','Hoffmann','Schäfer','Koch','Bauer','Richter','Klein','Wolf','Schröder','Neumann','Schwarz','Zimmermann'],
  Italy:['Rossi','Russo','Ferrari','Esposito','Bianchi','Romano','Colombo','Ricci','Marino','Greco','Bruno','Gallo','Conti','De Luca','Mancini','Costa','Giordano','Rizzo','Lombardi','Moretti'],
  Spain:['García','Rodríguez','González','Fernández','López','Martínez','Sánchez','Pérez','Gómez','Martín','Jiménez','Ruiz','Hernández','Díaz','Moreno','Álvarez','Muñoz','Romero','Alonso','Gutiérrez'],
  Portugal:['Silva','Santos','Ferreira','Pereira','Oliveira','Costa','Rodrigues','Martins','Jesus','Sousa','Fernandes','Gonçalves','Gomes','Lopes','Marques','Alves','Almeida','Ribeiro','Pinto','Carvalho'],
  Netherlands:['De Jong','Jansen','De Vries','Van Dijk','Bakker','Visser','Smit','Meijer','Mulder','De Boer','Bos','Vos','Peters','Hendriks','Van Leeuwen','Dekker','Brouwer','De Wit','Dijkstra','Smits'],
  Belgium:['Peeters','Janssens','Maes','Jacobs','Mertens','Willems','Claes','Goossens','Wouters','De Smet','Segers','Cools','Vermeulen','Luyten','Vandecasteele','Vandenberghe','Leroux','Michiels','Gillis','Smet'],
  Brazil:['Silva','Santos','Oliveira','Souza','Pereira','Lima','Ferreira','Almeida','Rodrigues','Costa','Gomes','Martins','Ribeiro','Carvalho','Alves','Fernandes','Lopes','Soares','Nascimento','Araújo'],
  Argentina:['González','Rodríguez','Gómez','Fernández','López','Martínez','Pérez','Sánchez','Romero','Sosa','Alvarez','Torres','Ramírez','Herrera','Vargas','Molina','Silva','Suárez','Díaz','Acosta'],
  Default:['Smith','Johnson','Williams','Brown','Jones','Garcia','Miller','Davis','Rodriguez','Martinez','Hernandez','Lopez','Gonzalez','Wilson','Anderson','Thomas','Taylor','Moore','Jackson','Martin']
};

// ---------- UTILITIES ----------
const $ = (sel, ctx=document) => ctx.querySelector(sel);
const $$ = (sel, ctx=document) => [...ctx.querySelectorAll(sel)];
const fmt = (n) => n.toLocaleString();
const clamp = (v,min,max) => Math.max(min,Math.min(max,v));
const rnd = (min,max) => Math.random()*(max-min)+min;
const irnd = (min,max) => Math.floor(rnd(min,max+1));
const pick = (arr) => arr[irnd(0,arr.length-1)];
const uid = () => Math.random().toString(36).slice(2,10);
const deepClone = (o) => JSON.parse(JSON.stringify(o));

// ---------- SETTINGS ----------
const DEF_SETTINGS = {
  lang:'en', vibration:true, sounds:true, music:true, effects:true,
  masterVol:0.7, musicVol:0.5, fxVol:0.7, autoSave:true, theme:'dark'
};
let SETTINGS = loadSettings();

// ---------- AUDIO ENGINE ----------
const AudioEngine = (() => {
  let ctx, masterGain, musicGain, fxGain, musicSrc, musicBuffer, unlocked=false;
  const tones = {
    click:()=>playTone(800,0.05,'square',0.3),
    success:()=>{playTone(600,0.1,'sine',0.4);setTimeout(()=>playTone(900,0.1,'sine',0.4),80);},
    error:()=>playTone(200,0.3,'sawtooth',0.4),
    goal:()=>{playTone(400,0.15,'triangle',0.5);setTimeout(()=>playTone(600,0.15,'triangle',0.5),60);setTimeout(()=>playTone(800,0.2,'triangle',0.5),120);},
    whistle:()=>{playTone(800,0.3,'sine',0.4);setTimeout(()=>playTone(600,0.2,'sine',0.4),100);},
    transfer:()=>{playTone(500,0.1,'sine',0.3);setTimeout(()=>playTone(700,0.1,'sine',0.3),50);setTimeout(()=>playTone(900,0.1,'sine',0.3),100);}
  };
  function init(){
    if(ctx) return;
    try{ctx = new (window.AudioContext||window.webkitAudioContext)();}catch(e){return;}
    masterGain = ctx.createGain(); masterGain.connect(ctx.destination);
    musicGain = ctx.createGain(); musicGain.connect(masterGain);
    fxGain = ctx.createGain(); fxGain.connect(masterGain);
    updateVolumes();
    // Unlock on first interaction
    document.body.addEventListener('click', unlock, {once:true});
    document.body.addEventListener('touchstart', unlock, {once:true});
  }
  function unlock(){
    if(ctx.state==='suspended') ctx.resume();
    unlocked=true;
    startMusic();
  }
  function updateVolumes(){
    if(!masterGain) return;
    masterGain.gain.value = SETTINGS.masterVol;
    musicGain.gain.value = SETTINGS.musicVol;
    fxGain.gain.value = SETTINGS.fxVol;
  }
  function playTone(freq,dur,type,vol){
    if(!ctx || !SETTINGS.sounds || !SETTINGS.effects) return;
    if(ctx.state==='suspended') ctx.resume();
    const o=ctx.createOscillator(), g=ctx.createGain();
    o.type=type; o.frequency.value=freq;
    g.gain.value=vol*SETTINGS.fxVol;
    o.connect(g); g.connect(fxGain);
    o.start(); o.stop(ctx.currentTime+dur);
  }
  function play(name){
    if(tones[name]) tones[name]();
    if(SETTINGS.vibration && navigator.vibrate) navigator.vibrate(name==='goal'?[100,50,100]:50);
  }
  function startMusic(){
    if(!ctx || !SETTINGS.music || musicSrc) return;
    // Generate simple ambient loop
    const bpm=60, beats=16, sec=60/bpm;
    const len=ctx.sampleRate*beats*sec;
    musicBuffer=ctx.createBuffer(2,len,ctx.sampleRate);
    for(let ch=0;ch<2;ch++){
      const data=musicBuffer.getChannelData(ch);
      for(let i=0;i<len;i++){
        const t=i/ctx.sampleRate;
        const beat=Math.floor(t/sec)%4;
        const chord=[220,277,330,220][beat]; // A minor loop
        data[i]=Math.sin(2*Math.PI*chord*t)*0.02*Math.exp(-t*0.3);
      }
    }
    musicSrc=ctx.createBufferSource();
    musicSrc.buffer=musicBuffer; musicSrc.loop=true; musicSrc.connect(musicGain);
    musicSrc.start();
  }
  function stopMusic(){if(musicSrc){musicSrc.stop();musicSrc=null;}}
  function toggleMusic(on){SETTINGS.music=on;saveSettings();on?startMusic():stopMusic();}
  return {init,play,updateVolumes,startMusic,stopMusic,toggleMusic,get unlocked(){return unlocked;}};
})();

// ---------- STATE ----------
let STATE = {
  saveVersion:1,
  career:null, // {id, type:'player'|'manager', created, season, week, day, player, club, league, stats, history, settings}
  lastAutoSave:0
};

// ---------- PLAYER GENERATION ----------
function genPlayer(opts={}){
  const nat = opts.nationality || pick(Object.keys(FIRST_NAMES).filter(k=>k!='Default'));
  const fn = pick(FIRST_NAMES[nat]||FIRST_NAMES.Default);
  const ln = pick(LAST_NAMES[nat]||LAST_NAMES.Default);
  const age = opts.age || irnd(16,36);
  const pos = opts.position || pick(['GK','CB','LB','RB','CDM','CM','CAM','LM','RM','LW','RW','ST']);
  const base = opts.ovr || clamp(irnd(45,85) + (age<21?10:0) - (age>30?(age-30)*1.5:0), 30, 95);
  const pot = Math.min(99, base + irnd(0, age<21?25: age<24?15: age<28?8: age<32?3:0));
  return {
    id:uid(), name:`${fn} ${ln}`, nationality:nat, age, position:pos,
    overall:base, potential:pot,
    value:Math.round((base*base/100)*rnd(0.8,1.2)*100000),
    wage:Math.round(base*rnd(800,1500)),
    contract:irnd(1,5),
    morale:irnd(40,90), form:irnd(40,90), fitness:irnd(70,100),
    stats:{apps:0,goals:0,assists:0,cleanSheets:0,yellow:0,red:0,motm:0,avgRating:0},
    history:[], // {season,club,league,apps,goals,assists,rating}
    traits:[],
    injured:false, injuryWeeks:0,
    club:opts.club||null, league:opts.league||null
  };
}

function genSquad(teamName, leagueName, count=25){
  const squad = [];
  const posDist = ['GK','CB','CB','LB','RB','CDM','CM','CAM','LM','RM','LW','RW','ST','ST'];
  for(let i=0;i<count;i++){
    const pos = posDist[i%posDist.length] || pick(['CB','CM','ST']);
    const ovr = (i<11?irnd(65,85):irnd(50,70));
    const age = (i<11?irnd(22,30):irnd(17,25));
    squad.push(genPlayer({position:pos,ovr,age,club:teamName,league:leagueName}));
  }
  return squad;
}

function simMatch(home, away, homeAdv=1.15){
  const hStr = home.reduce((s,p)=>s+p.overall,0)/11 * homeAdv;
  const aStr = away.reduce((s,p)=>s+p.overall,0)/11;
  const diff = (hStr - aStr) / 100;
  const baseGoals = 2.5;
  const hExp = baseGoals * (1 + diff * 0.8);
  const aExp = baseGoals * (1 - diff * 0.8);
  const hGoals = poisson(hExp);
  const aGoals = poisson(aExp);
  const events = genMatchEvents(home, away, hGoals, aGoals);
  return {home:hGoals, away:aGoals, events, possession:clamp(50+diff*30,30,70), shots:{home:irnd(8,20),away:irnd(8,20)}};
}
function poisson(lambda){let L=Math.exp(-lambda),k=0,p=1;do{k++;p*=Math.random()}while(p>L);return k-1;}
function genMatchEvents(home,away,hg,ag){
  const ev=[], all=[...home.map(p=>({...p,team:'home'})), ...away.map(p=>({...p,team:'away'}))];
  for(let i=0;i<hg;i++){
    const scorer = weightedPick(home.filter(p=>!['GK','CB','LB','RB'].includes(p.position)));
    const min = irnd(1,90);
    ev.push({min,type:'goal',team:'home',player:scorer.name,assist:pick(home.filter(p=>p!==scorer))?.name});
  }
  for(let i=0;i<ag;i++){
    const scorer = weightedPick(away.filter(p=>!['GK','CB','LB','RB'].includes(p.position)));
    const min = irnd(1,90);
    ev.push({min,type:'goal',team:'away',player:scorer.name,assist:pick(away.filter(p=>p!==scorer))?.name});
  }
  for(let i=0;i<irnd(0,4);i++) ev.push({min:irnd(1,90),type:'yellow',team:pick(['home','away']),player:pick(all).name});
  for(let i=0;i<irnd(0,1);i++) ev.push({min:irnd(1,90),type:'red',team:pick(['home','away']),player:pick(all).name});
  return ev.sort((a,b)=>a.min-b.min);
}
function weightedPick(arr){if(!arr.length) return null; const w=arr.map(p=>Math.max(1,(p.overall-40)* (['ST','CF','LW','RW','CAM'].includes(p.position)?2:1))); const t=w.reduce((a,b)=>a+b,0); let r=Math.random()*t; for(let i=0;i<arr.length;i++){r-=w[i];if(r<=0)return arr[i];} return arr[arr.length-1];}

function saveGame(){try{localStorage.setItem('fc_save',JSON.stringify(STATE)); STATE.lastAutoSave=Date.now(); return true;}catch(e){console.error(e);return false;}}
function loadGame(){try{const s=localStorage.getItem('fc_save'); if(s){STATE=JSON.parse(s); return true;}}catch(e){console.error(e);} return false;}
function loadSettings(){try{const s=localStorage.getItem('fc_settings'); return s?{...DEF_SETTINGS,...JSON.parse(s)}:DEF_SETTINGS;}catch(e){return DEF_SETTINGS;}}
function saveSettings(){try{localStorage.setItem('fc_settings',JSON.stringify(SETTINGS));}catch(e){}}
function exportSave(){const blob=new Blob([JSON.stringify(STATE,null,2)],{type:'application/json'}); const url=URL.createObjectURL(blob); const a=document.createElement('a'); a.href=url; a.download=`football-career-${Date.now()}.json`; a.click(); URL.revokeObjectURL(url);}
function importSave(file){return new Promise((res,rej)=>{const r=new FileReader(); r.onload=e=>{try{STATE=JSON.parse(e.target.result); saveGame(); res(true);}catch(err){rej(err);}}; r.readAsText(file);});}

function t(path){const keys=path.split('.'); let o=I18N[SETTINGS.lang]||I18N.en; for(const k of keys){if(!o) return path; o=o[k];} return o||path;}
function setLang(l){if(LANGS[l]){SETTINGS.lang=l; document.documentElement.dir=LANGS[l].dir; saveSettings(); render();}}

const ROOT = document.getElementById('gameRoot');
function render(){ROOT.innerHTML=''; ROOT.appendChild(buildUI()); applyTheme();}
function applyTheme(){document.body.classList.toggle('light', SETTINGS.theme==='light');}

function buildUI(){
  const wrap = document.createElement('div');
  wrap.style.cssText='display:flex;flex-direction:column;height:100vh';
  wrap.innerHTML = `
    <header>
      <h1>⚽ Football Career</h1>
      <div class="header-right">
        <button class="btn icon" id="btnSettings" aria-label="${t('common.settings')}">⚙️</button>
      </div>
    </header>
    <main id="mainContent"></main>
    <div id="toastContainer"></div>
  `;
  setTimeout(()=>{
    $('#btnSettings',wrap).onclick=()=>openModal(buildSettings());
    navigate('home');
  },0);
  return wrap;
}

function navigate(screen){
  const main = $('#mainContent');
  if(!main) return;
  if(screen==='home') main.innerHTML = buildHome();
  else if(screen==='career') main.innerHTML = buildCareerHub();
  else if(screen==='newCareer') main.innerHTML = buildNewCareer();
  else if(screen==='loadCareer') main.innerHTML = buildLoadCareer();
  else if(screen==='match') main.innerHTML = buildMatchScreen();
  else if(screen==='squad') main.innerHTML = buildSquadScreen();
  else if(screen==='transfers') main.innerHTML = buildTransfersScreen();
  else if(screen==='settings') main.innerHTML = buildSettings();
  attachNavListeners(main);
}

function attachNavListeners(ctx){
  $$('.nav-btn',ctx).forEach(b=>b.onclick=()=>{AudioEngine.play('click'); navigate(b.dataset.screen);});
  $$('.action-btn',ctx).forEach(b=>b.onclick=()=>{AudioEngine.play('click'); handleAction(b.dataset.action,b);});
}

function handleAction(action,btn){
  if(action==='newCareer') navigate('newCareer');
  else if(action==='loadCareer') navigate('loadCareer');
  else if(action==='continueCareer'){resumeCareer();}
  else if(action==='startPlayer') startNewCareer('player');
  else if(action==='startManager') startNewCareer('manager');
  else if(action==='playMatch') playNextMatch();
  else if(action==='simMatch') simulateMatch();
  else if(action==='viewSquad') navigate('squad');
  else if(action==='viewTransfers') navigate('transfers');
  else if(action==='saveGame'){saveGame(); toast(t('common.success')+': '+t('career.save'));}
  else if(action==='retire'){if(confirm(t('career.retire')+'?')){endCareer();}}
  else if(action==='settings') openModal(buildSettings());
}

function buildHome(){
  const hasSave = !!STATE.career;
  return `
    <div style="display:flex;flex-direction:column;align-items:center;justify-content:center;height:100%;text-align:center;gap:1.5rem;padding:1rem">
      <div style="font-size:4rem">⚽</div>
      <h2 style="font-size:1.5rem;background:linear-gradient(90deg,var(--accent),var(--accent2));-webkit-background-clip:text;background-clip:text;color:transparent">Football Career</h2>
      <p style="color:var(--muted);max-width:300px">Build your legacy as a player or manager. Real leagues, real teams, deep simulation.</p>
      <div style="display:flex;flex-direction:column;gap:.75rem;width:100%;max-width:300px">
        ${hasSave?`<button class="btn primary action-btn" data-action="continueCareer" style="width:100%">${t('common.continue')}</button>`:''}
        <button class="btn primary action-btn" data-action="newCareer" style="width:100%">${t('career.new')}</button>
        ${hasSave?`<button class="btn action-btn" data-action="loadCareer" style="width:100%">${t('career.load')}</button>`:''}
        <button class="btn action-btn" data-action="settings" style="width:100%">${t('common.settings')}</button>
      </div>
      <div style="margin-top:2rem;font-size:.75rem;color:var(--muted)">v1.0.0 | ${LEAGUES.length} leagues | ${ALL_TEAMS.length} teams</div>
    </div>
  `;
}

function buildCareerHub(){
  const c = STATE.career; if(!c) return navigate('home');
  const isPlayer = c.type==='player';
  const pl = c.player;
  return `
    <div style="display:flex;flex-direction:column;gap:1rem;height:100%;overflow:auto">
      <header class="panel" style="flex-shrink:0;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:1rem">
        <div>
          <h2 style="margin:0;font-size:1.1rem">${pl.name} <span class="badge">${isPlayer?t('career.player'):t('career.manager')}</span></h2>
          <div style="font-size:.8rem;color:var(--muted)">${pl.club} • ${c.leagueName} • ${t('career.season')} ${c.season}</div>
        </div>
        <div style="display:flex;gap:.5rem;flex-wrap:wrap">
          <button class="btn primary action-btn" data-action="playMatch">${t('career.matchDay')}</button>
          <button class="btn action-btn" data-action="simMatch">${t('match.sim')}</button>
          <button class="btn action-btn" data-action="viewSquad">${t('nav.squad')}</button>
          <button class="btn action-btn" data-action="viewTransfers">${t('nav.transfers')}</button>
          <button class="btn action-btn" data-action="saveGame">${t('career.save')}</button>
          ${isPlayer?`<button class="btn action-btn warn" data-action="retire">${t('career.retire')}</button>`:''}
        </div>
      </header>
      <div class="panel" style="flex:1;overflow:auto">${isPlayer?buildPlayerDashboard(c):buildManagerDashboard(c)}</div>
    </div>
  `;
}

function buildPlayerDashboard(c){
  const p=c.player;
  const attrs = ['PAC','SHO','PAS','DRI','DEF','PHY'];
  const vals = attrs.map(()=>clamp(p.overall+irnd(-10,10),1,99));
  return `
    <div class="grid grid-2" style="gap:1rem">
      <div class="card">
        <h3>${t('career.attributes')}</h3>
        ${attrs.map((a,i)=>`<div class="stat-row"><span>${a}</span><span>${vals[i]}</span><div class="progress"><div style="width:${vals[i]}%"></div></div></div>`).join('')}
      </div>
      <div class="card">
        <h3>${t('career.stats')}</h3>
        <div class="grid grid-3">
          ${[
            [t('career.goals'),p.stats.goals],
            [t('career.assists'),p.stats.assists],
            [t('career.apps'),p.stats.apps],
            [t('career.rating'),p.stats.avgRating.toFixed(1)],
            [t('career.motm'),p.stats.motm],
            [t('career.cleanSheets'),p.stats.cleanSheets]
          ].map(([l,v])=>`<div class="card" style="text-align:center;padding:1rem"><div style="font-size:1.5rem;font-weight:700;color:var(--accent)">${v}</div><div style="font-size:.7rem;color:var(--muted)">${l}</div></div>`).join('')}
        </div>
      </div>
      <div class="card" style="grid-column:1/-1">
        <h3>${t('career.history')}</h3>
        <div style="display:flex;flex-direction:column;gap:.5rem;max-height:300px;overflow:auto">
          ${p.history.slice().reverse().map(h=>`<div class="card" style="display:flex;justify-content:space-between;align-items:center;padding:.75rem"><div><strong>${h.season}</strong> ${h.club} (${h.league})</div><div style="color:var(--muted);font-size:.8rem">${h.apps} apps • ${h.goals}G ${h.assists}A • ${h.rating.toFixed(1)} avg</div></div>`).join('')||`<div style="color:var(--muted);text-align:center;padding:2rem">${t('common.none')}</div>`}
        </div>
      </div>
      <div class="card" style="grid-column:1/-1">
        <h3>${t('career.contract')}</h3>
        <div class="grid grid-4">
          <div class="stat-row"><span>${t('career.wage')}</span><span>€${fmt(p.wage)}/wk</span></div>
          <div class="stat-row"><span>${t('career.value')}</span><span>€${fmt(p.value)}</span></div>
          <div class="stat-row"><span>${t('career.contract')}</span><span>${p.contract} yrs</span></div>
          <div class="stat-row"><span>${t('career.morale')}</span><span>${p.morale}</span></div>
        </div>
      </div>
    </div>
  `;
}

function buildManagerDashboard(c){
  return `
    <div class="card">
      <h3>${t('career.objectives')}</h3>
      <p style="color:var(--muted)">${t('common.info')}: Board expectations for this season.</p>
      <div class="grid grid-2" style="margin-top:1rem">
        <div class="card"><strong>League Position</strong><div style="color:var(--accent);font-size:1.5rem">Top ${irnd(1,4)}</div></div>
        <div class="card"><strong>Domestic Cup</strong><div style="color:var(--accent);font-size:1.5rem">Quarter-finals</div></div>
        <div class="card"><strong>Develop Youth</strong><div style="color:var(--accent);font-size:1.5rem">${irnd(2,4)} players</div></div>
        <div class="card"><strong>Budget Balance</strong><div style="color:var(--accent);font-size:1.5rem">Positive</div></div>
      </div>
      </div>
    <div class="card">
      <h3>${t('career.budget')}</h3>
      <div class="grid grid-3">
        <div class="stat-row"><span>Transfer</span><span>€${fmt(irnd(5,50))}M</span></div>
        <div class="stat-row"><span>Wage</span><span>€${fmt(irnd(2,15))}M/yr</span></div>
        <div class="stat-row"><span>Balance</span><span style="color:var(--accent)">€${fmt(irnd(-10,30))}M</span></div>
      </div>
    </div>
    <div class="card">
      <h3>${t('career.scouting')}</h3>
      <button class="btn primary" style="width:100%" onclick="navigate('transfers')">${t('transfers.search')}</button>
    </div>
  `;
}
function buildNewCareer(){
  return `
    <div class="panel" style="max-width:500px;margin:auto;width:100%">
      <h2 style="text-align:center;margin-bottom:1.5rem">${t('career.new')}</h2>
      <div class="tabs" role="tablist">
        <button class="tab active" role="tab" data-tab="player">${t('career.player')}</button>
        <button class="tab" role="tab" data-tab="manager">${t('career.manager')}</button>
      </div>
      <div class="tab-content active" id="tabPlayer">
        <label>${t('career.name')}</label><input type="text" id="ncName" placeholder="Alex Morgan">
        <label>${t('career.nationality')}</label><select id="ncNat">${Object.entries(LANGS).map(([k,v])=>`<option value="${k}">${v.native}</option>`).join('')}</select>
        <label>${t('career.age')}</label><input type="number" id="ncAge" value="19" min="16" max="23">
        <label>${t('career.position')}</label><select id="ncPos">${['GK','CB','LB','RB','CDM','CM','CAM','LM','RM','LW','RW','ST'].map(p=>`<option value="${p}">${p}</option>`).join('')}</select>
        <label>${t('career.club')}</label><select id="ncClub">${LEAGUES.flatMap(l=>l.teams.map(t=>`<option value="${t}|${l.id}">${t} (${l.name})</option>`)).join('')}</select>
        <button class="btn primary" style="width:100%;margin-top:1rem" onclick="createPlayerCareer()">${t('common.create')}</button>
      </div>
      <div class="tab-content" id="tabManager">
        <label>${t('career.name')}</label><input type="text" id="ncMName" placeholder="John Smith">
        <label>${t('career.nationality')}</label><select id="ncMNat">${Object.entries(LANGS).map(([k,v])=>`<option value="${k}">${v.native}</option>`).join('')}</select>
        <label>${t('career.age')}</label><input type="number" id="ncMAge" value="38" min="30" max="65">
        <label>${t('career.club')}</label><select id="ncMClub">${LEAGUES.flatMap(l=>l.teams.map(t=>`<option value="${t}|${l.id}">${t} (${l.name})</option>`)).join('')}</select>
        <button class="btn primary" style="width:100%;margin-top:1rem" onclick="createManagerCareer()">${t('common.create')}</button>
      </div>
    </div>
    <script>document.querySelectorAll('.tab').forEach(t=>t.onclick=e=>{document.querySelectorAll('.tab').forEach(x=>x.classList.remove('active'));document.querySelectorAll('.tab-content').forEach(x=>x.classList.remove('active'));e.target.classList.add('active');document.getElementById('tab'+e.target.dataset.tab.charAt(0).toUpperCase()+e.target.dataset.tab.slice(1)).classList.add('active');});</script>
  `;
}

function createPlayerCareer(){
  const name=$('#ncName').value.trim()||'Alex Morgan';
  const nat=$('#ncNat').value;
  const age=parseInt($('#ncAge').value);
  const pos=$('#ncPos').value;
  const [club,leagueId]=$('#ncClub').value.split('|');
  const league=LEAGUES.find(l=>l.id===leagueId);
  const player=genPlayer({name,nationality:nat,age,position:pos,club,league:league.name,ovr:irnd(55,70)});
  STATE.career={id:uid(),type:'player',created:Date.now(),season:2024,week:1,day:1,player,club,league:leagueId,leagueName:league.name,stats:{},history:[]};
  saveGame(); AudioEngine.play('success'); navigate('career');
}

function createManagerCareer(){
  const name=$('#ncMName').value.trim()||'John Smith';
  const nat=$('#ncMNat').value;
  const age=parseInt($('#ncMAge').value);
  const [club,leagueId]=$('#ncMClub').value.split('|');
  const league=LEAGUES.find(l=>l.id===leagueId);
  STATE.career={id:uid(),type:'manager',created:Date.now(),season:2024,week:1,day:1,player:{id:uid(),name,nationality:nat,age,position:'Manager',overall:irnd(60,85),club,league:league.name},club,league:leagueId,leagueName:league.name,stats:{},history:[]};
  saveGame(); AudioEngine.play('success'); navigate('career');
}

function buildLoadCareer(){
  return `<div class="panel" style="text-align:center;padding:3rem"><p>${t('common.info')}: Auto-save loaded on start.</p><button class="btn primary" onclick="navigate('home')">${t('common.back')}</button></div>`;
}

function resumeCareer(){navigate('career');}

// ---------- MATCH ENGINE ----------
let MATCH_STATE=null;
function playNextMatch(){
  const c=STATE.career; if(!c) return;
  const league=LEAGUES.find(l=>l.id===c.league);
  const opponents=league.teams.filter(t=>t!==c.club);
  const opp=pick(opponents);
  const homeSquad=genSquad(c.club,league.name);
  const awaySquad=genSquad(opp,league.name);
  const isHome=Math.random()<0.5;
  MATCH_STATE={home:isHome?c.club:opp,away:isHome?opp:c.club,homeSquad:isHome?homeSquad:awaySquad,awaySquad:isHome?awaySquad:homeSquad,minute:0,events:[],result:null,simulating:false,speed:1};
  navigate('match');
  runMatch();
}

function simulateMatch(){
  const c=STATE.career; if(!c) return;
  const league=LEAGUES.find(l=>l.id===c.league);
  const opponents=league.teams.filter(t=>t!==c.club);
  const opp=pick(opponents);
  const homeSquad=genSquad(c.club,league.name);
  const awaySquad=genSquad(opp,league.name);
  const isHome=Math.random()<0.5;
  const res=simMatch(isHome?homeSquad:awaySquad, isHome?awaySquad:homeSquad);
  applyMatchResult(c, res, isHome?c.club:opp, isHome?opp:c.club);
  toast(`${t('match.result')}: ${res.home}-${res.away}`);
  saveGame(); navigate('career');
}

function runMatch(){
  const tick=()=>{
    if(!MATCH_STATE || MATCH_STATE.minute>=90+irnd(0,5)){finishMatch();return;}
    MATCH_STATE.minute++;
    renderMatch();
    if(MATCH_STATE.simulating) setTimeout(tick,50);
    else setTimeout(tick,1000/MATCH_STATE.speed);
  };
  tick();
}

function finishMatch(){
  const res=simMatch(MATCH_STATE.homeSquad, MATCH_STATE.awaySquad);
  MATCH_STATE.result=res;
  MATCH_STATE.events=res.events;
  applyMatchResult(STATE.career, res, MATCH_STATE.home, MATCH_STATE.away);
  renderMatch();
  setTimeout(()=>{AudioEngine.play('whistle'); saveGame();},500);
}

function applyMatchResult(career, res, homeTeam, awayTeam){
  const isPlayer=career.type==='player';
  const myTeam=career.club;
  const isHome=homeTeam===myTeam;
  const myGoals=isHome?res.home:res.away;
  const oppGoals=isHome?res.away:res.home;
  const diff=myGoals-oppGoals;
  // Update player stats
  if(isPlayer){
    const p=career.player;
    p.stats.apps++;
    const perf=clamp(6+rnd(-1,2)+diff*0.5,1,10);
    p.stats.avgRating=((p.stats.avgRating*(p.stats.apps-1))+perf)/p.stats.apps;
    // Random goal/assist chance
    if(Math.random()<0.3){p.stats.goals++; p.history.push({season:career.season,club:myTeam,league:career.leagueName,apps:1,goals:1,assists:0,rating:perf});}
    else if(Math.random()<0.2){p.stats.assists++; p.history.push({season:career.season,club:myTeam,league:career.leagueName,apps:1,goals:0,assists:1,rating:perf});}
    else p.history.push({season:career.season,club:myTeam,league:career.leagueName,apps:1,goals:0,assists:0,rating:perf});
    // Development
    if(p.age<24 && Math.random()<0.15) p.overall=clamp(p.overall+1,1,99);
    if(p.age>30 && Math.random()<0.1) p.overall=clamp(p.overall-1,1,99);
    p.value=Math.round(p.overall*p.overall/100*rnd(0.8,1.2)*100000);
  }
  career.week++;
  if(career.week>38){career.week=1; career.season++;}
}

function buildMatchScreen(){
  if(!MATCH_STATE) return navigate('career');
  return `
    <div class="match-view" style="height:100%">
      <div class="match-header">
        <div class="team-row"><div class="crest">${MATCH_STATE.home[0]}</div><div class="team-info"><div class="team-name">${MATCH_STATE.home}</div><div class="team-score" id="homeScore">0</div></div></div>
        <div class="vs">VS</div>
        <div class="team-row" style="flex-direction:row-reverse"><div class="crest">${MATCH_STATE.away[0]}</div><div class="team-info" style="align-items:flex-end"><div class="team-name">${MATCH_STATE.away}</div><div class="team-score" id="awayScore">0</div></div></div>
        <div class="match-time" id="matchTime">${t('match.kickoff')}</div>
      </div>
      <div class="commentary" id="commentary"></div>
      <div class="match-actions">
        ${!MATCH_STATE.simulating?`<button class="btn primary action-btn" data-action="simMatch">${t('match.sim')}</button>`:''}
        <button class="btn action-btn" data-action="pauseMatch">${MATCH_STATE.paused?t('common.continue'):t('common.pause')}</button>
        <select id="matchSpeed" style="padding:.4rem;border-radius:8px;background:var(--panel2);border:1px solid var(--border);color:var(--text)"><option value="1">1x</option><option value="2">2x</option><option value="5">5x</option><option value="10" selected>10x</option><option value="50">50x</option></select>
      </div>
    </div>
  `;
}

function renderMatch(){
  if(!MATCH_STATE) return;
  const ms=MATCH_STATE;
  const timeEl=$('#matchTime');
  if(timeEl) timeEl.textContent=ms.minute>=90?`${t('match.fullTime')}`:`${ms.minute}'`;
  $('#homeScore').textContent=ms.result? (ms.home===STATE.career.club?ms.result.home:ms.result.away) : 0;
  $('#awayScore').textContent=ms.result? (ms.away===STATE.career.club?ms.result.home:ms.result.away) : 0;
  const comm=$('#commentary');
  if(comm && ms.events.length){
    const newEvents=ms.events.filter(e=>e.min===ms.minute);
    newEvents.forEach(e=>{
      const div=document.createElement('div');
      div.className=`commentary-entry ${e.type==='goal'?'goal':e.type==='yellow'||e.type==='red'?'danger':'highlight'}`;
      div.innerHTML=`<span class="commentary-time">${e.min}'</span>${t('match.'+e.type)}: ${e.player}${e.assist?` (${e.assist})`:''}`;
      comm.prepend(div);
      if(e.type==='goal') AudioEngine.play('goal');
    });
  }
}

function handleAction(action,btn){
  // ... previous handlers ...
  if(action==='simMatch'){MATCH_STATE.simulating=true; MATCH_STATE.speed=50; btn.disabled=true;}
  if(action==='pauseMatch'){MATCH_STATE.paused=!MATCH_STATE.paused;}
  if(action==='matchSpeed'){MATCH_STATE.speed=parseInt(btn.value);}
}

// ---------- SQUAD ----------
function buildSquadScreen(){
  const c=STATE.career; if(!c) return navigate('home');
  const squad=genSquad(c.club,c.leagueName);
  const byPos={GK:[],CB:[],LB:[],RB:[],CDM:[],CM:[],CAM:[],LM:[],RM:[],LW:[],RW:[],ST:[]};
  squad.forEach(p=>byPos[p.position].push(p));
  return `
    <div style="display:flex;flex-direction:column;gap:1rem;height:100%;overflow:auto">
      <header class="panel" style="flex-shrink:0;display:flex;justify-content:space-between;align-items:center">
        <h2>${c.club} ${t('nav.squad')}</h2>
        <button class="btn action-btn" data-action="career">${t('common.back')}</button>
      </header>
      <div class="panel" style="flex:1;overflow:auto">
        ${['GK','CB','LB','RB','CDM','CM','CAM','LM','RM','LW','RW','ST'].map(pos=>byPos[pos].length?`<div class="card"><h3>${t('squad.'+pos.toLowerCase().replace('cb','defenders').replace('lb','defenders').replace('rb','defenders').replace('cdm','midfielders').replace('cm','midfielders').replace('cam','midfielders').replace('lm','midfielders').replace('rm','midfielders').replace('lw','forwards').replace('rw','forwards').replace('st','forwards'))||pos}</h3>${byPos[pos].map(p=>`<div class="stat-row" style="display:flex;align-items:center;gap:1rem;padding:.4rem 0;border-bottom:1px solid var(--border)"><span style="width:40px;font-weight:600">${p.overall}</span><span style="flex:1">${p.name}</span><span style="color:var(--muted)">${p.age} | €${fmt(p.value)}</span></div>`).join('')}</div>`:'').join('')}
      </div>
    </div>
  `;
}

// ---------- TRANSFERS ----------
function buildTransfersScreen(){
  const c=STATE.career; if(!c) return navigate('home');
  const freeAgents=Array.from({length:20},()=>genPlayer({age:irnd(18,32),ovr:irnd(60,85)}));
  return `
    <div style="display:flex;flex-direction:column;gap:1rem;height:100%;overflow:auto">
      <header class="panel" style="flex-shrink:0;display:flex;justify-content:space-between;align-items:center">
        <h2>${t('nav.transfers')}</h2>
        <button class="btn action-btn" data-action="career">${t('common.back')}</button>
      </header>
      <div class="panel" style="flex:1;overflow:auto">
        <div class="tabs" role="tablist">
          <button class="tab active" role="tab" data-tab="search">${t('transfers.search')}</button>
          <button class="tab" role="tab" data-tab="free">${t('transfers.freeAgents')}</button>
          <button class="tab" role="tab" data-tab="shortlist">${t('transfers.shortlist')}</button>
        </div>
        <div class="tab-content active" id="tabSearch">
          <input type="text" class="search-input" placeholder="${t('common.search')}" style="width:100%;margin-bottom:1rem;padding:.6rem;border-radius:8px;background:var(--panel2);border:1px solid var(--border);color:var(--text)">
          <div class="grid" id="searchResults" style="grid-template-columns:repeat(auto-fill,minmax(280px,1fr))"></div>
        </div>
        <div class="tab-content" id="tabFree">${freeAgents.map(p=>`<div class="card" style="display:flex;justify-content:space-between;align-items:center;padding:.75rem"><div><strong>${p.name}</strong> <span class="badge">${p.position}</span> <span style="color:var(--muted)">${p.age} • ${p.overall} OVR</span></div><div><span style="color:var(--accent)">€${fmt(p.value)}</span> <button class="btn primary btn small" onclick="makeOffer('${p.id}')">${t('transfers.makeOffer')}</button></div></div>`).join('')}</div>
        <div class="tab-content" id="tabShortlist"><p style="color:var(--muted);text-align:center;padding:2rem">${t('common.empty')}</p></div>
      </div>
    </div>
    <script>document.querySelectorAll('.tab').forEach(t=>t.onclick=e=>{document.querySelectorAll('.tab').forEach(x=>x.classList.remove('active'));document.querySelectorAll('.tab-content').forEach(x=>x.classList.remove('active'));e.target.classList.add('active');document.getElementById('tab'+e.target.dataset.tab).classList.add('active');});</script>
  `;
}

function makeOffer(playerId){AudioEngine.play('transfer'); toast(t('transfers.makeOffer')+' sent!');}

// ---------- SETTINGS MODAL ----------
function buildSettings(){
  return `
    <div class="panel" style="max-width:500px;width:100%">
      <h2 style="margin-bottom:1.5rem">${t('common.settings')}</h2>
      <label>${t('settings.language')}</label>
      <select id="setLang" onchange="setLang(this.value)">${Object.entries(LANGS).map(([k,v])=>`<option value="${k}" ${k===SETTINGS.lang?'selected':''}>${v.native}</option>`).join('')}</select>
      <div class="row" style="margin-top:1rem">
        <div class="col"><label>${t('settings.vibration')}</label><label class="toggle"><input type="checkbox" ${SETTINGS.vibration?'checked':''} onchange="toggleSetting('vibration',this.checked)"><span></span></label></div>
        <div class="col"><label>${t('settings.sounds')}</label><label class="toggle"><input type="checkbox" ${SETTINGS.sounds?'checked':''} onchange="toggleSetting('sounds',this.checked)"><span></span></label></div>
      </div>
      <div class="row">
        <div class="col"><label>${t('settings.music')}</label><label class="toggle"><input type="checkbox" ${SETTINGS.music?'checked':''} onchange="toggleSetting('music',this.checked)"><span></span></label></div>
        <div class="col"><label>${t('settings.effects')}</label><label class="toggle"><input type="checkbox" ${SETTINGS.effects?'checked':''} onchange="toggleSetting('effects',this.checked)"><span></span></label></div>
      </div>
      <div style="margin-top:1rem">
        <label>${t('settings.masterVolume')} <span id="mvVal">${Math.round(SETTINGS.masterVol*100)}%</span></label>
        <input type="range" min="0" max="1" step="0.05" value="${SETTINGS.masterVol}" oninput="setVol('masterVol',this.value)">
      </div>
      <div style="margin-top:1rem">
        <label>${t('settings.musicVolume')} <span id="muvVal">${Math.round(SETTINGS.musicVol*100)}%</span></label>
        <input type="range" min="0" max="1" step="0.05" value="${SETTINGS.musicVol}" oninput="setVol('musicVol',this.value)">
      </div>
      <div style="margin-top:1rem">
        <label>${t('settings.effectsVolume')} <span id="fvVal">${Math.round(SETTINGS.fxVol*100)}%</span></label>
        <input type="range" min="0" max="1" step="0.05" value="${SETTINGS.fxVol}" oninput="setVol('fxVol',this.value)">
      </div>
      <div style="margin-top:1rem">
        <label>${t('settings.autoSave')}</label><label class="toggle"><input type="checkbox" ${SETTINGS.autoSave?'checked':''} onchange="toggleSetting('autoSave',this.checked)"><span></span></label>
      </div>
      <div style="margin-top:1rem;display:flex;gap:.5rem;flex-wrap:wrap">
        <button class="btn" onclick="exportSave()">${t('settings.exportSave')}</button>
        <button class="btn" onclick="document.getElementById('importFile').click()">${t('settings.importSave')}</button>
        <input type="file" id="importFile" accept=".json" hidden onchange="importSave(this.files[0]).then(ok=>{if(ok){toast('Imported!');render();}else{toast('Failed',true);}})">
        <button class="btn" style="color:var(--danger)" onclick="if(confirm('Reset all?')){localStorage.clear();location.reload();}">${t('settings.resetSettings')}</button>
      </div>
      <div style="margin-top:1.5rem;padding-top:1rem;border-top:1px solid var(--border);font-size:.8rem;color:var(--muted)">${t('settings.about')}: Football Career v1.0 | ${LEAGUES.length} leagues, ${ALL_TEAMS.length} teams | 8 languages</div>
    </div>
  `;
}

function toggleSetting(k,v){SETTINGS[k]=v; saveSettings(); AudioEngine.updateVolumes(); if(k==='music') AudioEngine.toggleMusic(v); render();}
function setVol(k,v){SETTINGS[k]=parseFloat(v); saveSettings(); AudioEngine.updateVolumes(); document.getElementById(k[0]+'vVal').textContent=Math.round(v*100)+'%';}
function openModal(content){const m=document.createElement('div'); m.className='modal'; m.innerHTML=`<div class="modal-content" style="max-height:90vh;overflow:auto">${content}</div>`; m.onclick=e=>{if(e.target===m) m.remove();}; document.body.appendChild(m);}

// ---------- TOAST ----------
function toast(msg,err=false){const c=document.getElementById('toastContainer')||document.body.appendChild(Object.assign(document.createElement('div'),{id:'toastContainer'})); const t=document.createElement('div'); t.className='toast '+(err?'error':'success'); t.textContent=msg; c.appendChild(t); setTimeout(()=>t.remove(),3000);}

// ---------- INIT ----------
function init(){
  AudioEngine.init();
  loadGame();
  loadSettings();
  document.documentElement.dir=LANGS[SETTINGS.lang]?.dir||'ltr';
  render();
  // Auto-save
  setInterval(()=>{if(SETTINGS.autoSave && STATE.career) saveGame();},30 000);
}
document.addEventListener('DOMContentLoaded',init);
// Expose globals for inline handlers
window.navigate=navigate; window.setLang=setLang; window.toggleSetting=toggleSetting; window.setVol=setVol;
window.exportSave=exportSave; window.importSave=importSave; window.makeOffer=makeOffer;
window.createPlayerCareer=createPlayerCareer; window.createManagerCareer=createManagerCareer;
window.playNextMatch=playNextMatch; window.simulateMatch=simulateMatch;
window.resumeCareer=resumeCareer; window.handleAction=handleAction;
window.buildSettings=buildSettings; window.openModal=openModal;
window.toast=toast;
})();
// ===== END GAME =====
</script>
</body>
</html>
