[index.html](https://github.com/user-attachments/files/30176721/index.html)
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>시화·반월공단 500평 공장 임장 체크리스트 | 다원부동산</title>
<meta name="description" content="시화·반월공단 500평 공장 매수 전 현장에서 확인할 항목을 체크하는 도구. 입지·건물·설비·법적사항·비용까지. 다원부동산.">
<style>
  :root{
    --navy:#0d1f33; --navy2:#16304d; --line:#2c4a6e;
    --blue:#378ADD; --orange:#e8762c; --lblue:#9fb8d1;
    --white:#fff; --red:#C0392B; --gold:#D4A030; --green:#1D9E75;
    --ink:#1a2b3d;
  }
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
  body{margin:0;background:#eef2f6;font-family:'Noto Sans KR','맑은 고딕',Malgun Gothic,sans-serif;color:var(--ink);line-height:1.6;}
  .wrap{max-width:620px;margin:0 auto;background:#f7f9fb;min-height:100vh;}

  header{background:var(--navy);color:#fff;padding:26px 22px 22px;position:relative;overflow:hidden;}
  header .bar{position:absolute;top:0;left:0;right:0;height:6px;background:var(--blue);}
  header .badge{display:inline-block;background:var(--blue);color:#fff;font-size:12.5px;font-weight:800;padding:5px 12px;border-radius:6px;letter-spacing:.3px;}
  header h1{margin:14px 0 4px;font-size:25px;font-weight:800;letter-spacing:-.5px;}
  header h1 b{color:var(--blue);}
  header p{margin:0;color:var(--lblue);font-size:14px;}
  header .wm{position:absolute;right:-10px;bottom:-40px;font-size:150px;font-weight:900;color:var(--blue);opacity:.08;line-height:1;pointer-events:none;}

  .progress{position:sticky;top:0;z-index:20;background:var(--navy);padding:12px 22px 14px;border-top:1px solid var(--line);}
  .progress .row{display:flex;justify-content:space-between;align-items:baseline;margin-bottom:8px;}
  .progress .txt{color:var(--lblue);font-size:13px;}
  .progress .cnt{color:#fff;font-size:15px;font-weight:800;}
  .progress .cnt b{color:var(--blue);font-size:20px;}
  .track{height:8px;background:var(--line);border-radius:5px;overflow:hidden;}
  .fill{height:100%;width:0;background:var(--blue);border-radius:5px;transition:width .35s cubic-bezier(.4,0,.2,1);}

  .cat{margin:0;padding:22px 18px 6px;}
  .cat-h{display:flex;align-items:center;gap:10px;margin-bottom:6px;}
  .cat-n{flex:none;width:30px;height:30px;border-radius:8px;background:var(--navy);color:#fff;font-weight:800;font-size:15px;display:flex;align-items:center;justify-content:center;}
  .cat-t{font-size:18px;font-weight:800;color:var(--navy);}
  .cat-s{margin:0 0 12px 40px;font-size:13px;color:#6b7c8f;}

  .item{display:flex;align-items:flex-start;gap:13px;background:#fff;border:1px solid #e2e8ef;border-radius:12px;padding:15px 16px;margin-bottom:10px;cursor:pointer;transition:all .18s;}
  .item:active{transform:scale(.99);}
  .item.on{border-color:var(--blue);background:#f2f8fe;}
  .box{flex:none;width:24px;height:24px;border-radius:7px;border:2px solid #c3cfdb;background:#fff;margin-top:1px;position:relative;transition:all .18s;}
  .item.on .box{background:var(--blue);border-color:var(--blue);}
  .box svg{position:absolute;inset:0;width:100%;height:100%;stroke:#fff;stroke-width:3;fill:none;opacity:0;transition:opacity .18s;}
  .item.on .box svg{opacity:1;}
  .item .body{flex:1;}
  .item .q{font-size:15px;font-weight:600;color:var(--ink);}
  .item .hint{font-size:12.5px;color:#8494a4;margin-top:3px;}
  .item .flag{display:inline-block;font-size:11px;font-weight:700;padding:2px 8px;border-radius:5px;margin-top:7px;margin-right:5px;}
  .flag.tax{background:#fbf1dc;color:#8a6a1a;}
  .flag.law{background:#fdeceb;color:#a02820;}
  .flag.cost{background:#eafaf3;color:#157a5a;}
  .flag.key{background:#fdeceb;color:#a02820;}
  .flag.special{background:#e9e6fb;color:#5a4bbd;}

  .choice{background:#fff;border:1px solid #e2e8ef;border-radius:12px;padding:15px 16px;margin-bottom:10px;}
  .choice .q{font-size:15px;font-weight:700;color:var(--ink);margin-bottom:3px;}
  .choice .hint{font-size:12.5px;color:#8494a4;margin-bottom:11px;}
  .choice .flag{display:inline-block;font-size:11px;font-weight:700;padding:2px 8px;border-radius:5px;margin-bottom:9px;}
  .opts{display:flex;gap:8px;flex-wrap:wrap;}
  .opt{flex:1;min-width:0;border:1.5px solid #d3dde7;background:#fff;border-radius:9px;padding:11px 8px;text-align:center;font-size:13.5px;font-weight:700;color:#6b7c8f;cursor:pointer;transition:all .16s;}
  .opt.sel{border-color:var(--blue);background:var(--blue);color:#fff;}
  .note{margin-top:11px;font-size:12.5px;color:var(--navy);background:#eef4fb;border-left:3px solid var(--blue);padding:9px 12px;border-radius:0 8px 8px 0;display:none;}
  .note.show{display:block;}

  .subin{margin-top:11px;display:none;align-items:center;gap:8px;flex-wrap:wrap;}
  .subin.show{display:flex;}
  .subin input{width:90px;border:1.5px solid #d3dde7;border-radius:8px;padding:9px 11px;font-family:inherit;font-size:15px;font-weight:700;color:var(--ink);text-align:right;}
  .subin input:focus{outline:none;border-color:var(--blue);}
  .subin span{font-size:14px;color:#6b7c8f;font-weight:600;}

  /* 비용 항목 — 특약 대상 표시 */
  .item.cost-item.on{border-color:var(--gold);background:#fdf8ec;}
  .item.cost-item.on .box{background:var(--gold);border-color:var(--gold);}
  .special-tag{margin-top:9px;display:none;font-size:12px;color:#8a6a1a;background:#fbf1dc;border-radius:7px;padding:8px 10px;}
  .item.cost-item.on .special-tag{display:block;}

  .memo{margin:0 18px 8px;}
  .memo textarea{width:100%;border:1px solid #e2e8ef;border-radius:10px;padding:12px 14px;font-family:inherit;font-size:14px;resize:vertical;min-height:70px;color:var(--ink);background:#fff;}
  .memo textarea:focus{outline:none;border-color:var(--blue);}
  .memo label{display:block;font-size:13px;font-weight:700;color:var(--navy);margin-bottom:7px;}

  .actions{padding:8px 18px 20px;display:grid;grid-template-columns:1fr 1fr;gap:10px;}
  .btn{border:none;border-radius:11px;padding:15px;font-family:inherit;font-size:15px;font-weight:800;cursor:pointer;transition:all .18s;display:flex;align-items:center;justify-content:center;gap:7px;}
  .btn:active{transform:translateY(1px);}
  .btn-save{background:var(--navy);color:#fff;}
  .btn-share{background:var(--blue);color:#fff;}
  .btn-reset{grid-column:1/3;background:transparent;color:#8494a4;font-size:13px;font-weight:600;padding:6px;}

  .summary{margin:0 18px 18px;background:#fff;border:1px solid #e2e8ef;border-radius:14px;padding:18px;display:none;}
  .summary.show{display:block;}
  .summary h3{margin:0 0 4px;font-size:16px;color:var(--navy);font-weight:800;}
  .summary .sub{font-size:13px;color:#6b7c8f;margin-bottom:14px;}
  .prof{background:#f2f8fe;border-radius:10px;padding:12px 14px;margin-bottom:14px;font-size:13.5px;color:var(--navy);line-height:1.7;}
  .prof b{color:var(--blue);}
  .sline{display:flex;justify-content:space-between;padding:9px 0;border-bottom:1px solid #eef2f6;font-size:14px;}
  .sline:last-child{border:none;}
  .sline .k{color:#6b7c8f;}
  .sline .v{font-weight:800;}
  .sline .v.done{color:var(--green);}
  .sline .v.miss{color:var(--red);}
  .block{margin-top:14px;padding-top:14px;border-top:1px dashed var(--line);}
  .block .t{font-size:13px;font-weight:800;margin-bottom:8px;}
  .block.neg .t{color:var(--red);}
  .block.spc .t{color:#8a6a1a;}
  .block ul{margin:0;padding-left:18px;}
  .block li{font-size:13.5px;color:var(--ink);margin-bottom:5px;}

  .cta{background:var(--navy);border-radius:16px;margin:0 18px 22px;padding:30px 24px;text-align:center;}
  .cta .copy{color:var(--lblue);font-size:14px;margin:0 0 12px;}
  .cta .name{color:#fff;font-size:20px;font-weight:800;margin:0 0 6px;}
  .cta .rep{color:#fff;font-size:15px;margin:0 0 14px;}
  .cta .tel{color:var(--orange);font-size:27px;font-weight:900;margin:0 0 14px;text-decoration:none;display:block;}
  .cta .foot{color:var(--lblue);font-size:12.5px;line-height:1.7;margin:0;}

  .toast{position:fixed;left:50%;bottom:28px;transform:translateX(-50%) translateY(80px);background:var(--navy);color:#fff;padding:13px 22px;border-radius:30px;font-size:14px;font-weight:600;box-shadow:0 8px 24px rgba(0,0,0,.25);opacity:0;transition:all .3s;z-index:50;}
  .toast.show{transform:translateX(-50%) translateY(0);opacity:1;}
</style>
</head>
<body>
<div class="wrap">

  <header>
    <div class="bar"></div>
    <span class="badge">매수 B-05 · 임장 도구</span>
    <h1>500평 공장 <b>임장 체크</b></h1>
    <p>현장에서 손에 들고 하나씩 확인하세요 · 시화·반월공단</p>
    <div class="wm">500</div>
  </header>

  <div class="progress">
    <div class="row">
      <span class="txt">확인한 항목</span>
      <span class="cnt"><b id="pcount">0</b> / <span id="ptotal">0</span></span>
    </div>
    <div class="track"><div class="fill" id="pfill"></div></div>
  </div>

  <div id="cats"></div>

  <div class="memo">
    <label>현장 메모</label>
    <textarea id="memo" placeholder="예: 지분형이라 등기부 확인 필요 / 천장 일부 누수 흔적 / 임차인 명도 구두약속만 / 마당 배수 불량 등"></textarea>
  </div>

  <div class="actions">
    <button class="btn btn-save" onclick="save()">
      <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.2"><path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"/><path d="M17 21v-8H7v8M7 3v5h8"/></svg>
      결과 정리
    </button>
    <button class="btn btn-share" onclick="share()">
      <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.2"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><path d="M8.6 13.5l6.8 4M15.4 6.5l-6.8 4"/></svg>
      공유
    </button>
    <button class="btn btn-reset" onclick="resetAll()">전체 초기화</button>
  </div>

  <div class="summary" id="summary"></div>

  <div class="cta">
    <p class="copy">체크하다 막히는 항목이 있으면 현장에서 바로 물어보세요</p>
    <p class="name">시화·반월공단 공장 전문 다원부동산</p>
    <p class="rep">대표 황기봉</p>
    <a class="tel" href="tel:010-9501-3218">📞 010-9501-3218</a>
    <p class="foot">상담 영역 : 시화공단 · 반월공단 · 남동공단 · 화성시<br>블로그 blog.naver.com/bongtv2023 &nbsp;|&nbsp; 네이버TV "공장다모여"</p>
  </div>

</div>

<div class="toast" id="toast"></div>

<script>
const DATA = [
  { n:1, t:"입지 · 접근", s:"대형 화물차가 매일 드나든다는 전제로 봅니다",
    items:[
      {type:"check", id:"a1", q:"정문 앞 도로가 4차선 이상인가", hint:"대형차 교행 가능 여부. 좁으면 물류·회전 문제"},
      {type:"check", id:"a2", q:"대형 트레일러가 부지 안까지 진입되나", hint:"진입로 폭·회전 반경 실측. 대형차 기준으로 확인", flag:"cost"},
      {type:"check", id:"a3", q:"코너 또는 두 면 접도인가", hint:"차량 동선과 재매각 가치에 직결"},
      {type:"check", id:"a4", q:"주변 확장·재개발·도로계획을 확인했나", hint:"토지이용계획 열람. 진입로가 막히면 고착됨", flag:"law"},
    ]},
  { n:2, t:"건물 · 구조", s:"내가 찾는 공장 형태와 맞는지부터 정합니다",
    items:[
      {type:"choice", id:"b_form", q:"공장 형태가 내 필요와 맞나", hint:"형태에 따라 관리·확장·재매각이 완전히 다릅니다",
        options:[
          {v:"단독형", note:"단독형 — 부지·건물을 단독 사용. 확장·증축 자유롭고 재매각 쉬움. 대신 관리비 전액 부담."},
          {v:"지분형", note:"지분형 — 토지를 지분으로 나눠 소유. 저렴하지만 매각·담보대출 시 다른 소유주 동의가 걸릴 수 있음. 등기부 반드시 확인."},
          {v:"아파트형", note:"아파트형(지식산업센터) — 관리 편하고 초기비용 낮음. 단 층고·바닥하중·화물 승강기 제약. 500평 단일 사용엔 드묾."},
        ]},
      {type:"check_input", id:"b_office", q:"사무실 공간이 필요한가", hint:"필요하면 몇 평이 필요한지 적어두고 현장과 비교", unit:"평", placeholder:"예: 30"},
      {type:"check", id:"b_yard", q:"마당(야적·주차)이 필요한가", hint:"필요하면 실제 야적 가능 면적·바닥 상태 확인", flag:"cost"},
      {type:"check", id:"b_height", q:"층고가 내 설비·물류에 충분한가", hint:"지게차 적재·랙 높이·크레인 여유. 낮으면 되돌릴 수 없음"},
      {type:"check", id:"b_floor", q:"바닥 하중이 내 장비를 버티나", hint:"중량 설비는 바닥 크랙·침하·두께 확인", flag:"cost"},
    ]},
  { n:3, t:"동력 · 설비", s:"내 업종의 전력·중량 요구와 맞는지 봅니다",
    items:[
      {type:"check", id:"c1", q:"계약 전력이 내 설비 용량에 충분한가", hint:"부족하면 증설. 한전 신청·비용·기간이 든다", flag:"cost"},
      {type:"check", id:"c2", q:"호이스트/크레인 보 하중이 표시돼 있나", hint:"명판 확인. 없으면 사용 가정 금지"},
      {type:"check", id:"c3", q:"오폐수·배출 설비가 내 업종에 맞나", hint:"환경 인허가와 직결. 없으면 신설 비용", flag:"law"},
    ]},
  { n:4, t:"법적 · 행정", s:"여기서 데이면 계약금·잔금이 걸립니다",
    items:[
      {type:"choice", id:"d_lease", q:"임차인이 있다면 — 승계인가 명도인가", hint:"실사용이면 명도(공실 인도), 임대수익 목적이면 승계. 목적부터 정하세요", flag:"key",
        options:[
          {v:"공실 인도", note:"명도 조건 — 잔금일에 임차인을 내보내고 공실로 인도받음. 임대차 종료·명도 시점·지연 시 책임을 특약으로 명시. 미명도 시 잔금 지급을 거절할 수 있도록 계약서에 못 박아야 함."},
          {v:"임대차 승계", note:"승계 조건 — 임차인을 그대로 두고 임대인 지위를 넘겨받음. 보증금·차임·계약 만기·연체 내역을 확인하고, 보증금은 매매대금에서 정산. 확정일자·대항력 있는 임차인인지 반드시 확인."},
          {v:"임차인 없음", note:"공실 매물 — 임대차 문제는 없음. 다만 직전 임차인의 원상복구·미납 공과금·시설 잔존물이 남아있지 않은지 확인."},
        ]},
      {type:"check", id:"d_upjong", q:"내 업종이 이 공장에 입주 가능한가", hint:"산단은 업종 제한이 있다. 팩토리온(factoryon.go.kr) 조회 필수 — L-01 참고", flag:"law"},
      {type:"check", id:"d_illegal", q:"위반건축물 등재 여부를 확인했나", hint:"건축물대장 확인. 등재 시 대출·이행강제금 문제", flag:"law"},
      {type:"check", id:"d_regi", q:"공장등록증이 정상인가", hint:"미등록·용도 불일치면 매수 후 정정 부담", flag:"law"},
    ]},
  { n:5, t:"비용 · 보수 (특약 대상)", s:"임장 때 발견한 하자는 '누가 고칠지'를 계약서에 넣어야 합니다",
    cost:true,
    items:[
      {type:"check", id:"e1", q:"천장·지붕 누수 흔적이 있나", hint:"천장 얼룩·곰팡이·빗물 자국. 보수는 큰돈", special:"매도자 보수 or 금액 감액을 특약에"},
      {type:"check", id:"e2", q:"전기 증설이 필요한가", hint:"내 설비 대비 부족 시 증설비·기간 발생", special:"증설 비용 부담 주체를 특약에"},
      {type:"check", id:"e3", q:"바닥·외벽 균열, 방수 상태는", hint:"구조 균열은 수리비가 크게 뛴다", special:"보수 범위·책임을 특약에"},
      {type:"check", id:"e4", q:"소방·전기 안전 설비가 기준에 맞나", hint:"소방 개수·누전차단·접지. 미비 시 시정비용", special:"인수 전 시정 여부를 특약에"},
      {type:"check", id:"e5", q:"철거할 잔존 설비·폐기물이 있나", hint:"전 사용자의 설비·폐기물 처리비는 의외로 큼", special:"철거·처리 주체를 특약에"},
      {type:"check", id:"e6", q:"원상복구 범위가 정해졌나", hint:"임차인·매도자의 원상복구 의무 범위 확정", special:"원상복구 범위를 특약에"},
    ]},
];

let state = { checked:{}, choice:{}, input:{}, memo:"" };

function countable(){ let c=0; DATA.forEach(cat=>cat.items.forEach(()=>c++)); return c; }
function doneCount(){
  let d=0;
  DATA.forEach(cat=>cat.items.forEach(it=>{
    const ok = it.type==="choice" ? !!state.choice[it.id] : !!state.checked[it.id];
    if(ok) d++;
  }));
  return d;
}
function flagLabel(f){ return {cost:"비용 함정", law:"법적 확인", tax:"세금", key:"최우선 확인", special:"특약 대상"}[f]; }

function render(){
  const root = document.getElementById("cats");
  root.innerHTML = "";
  DATA.forEach(cat=>{
    const sec = document.createElement("div");
    sec.className = "cat";
    sec.innerHTML = `<div class="cat-h"><div class="cat-n">${cat.n}</div><div class="cat-t">${cat.t}</div></div><p class="cat-s">${cat.s}</p>`;
    cat.items.forEach(it=>{
      sec.appendChild(it.type==="choice" ? renderChoice(it) : renderCheck(it, cat.cost));
    });
    root.appendChild(sec);
  });
  document.getElementById("ptotal").textContent = countable();
  updateProgress();
}

function renderCheck(it, isCost){
  const on = state.checked[it.id];
  const flag = it.flag ? `<span class="flag ${it.flag}">${flagLabel(it.flag)}</span>` : "";
  const el = document.createElement("div");
  el.className = "item" + (isCost?" cost-item":"") + (on?" on":"");
  let inputHtml = "";
  if(it.type==="check_input"){
    inputHtml = `<div class="subin ${on?'show':''}" onclick="event.stopPropagation()">
      <input type="number" inputmode="numeric" placeholder="${it.placeholder||''}" value="${state.input[it.id]||''}"
             oninput="setInput('${it.id}', this.value)"><span>${it.unit||''} 필요</span></div>`;
  }
  const special = (isCost && it.special) ? `<div class="special-tag">✎ 발견 시 → ${it.special}</div>` : "";
  el.innerHTML = `<div class="box"><svg viewBox="0 0 24 24"><path d="M5 13l4 4L19 7"/></svg></div>
    <div class="body"><div class="q">${it.q}</div><div class="hint">${it.hint}</div>${flag}${inputHtml}${special}</div>`;
  el.onclick = ()=>toggle(it.id);
  return el;
}

function renderChoice(it){
  const wrap = document.createElement("div");
  wrap.className = "choice";
  const sel = state.choice[it.id];
  const flag = it.flag ? `<span class="flag ${it.flag}">${flagLabel(it.flag)}</span><br>` : "";
  const opts = it.options.map(o=>`<div class="opt ${sel===o.v?'sel':''}" onclick="setChoice('${it.id}','${o.v}')">${o.v}</div>`).join("");
  let noteText = "";
  if(sel){ const f = it.options.find(o=>o.v===sel); if(f) noteText = f.note; }
  wrap.innerHTML = `<div class="q">${it.q}</div><div class="hint">${it.hint}</div>${flag}
    <div class="opts">${opts}</div><div class="note ${sel?'show':''}">${noteText}</div>`;
  return wrap;
}

function toggle(id){ state.checked[id] = !state.checked[id]; render(); }
function setChoice(id,v){ state.choice[id] = (state.choice[id]===v?null:v); render(); }
function setInput(id,v){ state.input[id] = v; }

function updateProgress(){
  document.getElementById("pcount").textContent = doneCount();
  document.getElementById("pfill").style.width = (doneCount()/countable()*100)+"%";
}

function persist(){ try{ localStorage.setItem("dawon_imjang_v1", JSON.stringify(state)); }catch(e){} }

function save(){
  state.memo = document.getElementById("memo").value;
  persist();
  showSummary();
  toast("현장 기록을 정리했습니다");
}

function showSummary(){
  const box = document.getElementById("summary");
  let html = `<h3>임장 기록</h3><div class="sub">${new Date().toLocaleString('ko-KR',{month:'long',day:'numeric',hour:'2-digit',minute:'2-digit'})} 기준 · 다원부동산</div>`;

  const form = state.choice["b_form"];
  const office = state.checked["b_office"] ? (state.input["b_office"] ? `사무실 ${state.input["b_office"]}평` : "사무실 필요") : "사무실 불필요";
  const yard = state.checked["b_yard"] ? "마당 필요" : "마당 불필요";
  const lease = state.choice["d_lease"];
  let profParts = [];
  if(form) profParts.push(`<b>${form}</b>`);
  profParts.push(office, yard);
  if(lease) profParts.push(lease);
  html += `<div class="prof">내가 찾는 공장 &nbsp;›&nbsp; ${profParts.join(" · ")}</div>`;

  const misses = [];
  const specials = [];
  DATA.forEach(cat=>{
    let done=0, all=0;
    cat.items.forEach(it=>{
      all++;
      const ok = it.type==="choice" ? !!state.choice[it.id] : !!state.checked[it.id];
      if(ok){
        done++;
        if(cat.cost && it.special) specials.push(it.special);
      }else if(it.type!=="choice" || it.flag==="key"){
        misses.push({q:it.q, key:it.flag==="key"});
      }
    });
    const cls = done===all ? "done" : (done===0?"miss":"");
    html += `<div class="sline"><span class="k">${cat.n}. ${cat.t}</span><span class="v ${cls}">${done} / ${all}</span></div>`;
  });

  if(specials.length){
    html += `<div class="block spc"><div class="t">✎ 계약서 특약에 넣을 것 (${specials.length})</div><ul>${
      specials.map(s=>`<li>${s}</li>`).join("")}</ul></div>`;
  }
  if(misses.length){
    misses.sort((a,b)=>(b.key?1:0)-(a.key?1:0));
    html += `<div class="block neg"><div class="t">아직 확인 못 한 ${misses.length}개 — 협상 카드입니다</div><ul>${
      misses.map(m=>`<li>${m.q}${m.key?' <b style="color:#C0392B">← 최우선</b>':''}</li>`).join("")}</ul></div>`;
  }
  box.innerHTML = html;
  box.classList.add("show");
  box.scrollIntoView({behavior:"smooth", block:"nearest"});
}

function share(){
  state.memo = document.getElementById("memo").value;
  persist();
  let lines = ["[500평 공장 임장 체크]"];
  const form = state.choice["b_form"];
  if(form) lines.push("형태: " + form);
  const specials = [];
  DATA.forEach(cat=>{
    lines.push("\n" + cat.n + ". " + cat.t);
    cat.items.forEach(it=>{
      if(it.type==="choice"){
        lines.push("- " + it.q.split(" — ")[0] + ": " + (state.choice[it.id]||"미정"));
      }else{
        const on = state.checked[it.id];
        const extra = (it.type==="check_input" && on && state.input[it.id]) ? ` (${state.input[it.id]}${it.unit})` : "";
        lines.push((on?"[O]":"[ ]") + " " + it.q + extra);
        if(cat.cost && on && it.special) specials.push(it.special);
      }
    });
  });
  if(specials.length){ lines.push("\n[계약서 특약에 넣을 것]"); specials.forEach(s=>lines.push("· " + s)); }
  if(state.memo) lines.push("\n메모: " + state.memo);
  lines.push("\n— 시화·반월공단 공장 전문 다원부동산 010-9501-3218");
  const text = lines.join("\n");
  if(navigator.share){ navigator.share({title:"공장 임장 체크", text}).catch(()=>{}); }
  else{ navigator.clipboard.writeText(text).then(()=>toast("체크 내용을 복사했습니다")).catch(()=>toast("길게 눌러 복사하세요")); }
}

function resetAll(){
  state = { checked:{}, choice:{}, input:{}, memo:"" };
  document.getElementById("memo").value = "";
  document.getElementById("summary").classList.remove("show");
  try{ localStorage.removeItem("dawon_imjang_v1"); }catch(e){}
  render();
  toast("초기화했습니다");
}

let tt;
function toast(msg){
  const el = document.getElementById("toast");
  el.textContent = msg; el.classList.add("show");
  clearTimeout(tt); tt = setTimeout(()=>el.classList.remove("show"), 2200);
}

try{
  const saved = localStorage.getItem("dawon_imjang_v1");
  if(saved){ state = Object.assign({checked:{},choice:{},input:{},memo:""}, JSON.parse(saved)); }
}catch(e){}
render();
document.getElementById("memo").value = state.memo || "";
</script>
</body>
</html>
