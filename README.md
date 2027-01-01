<html>
<meta property="og:image" content="https://batifl.github.io/Rhinomanancy/og-image.png" />
<meta property="og:url" content="https://batifl.github.io/Rhinomanancy/" />
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>2027 정미년 신년운세 · 비인강 점술 판독기</title>
  <style>
    :root {
      --bg: #08090d; --card: #11131b; --line: #282c3d;
      --gold: #d9b66a; --crimson: #c93b4b; --text: #eceef4; --muted: #98a0b5;
      --accent: #5b8cff;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans KR", sans-serif;
      background: radial-gradient(circle at top, #171a26 0%, var(--bg) 65%);
      color: var(--text); min-height: 100vh; padding: 28px 16px 60px;
    }
    .wrap { max-width: 720px; margin: 0 auto; }
    .eyebrow {
      color: var(--accent); font-size: 14px; font-weight: 700;
      letter-spacing: 0.06em; margin-bottom: 8px; white-space: nowrap;
    }
    h1 { margin: 0 0 6px; font-size: 26px; color: var(--gold); line-height: 1.25; }
    .sub { color: var(--muted); font-size: 14px; margin-bottom: 8px; }
    .how-to { color: var(--muted); font-size: 12px; line-height: 1.55; margin-bottom: 22px; }
    .panel { background: var(--card); border: 1px solid var(--line); border-radius: 14px; padding: 18px; margin-bottom: 14px; }
    .step-title { font-size: 13px; color: var(--gold); font-weight: 700; margin-bottom: 10px; }
    .opts { display: flex; flex-wrap: wrap; gap: 8px; }
    button.opt { background: #171a24; color: var(--text); border: 1px solid var(--line); border-radius: 999px; padding: 8px 13px; font-size: 13px; cursor: pointer; }
    button.opt.active { border-color: var(--gold); background: rgba(217, 182, 106, 0.16); color: #fff3d1; }
    .run-btn { width: 100%; padding: 14px; border-radius: 12px; border: 0; background: linear-gradient(135deg, #b88b3a, #e2c27a); color: #111; font-weight: 800; font-size: 15px; cursor: pointer; }
    .result { display: none; margin-top: 20px; border: 1px solid var(--gold); border-radius: 16px; padding: 22px; background: linear-gradient(180deg, #161822 0%, #0d0f16 100%); }
    .result.ssr { border-color: var(--crimson); box-shadow: 0 0 28px rgba(201, 59, 75, 0.25); }
    .badge { display: inline-block; padding: 4px 10px; border-radius: 6px; font-size: 12px; font-weight: 800; background: #262938; color: var(--gold); }
    .result.ssr .badge { background: var(--crimson); color: #fff; }
    .oracle { font-size: 17px; font-weight: 700; margin: 14px 0 12px; line-height: 1.55; }
    .meta { color: var(--muted); font-size: 13px; line-height: 1.7; }
    .rx-box { margin-top: 16px; padding-top: 14px; border-top: 1px dashed var(--line); }
    .rx-title { font-size: 12px; color: var(--gold); font-weight: 700; margin-bottom: 10px; }
    .rx-links { display: flex; flex-wrap: wrap; gap: 8px; }
    .rx-btn { display: inline-block; padding: 9px 13px; border-radius: 10px; background: #1b1f2d; border: 1px solid #3a4058; color: #f3f5fb; text-decoration: none; font-size: 13px; font-weight: 600; }
    .rx-btn:hover { border-color: var(--gold); background: #252b3e; }
    .disclosure { margin-top: 12px; font-size: 11px; color: var(--muted); line-height: 1.5; }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="eyebrow">2027 정미년 신년운세</div>
    <h1>비인강 점술(鼻腔占卜) 판독기</h1>
    <div class="sub">회전 궤적 · 휴지 지형 · 특이사항 · 영물 형상 투시</div>
    <div class="how-to">점보는 법: 휴지 끝을 말아 콧속에 살짝 돌린 뒤 꺼내어 모양·특이사항을 보고 아래 4단계를 고르세요.</div>

    <div class="panel">
      <div class="step-title">1. 콧구멍 &amp; 회전</div>
      <div class="opts" id="g-side">
        <button class="opt active" data-v="좌측·시계">좌측 시계</button>
        <button class="opt" data-v="좌측·반시계">좌측 반시계</button>
        <button class="opt" data-v="우측·시계">우측 시계</button>
        <button class="opt" data-v="우측·반시계">우측 반시계</button>
      </div>
    </div>

    <div class="panel">
      <div class="step-title">2. 휴지 형상</div>
      <div class="opts" id="g-shape">
        <button class="opt active" data-v="원통">원통형</button>
        <button class="opt" data-v="너덜">끝이 너덜너덜</button>
        <button class="opt" data-v="잔류">조각 잔류</button>
        <button class="opt" data-v="수몰">물기 붕괴</button>
      </div>
    </div>

    <div class="panel">
      <div class="step-title">3. 특이사항</div>
      <div class="opts" id="g-special">
        <button class="opt active" data-v="없음">없음</button>
        <button class="opt" data-v="콧털">콧털 1가닥 (SR)</button>
        <button class="opt" data-v="코피">붉은 기운/코피 (SSR)</button>
      </div>
    </div>

    <div class="panel">
      <div class="step-title">4. 영물 형상 투시</div>
      <div class="opts" id="g-omen">
        <button class="opt active" data-v="까마귀">까마귀</button>
        <button class="opt" data-v="고양이">고양이</button>
        <button class="opt" data-v="뱀">뱀</button>
        <button class="opt" data-v="애호박">애호박</button>
        <button class="opt" data-v="버섯">버섯</button>
        <button class="opt" data-v="열쇠">열쇠</button>
        <button class="opt" data-v="숟가락">휜 숟가락</button>
        <button class="opt" data-v="없음">없음</button>
      </div>
    </div>

    <button class="run-btn" id="run">신탁 내리기</button>

    <div class="result" id="result">
      <span class="badge" id="badge"></span>
      <div class="oracle" id="oracle"></div>
      <div class="meta" id="meta"></div>
      <div class="rx-box">
        <div class="rx-title">오늘의 처방템(클릭)</div>
        <div class="rx-links" id="rx-links"></div>
        <div class="disclosure">이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.</div>
      </div>
    </div>
  </div>

  <script>
    const ORACLES = {
      SSR: {
        badge: '[SSR] 적화(赤化)의 계시',
        message: '“피를 보았는가? 축하한다. 우주가 네 점막을 제물로 삼아 오늘의 길을 뚫어주었다. 지금 당장 미뤄뒀던 큰일을 지르라. (단, 콧구멍에 휴지 꽂고 진행할 것)”',
        items: ['점막 진정 가습기', '피지컬 회복 포카리', '등짝 지지는 전기매트', '주머니 속 불씨 핫팩', '결계용 난방텐트'],
        taboos: ['인위적으로 코 더 후비기', '재채기 참다가 폭발하기'],
        links: [
          { label: '점막 구원 💧', url: 'https://link.coupang.com/a/jW1l74E9tc' },
          { label: '생명수 수혈 ⚡', url: 'https://link.coupang.com/a/jW33wlZDCS' },
          { label: '허리 지짐 🔥', url: 'https://link.coupang.com/a/jW3T7cFkUS' },
          { label: '휴대용 결계 ♨️', url: 'https://link.coupang.com/a/jW3M5UvLQO' },
          { label: '동굴 사수 ⛺', url: 'https://link.coupang.com/a/jW3Qot3kPY' }
        ]
      },
      SR: {
        badge: '[SR] 흑모(黑毛)의 현현',
        message: '“검고 굵은 기운이 휴지에 감겨 나왔다. 오늘 너를 붙잡던 애매한 인연이나 찝찝한 고민 하나가 억지로 끊어질 징조. 쿨하게 놓아주고, 뽑힌 콧털은 미련 없이 쓰레기통에 봉인하라.”',
        items: ['업보 봉인 쓰레기통', '잔재 회수 돌돌이', '인연 흡입 청소기', '모근 단두대 손톱깎이', '쿨링 물티슈'],
        taboos: ['뽑힌 콧털 길이 자로 재보기', '전 연인 SNS 몰래 염탐'],
        links: [
          { label: '업보 봉인 🗑️', url: 'https://link.coupang.com/a/jW18YPX9WK' },
          { label: '잔재 회수 🧻', url: 'https://link.coupang.com/a/jW2eaEx41I' },
          { label: '흑역사 소멸 🌪️', url: 'https://link.coupang.com/a/jW2hOR1AhE' },
          { label: '흑막 단두대 ✂️', url: 'https://link.coupang.com/a/jW2kgJZm3M' },
          { label: '냉각 결계 ❄️', url: 'https://link.coupang.com/a/jW2l19dCpw' }
        ]
      },
      R: {
        badge: '[R] 원통의 질서',
        message: '“형체가 완벽하다. 오늘 하루는 감정 낭비 없이 기계처럼 깔끔하게 정리되는 날. 할 일만 딱 끝내고 일찍 누워라.”',
        items: ['미지근한 물 한 잔', '각 잡힌 새 곽티슈', '심플한 일기장', '수면 결계 이불세트', '질서 정돈 수납함'],
        taboos: ['쓸데없는 회식 2차 따라가기', '새벽 감성 카톡 전송'],
        links: [
          { label: '교양 한 잔 🥛', url: 'https://link.coupang.com/a/jW2pG5utLo' },
          { label: '직각 정렬 📐', url: 'https://link.coupang.com/a/jW2sEvEahU' },
          { label: '냉철한 습관 📓', url: 'https://link.coupang.com/a/jW2y7pdo7g' },
          { label: '숙면 결계 🛏️', url: 'https://link.coupang.com/a/jW2CUk7wNU' },
          { label: '강제 봉인 📦', url: 'https://link.coupang.com/a/jW3Eq9rVG8' }
        ]
      },
      N: {
        badge: '[N] 파열의 전조',
        message: '“지형이 거칠다. 오늘 네 입에서 나가는 말이나 손가락이 치는 카톡 중 하나가 사달을 낼 수 있다. 대답하기 전에 심호흡 한 번, 콧속도 한 번 점검하고 말하라.”',
        items: ['갈라짐 방지 수분크림', '말소리 차단 이어폰', '침묵의 마스크팩', '손가락 진정 핸드크림', '전신 보호 바디크림'],
        taboos: ['단톡방에 급발진 발언', '지각 변명 길게 늘여 쓰기'],
        links: [
          { label: '분열 방지 🧴', url: 'https://link.coupang.com/a/jW2EVs0hSC' },
          { label: '소음 차단 🎧', url: 'https://link.coupang.com/a/jW2JgxOKbc' },
          { label: '강제 묵언 🎭', url: 'https://link.coupang.com/a/jW2K0dc3ky' },
          { label: '억까 방지 ✋', url: 'https://link.coupang.com/a/jW2MOMP5sO' },
          { label: '최소한의 방어막 🛡️', url: 'https://link.coupang.com/a/jW2QnYoQ0W' }
        ]
      },
      C: {
        badge: '[C] 잔류물의 저주',
        message: '“매듭을 짓지 못했다. 오늘 끝낸 줄 알았던 일에 찜찜한 뒷말이 남거나, 사소한 물건을 두고 나올 상. 현관문 닫기 전에 가스불과 지갑, 그리고 콧구멍 내부를 재확인하라.”',
        items: ['잔털 소탕 코털제거기', '진실 비추는 탁상 거울', '생명 연장 보조배터리', '야생 조리용 가스버너', '영역 사수 방묘문'],
        taboos: ['퇴근 직전 임시저장 안 누르기', '버스/지하철에서 이어폰 한쪽 빼놓기'],
        links: [
          { label: '잔털 소탕 ⚙️', url: 'https://link.coupang.com/a/jW2TGcSXnw' },
          { label: '양심 직시 🪞', url: 'https://link.coupang.com/a/jW2Xkb8ST6' },
          { label: '방전 방지 🔋', url: 'https://link.coupang.com/a/jW20PxcxIO' },
          { label: '야생 화력 🔥', url: 'https://link.coupang.com/a/jW286Old12' },
          { label: '침입 차단 🚪', url: 'https://link.coupang.com/a/jW25D2YcJo' }
        ]
      },
      F: {
        badge: '[F] 수몰의 징조',
        message: '“내면의 습도가 너무 높다. 억지로 애써봤자 휴지처럼 흐물흐물해지는 날이니, 중요한 결정은 내일로 미루고 오늘은 그냥 멍 때리며 건조의 시간을 가져라.”',
        items: ['습기 강탈 제습기', '홍수 대비 대용량 휴지', '감성 화력 벽난로히터', '속 데우는 생강차', '즉각 건조 전기난로'],
        taboos: ['오늘 안에 인생 계획 세우기', '찬바람 맞으며 아이스 아메리카노 원샷'],
        links: [
          { label: '습기 강탈 🏜️', url: 'https://link.coupang.com/a/jW3bTRQ34u' },
          { label: '대홍수 대비 🧻', url: 'https://link.coupang.com/a/jW3f0FGig8' },
          { label: '감성 화력 🕯️', url: 'https://link.coupang.com/a/jW3luzCU5k' },
          { label: '해동 부적 🫚', url: 'https://link.coupang.com/a/jW3r2zWRQy' },
          { label: '즉각 건조 ☀️', url: 'https://link.coupang.com/a/jW3zjcI3wG' }
        ]
      }
    };

    const omens = {
      '까마귀': '노을빛 전령이 떴다. 남들이 무서워하는 선택지가 오히려 네 편이 된다.',
      '고양이': '도도한 경계선. 다가오는 참견은 꼬리로 쳐내고 혼자만의 영역을 사수하라.',
      '뱀': '허물 벗기의 상. 오래된 습관 하나가 껍질처럼 떨어져 나간다.',
      '애호박': '생존과 수확의 기운. 작은 싹을 방치하지 말 것.',
      '버섯': '어둠 속에서 불쑥 자라난 변수. 출처 불명의 제안은 한 번 더 의심하라.',
      '열쇠': '잠긴 문이 열린다. 다만 그 문이 네가 원하던 방인지는 장담 못 한다.',
      '숟가락': '휘어진 도구. 정공법 대신 비틀린 우회로가 오늘의 해답이다.',
      '없음': '무형(無形)의 여백. 억지로 뜻을 끼워 맞추지 말고 오늘은 비워둬라.'
    };
    const shapeToTier = { '원통': 'R', '너덜': 'N', '잔류': 'C', '수몰': 'F' };

    document.querySelectorAll('.opts').forEach(g => {
      g.addEventListener('click', e => {
        if (!e.target.classList.contains('opt')) return;
        g.querySelectorAll('.opt').forEach(b => b.classList.remove('active'));
        e.target.classList.add('active');
      });
    });
    const pick = id => document.querySelector(`#${id} .opt.active`).dataset.v;

    document.getElementById('run').addEventListener('click', () => {
      const side = pick('g-side'), shape = pick('g-shape'), special = pick('g-special'), omen = pick('g-omen');
      const key = special === '코피' ? 'SSR' : special === '콧털' ? 'SR' : shapeToTier[shape];
      const o = ORACLES[key];

      const res = document.getElementById('result');
      res.classList.toggle('ssr', key === 'SSR');
      document.getElementById('badge').textContent = o.badge;
      document.getElementById('oracle').textContent = o.message;
      document.getElementById('meta').innerHTML =
        `<strong>궤적:</strong> ${side} · <strong>지형:</strong> ${shape}<br>` +
        `<strong>영물 투시 (${omen}):</strong> ${omens[omen]}<br>` +
        `<strong>행운템:</strong> ${o.items.join(', ')}<br>` +
        `<strong>금기:</strong> ${o.taboos.join(' / ')}`;
      document.getElementById('rx-links').innerHTML = o.links.map(l =>
        `<a class="rx-btn" href="${l.url}" target="_blank" rel="nofollow sponsored noopener">${l.label}</a>`
      ).join('');
      res.style.display = 'block';
    });
  </script>
</body>
</html>
