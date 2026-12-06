<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover,user-scalable=no">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="NetPulse">
<meta name="theme-color" content="#0b1020">
<title>NetPulse</title>
<style>
:root{
  --good:#34d399;--warn:#fbbf24;--bad:#f87171;
  --text:#fff;--dim:rgba(255,255,255,.62);
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;min-height:100%;background:#0b1020;color:var(--text);
  font-family:-apple-system,BlinkMacSystemFont,"SF Pro Display","PingFang SC",sans-serif;
  -webkit-font-smoothing:antialiased}
body{padding:calc(env(safe-area-inset-top) + 16px) 16px calc(env(safe-area-inset-bottom) + 32px);
  max-width:560px;margin:0 auto;overflow-x:hidden}

/* 背景光斑 */
.bg{position:fixed;inset:0;z-index:-1;overflow:hidden;background:linear-gradient(160deg,#0b1020,#16123a 55%,#0b2030)}
.blob{position:absolute;border-radius:50%;filter:blur(60px);opacity:.75;animation:float 18s ease-in-out infinite}
.b1{width:320px;height:320px;background:#6366f1;top:-60px;left:-80px}
.b2{width:280px;height:280px;background:#06b6d4;top:38%;right:-100px;animation-delay:-6s}
.b3{width:300px;height:300px;background:#ec4899;bottom:-80px;left:10%;animation-delay:-11s;opacity:.55}
@keyframes float{50%{transform:translate(40px,-50px) scale(1.15)}}

/* 液态玻璃 */
.glass{position:relative;border-radius:28px;padding:18px;margin-bottom:14px;
  background:linear-gradient(135deg,rgba(255,255,255,.20),rgba(255,255,255,.05));
  backdrop-filter:blur(26px) saturate(190%);-webkit-backdrop-filter:blur(26px) saturate(190%);
  border:1px solid rgba(255,255,255,.22);
  box-shadow:inset 0 1px 0 rgba(255,255,255,.55),inset 0 -1px 0 rgba(255,255,255,.08),
             inset 0 0 24px rgba(255,255,255,.04),0 12px 40px rgba(0,0,0,.28)}
.glass::before{content:"";position:absolute;inset:0;border-radius:inherit;pointer-events:none;
  background:radial-gradient(120% 60% at 20% 0%,rgba(255,255,255,.22),transparent 55%)}
.glass>*{position:relative}

header{display:flex;align-items:center;justify-content:space-between;margin:4px 4px 16px}
h1{font-size:28px;margin:0;font-weight:700;letter-spacing:-.5px}
.pill{display:flex;align-items:center;gap:8px;padding:8px 14px;border-radius:999px;font-size:14px;font-weight:600;
  background:rgba(255,255,255,.12);border:1px solid rgba(255,255,255,.2);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px)}
.dot{width:9px;height:9px;border-radius:50%;background:var(--good);box-shadow:0 0 10px currentColor;color:var(--good)}
.dot.warn{background:var(--warn);color:var(--warn)}
.dot.bad{background:var(--bad);color:var(--bad)}
.dot.idle{background:#9ca3af;color:#9ca3af}

.hero{text-align:center;padding:26px 18px 20px}
.hero .big{font-size:76px;font-weight:700;letter-spacing:-3px;line-height:1;font-variant-numeric:tabular-nums}
.hero .big small{font-size:24px;font-weight:600;letter-spacing:0;margin-left:4px;color:var(--dim)}
.hero .sub{margin-top:8px;color:var(--dim);font-size:15px}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-top:20px}
.stat{padding:10px 4px;border-radius:18px;background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.1)}
.stat b{display:block;font-size:18px;font-variant-numeric:tabular-nums}
.stat span{font-size:11px;color:var(--dim)}

.title{display:flex;justify-content:space-between;align-items:center;margin:0 0 12px;font-size:15px;font-weight:600;color:var(--dim)}
canvas{width:100%;height:170px;display:block}

.t{display:flex;align-items:center;gap:12px;padding:12px 0;border-top:1px solid rgba(255,255,255,.1)}
.t:first-of-type{border-top:0}
.sw{width:10px;height:36px;border-radius:6px;flex:none}
.t .n{flex:1;min-width:0}
.t .n b{display:block;font-size:15px}
.t .n span{font-size:12px;color:var(--dim)}
.t .v{font-size:20px;font-weight:700;font-variant-numeric:tabular-nums;text-align:right}
.t .v small{display:block;font-size:11px;font-weight:500;color:var(--dim)}
.x{background:none;border:0;color:var(--dim);font-size:18px;padding:6px}

.row{display:flex;gap:10px;flex-wrap:wrap}
.btn{flex:1;min-width:calc(50% - 5px);padding:14px;border-radius:20px;font-size:15px;font-weight:600;color:#fff;
  background:linear-gradient(135deg,rgba(255,255,255,.26),rgba(255,255,255,.08));
  border:1px solid rgba(255,255,255,.28);box-shadow:inset 0 1px 0 rgba(255,255,255,.5);
  backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);transition:transform .15s}
.btn:active{transform:scale(.96)}
.btn.on{background:linear-gradient(135deg,rgba(99,102,241,.7),rgba(6,182,212,.5))}
.set{display:flex;justify-content:space-between;align-items:center;padding:10px 0;font-size:15px}
.seg{display:flex;background:rgba(255,255,255,.1);border-radius:14px;padding:3px}
.seg button{border:0;background:none;color:var(--dim);padding:7px 12px;border-radius:11px;font-size:14px;font-weight:600}
.seg button.on{background:rgba(255,255,255,.25);color:#fff;box-shadow:inset 0 1px 0 rgba(255,255,255,.4)}

.log{max-height:240px;overflow:auto;font-size:13px}
.log div{padding:8px 0;border-top:1px solid rgba(255,255,255,.08);display:flex;gap:10px}
.log div:first-child{border-top:0}
.log time{color:var(--dim);flex:none;font-variant-numeric:tabular-nums}
.log .bad{color:var(--bad)}.log .warn{color:var(--warn)}.log .ok{color:var(--good)}
.empty{color:var(--dim);font-size:13px;text-align:center;padding:10px}
.foot{text-align:center;color:var(--dim);font-size:12px;margin-top:6px;line-height:1.6}
</style>
</head>
<body>
<div class="bg"><div class="blob b1"></div><div class="blob b2"></div><div class="blob b3"></div></div>

<header>
  <h1>NetPulse</h1>
  <div class="pill"><span class="dot idle" id="dot"></span><span id="status">待机</span></div>
</header>

<section class="glass hero">
  <div class="big"><span id="cur">--</span><small>ms</small></div>
  <div class="sub" id="sub">点击下方「开始」</div>
  <div class="stats">
    <div class="stat"><b id="avg">--</b><span>平均 ms</span></div>
    <div class="stat"><b id="jit">--</b><span>抖动 ms</span></div>
    <div class="stat"><b id="loss">--</b><span>丢包 %</span></div>
    <div class="stat"><b id="max">--</b><span>峰值 ms</span></div>
  </div>
</section>

<section class="glass">
  <div class="title"><span>实时延迟</span><span id="range">最近 60 次</span></div>
  <canvas id="chart"></canvas>
</section>

<section class="glass">
  <div class="title"><span>探测目标</span><button class="x" id="add" style="font-size:15px;color:#fff">＋ 添加</button></div>
  <div id="targets"></div>
</section>

<section class="glass">
  <div class="row">
    <button class="btn on" id="toggle">开始</button>
    <button class="btn" id="wake">保持亮屏：关</button>
  </div>
  <div class="set" style="margin-top:8px"><span>探测间隔</span>
    <div class="seg" id="iv"><button data-v="1000">1秒</button><button data-v="2000">2秒</button><button data-v="5000">5秒</button></div>
  </div>
  <div class="set"><span>延迟警戒线</span>
    <div class="seg" id="th"><button data-v="150">150</button><button data-v="300">300</button><button data-v="600">600</button></div>
  </div>
</section>

<section class="glass">
  <div class="title"><span>异常记录</span><span><button class="x" id="csv" style="font-size:14px;color:#fff">导出</button><button class="x" id="clr" style="font-size:14px;color:#fff">清空</button></span></div>
  <div class="log" id="log"></div>
</section>

<p class="foot">延迟 = 浏览器到目标的 HTTPS 往返耗时，与系统 ping 略有差异<br>请保持本页面在前台，切到后台会暂停监测</p>

<script>
const $=s=>document.querySelector(s);
const TIMEOUT=3000, KEEP=120, SHOW=60;
const COLORS=['#60a5fa','#34d399','#fbbf24','#f472b6','#a78bfa','#fb923c'];
const DEFAULTS=[
  {name:'Cloudflare',url:'https://www.cloudflare.com/cdn-cgi/trace'},
  {name:'Apple',url:'https://captive.apple.com/hotspot-detect.html'},
  {name:'Google',url:'https://www.gstatic.com/generate_204'},
  {name:'Baidu',url:'https://www.baidu.com/favicon.ico'}
];
const load=(k,d)=>{try{const v=JSON.parse(localStorage.getItem(k));return v??d}catch(e){return d}};
const save=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};

let targets=load('np_targets',DEFAULTS).map((t,i)=>({...t,color:COLORS[i%COLORS.length],hist:[],sent:0,lost:0,fails:0,last:{}}));
let interval=load('np_interval',2000), thresh=load('np_thresh',300);
let events=load('np_events',[]);
let running=false, timer=null, wakeLock=null, overallHist=[];

/* ---------- 图标（供"添加到主屏幕"） ---------- */
(function(){
  const c=document.createElement('canvas');c.width=c.height=180;const g=c.getContext('2d');
  const gr=g.createLinearGradient(0,0,180,180);gr.addColorStop(0,'#6366f1');gr.addColorStop(1,'#06b6d4');
  g.fillStyle=gr;g.fillRect(0,0,180,180);
  g.strokeStyle='#fff';g.lineWidth=12;g.lineCap='round';g.lineJoin='round';g.beginPath();
  g.moveTo(24,98);g.lineTo(56,98);g.lineTo(74,52);g.lineTo(100,134);g.lineTo(118,86);g.lineTo(156,86);g.stroke();
  const l=document.createElement('link');l.rel='apple-touch-icon';l.href=c.toDataURL('image/png');document.head.appendChild(l);
})();

/* ---------- 探测 ---------- */
async function probe(t){
  const ctl=new AbortController(), to=setTimeout(()=>ctl.abort(),TIMEOUT);
  const s=performance.now();let ms=null;
  try{
    await fetch(t.url+(t.url.includes('?')?'&':'?')+'_='+Date.now()+Math.random().toString(36).slice(2,6),
      {mode:'no-cors',cache:'no-store',signal:ctl.signal});
    ms=performance.now()-s;
  }catch(e){ms=null}
  clearTimeout(to);return ms;
}
function stats(arr){
  const ok=arr.filter(v=>v!=null);
  const avg=ok.length?ok.reduce((a,b)=>a+b,0)/ok.length:null;
  let j=0,n=0;for(let i=1;i<arr.length;i++){if(arr[i]!=null&&arr[i-1]!=null){j+=Math.abs(arr[i]-arr[i-1]);n++}}
  return {avg,jit:n?j/n:null,max:ok.length?Math.max(...ok):null,
          loss:arr.length?(arr.length-ok.length)/arr.length*100:null};
}
const fmt=v=>v==null?'--':Math.round(v);
function cls(ms){return ms==null?'bad':ms>thresh?'warn':'good'}

function logEvent(kind,text){
  const e={t:Date.now(),kind,text};events.unshift(e);events=events.slice(0,300);save('np_events',events);renderLog();
}
function throttle(t,key,ms=15000){const n=Date.now();if(t.last[key]&&n-t.last[key]<ms)return false;t.last[key]=n;return true}

async function tick(){
  const res=await Promise.all(targets.map(probe));
  const oks=[];
  targets.forEach((t,i)=>{
    const ms=res[i];t.hist.push(ms);if(t.hist.length>KEEP)t.hist.shift();
    t.sent++;
    if(ms==null){
      t.lost++;t.fails++;
      if(t.fails===2&&throttle(t,'down'))logEvent('bad',`${t.name} 连续丢包`);
    }else{
      if(t.fails>=2)logEvent('ok',`${t.name} 已恢复`);
      t.fails=0;oks.push(ms);
      if(ms>thresh&&throttle(t,'slow'))logEvent('warn',`${t.name} 延迟 ${Math.round(ms)} ms（超过 ${thresh}）`);
    }
  });
  const avgNow=oks.length?oks.reduce((a,b)=>a+b,0)/oks.length:null;
  overallHist.push(avgNow);if(overallHist.length>KEEP)overallHist.shift();
  render(avgNow);
}

async function loop(){
  if(!running)return;
  const start=performance.now();
  await tick();
  if(!running)return;
  timer=setTimeout(loop,Math.max(0,interval-(performance.now()-start)));
}

/* ---------- 渲染 ---------- */
function render(now){
  const st=stats(overallHist);
  $('#cur').textContent=fmt(now);
  $('#avg').textContent=fmt(st.avg);$('#jit').textContent=fmt(st.jit);
  $('#max').textContent=fmt(st.max);$('#loss').textContent=st.loss==null?'--':st.loss.toFixed(st.loss<10&&st.loss>0?1:0);
  const c=!navigator.onLine||now==null?'bad':cls(now);
  $('#dot').className='dot '+(c==='good'?'':c);
  $('#status').textContent=!navigator.onLine?'离线':now==null?'无响应':c==='warn'?'较慢':'良好';
  $('#sub').textContent=now==null?'所有目标均未响应':`${targets.filter(t=>t.hist.at(-1)!=null).length}/${targets.length} 个目标在线`;
  renderTargets();drawChart();
}
function renderTargets(){
  $('#targets').innerHTML=targets.map((t,i)=>{
    const s=stats(t.hist),cur=t.hist.at(-1);
    const col=cur==null&&t.hist.length?'var(--bad)':cur>thresh?'var(--warn)':'var(--text)';
    return `<div class="t"><div class="sw" style="background:${t.color}"></div>
      <div class="n"><b>${t.name}</b><span>均 ${fmt(s.avg)} · 抖 ${fmt(s.jit)} · 丢 ${s.loss==null?'--':s.loss.toFixed(0)}%</span></div>
      <div class="v" style="color:${col}">${cur==null?(t.hist.length?'×':'--'):Math.round(cur)}<small>ms</small></div>
      <button class="x" data-i="${i}">✕</button></div>`}).join('')||'<div class="empty">没有目标，点右上角添加</div>';
}
function renderLog(){
  $('#log').innerHTML=events.length?events.map(e=>{
    const d=new Date(e.t);const ts=d.toLocaleTimeString('zh-CN',{hour12:false});
    return `<div><time>${ts}</time><span class="${e.kind}">${e.text}</span></div>`}).join('')
    :'<div class="empty">暂无异常，一切正常</div>';
}

/* ---------- 图表 ---------- */
function drawChart(){
  const cv=$('#chart'),dpr=window.devicePixelRatio||1,w=cv.clientWidth,h=cv.clientHeight;
  if(cv.width!==w*dpr){cv.width=w*dpr;cv.height=h*dpr}
  const g=cv.getContext('2d');g.setTransform(dpr,0,0,dpr,0,0);g.clearRect(0,0,w,h);
  const padL=34,padB=4,padT=6,W=w-padL,H=h-padB-padT;
  let mx=100;targets.forEach(t=>t.hist.slice(-SHOW).forEach(v=>{if(v!=null&&v>mx)mx=v}));
  mx=Math.min(TIMEOUT,Math.max(mx*1.15,thresh*1.05));
  const y=v=>padT+H-(v/mx)*H, x=(i,n)=>padL+(n<=1?W:i/(SHOW-1)*W);
  g.font='10px -apple-system,sans-serif';g.fillStyle='rgba(255,255,255,.55)';g.textAlign='right';
  g.strokeStyle='rgba(255,255,255,.08)';g.lineWidth=1;
  for(let k=0;k<=3;k++){const v=mx*k/3,yy=y(v);g.beginPath();g.moveTo(padL,yy);g.lineTo(w,yy);g.stroke();g.fillText(Math.round(v),padL-6,yy+3)}
  // 警戒线
  g.setLineDash([4,4]);g.strokeStyle='rgba(251,191,36,.55)';g.beginPath();g.moveTo(padL,y(thresh));g.lineTo(w,y(thresh));g.stroke();g.setLineDash([]);
  targets.forEach(t=>{
    const d=t.hist.slice(-SHOW),off=SHOW-d.length;
    g.strokeStyle=t.color;g.lineWidth=2;g.lineJoin='round';g.beginPath();let pen=false;
    d.forEach((v,i)=>{const xx=padL+((i+off)/(SHOW-1))*W;
      if(v==null){pen=false;return}
      pen?g.lineTo(xx,y(v)):g.moveTo(xx,y(v));pen=true});
    g.stroke();
    d.forEach((v,i)=>{if(v==null){const xx=padL+((i+off)/(SHOW-1))*W;g.fillStyle='#f87171';g.beginPath();g.arc(xx,padT+H-3,3,0,7);g.fill()}});
  });
}

/* ---------- 交互 ---------- */
function setRunning(on){
  running=on;$('#toggle').textContent=on?'暂停':'开始';$('#toggle').classList.toggle('on',!on);
  clearTimeout(timer);
  if(on){loop()}else{$('#dot').className='dot idle';$('#status').textContent='已暂停'}
}
$('#toggle').onclick=()=>setRunning(!running);
$('#add').onclick=()=>{
  let u=prompt('输入要探测的网址（如 https://example.com）');if(!u)return;
  u=u.trim();if(!/^https?:\/\//i.test(u))u='https://'+u;
  let name;try{name=new URL(u).hostname.replace(/^www\./,'')}catch(e){return alert('网址格式不对')}
  targets.push({name,url:u,color:COLORS[targets.length%COLORS.length],hist:[],sent:0,lost:0,fails:0,last:{}});
  persistTargets();renderTargets();
};
$('#targets').onclick=e=>{const b=e.target.closest('button[data-i]');if(!b)return;targets.splice(+b.dataset.i,1);persistTargets();renderTargets();drawChart()};
function persistTargets(){save('np_targets',targets.map(({name,url})=>({name,url})))}
$('#clr').onclick=()=>{events=[];save('np_events',events);renderLog()};
$('#csv').onclick=()=>{
  if(!events.length)return alert('还没有记录');
  const rows=['时间,类型,内容',...events.map(e=>`${new Date(e.t).toLocaleString('zh-CN',{hour12:false})},${e.kind},"${e.text}"`)];
  const a=document.createElement('a');a.href=URL.createObjectURL(new Blob(['\ufeff'+rows.join('\n')],{type:'text/csv'}));
  a.download='netpulse-log.csv';a.click();
};
function seg(sel,val,cb){
  const el=$(sel);const mark=()=>[...el.children].forEach(b=>b.classList.toggle('on',+b.dataset.v===val()));
  el.onclick=e=>{const b=e.target.closest('button');if(!b)return;cb(+b.dataset.v);mark()};mark();
}
seg('#iv',()=>interval,v=>{interval=v;save('np_interval',v);if(running){clearTimeout(timer);loop()}});
seg('#th',()=>thresh,v=>{thresh=v;save('np_thresh',v);drawChart()});

async function setWake(on){
  try{
    if(on){wakeLock=await navigator.wakeLock.request('screen');wakeLock.addEventListener('release',()=>{});}
    else{await wakeLock?.release();wakeLock=null}
    $('#wake').textContent='保持亮屏：'+(on?'开':'关');$('#wake').classList.toggle('on',on);
  }catch(e){alert('当前浏览器不支持保持亮屏，请在 设置→显示与亮度 里把自动锁定设为"永不"')}
}
$('#wake').onclick=()=>setWake(!wakeLock);
document.addEventListener('visibilitychange',async()=>{
  if(document.visibilityState==='visible'&&$('#wake').classList.contains('on')&&!wakeLock){try{wakeLock=await navigator.wakeLock.request('screen')}catch(e){}}
});
addEventListener('offline',()=>logEvent('bad','设备已离线'));
addEventListener('online',()=>logEvent('ok','网络已恢复'));
addEventListener('resize',drawChart);

renderTargets();renderLog();drawChart();
</script>
</body>
</html>
