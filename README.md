# o
<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>폐배터리 순환 플랫폼 — 프로토타입</title>
<style>
  /* 기본 스타일: 깔끔하고 현대적 디자인 (색상과 타이포는 심플) */
  :root{
    --bg:#f6f8fa; --card:#ffffff; --muted:#6b7280; --accent:#0ea5a4; --accent-2:#0b7285;
    --glass: rgba(255,255,255,0.7);
    font-family: "Helvetica Neue", Arial, sans-serif;
  }
  html,body{height:100%; margin:0; background:linear-gradient(180deg,#eef2f3 0%,var(--bg) 60%); color:#0f1724;}
  .container{max-width:1000px; margin:28px auto; padding:20px;}
  header{display:flex; gap:16px; align-items:center; margin-bottom:18px;}
  header img{width:56px; height:56px; border-radius:10px; object-fit:cover; box-shadow:0 6px 18px rgba(11,11,11,0.08);}
  h1{font-size:1.4rem; margin:0;}
  p.lead{margin:4px 0 0; color:var(--muted); font-size:0.95rem;}
  .grid{display:grid; grid-template-columns:1fr 360px; gap:18px; align-items:start;}
  .card{background:var(--card); border-radius:12px; padding:16px; box-shadow:0 6px 18px rgba(12,15,20,0.05);}
  .section-title{font-weight:700; margin:0 0 8px; font-size:1rem;}
  .muted{color:var(--muted); font-size:0.92rem;}
  label{display:block; font-size:0.9rem; margin:8px 0 6px;}
  input[type=text], input[type=number], select, textarea{width:100%; padding:10px 12px; border-radius:8px; border:1px solid #e6e9ee; box-sizing:border-box; font-size:0.95rem; background:#fff;}
  textarea{min-height:80px; resize:vertical;}
  button{background:var(--accent); color:white; border:none; padding:10px 12px; border-radius:8px; cursor:pointer; font-weight:600;}
  button.secondary{background:#e6eef0; color:#064848;}
  .small{font-size:0.85rem;}
  .list{display:flex; flex-direction:column; gap:8px; margin-top:8px;}
  .item{padding:10px; border-radius:8px; background:linear-gradient(180deg,#fbffff,#f7ffff); border:1px solid #e8f3f4;}
  .flex{display:flex; gap:8px; align-items:center;}
  .chip{background:#f1f5f5; color:#0b7285; padding:6px 8px; border-radius:999px; font-size:0.85rem; font-weight:600;}
  footer{margin-top:18px; color:var(--muted); font-size:0.85rem; text-align:center;}
  /* responsive */
  @media (max-width:980px){
    .grid{grid-template-columns:1fr; }
  }
  /* table-like list for passport */
  .passport-table{width:100%; border-collapse:collapse; margin-top:8px;}
  .passport-table th, .passport-table td{padding:8px 6px; border-bottom:1px solid #f0f2f3; text-align:left; font-size:0.9rem;}
  .danger{color:#b91c1c;}
</style>
</head>
<body>
  <div class="container" role="main">
    <header>
      <img src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='200' height='200'><rect width='100%' height='100%' rx='20' fill='%230ea5a4'/><text x='50%' y='55%' font-size='80' text-anchor='middle' fill='white' font-family='Arial' dy='.35em'>B</text></svg>" alt="Battery icon">
      <div>
        <h1>폐배터리 순환 플랫폼 — 프로토타입</h1>
        <p class="lead">배터리 패스포트 · 반납 접수 · 수거 거점 추천을 시뮬레이션합니다. (로컬 데모)</p>
      </div>
    </header>

    <div class="grid">
      <!-- 주요 내용 영역 -->
      <div>
        <section class="card" aria-labelledby="why">
          <h2 id="why" class="section-title">문제 요약 & 해결 방향</h2>
          <p class="muted">폐배터리는 유해물질과 가치 금속(리튬, 니켈, 코발트 등)을 포함하며, 부적절한 폐기는 환경·인간 건강·자원 안보에 위험을 준다. 아래 기능으로 실습 프로토타입을 제공합니다.</p>
          <ul class="muted small" aria-hidden="false">
            <li>배터리 패스포트 생성으로 이력 추적(모의)</li>
            <li>반납 접수: 사용자 입력을 로컬에 저장</li>
            <li>수거 거점 추천: 주소 기반 간단 매칭</li>
            <li>관리자 모드: 접수·패스포트 조회</li>
          </ul>
        </section>

        <section class="card" aria-labelledby="passport">
          <h3 id="passport" class="section-title">배터리 패스포트 생성</h3>
          <form id="passportForm" onsubmit="return false;">
            <label for="serial">일련번호 (Serial)</label>
            <input id="serial" type="text" placeholder="예: EV-2025-0001" required>
            <label for="maker">제조사</label>
            <input id="maker" type="text" placeholder="예: 예시배터리 주식회사" required>
            <label for="capacity">초기 용량 (kWh)</label>
            <input id="capacity" type="number" min="0" step="0.1" placeholder="예: 75">
            <label for="remain">현재 잔존용량 (%)</label>
            <input id="remain" type="number" min="0" max="100" step="1" placeholder="예: 72">
            <label for="notes">메모 (사용이력 등)</label>
            <textarea id="notes" placeholder="예: 2024-05-12 교체, 충전사고 없음"></textarea>
            <div style="display:flex; gap:8px; margin-top:8px;">
              <button id="createPassport">패스포트 생성</button>
              <button class="secondary" id="clearPass">초기화</button>
            </div>
            <p id="passportMsg" class="muted small" style="margin-top:8px;"></p>
          </form>

          <div id="passportList" style="margin-top:12px;">
            <h4 class="small" style="margin:6px 0 6px;">생성된 패스포트</h4>
            <table class="passport-table" aria-live="polite">
              <thead><tr><th>Serial</th><th>제조사</th><th>잔존(%)</th><th>생성일</th></tr></thead>
              <tbody id="passportTbody"></tbody>
            </table>
            <p class="muted small" id="noPassport" style="display:none;">생성된 패스포트가 없습니다.</p>
          </div>
        </section>

        <section class="card" aria-labelledby="dropoff" style="margin-top:12px;">
          <h3 id="dropoff" class="section-title">폐배터리 반납 접수</h3>
          <form id="dropForm" onsubmit="return false;">
            <label for="name">이름</label>
            <input id="name" type="text" placeholder="홍길동" required>
            <label for="phone">연락처</label>
            <input id="phone" type="text" placeholder="010-1234-5678" required>
            <label for="addr">주소(시/군/구)</label>
            <input id="addr" type="text" placeholder="예: 경상남도 통영시" required>
            <label for="btype">배터리 종류</label>
            <select id="btype">
              <option value="ev">전기차 배터리 (EV)</option>
              <option value="pwb">소형 전자(폰/노트북)</option>
              <option value="es">에너지저장장치(ESS)</option>
              <option value="ebike">전동킥보드/자전거</option>
            </select>
            <label for="qty">수량(개)</label>
            <input id="qty" type="number" min="1" step="1" value="1">
            <label for="comment">추가 요청사항</label>
            <textarea id="comment" placeholder="예: 대형 배터리 운송 도움 필요"></textarea>

            <div style="display:flex; gap:8px; margin-top:8px;">
              <button id="submitDrop">접수하기</button>
              <button class="secondary" id="clearDrop">초기화</button>
            </div>
            <p id="dropMsg" class="muted small" style="margin-top:8px;"></p>
          </form>

          <div style="margin-top:12px;">
            <h4 class="small">최근 접수</h4>
            <div id="dropList" class="list" aria-live="polite"></div>
          </div>
        </section>
      </div>

      <!-- 사이드바: 추천 수거 거점 + 관리자 보기 -->
      <aside>
        <section class="card" aria-labelledby="hubs">
          <h3 id="hubs" class="section-title">가까운 수거 거점(샘플)</h3>
          <p class="muted small">주소 입력 후 매칭되는 거점을 추천합니다. (데모)</p>
          <label for="queryAddr">시/도 또는 시/군/구 입력</label>
          <input id="queryAddr" type="text" placeholder="예: 통영시">
          <div style="display:flex; gap:8px; margin-top:8px;">
            <button id="findHub">거점 찾기</button>
            <button class="secondary" id="showAll">모두 보기</button>
          </div>
          <div id="hubList" class="list" style="margin-top:12px;"></div>
        </section>

        <section class="card" aria-labelledby="admin" style="margin-top:12px;">
          <h3 id="admin" class="section-title">관리자 모드</h3>
          <p class="muted small">로컬 저장된 접수 및 패스포트 데이터를 확인·내보낼 수 있습니다.</p>
          <div style="display:flex; gap:8px; margin-top:8px;">
            <button id="viewAll">데이터 보기</button>
            <button class="secondary" id="exportData">JSON 내보내기</button>
          </div>
          <div id="adminOut" style="margin-top:10px; font-size:0.9rem; color:var(--muted);"></div>
        </section>

        <section class="card" style="margin-top:12px;">
          <h4 class="section-title">아이디어 노트</h4>
          <p class="muted small">이 프로토타입은 <strong>로컬 시뮬레이션</strong>입니다. 실제 운영엔 <em>안전규정, 운송 프로토콜, 보안</em>이 반드시 필요합니다.</p>
          <div class="flex" style="margin-top:8px;">
            <span class="chip">EPR</span><span class="chip">Battery Passport</span><span class="chip">Second-Life</span>
          </div>
        </section>
      </aside>
    </div>

    <footer>
      이 데모는 교육용입니다 — 저장 기능은 브라우저의 로컬 스토리지를 사용합니다. &nbsp;|&nbsp; 만든이: ChatGPT 프로토타입
    </footer>
  </div>

<script>
/* ========== 샘플 수거 거점 데이터 (현실적으로는 API로 대체) ========== */
const HUBS = [
  {id:1, name:'통영시청 수거센터', addr:'경상남도 통영시 중앙로 1', types:['ev','pwb','es','ebike'], phone:'055-650-0001'},
  {id:2, name:'거제 친환경 센터', addr:'경상남도 거제시 xx로', types:['pwb','ebike'], phone:'055-680-0002'},
  {id:3, name:'부산 남부 재활용 허브', addr:'부산광역시 xx구', types:['ev','es','pwb'], phone:'051-700-0003'},
  {id:4, name:'창원 순환자원센터', addr:'경상남도 창원시 yy로', types:['pwb','es'], phone:'055-730-0004'}
];

/* ====== 유틸: 로컬스토리지 키 ====== */
const KEY_PASSPORTS = 'demo_passports_v1';
const KEY_DROPS = 'demo_drops_v1';

/* ====== 초기화: 화면에 데이터 렌더링 함수들 ====== */
function loadPassports(){
  const arr = JSON.parse(localStorage.getItem(KEY_PASSPORTS) || '[]');
  const tbody = document.getElementById('passportTbody');
  tbody.innerHTML = '';
  if(arr.length === 0){
    document.getElementById('noPassport').style.display = 'block';
    return;
  }
  document.getElementById('noPassport').style.display = 'none';
  arr.forEach(p=>{
    const tr = document.createElement('tr');
    tr.innerHTML = `<td>${escapeHtml(p.serial)}</td><td>${escapeHtml(p.maker)}</td><td>${escapeHtml(p.remain)}%</td><td>${new Date(p.created).toLocaleString()}</td>`;
    tbody.appendChild(tr);
  });
}

function loadDrops(){
  const arr = JSON.parse(localStorage.getItem(KEY_DROPS) || '[]');
  const list = document.getElementById('dropList');
  list.innerHTML = '';
  if(arr.length === 0){
    list.innerHTML = '<p class="muted small">접수된 건이 없습니다.</p>';
    return;
  }
  arr.slice().reverse().forEach(d=>{
    const div = document.createElement('div');
    div.className = 'item';
    div.innerHTML = `<strong>${escapeHtml(d.name)}</strong> · ${escapeHtml(d.btype)} · ${escapeHtml(d.qty)}개<br><span class="muted small">${escapeHtml(d.addr)} · ${new Date(d.created).toLocaleString()}</span>`;
    list.appendChild(div);
  });
}

/* ====== 이벤트: 패스포트 생성 ====== */
document.getElementById('createPassport').addEventListener('click', ()=>{
  const serial = document.getElementById('serial').value.trim();
  const maker = document.getElementById('maker').value.trim();
  const capacity = parseFloat(document.getElementById('capacity').value) || null;
  const remain = parseInt(document.getElementById('remain').value) || null;
  const notes = document.getElementById('notes').value.trim();
  const msg = document.getElementById('passportMsg');
  if(!serial || !maker){
    msg.textContent = '일련번호와 제조사는 필수입니다.';
    return;
  }
  const arr = JSON.parse(localStorage.getItem(KEY_PASSPORTS) || '[]');
  // 중복 체크 (간단)
  if(arr.some(x=>x.serial === serial)){
    msg.innerHTML = '<span class="danger">동일한 일련번호가 이미 존재합니다.</span>';
    return;
  }
  const rec = {serial, maker, capacity, remain, notes, created: new Date().toISOString()};
  arr.push(rec);
  localStorage.setItem(KEY_PASSPORTS, JSON.stringify(arr));
  msg.textContent = '패스포트가 생성되었습니다.';
  document.getElementById('passportForm').reset();
  loadPassports();
});

/* 패스포트 초기화 */
document.getElementById('clearPass').addEventListener('click', ()=>{
  document.getElementById('passportForm').reset();
  document.getElementById('passportMsg').textContent = '';
});

/* ====== 접수 폼 ====== */
document.getElementById('submitDrop').addEventListener('click', ()=>{
  const name = document.getElementById('name').value.trim();
  const phone = document.getElementById('phone').value.trim();
  const addr = document.getElementById('addr').value.trim();
  const btype = document.getElementById('btype').value;
  const qty = parseInt(document.getElementById('qty').value) || 1;
  const comment = document.getElementById('comment').value.trim();
  const msg = document.getElementById('dropMsg');
  if(!name || !phone || !addr){
    msg.textContent = '이름·연락처·주소는 필수입니다.';
    return;
  }
  const arr = JSON.parse(localStorage.getItem(KEY_DROPS) || '[]');
  const rec = {id: 'drop-'+(Date.now()), name, phone, addr, btype, qty, comment, created: new Date().toISOString()};
  arr.push(rec);
  localStorage.setItem(KEY_DROPS, JSON.stringify(arr));
  msg.textContent = '접수되었습니다. 가까운 수거 거점을 확인해 주세요.';
  document.getElementById('dropForm').reset();
  loadDrops();
});

/* 접수 초기화 */
document.getElementById('clearDrop').addEventListener('click', ()=>{
  document.getElementById('dropForm').reset();
  document.getElementById('dropMsg').textContent = '';
});

/* ====== 수거 거점 검색(간단 매칭) ====== */
document.getElementById('findHub').addEventListener('click', ()=>{
  const q = document.getElementById('queryAddr').value.trim();
  const list = document.getElementById('hubList');
  list.innerHTML = '';
  if(!q){
    list.innerHTML = '<p class="muted small">검색어(시/군/구)를 입력해 주세요.</p>';
    return;
  }
  // 아주 단순 매칭: 주소 문자열 포함 여부로 필터
  const matches = HUBS.filter(h => h.addr.includes(q) || h.name.includes(q) || q.includes(h.addr.split(' ')[0]));
  if(matches.length === 0){
    list.innerHTML = '<p class="muted small">근처 수거 거점이 없습니다. (샘플 데이터)</p>';
    return;
  }
  matches.forEach(h=>{
    const d = document.createElement('div');
    d.className = 'item';
    d.innerHTML = `<strong>${h.name}</strong><div class="muted small">${h.addr}</div><div style="margin-top:6px;"><button onclick="selectHub(${h.id})">여기로 반납</button></div>`;
    list.appendChild(d);
  });
});

/* 모두 보기 */
document.getElementById('showAll').addEventListener('click', ()=>{
  const list = document.getElementById('hubList');
  list.innerHTML = '';
  HUBS.forEach(h=>{
    const d = document.createElement('div');
    d.className = 'item';
    d.innerHTML = `<strong>${h.name}</strong><div class="muted small">${h.addr}</div><div style="margin-top:6px;"><button onclick="selectHub(${h.id})">여기로 반납</button></div>`;
    list.appendChild(d);
  });
});

/* 수거 거점 선택 시 동작 (샘플): 반납 폼에 자동 채움 */
function selectHub(id){
  const hub = HUBS.find(h=>h.id===id);
  if(!hub) return;
  const addrInput = document.getElementById('addr');
  addrInput.value = hub.addr;
  alert(`${hub.name}로 반납 접수를 진행할 수 있도록 주소가 입력되었습니다.`);
}

/* ====== 관리자: 데이터 보기, 내보내기 ====== */
document.getElementById('viewAll').addEventListener('click', ()=>{
  const passports = JSON.parse(localStorage.getItem(KEY_PASSPORTS) || '[]');
  const drops = JSON.parse(localStorage.getItem(KEY_DROPS) || '[]');
  const out = {passports, drops};
  document.getElementById('adminOut').textContent = JSON.stringify(out, null, 2);
});

document.getElementById('exportData').addEventListener('click', ()=>{
  const passports = JSON.parse(localStorage.getItem(KEY_PASSPORTS) || '[]');
  const drops = JSON.parse(localStorage.getItem(KEY_DROPS) || '[]');
  const blob = new Blob([JSON.stringify({passports,drops},null,2)], {type:'application/json'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = 'recycle_data.json';
  a.click();
  URL.revokeObjectURL(url);
});

/* ====== 유틸 함수 ====== */
function escapeHtml(s){ if(!s) return ''; return s.replace(/[&<>"']/g, c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'})[c]); }

/* 페이지 로드 시 데이터 렌더링 */
loadPassports();
loadDrops();

/* 설명용: 로컬 데이터 초기화(개발 중 사용할 때 주석 제거) */
// localStorage.removeItem(KEY_PASSPORTS);
// localStorage.removeItem(KEY_DROPS);

</script>
</body>
</html>
