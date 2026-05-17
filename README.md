# fack
9
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>모바일 신분증</title>
  <style>
    * { box-sizing: border-box; }
    html, body { margin: 0; padding: 0; }
    body {
      font-family: "Pretendard", "Apple SD Gothic Neo", "Malgun Gothic", sans-serif;
      background: #ffffff;
      color: #111;
      min-height: 100vh;
    }

    .phone {
      width: 100%;
      min-height: 100vh;
      background: #ffffff;
      overflow: hidden;
    }

    .topbar {
      height: 86px;
      background: #fff;
      display: grid;
      grid-template-columns: 60px 1fr 60px;
      align-items: center;
      padding: 0 12px;
      border-bottom: 1px solid rgba(0,0,0,0.04);
    }

    .icon-btn {
      border: 0;
      background: transparent;
      font-size: 34px;
      line-height: 1;
      cursor: pointer;
      color: #111;
    }

    .title {
      text-align: center;
      font-size: 25px;
      font-weight: 700;
      letter-spacing: -0.05em;
    }

    .tabs {
      display: flex;
      gap: 36px;
      background: #fff;
      padding: 0 26px;
      height: 62px;
      align-items: end;
      border-bottom: 1px solid rgba(0,0,0,0.03);
    }

    .tab {
      font-size: 22px;
      color: #a6a6a6;
      padding-bottom: 12px;
      border-bottom: 5px solid transparent;
      font-weight: 500;
      letter-spacing: -0.04em;
    }

    .tab.active {
      color: #111;
      border-bottom-color: #222;
    }

    .screen {
      padding: 18px 14px 16px;
      min-height: calc(100vh - 148px);
      position: relative;
    }

    .card {
      position: relative;
      background: #f7f7f7;
      border-radius: 26px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.08);
      overflow: hidden;
      display: grid;
      grid-template-rows: 1fr auto auto;
      min-height: calc(100vh - 190px);
    }

    .demo-badge {
      position: absolute;
      top: 12px;
      right: 12px;
      z-index: 4;
      background: rgba(107, 46, 244, 0.12);
      color: #5f38eb;
      font-size: 11px;
      font-weight: 800;
      padding: 7px 10px;
      border-radius: 999px;
      letter-spacing: 0.08em;
    }

    .watermark {
      position: absolute;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: min(17vw, 84px);
      font-weight: 900;
      color: rgba(0,0,0,0.035);
      transform: rotate(-22deg);
      pointer-events: none;
      user-select: none;
      z-index: 0;
    }

    .card-body {
      position: relative;
      z-index: 1;
      padding: 20px 22px 10px;
      display: grid;
      grid-template-columns: 1fr 146px;
      align-items: start;
      gap: 10px;
      min-height: 0;
    }

    .photo-box {
      width: 100%;
      max-width: 170px;
      aspect-ratio: 3 / 4;
      margin: 18px auto 10px;
      border: 1px solid #dddddd;
      background: #fff;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #c1c1c1;
      text-align: center;
      font-size: 13px;
      line-height: 1.5;
      padding: 10px;
    }

    .photo-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: none;
    }

    .info {
      padding: 0 2px 0;
    }

    .label {
      font-size: 12px;
      color: #8b8b8b;
      margin-bottom: 5px;
      font-weight: 700;
      letter-spacing: -0.02em;
    }

    .value {
      font-size: 24px;
      font-weight: 800;
      margin-bottom: 12px;
      letter-spacing: -0.05em;
      word-break: keep-all;
    }

    .value.small {
      font-size: 19px;
      font-weight: 700;
    }

    .qr-wrap {
      display: flex;
      justify-content: center;
      align-items: center;
      padding-top: 164px;
      padding-right: 4px;
    }

    .qr-photo-box {
      width: 126px;
      height: 126px;
      background: #fff;
      border: 1px solid #e0e0e0;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      cursor: pointer;
      position: relative;
    }

    .qr-photo-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: none;
    }

    .qr-photo-box span {
      font-size: 14px;
      color: #9c9c9c;
      text-align: center;
      line-height: 1.4;
    }

    .progress-zone {
      position: relative;
      z-index: 1;
      padding: 0 24px 16px;
    }

    .progress {
      width: 100%;
      height: 12px;
      border-radius: 999px;
      background: #d7d7d7;
      overflow: hidden;
    }

    .bar {
      height: 100%;
      width: 66%;
      border-radius: 999px;
      background: linear-gradient(90deg, #73b2f8 0%, #5a5cf2 62%, #6b2ef4 100%);
      transition: width 0.2s linear;
    }

    .time-left {
      margin-top: 10px;
      font-size: 18px;
      color: #ababab;
      letter-spacing: -0.03em;
    }

    .time-left strong {
      color: #5599e9;
      font-weight: 800;
    }

    .bottom-btn {
      width: 100%;
      border: 0;
      background: #1e1e1e;
      color: #fff;
      font-size: 24px;
      font-weight: 500;
      padding: 24px 20px 26px;
      border-radius: 0;
      cursor: pointer;
      letter-spacing: -0.05em;
    }

    .detail-sheet {
      position: absolute;
      left: 16px;
      right: 16px;
      bottom: 96px;
      z-index: 5;
      background: rgba(255,255,255,0.97);
      border-radius: 22px;
      box-shadow: 0 12px 30px rgba(0,0,0,0.16);
      padding: 18px 16px 16px;
      transform: translateY(118%);
      opacity: 0;
      pointer-events: none;
      transition: transform 0.28s ease, opacity 0.28s ease;
    }

    .detail-sheet.open {
      transform: translateY(0);
      opacity: 1;
      pointer-events: auto;
    }

    .detail-title {
      font-size: 18px;
      font-weight: 800;
      margin-bottom: 12px;
      letter-spacing: -0.04em;
    }

    .detail-row {
      padding: 10px 0;
      border-bottom: 1px solid #eeeeee;
    }

    .detail-row:last-child {
      border-bottom: 0;
    }

    .detail-label {
      font-size: 12px;
      color: #8d8d8d;
      margin-bottom: 4px;
      font-weight: 700;
    }

    .detail-value {
      font-size: 18px;
      color: #111;
      font-weight: 700;
      line-height: 1.45;
      word-break: keep-all;
    }

    .panel {
      position: fixed;
      top: 88px;
      right: 10px;
      width: min(360px, calc(100vw - 20px));
      max-height: calc(100vh - 100px);
      overflow: auto;
      background: #fff;
      border-radius: 18px;
      box-shadow: 0 14px 34px rgba(0,0,0,0.14);
      padding: 16px;
      z-index: 30;
      opacity: 0;
      pointer-events: none;
      transform: translateY(-12px) scale(0.98);
      transition: opacity 0.22s ease, transform 0.22s ease;
    }

    .panel.open {
      opacity: 1;
      pointer-events: auto;
      transform: translateY(0) scale(1);
    }

    .panel h2 {
      margin: 0 0 12px;
      font-size: 18px;
      letter-spacing: -0.03em;
    }

    .grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .field.full { grid-column: 1 / -1; }

    .field span {
      font-size: 13px;
      color: #555;
      font-weight: 700;
    }

    input[type="text"], input[type="date"], input[type="number"] {
      width: 100%;
      border: 1px solid #d9d9d9;
      border-radius: 12px;
      padding: 12px 13px;
      font-size: 15px;
      outline: none;
      background: #fff;
    }

    input[type="file"] {
      font-size: 14px;
    }

    .hint {
      margin: 10px 0 0;
      font-size: 12px;
      color: #767676;
      line-height: 1.45;
    }

    @media (max-width: 430px) {
      .topbar { height: 76px; }
      .title { font-size: 22px; }
      .tabs { height: 56px; gap: 26px; padding: 0 20px; }
      .tab { font-size: 18px; }
      .screen { padding: 14px 10px 12px; }
      .card { min-height: calc(100vh - 170px); }
      .card-body { grid-template-columns: 1fr 124px; padding: 18px 16px 8px; }
      .photo-box { max-width: 150px; margin-top: 18px; }
      .value { font-size: 22px; }
      .value.small { font-size: 18px; }
      .qr-wrap { padding-top: 150px; }
      .qr-photo-box { width: 112px; height: 112px; }
      .bottom-btn { font-size: 20px; }
      .detail-sheet { left: 12px; right: 12px; bottom: 84px; }
      .panel {
        top: 76px;
        right: 8px;
        width: calc(100vw - 16px);
        max-height: calc(100vh - 84px);
      }
    }
  </style>
</head>
<body>
  <div class="phone">
    <header class="topbar">
      <button class="icon-btn" aria-label="뒤로가기">‹</button>
      <div class="title">모바일신분증</div>
      <button class="icon-btn" id="menuToggle" aria-label="메뉴">☰</button>
    </header>

    <nav class="tabs" aria-label="신분증 종류">
      <div class="tab active">주민등록증</div>
      <div class="tab">운전면허증</div>
    </nav>

    <section class="screen">
      <div class="card">
        <div class="demo-badge">DEMO</div>
        <div class="watermark">DEMO</div>

        <div class="card-body">
          <div>
            <div class="photo-box">
              <img id="preview" alt="증명사진 미리보기" />
              <div id="photoPlaceholder">사진 업로드</div>
            </div>

            <div class="info">
              <div class="label">이름</div>
              <div class="value" id="nameView">홍길동</div>

              <div class="label">생년월일</div>
              <div class="value small" id="birthView">2000.01.01</div>
            </div>
          </div>

          <div class="qr-wrap">
            <label class="qr-photo-box" for="qrPhotoInput">
              <img id="qrPreview" alt="오른쪽 영역 사진 미리보기" />
              <span id="qrPlaceholder">QR / 사진</span>
            </label>
          </div>
        </div>

        <div class="progress-zone">
          <div class="progress"><div class="bar" id="bar"></div></div>
          <div class="time-left">남은시간 <strong id="seconds">20초</strong></div>
        </div>

        <div class="detail-sheet" id="detailSheet">
          <div class="detail-title">상세정보</div>
          <div class="detail-row">
            <div class="detail-label">이름</div>
            <div class="detail-value" id="detailName">김효진</div>
          </div>
          <div class="detail-row">
            <div class="detail-label">주민등록번호</div>
            <div class="detail-value" id="detailRrn">070512-4408818</div>
          </div>
          <div class="detail-row">
            <div class="detail-label">주소</div>
            <div class="detail-value" id="detailAddress">대전 동구 신기로 100은어송마을 이파트 6단디 703호</div>
          </div>
        </div>

        <button class="bottom-btn" id="detailToggle" type="button">상세정보 표시</button>
      </div>

      <section class="panel" id="inputPanel">
        <h2>정보 입력</h2>
        <div class="grid">
          <label class="field full">
            <span>왼쪽 사진 업로드</span>
            <input type="file" id="photoInput" accept="image/*" />
          </label>

          <label class="field full">
            <span>오른쪽 영역 사진 업로드</span>
            <input type="file" id="qrPhotoInput" accept="image/*" />
          </label>

          <label class="field">
            <span>이름</span>
            <input type="text" id="nameInput" value="김효진" placeholder="이름 입력" />
          </label>

          <label class="field">
            <span>생년월일</span>
            <input type="date" id="birthInput" value="2007-05-12" />
          </label>

          <label class="field full">
            <span>주민등록번호</span>
            <input type="text" id="rrnInput" value="000000-0000000" placeholder="000000-0000000" maxlength="14" />
          </label>

          <label class="field full">
            <span>주소</span>
            <input type="text" id="addressInput" value="서울특별시 중구 세종대로 110" placeholder="주소 입력" />
          </label>

          <label class="field">
            <span>남은시간</span>
            <input type="number" id="timerInput" value="20" min="1" max="120" />
          </label>
        </div>
        <p class="hint">실제 신분증이 아니라 화면 시연용 데모입니다.</p>
      </section>
    </section>
  </div>

  <script>
    const photoInput = document.getElementById('photoInput');
    const preview = document.getElementById('preview');
    const photoPlaceholder = document.getElementById('photoPlaceholder');
    const qrPhotoInput = document.getElementById('qrPhotoInput');
    const qrPreview = document.getElementById('qrPreview');
    const qrPlaceholder = document.getElementById('qrPlaceholder');
    const nameInput = document.getElementById('nameInput');
    const birthInput = document.getElementById('birthInput');
    const rrnInput = document.getElementById('rrnInput');
    const addressInput = document.getElementById('addressInput');
    const timerInput = document.getElementById('timerInput');
    const nameView = document.getElementById('nameView');
    const birthView = document.getElementById('birthView');
    const detailName = document.getElementById('detailName');
    const detailRrn = document.getElementById('detailRrn');
    const detailAddress = document.getElementById('detailAddress');
    const detailToggle = document.getElementById('detailToggle');
    const detailSheet = document.getElementById('detailSheet');
    const menuToggle = document.getElementById('menuToggle');
    const inputPanel = document.getElementById('inputPanel');
    const secondsView = document.getElementById('seconds');
    const bar = document.getElementById('bar');

    let total = 20;
    let remain = 20;
    let timerId = null;

    function formatBirth(value) {
      if (!value) return '2000.01.01';
      return value.replaceAll('-', '.');
    }

    function formatRrn(value) {
      const digits = value.replace(/\D/g, '').slice(0, 13);
      if (digits.length <= 6) return digits;
      return digits.slice(0, 6) + '-' + digits.slice(6);
    }

    function updatePreviewText() {
      const name = nameInput.value.trim() || '홍길동';
      const birth = formatBirth(birthInput.value);
      const rrn = formatRrn(rrnInput.value.trim() || '0000000000000');
      const address = addressInput.value.trim() || '서울특별시 중구 세종대로 110';

      rrnInput.value = rrn;
      nameView.textContent = name;
      birthView.textContent = birth;
      detailName.textContent = name;
      detailRrn.textContent = rrn || '000000-0000000';
      detailAddress.textContent = address;
    }

    function updateTimerView() {
      secondsView.textContent = `${remain}초`;
      const percent = Math.max(0, (remain / total) * 100);
      bar.style.width = `${percent}%`;
    }

    function startTimer() {
      clearInterval(timerId);
      total = Math.max(1, Number(timerInput.value) || 20);
      remain = total;
      updateTimerView();
      timerId = setInterval(() => {
        remain -= 1;
        if (remain <= 0) {
          remain = 0;
          updateTimerView();
          clearInterval(timerId);
          return;
        }
        updateTimerView();
      }, 1000);
    }

    photoInput.addEventListener('change', (e) => {
      const file = e.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (event) => {
        preview.src = event.target.result;
        preview.style.display = 'block';
        photoPlaceholder.style.display = 'none';
      };
      reader.readAsDataURL(file);
    });

    qrPhotoInput.addEventListener('change', (e) => {
      const file = e.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (event) => {
        qrPreview.src = event.target.result;
        qrPreview.style.display = 'block';
        qrPlaceholder.style.display = 'none';
      };
      reader.readAsDataURL(file);
    });

    nameInput.addEventListener('input', updatePreviewText);
    birthInput.addEventListener('input', updatePreviewText);
    rrnInput.addEventListener('input', updatePreviewText);
    addressInput.addEventListener('input', updatePreviewText);
    timerInput.addEventListener('change', startTimer);

    detailToggle.addEventListener('click', () => {
      const opened = detailSheet.classList.toggle('open');
      detailToggle.textContent = opened ? '상세정보 닫기' : '상세정보 표시';
    });

    menuToggle.addEventListener('click', (e) => {
      e.stopPropagation();
      inputPanel.classList.toggle('open');
    });

    inputPanel.addEventListener('click', (e) => {
      e.stopPropagation();
    });

    document.addEventListener('click', () => {
      inputPanel.classList.remove('open');
    });

    updatePreviewText();
    startTimer();
  </script>
</body>
</html>
