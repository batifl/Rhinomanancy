# Rhinomanancy.github.io
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>비인강 점술(鼻腔占卜) 판독기 — 2027</title>
  <style>
    :root {
      --bg: #08090d;
      --card: #11131b;
      --line: #282c3d;
      --gold: #d9b66a;
      --crimson: #c93b4b;
      --text: #eceef4;
      --muted: #98a0b5;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans KR", sans-serif;
      background: radial-gradient(circle at top, #171a26 0%, var(--bg) 65%);
      color: var(--text);
      min-height: 100vh;
      padding: 28px 16px 60px;
    }
    .wrap { max-width: 720px; margin: 0 auto; }
    h1 { margin: 0 0 6px; font-size: 26px; letter-spacing: -0.02em; color: var(--gold); }
    .sub { color: var(--muted); font-size: 14px; margin-bottom: 24px; }
    .panel {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: 14px;
      padding: 18px;
      margin-bottom: 16px;
    }
    .step-title { font-size: 13px; color: var(--gold); font-weight: 700; margin-bottom: 10px; }
    .opts { display: flex; flex-wrap: wrap; gap: 8px; }
    button.opt {
      background: #171a24;
      color: var(--text);
      border: 1px solid var(--line);
      border-radius: 999px;
      padding: 8px 13px;
      font-size: 13px;
      cursor: pointer;
    }
    button.opt.active {
      border-color: var(--gold);
      background: rgba(217, 182, 106, 0.16);
      color: #fff3d1;
    }
    .run-btn {
      width: 100%;
      padding: 14px;
      border-radius: 12px;
      border: 0;
      background: linear-gradient(135deg, #b88b3a, #e2c27a);
      color: #111;
      font-weight: 800;
      font-size: 15px;
      cursor: pointer;
      margin-top: 6px;
    }
    .result {
      display: none;
      margin-top: 20px;
      border: 1px solid var(--gold);
      border-radius: 16px;
      padding: 22px;
      background: linear-gradient(180deg, #161822 0%, #0d0f16 100%);
    }
    .result.ssr { border-color: var(--crimson); box-shadow: 0 0 28px rgba(201, 59, 75, 0.25); }
    .badge { display: inline-block; padding: 4px 10px; border-radius: 6px; font-size: 12px; font-weight: 800; background: #262938; color: var(--gold); }
    .result.ssr .badge { background: var(--crimson); color: #fff; }
    .oracle { font-size: 18px; font-weight: 700; margin: 14px 0 10px; line-height: 1.5; }
    .meta { color: var(--muted); font-size: 13px; line-height: 1.65; }
    .foot { margin-top: 24px; font-size: 12px; color: var(--muted); line-height: 1.6; }
  </style>
</head>
<body>
  <div class="wrap">
    <h1>비인강 점술(鼻腔占卜) 판독기</h1>
    <div class="sub">회전 궤적 · 휴지 지형 · 특이사항 · 영물 형상 투시</div>

    <div class="panel">
      <div class="step-title">1. 콧구멍 & 회전</div>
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
      <div class="step-title">4. 영물 형상 투시 (구름 보듯 억지 해석)</div>
      <div class="opts" id="g-omen">
        <button class="opt active" data-v="까마귀">동물: 까마귀</button>
        <button class="opt" data-v="고양이">동물: 고양이</button>
        <button class="opt" data-v="뱀">동물: 뱀</button>
        <button class="opt" data-v="애호박">식물: 애호박</button>
        <button class="opt" data-v="버섯">식물: 버섯</button>
        <button class="opt" data-v="열쇠">사물: 열쇠</button>
        <button class="opt" data-v="숟가락">사물: 휜 숟가락</button>
        <button class="opt" data-v="없음">형상 없음</button>
      </div>
    </div>

    <button class="run-btn" id="run">신탁 내리기</button>

    <div class="result" id="result">
      <span class="badge" id="badge"></span>
      <div class="oracle" id="oracle"></div>
      <div class="meta" id="meta"></div>
    </div>

    <div class="foot">
      ※ 의학적 근거 없음. 재채기 발생 시 무효. 출혈을 유도하려 무리하게 후비지 마세요.
    </div>
  </div>

  <script>
    const omens = {
      "까마귀": "노을빛 전령이 떴다. 남들이 무서워하는 선택지가 오히려 네 편이 된다.",
      "고양이": "도도한 경계선. 다가오는 참견은 꼬리로 쳐내고 혼자만의 영역을 사수하라.",
      "뱀": "허물 벗기의 상. 오래된 습관 하나가 껍질처럼 떨어져 나간다.",
      "애호박": "생존과 수확의 기운. 베란다든 책상이든 작은 싹을 방치하지 말 것.",
      "버섯": "어둠 속에서 불쑥 자라난 변수. 출처 불명의 제안은 한 번 더 의심하라.",
      "열쇠": "잠긴 문이 열린다. 다만 그 문이 네가 원하던 방인지는 장담 못 한다.",
      "숟가락": "휘어진 도구. 정공법 대신 비틀린 우회로가 오늘의 해답이다.",
      "없음": "무형(無形)의 여백. 억지로 뜻을 끼워 맞추지 말고 오늘은 비워둬라."
    };

    document.querySelectorAll(".opts").forEach(group => {
      group.addEventListener("click", e => {
        if (!e.target.classList.contains("opt")) return;
        group.querySelectorAll(".opt").forEach(b => b.classList.remove("active"));
        e.target.classList.add("active");
      });
    });

    const pick = id => document.querySelector(`#${id} .opt.active`).dataset.v;

    document.getElementById("run").addEventListener("click", () => {
      const side = pick("g-side");
      const shape = pick("g-shape");
      const special = pick("g-special");
      const omen = pick("g-omen");

      const res = document.getElementById("result");
      const badge = document.getElementById("badge");
      const oracle = document.getElementById("oracle");
      const meta = document.getElementById("meta");

      res.classList.toggle("ssr", special === "코피");

      if (special === "코피") {
        badge.textContent = "SSR · 적화(赤化)의 계시";
        oracle.textContent = "우주가 점막을 제물로 삼아 판을 뚫었다. 오늘 큰일을 질러도 된다. (단, 지혈 우선)";
      } else if (special === "콧털") {
        badge.textContent = "SR · 흑모(黑毛)의 현현";
        oracle.textContent = "애매한 인연이나 찝찝한 고민이 뽑혀 나갔다. 미련 없이 봉인하라.";
      } else {
        const gradeMap = { "원통": "R · 원통의 질서", "너덜": "N · 파열의 전조", "잔류": "C · 잔류물의 저주", "수몰": "F · 수몰의 징조" };
        const textMap = {
          "원통": "감정 소모 없이 깔끔하게 정리되는 하루.",
          "너덜": "말실수와 메신저 오타를 조심할 것.",
          "잔류": "매듭 못 진 숙제가 남는다. 문단속 재확인.",
          "수몰": "습도 과다. 중요한 결정은 내일로 미뤄라."
        };
        badge.textContent = gradeMap[shape];
        oracle.textContent = textMap[shape];
      }

      meta.innerHTML = `<strong>궤적:</strong> ${side} · <strong>지형:</strong> ${shape}<br><strong>영물 투시 (${omen}):</strong> ${omens[omen]}`;
      res.style.display = "block";
    });
  </script>
</body>
</html>
