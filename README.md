
<!DOCTYPE html>
<html lang="ms">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Live</title>
<style>
:root{--red:#ff2e4d;--glass:rgba(0,0,0,.45)}
*{box-sizing:border-box;min-width:0}
html,body{margin:0;height:100%;background:#000;color:#fff;font:16px/1.45 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
button,input{font:inherit}
button{border:0;border-radius:999px;padding:12px 18px;font-weight:700;cursor:pointer;min-height:44px}
input{width:100%;padding:12px 14px;border-radius:12px;border:1px solid #ddd;font-size:16px;color:#111;background:#fff}
.hide{display:none!important}
#setup{min-height:100%;display:grid;place-items:center;padding:24px;background:linear-gradient(160deg,#ff2e4d,#7a0a2a)}
#setup .box{width:100%;max-width:420px;background:#fff;color:#111;border-radius:22px;padding:24px}
#setup h1{margin:0 0 4px;font-size:30px;line-height:1.1}
#setup p{margin:0 0 18px;color:#555}
#setup label{display:block;font-size:14px;font-weight:600;margin:12px 0 6px}
.go{width:100%;margin-top:20px;background:var(--red);color:#fff;font-size:18px}
#stage{position:fixed;inset:0;overflow:hidden}
video{width:100%;height:100%;object-fit:cover;background:#111}
.top{position:absolute;top:0;left:0;right:0;padding:calc(env(safe-area-inset-top) + 12px) 12px 12px;display:flex;gap:8px;align-items:center;background:linear-gradient(#0009,#0000)}
.badge{background:var(--red);padding:4px 10px;border-radius:6px;font-weight:800;font-size:13px}
.pill{background:var(--glass);padding:4px 10px;border-radius:999px;font-size:13px}
.name{font-weight:700;flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.icon{background:var(--glass);color:#fff;padding:8px 14px;font-size:14px}
.bottom{position:absolute;left:0;right:0;bottom:0;padding:12px 12px calc(env(safe-area-inset-bottom) + 12px);background:linear-gradient(#0000,#000c)}
#chat{max-height:38vh;overflow-y:auto;display:flex;flex-direction:column;gap:4px;margin-bottom:10px;mask-image:linear-gradient(#0000,#000 30%)}
#chat div{background:var(--glass);padding:5px 10px;border-radius:12px;align-self:flex-start;max-width:85%;font-size:14px;overflow-wrap:anywhere}
#chat b{color:#ffd166;margin-right:4px}
#chat .sys{color:#bbb;font-style:italic}
.row{display:flex;gap:8px}
.row input{flex:1;background:var(--glass);border:1px solid #fff4;color:#fff}
.row input::placeholder{color:#ddd}
.send{background:#fff;color:#111}
#panel{position:absolute;left:12px;right:12px;bottom:calc(env(safe-area-inset-bottom) + 12px);background:#fff;color:#111;border-radius:18px;padding:16px;box-shadow:0 10px 40px #0008}
#panel h3{margin:0 0 10px}
#panel .row{margin-top:10px}
.link{background:#f3f3f3;padding:10px;border-radius:10px;font-size:13px;overflow-wrap:anywhere;margin:8px 0}
.dark{background:#111;color:#fff}
.red{background:var(--red);color:#fff;flex:1;text-align:center;text-decoration:none;border-radius:999px;padding:12px;font-weight:700}
#msg{position:absolute;inset:0;display:grid;place-items:center;text-align:center;padding:24px;background:#000c}
#msg div{max-width:340px}
#toast{position:absolute;top:70px;left:50%;transform:translateX(-50%);background:#000d;padding:8px 14px;border-radius:999px;font-size:14px;z-index:9}
#nameBox{position:absolute;inset:0;display:grid;place-items:center;padding:24px;background:#000c}
#nameBox form{width:100%;max-width:360px;background:#fff;color:#111;border-radius:18px;padding:20px}
#nameBox h3{margin:0 0 12px}
</style>
<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
</head>
<body>

<section id="setup" class="hide">
  <div class="box">
    <h1>Mula Live</h1>
    <p>Live terus dari telefon anda. Percuma, tanpa server.</p>
    <label for="sName">Nama anda / nama live</label>
    <input id="sName" placeholder="Cth: Live Aisyah">
    <button class="go" id="btnStart">● Mula Live</button>
    <p style="margin-top:14px;font-size:13px">Sesuai untuk lebih kurang 5–15 penonton serentak (bergantung internet anda).</p>
  </div>
</section>

<section id="stage" class="hide">
  <video id="vid" autoplay playsinline muted></video>
  <div class="top">
    <span class="badge">LIVE</span>
    <span class="pill" id="count">👁 0</span>
    <span class="name" id="hostName"></span>
    <button class="icon hide" id="btnUnmute">🔇 Bunyi</button>
    <button class="icon hide host" id="btnFlip">🔄</button>
    <button class="icon hide host" id="btnMenu">☰</button>
  </div>
  <div id="toast" class="hide"></div>
  <div class="bottom">
    <div id="chat"></div>
    <form class="row" id="chatForm">
      <input id="chatIn" placeholder="Tulis komen…" autocomplete="off" maxlength="200">
      <button class="send">Hantar</button>
    </form>
  </div>

  <div id="panel" class="hide">
    <h3>Kawalan live</h3>
    <div style="font-size:14px">Kongsi pautan ini kepada penonton:</div>
    <div class="link" id="shareLink"></div>
    <div class="row"><button class="dark" id="btnCopy" style="flex:1">Salin pautan</button><a id="waShare" class="red" target="_blank">Kongsi WA</a></div>
    <div class="row"><button class="dark" id="btnMic" style="flex:1">🎤 Mic: ON</button><button class="dark" id="btnClose" style="flex:1">Tutup</button></div>
    <button id="btnEnd" style="width:100%;margin-top:10px;background:#eee;color:#c00">Tamatkan live</button>
  </div>

  <div id="nameBox" class="hide">
    <form id="nameForm"><h3>Nama anda untuk komen</h3><input id="nameIn" maxlength="24" placeholder="Nama"><button class="red" style="width:100%;margin-top:12px;border:0">Masuk</button></form>
  </div>

  <div id="msg" class="hide"><div id="msgText"></div></div>
</section>

<script>
{
const $ = id => document.getElementById(id);
const LIVE_ID = new URLSearchParams(location.search).get('live');
const isHost = !LIVE_ID;
const esc = s => String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const store = {get:k=>{try{return localStorage.getItem(k)}catch(e){return null}}, set:(k,v)=>{try{localStorage.setItem(k,v)}catch(e){}}};
let peer, stream, host = '', history = [];

function toast(t){const e=$('toast');e.textContent=t;e.classList.remove('hide');clearTimeout(toast.t);toast.t=setTimeout(()=>e.classList.add('hide'),2200)}
function showMsg(t){$('msgText').innerHTML=t;$('msg').classList.remove('hide')}
function hideMsg(){$('msg').classList.add('hide')}
function addChat(n,m,sys){
  const d=document.createElement('div');
  if(sys){d.className='sys';d.textContent=m}else{d.innerHTML='<b>'+esc(n)+'</b>'+esc(m)}
  const c=$('chat');c.appendChild(d);while(c.children.length>80)c.firstChild.remove();c.scrollTop=c.scrollHeight;
}

/* ===== HOS (orang yang live) ===== */
if(isHost){
  $('setup').classList.remove('hide');
  document.querySelectorAll('.host').forEach(e=>e.classList.remove('hide'));
  $('sName').value=store.get('lv_host')||'';
  let facing='user', conns=new Map(), calls=new Map(), micOn=true;
  const cam=(audio)=>navigator.mediaDevices.getUserMedia({video:{facingMode:facing,width:{ideal:720},height:{ideal:1280}},audio:audio?{echoCancellation:true,noiseSuppression:true}:false});
  const broadcast=o=>conns.forEach(c=>{if(c.open)c.send(o)});
  const updCount=()=>{$('count').textContent='👁 '+conns.size;broadcast({t:'count',n:conns.size})};
  const myId=()=>{let id=store.get('lv_id');if(!id){id='lv'+Math.random().toString(36).slice(2,10);store.set('lv_id',id)}return id};

  $('btnStart').onclick=async()=>{
    host=$('sName').value.trim()||'Live';store.set('lv_host',host);
    if(!okUrl||!navigator.mediaDevices){return errBox('Fail ini dibuka terus dari telefon/WhatsApp, jadi kamera disekat. Muat naik fail ini ke laman https (cth: GitHub Pages) dan buka dari pautan https itu.')}
    try{stream=await cam(true)}catch(e){return errBox(e.name==='NotAllowedError'?'Kamera/mikrofon tidak dibenarkan. Tekan ikon di sebelah alamat web > Kebenaran > benarkan Kamera & Mikrofon, kemudian cuba lagi.':'Tak dapat buka kamera ('+e.name+'). Tutup app lain yang guna kamera dan cuba lagi.')}
    $('setup').classList.add('hide');$('stage').classList.remove('hide');
    $('vid').srcObject=stream;$('vid').style.transform='scaleX(-1)';$('hostName').textContent=host;
    startPeer(myId());
  };

  function errBox(t){let p=$('err');if(!p){p=document.createElement('p');p.id='err';p.style.color='#c00';$('btnStart').after(p)}p.textContent=t}
  const okUrl=location.protocol==='https:'||['localhost','127.0.0.1'].includes(location.hostname);
  if(!okUrl)errBox('⚠️ Laman ini bukan https, jadi kamera tak akan berfungsi. Hoskan fail ini di laman https dahulu.');

  function startPeer(id){
    showMsg('Menyambung…');
    peer=new Peer(id);
    peer.on('open',id=>{
      hideMsg();
      const link=location.origin+location.pathname+'?live='+id;
      $('shareLink').textContent=link;
      $('waShare').href='https://wa.me/?text='+encodeURIComponent('Saya tengah LIVE sekarang! Jom tengok: '+link);
      $('panel').classList.remove('hide');
      addChat('','Live bermula. Kongsi pautan kepada penonton.',true);
    });
    peer.on('error',e=>{
      if(e.type==='unavailable-id'){store.set('lv_id','');peer.destroy();startPeer(myId());return}
      if(['network','server-error','socket-error'].includes(e.type)){showMsg('Sambungan terputus. Cuba semula…');setTimeout(()=>{try{if(peer.disconnected)peer.reconnect()}catch(x){}hideMsg()},3000)}
    });
    peer.on('disconnected',()=>setTimeout(()=>{try{peer.reconnect()}catch(e){}},2000));
    peer.on('connection',conn=>{
      conn.on('open',()=>{
        conns.set(conn.peer,conn);
        conn.send({t:'init',host,history:history.slice(-30)});
        calls.set(conn.peer,peer.call(conn.peer,stream));
        updCount();
      });
      conn.on('data',d=>{
        if(!d)return;
        if(d.t==='chat'){const m={n:String(d.n).slice(0,24),m:String(d.m).slice(0,200)};history.push(m);addChat(m.n,m.m);broadcast({t:'chat',...m})}
        if(d.t==='join'){const t=String(d.n).slice(0,24)+' masuk';addChat('',t,true);broadcast({t:'sys',m:t})}
      });
      const gone=()=>{if(!conns.has(conn.peer))return;conns.delete(conn.peer);const c=calls.get(conn.peer);if(c)c.close();calls.delete(conn.peer);updCount()};
      conn.on('close',gone);conn.on('error',gone);
    });
  }

  $('chatForm').onsubmit=e=>{e.preventDefault();const m=$('chatIn').value.trim();if(!m)return;$('chatIn').value='';const o={n:host+' ⭐',m};history.push(o);addChat(o.n,m);broadcast({t:'chat',...o})};
  $('btnMenu').onclick=()=>$('panel').classList.toggle('hide');
  $('btnClose').onclick=()=>$('panel').classList.add('hide');
  $('btnCopy').onclick=async()=>{try{await navigator.clipboard.writeText($('shareLink').textContent);toast('Pautan disalin')}catch(e){toast('Salin manual pautan di atas')}};
  $('btnMic').onclick=()=>{micOn=!micOn;stream.getAudioTracks().forEach(t=>t.enabled=micOn);$('btnMic').textContent='🎤 Mic: '+(micOn?'ON':'OFF')};
  $('btnFlip').onclick=async()=>{
    facing=facing==='user'?'environment':'user';
    try{
      const nt=(await cam(false)).getVideoTracks()[0],old=stream.getVideoTracks()[0];
      calls.forEach(c=>{const s=c.peerConnection&&c.peerConnection.getSenders().find(s=>s.track&&s.track.kind==='video');if(s)s.replaceTrack(nt)});
      stream.removeTrack(old);old.stop();stream.addTrack(nt);
      $('vid').srcObject=stream;$('vid').style.transform=facing==='user'?'scaleX(-1)':'';
    }catch(e){toast('Tak dapat tukar kamera')}
  };
  $('btnEnd').onclick=()=>{broadcast({t:'end'});setTimeout(()=>{peer.destroy();stream.getTracks().forEach(t=>t.stop());$('panel').classList.add('hide');showMsg('<h2>Live tamat</h2><p>Muat semula halaman untuk live lagi.</p>')},400)};
}

/* ===== PENONTON: tonton, dengar, komen sahaja ===== */
else{
  $('stage').classList.remove('hide');
  $('btnUnmute').classList.remove('hide');
  let myName=store.get('lv_name')||'', conn, retry;
  $('btnUnmute').onclick=()=>{const v=$('vid');v.muted=!v.muted;v.play().catch(()=>{});$('btnUnmute').textContent=v.muted?'🔇 Bunyi':'🔊 Bunyi'};
  const sendChat=m=>{if(conn&&conn.open)conn.send({t:'chat',n:myName,m});else toast('Belum bersambung')};
  $('chatForm').onsubmit=e=>{
    e.preventDefault();const m=$('chatIn').value.trim();if(!m)return;
    if(!myName){$('nameBox').classList.remove('hide');$('nameIn').focus();return}
    $('chatIn').value='';sendChat(m);
  };
  $('nameForm').onsubmit=e=>{
    e.preventDefault();const n=$('nameIn').value.trim();if(!n)return;
    myName=n.slice(0,24);store.set('lv_name',myName);$('nameBox').classList.add('hide');
    if(conn&&conn.open)conn.send({t:'join',n:myName});
    const m=$('chatIn').value.trim();if(m){$('chatIn').value='';sendChat(m)}
  };

  showMsg('<h2>Menyambung ke live…</h2>');
  peer=new Peer();
  peer.on('open',connect);
  peer.on('call',call=>{call.answer();call.on('stream',s=>{$('vid').srcObject=s;$('vid').play().catch(()=>{});hideMsg();toast('Tekan 🔇 untuk dengar bunyi')})});
  peer.on('error',e=>{if(e.type==='peer-unavailable'){showMsg('<h2>Live belum bermula</h2><p>Halaman ini akan sambung sendiri bila live bermula.</p>');clearTimeout(retry);retry=setTimeout(connect,5000)}});

  function connect(){
    conn=peer.connect(LIVE_ID,{reliable:true});
    conn.on('open',()=>{if(myName)conn.send({t:'join',n:myName})});
    conn.on('data',d=>{
      if(!d)return;
      if(d.t==='init'){$('chat').innerHTML='';$('hostName').textContent=d.host;(d.history||[]).forEach(m=>addChat(m.n,m.m))}
      if(d.t==='chat')addChat(d.n,d.m);
      if(d.t==='sys')addChat('',d.m,true);
      if(d.t==='count')$('count').textContent='👁 '+d.n;
      if(d.t==='end'){clearTimeout(retry);showMsg('<h2>Live telah tamat</h2><p>Terima kasih kerana menonton!</p>');peer.destroy()}
    });
    conn.on('close',()=>{if(peer.destroyed)return;showMsg('<h2>Sambungan terputus</h2><p>Cuba sambung semula…</p>');clearTimeout(retry);retry=setTimeout(connect,4000)});
  }
}
}
</script>
</body>
</html>