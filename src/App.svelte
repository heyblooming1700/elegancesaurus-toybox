<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>킹받는 날파리 & 에러창 참교육 | SLAP THE BUG!</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Black+Han+Sans&family=Noto+Sans+KR:wght@500;700;900&display=swap');

    :root {
      --bg-dark: #14161f;
      --panel-bg: #1e2230;
      --border-line: #323952;
      --accent-yellow: #fde047;
      --accent-pink: #fb7185;
      --accent-cyan: #38bdf8;
      --accent-green: #4ade80;
      --text-main: #f8fafc;
      --text-sub: #94a3b8;
    }

    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100dvh;
      overflow: hidden;
      background-color: var(--bg-dark);
      color: var(--text-main);
      font-family: 'Noto Sans KR', sans-serif;
      display: flex;
      flex-direction: column;
    }

    .impact-font {
      font-family: 'Black Han Sans', 'Noto Sans KR', sans-serif;
      letter-spacing: 0.02em;
    }

    .game-shell {
      width: 100%;
      max-width: 1060px;
      height: 100dvh;
      margin: 0 auto;
      padding: 10px 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    /* 상단 HUD 스코어보드 */
    .hud-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 9px 14px;
      background: var(--panel-bg);
      border: 2px solid var(--border-line);
      border-radius: 14px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
      z-index: 5;
    }

    .title-area {
      display: flex;
      align-items: center;
      gap: 9px;
    }

    .badge-hot {
      background: var(--accent-pink);
      color: #0f172a;
      font-size: 11px;
      font-weight: 900;
      padding: 3px 7px;
      border-radius: 6px;
      transform: rotate(-3deg);
    }

    .main-title {
      font-size: clamp(16px, 2.5vw, 21px);
      margin: 0;
      color: var(--accent-yellow);
      text-shadow: 2px 2px 0 #090b10;
    }

    .stats-row {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .stat-chip {
      display: flex;
      flex-direction: column;
      align-items: center;
      background: #141722;
      border: 1px solid #2c334a;
      border-radius: 10px;
      padding: 4px 12px;
      min-width: 74px;
    }

    .stat-chip .label {
      font-size: 10px;
      font-weight: 700;
      color: var(--text-sub);
    }

    .stat-chip .val {
      font-size: 16px;
      font-weight: 900;
      font-variant-numeric: tabular-nums;
      color: #ffffff;
    }

    .stat-chip.combo .val {
      color: var(--accent-pink);
    }

    .stat-chip.score .val {
      color: var(--accent-yellow);
    }

    /* 피버 게이지 바 */
    .fever-box {
      display: flex;
      flex-direction: column;
      gap: 4px;
      min-width: 140px;
      flex: 1;
      max-width: 210px;
    }

    .fever-top {
      display: flex;
      justify-content: space-between;
      font-size: 11px;
      font-weight: 800;
      color: var(--text-sub);
    }

    .fever-top.active {
      color: var(--accent-yellow);
      animation: pulseText 0.4s infinite alternate;
    }

    @keyframes pulseText {
      from { transform: scale(1); }
      to { transform: scale(1.06); }
    }

    .fever-track {
      width: 100%;
      height: 11px;
      background: #11131c;
      border: 1px solid #333b54;
      border-radius: 999px;
      overflow: hidden;
    }

    .fever-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #38bdf8, #fde047, #fb7185);
      border-radius: 999px;
      transition: width 0.15s ease-out;
    }

    .mute-btn {
      background: #272d40;
      color: var(--text-main);
      border: 2px solid #3b4461;
      border-radius: 10px;
      padding: 7px 11px;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
      transition: transform 0.1s ease, border-color 0.15s ease;
    }

    .mute-btn:hover {
      border-color: var(--accent-cyan);
    }

    .mute-btn:active {
      transform: translateY(2px);
    }

    .mute-btn.muted {
      color: var(--text-sub);
      opacity: 0.7;
    }

    /* 메인 게임 캔버스 스테이지 */
    .arena-wrapper {
      position: relative;
      flex: 1;
      min-height: 250px;
      width: 100%;
      border-radius: 16px;
      border: 3px solid var(--border-line);
      overflow: hidden;
      background: #1e2433;
      box-shadow: 0 14px 36px rgba(0, 0, 0, 0.5);
      cursor: none;
      touch-action: none;
      transition: border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .arena-wrapper.fever-mode {
      border-color: #fde047;
      box-shadow: 0 0 28px rgba(253, 224, 71, 0.45), inset 0 0 22px rgba(251, 113, 133, 0.35);
      animation: rainbowBorder 1.2s linear infinite;
    }

    @keyframes rainbowBorder {
      0% { border-color: #fb7185; }
      33% { border-color: #fde047; }
      66% { border-color: #38bdf8; }
      100% { border-color: #fb7185; }
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
    }

    /* 시작 오버레이 */
    .start-overlay {
      position: absolute;
      inset: 0;
      background: rgba(15, 18, 28, 0.84);
      backdrop-filter: blur(4px);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 20px;
      z-index: 20;
      cursor: default;
      transition: opacity 0.25s ease;
    }

    .start-overlay.hidden {
      opacity: 0;
      pointer-events: none;
    }

    .hero-emoji {
      font-size: 46px;
      margin-bottom: 6px;
      filter: drop-shadow(0 6px 12px rgba(0, 0, 0, 0.5));
    }

    .overlay-heading {
      font-size: clamp(24px, 4.5vw, 38px);
      color: var(--accent-yellow);
      text-shadow: 3px 3px 0 #000000;
      margin: 0 0 10px 0;
      line-height: 1.2;
    }

    .overlay-copy {
      font-size: clamp(13px, 2vw, 15px);
      color: #cbd5e1;
      max-width: 480px;
      line-height: 1.6;
      margin: 0 0 22px 0;
    }

    .start-cta {
      background: linear-gradient(180deg, #fde047 0%, #eab308 100%);
      color: #0f172a;
      border: none;
      border-bottom: 5px solid #a16207;
      border-radius: 14px;
      padding: 15px 34px;
      font-size: 20px;
      cursor: pointer;
      box-shadow: 0 10px 26px rgba(253, 224, 71, 0.35);
      transition: transform 0.08s ease, filter 0.15s ease;
    }

    .start-cta:hover {
      filter: brightness(1.06);
    }

    .start-cta:active {
      transform: translateY(3px);
      border-bottom-width: 2px;
    }

    /* 하단 무기 선택 바 */
    .weapon-dock {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      background: var(--panel-bg);
      padding: 8px;
      border: 2px solid var(--border-line);
      border-radius: 14px;
    }

    .weapon-card {
      background: #151823;
      border: 2px solid #2b3247;
      border-bottom-width: 4px;
      border-radius: 11px;
      padding: 8px 10px;
      color: var(--text-sub);
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 9px;
      transition: all 0.12s ease;
      text-align: left;
      position: relative;
    }

    .weapon-card:hover {
      background: #1c2130;
      color: #ffffff;
    }

    .weapon-card.active {
      background: #242b3d;
      color: #ffffff;
      border-color: var(--accent-yellow);
      box-shadow: 0 0 14px rgba(253, 224, 71, 0.2);
      transform: translateY(-2px);
    }

    .weapon-card[data-weapon="electric"].active {
      border-color: var(--accent-cyan);
      box-shadow: 0 0 14px rgba(56, 189, 248, 0.25);
    }

    .weapon-card[data-weapon="hammer"].active {
      border-color: var(--accent-pink);
      box-shadow: 0 0 14px rgba(251, 113, 133, 0.25);
    }

    .w-icon {
      font-size: 24px;
      line-height: 1;
      flex-shrink: 0;
    }

    .w-meta {
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }

    .w-title {
      font-size: 13px;
      font-weight: 900;
      display: flex;
      align-items: center;
      gap: 5px;
      white-space: nowrap;
    }

    .w-key {
      font-size: 10px;
      background: #2e364f;
      color: #e2e8f0;
      padding: 1px 5px;
      border-radius: 4px;
    }

    .w-tag {
      font-size: 11px;
      color: var(--text-sub);
      margin-top: 2px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    @media (max-width: 720px) {
      .game-shell {
        padding: 6px 8px;
        gap: 6px;
      }
      .hud-header {
        padding: 7px 10px;
      }
      .fever-box {
        display: none;
      }
      .weapon-dock {
        grid-template-columns: repeat(2, 1fr);
        gap: 6px;
        padding: 6px;
      }
      .w-tag {
        display: none;
      }
    }
  </style>
</head>
<body>

  <div class="game-shell">
    <!-- 상단 HUD -->
    <header class="hud-header">
      <div class="title-area">
        <span class="badge-hot">스트레스 해방</span>
        <h1 class="main-title impact-font">킹받는 날파리 & 에러창 참교육</h1>
      </div>

      <div class="stats-row">
        <div class="stat-chip score">
          <span class="label">점수 SCORE</span>
          <span id="scoreVal" class="val">0</span>
        </div>
        <div class="stat-chip combo">
          <span class="label">연속 콤보</span>
          <span id="comboVal" class="val">0x</span>
        </div>
        <div class="stat-chip">
          <span class="label">참교육 수</span>
          <span id="killVal" class="val">0</span>
        </div>
      </div>

      <div class="fever-box">
        <div id="feverHeader" class="fever-top">
          <span>🔥 FEVER 게이지</span>
          <span id="feverText">0%</span>
        </div>
        <div class="fever-track">
          <div id="feverFill" class="fever-fill"></div>
        </div>
      </div>

      <button id="muteBtn" class="mute-btn" type="button">🔊 효과음 ON</button>
    </header>

    <!-- 중앙 캔버스 무대 -->
    <main id="arenaWrapper" class="arena-wrapper">
      <canvas id="gameCanvas"></canvas>

      <!-- 시작 안내 오버레이 -->
      <div id="startOverlay" class="start-overlay">
        <div class="hero-emoji">🩴⚡🔨</div>
        <h2 class="overlay-heading impact-font">킹받는 날파리 & 에러창 참교육</h2>
        <p class="overlay-copy">
          귓가에서 깐족대는 <strong>선글라스 모기</strong>, 떼로 몰려다니는 <strong>초파리</strong>,<br />
          그리고 닫기 버튼을 피해 도망치는 <strong>야생 에러 팝업창</strong>까지!<br />
          원하는 무기를 골라 화면을 클릭/터치해서 시원하게 날려버리세요!
        </p>
        <button id="startBtn" class="start-cta impact-font" type="button">참교육 시작 (START)</button>
      </div>
    </main>

    <!-- 하단 4종 무기 선택 바 -->
    <footer class="weapon-dock">
      <button class="weapon-card active" data-weapon="newspaper" type="button">
        <span class="w-icon">🗞️</span>
        <div class="w-meta">
          <span class="w-title">돌돌 만 신문지 <span class="w-key">1</span></span>
          <span class="w-tag">초고속 연타 & 치명타 2배</span>
        </div>
      </button>

      <button class="weapon-card" data-weapon="slipper" type="button">
        <span class="w-icon">🩴</span>
        <div class="w-meta">
          <span class="w-title">국룰 삼선 슬리퍼 <span class="w-key">2</span></span>
          <span class="w-tag">광역 압살 · 초파리 떼 싹쓸이</span>
        </div>
      </button>

      <button class="weapon-card" data-weapon="electric" type="button">
        <span class="w-icon">⚡</span>
        <div class="w-meta">
          <span class="w-title">전기 모기채 <span class="w-key">3</span></span>
          <span class="w-tag">고압 연쇄 번개 감전 찌지직!</span>
        </div>
      </button>

      <button class="weapon-card" data-weapon="hammer" type="button">
        <span class="w-icon">🔨</span>
        <div class="w-meta">
          <span class="w-title">대왕 뿅망치 <span class="w-key">4</span></span>
          <span class="w-tag">초거대 충격파 & 보스 참교육</span>
        </div>
      </button>
    </footer>
  </div>

  <script>
    /**
     * ============================================================================
     * 1. Web Audio API 프로시저럴 타격감 & 코믹 효과음 엔진
     * ============================================================================
     */
    class SlapAudioEngine {
      constructor() {
        this.ctx = null;
        this.muted = false;
        this.noiseBuffer = null;
        this.lastBuzzTime = 0;
      }

      init() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) {
            this.ctx = new AudioCtx();
            this.createNoiseBuffer();
          }
        }
        if (this.ctx && this.ctx.state === 'suspended') {
          this.ctx.resume();
        }
      }

      createNoiseBuffer() {
        if (!this.ctx) return;
        const len = this.ctx.sampleRate * 1.0;
        const buf = this.ctx.createBuffer(1, len, this.ctx.sampleRate);
        const data = buf.getChannelData(0);
        for (let i = 0; i < len; i++) {
          data[i] = Math.random() * 2 - 1;
        }
        this.noiseBuffer = buf;
      }

      toggleMute() {
        this.muted = !this.muted;
        return this.muted;
      }

      // 깐족 모기 호버 시 귓가를 맴도는 "위이잉~" 소리
      playMosquitoBuzz() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        if (now - this.lastBuzzTime < 0.42) return;
        this.lastBuzzTime = now;

        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(640, now);
        osc.frequency.linearRampToValueAtTime(790, now + 0.14);
        osc.frequency.linearRampToValueAtTime(610, now + 0.32);

        const filter = this.ctx.createBiquadFilter();
        filter.type = 'bandpass';
        filter.frequency.value = 1100;
        filter.Q.value = 3;

        gain.gain.setValueAtTime(0.001, now);
        gain.gain.linearRampToValueAtTime(0.035, now + 0.05);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.34);

        osc.connect(filter);
        filter.connect(gain);
        gain.connect(this.ctx.destination);

        osc.start(now);
        osc.stop(now + 0.36);
      }

      // [1] 신문지 & [2] 삼선 슬리퍼: 찰진 "짝!!" 파열음 + 서브베이스 펀치
      playSlap(isHeavy = false) {
        if (this.muted) return;
        this.init();
        if (!this.ctx || !this.noiseBuffer) return;

        const now = this.ctx.currentTime;

        // 1) 날카로운 "짝!" 스냅 노이즈
        const src = this.ctx.createBufferSource();
        src.buffer = this.noiseBuffer;

        const filter = this.ctx.createBiquadFilter();
        filter.type = 'bandpass';
        filter.frequency.setValueAtTime(isHeavy ? 1500 : 2300, now);
        filter.Q.value = 0.9;

        const noiseGain = this.ctx.createGain();
        noiseGain.gain.setValueAtTime(0.001, now);
        noiseGain.gain.linearRampToValueAtTime(isHeavy ? 0.34 : 0.26, now + 0.008);
        noiseGain.gain.exponentialRampToValueAtTime(0.001, now + (isHeavy ? 0.16 : 0.11));

        src.connect(filter);
        filter.connect(noiseGain);
        noiseGain.connect(this.ctx.destination);
        src.start(now, Math.random() * 0.4, 0.18);

        // 2) 묵직한 타격감 서브베이스 킥
        const osc = this.ctx.createOscillator();
        const subGain = this.ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(isHeavy ? 175 : 210, now);
        osc.frequency.exponentialRampToValueAtTime(38, now + (isHeavy ? 0.16 : 0.1));

        subGain.gain.setValueAtTime(isHeavy ? 0.35 : 0.22, now);
        subGain.gain.exponentialRampToValueAtTime(0.001, now + (isHeavy ? 0.17 : 0.11));

        osc.connect(subGain);
        subGain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.18);
      }

      // [3] 전기 모기채: 고압 방전 "찌지직!!" 스파크
      playElectricZap(chainCount = 0) {
        if (this.muted) return;
        this.init();
        if (!this.ctx) return;

        const now = this.ctx.currentTime;
        const duration = 0.16 + Math.min(0.18, chainCount * 0.04);

        const osc = this.ctx.createOscillator();
        const mod = this.ctx.createOscillator();
        const modGain = this.ctx.createGain();
        const mainGain = this.ctx.createGain();

        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(140, now);
        osc.frequency.linearRampToValueAtTime(95, now + duration);

        // 60Hz 교류 전기 험 + 불규칙 스파크 변조
        mod.type = 'square';
        mod.frequency.setValueAtTime(58, now);
        modGain.gain.setValueAtTime(420, now);

        mainGain.gain.setValueAtTime(0.001, now);
        mainGain.gain.linearRampToValueAtTime(0.24, now + 0.01);
        mainGain.gain.exponentialRampToValueAtTime(0.001, now + duration);

        mod.connect(modGain);
        modGain.connect(osc.frequency);
        osc.connect(mainGain);
        mainGain.connect(this.ctx.destination);

        osc.start(now);
        mod.start(now);
        osc.stop(now + duration + 0.02);
        mod.stop(now + duration + 0.02);
      }

      // [4] 대왕 뿅망치: 코믹 피치 밴딩 "뿅~!" + 쿵! 충격파
      playSqueakyHammer() {
        if (this.muted) return;
        this.init();
        if (!this.ctx) return;

        const now = this.ctx.currentTime;

        // 1) 뿅망치 고무 피리 소리 ("뿅~!")
        const squeak = this.ctx.createOscillator();
        const sqGain = this.ctx.createGain();
        squeak.type = 'sine';
        squeak.frequency.setValueAtTime(540, now);
        squeak.frequency.exponentialRampToValueAtTime(1480, now + 0.07);
        squeak.frequency.exponentialRampToValueAtTime(860, now + 0.16);

        sqGain.gain.setValueAtTime(0.001, now);
        sqGain.gain.linearRampToValueAtTime(0.22, now + 0.015);
        sqGain.gain.exponentialRampToValueAtTime(0.001, now + 0.17);

        squeak.connect(sqGain);
        sqGain.connect(this.ctx.destination);
        squeak.start(now);
        squeak.stop(now + 0.18);

        // 2) 대왕 망치 묵직한 저음 쿵!
        this.playSlap(true);
      }

      // 보스 폭발 & 피버 타임 진입 팡파르
      playFeverFanfare() {
        if (this.muted || !this.ctx) return;
        const notes = [523.25, 659.25, 783.99, 1046.5, 1318.5];
        notes.forEach((freq, idx) => {
          const now = this.ctx.currentTime + idx * 0.06;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(freq, now);

          gain.gain.setValueAtTime(0.001, now);
          gain.gain.linearRampToValueAtTime(0.16, now + 0.015);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.35);

          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + 0.36);
        });
      }
    }

    /**
     * ============================================================================
     * 2. 상수 및 킹받는 한국어 대사 풀 (Speech Bubbles & Hit Callouts)
     * ============================================================================
     */
    const MOSQUITO_TAUNTS = [
      '위잉~ 오늘도 6글자?',
      '야 너 방금 눈 마주쳤지',
      '잠은 다 잤네~ ㅋ',
      '불 끄면 바로 출동함',
      '또 코드 엎을 거지?',
      '여기 피 맛집이네 ㅎㅎ',
      '못 잡겠지롱~ 메롱'
    ];

    const FLY_TAUNTS = [
      '윙윙~',
      '분신술!',
      '어디 때려봐',
      '바나나 내놔',
      '헤헤 ㅋ'
    ];

    const ERROR_POPUP_TEXTS = [
      { title: '의욕.exe', body: '응답하지 않습니다.' },
      { title: '경고!', body: '저장 안 했지롱 ㅋ' },
      { title: 'Fatal Error', body: '뇌 RAM 부족 (0MB)' },
      { title: '빌드 실패', body: '세미콜론 어디갔냐?' },
      { title: '알림', body: '내일 월요일임 ㅅㄱ' }
    ];

    const BOSS_TAUNTS = [
      '내가 바로 야근 대마왕이다!',
      '간지러운 수준인데?',
      '모니터 뒤에 숨어야지~'
    ];

    const WEAPONS = {
      newspaper: {
        id: 'newspaper',
        name: '돌돌 만 신문지',
        radius: 52,
        damage: 2,
        cooldown: 0.07,
        color: '#fde047',
        hitWord: '찰싹!!'
      },
      slipper: {
        id: 'slipper',
        name: '국룰 삼선 슬리퍼',
        radius: 86,
        damage: 2,
        cooldown: 0.14,
        color: '#60a5fa',
        hitWord: '철썩!!'
      },
      electric: {
        id: 'electric',
        name: '전기 모기채',
        radius: 68,
        damage: 2,
        cooldown: 0.13,
        color: '#38bdf8',
        hitWord: '찌지직!!'
      },
      hammer: {
        id: 'hammer',
        name: '대왕 뿅망치',
        radius: 118,
        damage: 4,
        cooldown: 0.2,
        color: '#fb7185',
        hitWord: '뿅!! 참교육!!'
      }
    };

    /**
     * ============================================================================
     * 3. DOM 요소 & 게임 상태 관리
     * ============================================================================
     */
    const arenaWrapper = document.getElementById('arenaWrapper');
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');

    const scoreValEl = document.getElementById('scoreVal');
    const comboValEl = document.getElementById('comboVal');
    const killValEl = document.getElementById('killVal');
    const feverHeaderEl = document.getElementById('feverHeader');
    const feverTextEl = document.getElementById('feverText');
    const feverFillEl = document.getElementById('feverFill');
    const muteBtn = document.getElementById('muteBtn');
    const startOverlay = document.getElementById('startOverlay');
    const startBtn = document.getElementById('startBtn');
    const weaponCards = document.querySelectorAll('.weapon-card');

    const audio = new SlapAudioEngine();

    const state = {
      width: 900,
      height: 520,
      started: false,
      score: 0,
      combo: 0,
      comboTimer: 0,
      kills: 0,
      nextBossKillThreshold: 15,
      feverGauge: 0, // 0 ~ 100
      isFever: false,
      feverTimer: 0,
      activeWeapon: 'newspaper',
      attackCooldown: 0,
      hitStopTimer: 0, // 타격감용 순간 정지 프레임 (40ms)
      shakeTimer: 0,
      shakePower: 0,
      slapAnimTimer: 0,
      slapAngle: 0,
      pointerX: -200,
      pointerY: -200,
      spawnTimer: 0.5,
      time: 0
    };

    // 엔티티 및 시각 이펙트 배열
    let enemies = [];
    let splatDecals = [];     // 벽에 납작해진 벌레 실루엣 ("X_X") & 산산조각 픽셀
    let shockwaves = [];      // 타격 충격파 링
    let lightningBolts = [];  // 전기 모기채 연쇄 번개 아크
    let particles = [];       // 스파크 / 종이 조각 파티클
    let floatingTexts = [];   // "찰싹!", "싹쓸이 쾌감!", "+300" 팝업 텍스트
    let bgStars = [];

    function resizeCanvas() {
      const rect = arenaWrapper.getBoundingClientRect();
      if (rect.width <= 0 || rect.height <= 0) return;

      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      state.width = rect.width;
      state.height = rect.height;
      canvas.width = Math.floor(rect.width * dpr);
      canvas.height = Math.floor(rect.height * dpr);
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

      if (bgStars.length === 0) {
        for (let i = 0; i < 36; i++) {
          bgStars.push({
            x: Math.random(),
            y: Math.random() * 0.6,
            r: Math.random() > 0.7 ? 2 : 1.2,
            phase: Math.random() * Math.PI * 2
          });
        }
      }
    }

    window.addEventListener('resize', resizeCanvas);
    resizeCanvas();

    /**
     * ============================================================================
     * 4. 적(Enemy) 생성 & 행동 AI (깐족 모기, 초파리 떼, 도망치는 에러창, 대왕벌 보스)
     * ============================================================================
     */
    function spawnWave() {
      const w = state.width;
      const h = state.height;
      const roll = Math.random();

      if (roll < 0.36) {
        // 1) 깐족 모기 (선글라스 착용 + 지그재그 비행)
        spawnMosquito();
      } else if (roll < 0.72) {
        // 2) 초파리 떼 (6~8마리가 뭉쳐서 비행 -> 한 방에 싹쓸이 가능!)
        const count = 6 + Math.floor(Math.random() * 3);
        const cx = 80 + Math.random() * (w - 160);
        const cy = 70 + Math.random() * (h - 160);
        const groupId = Date.now() + Math.random();

        for (let i = 0; i < count; i++) {
          const angle = (Math.PI * 2 * i) / count;
          const dist = 12 + Math.random() * 24;
          enemies.push({
            type: 'fly',
            groupId,
            x: cx + Math.cos(angle) * dist,
            y: cy + Math.sin(angle) * dist,
            vx: (Math.random() - 0.5) * 95,
            vy: (Math.random() - 0.5) * 95,
            radius: 13,
            hp: 1,
            maxHp: 1,
            points: 40,
            phase: Math.random() * Math.PI * 2,
            taunt: i === 0 ? FLY_TAUNTS[Math.floor(Math.random() * FLY_TAUNTS.length)] : '',
            tauntTimer: 2.5,
            flashTimer: 0
          });
        }
      } else {
        // 3) 야생 에러 팝업창 (닫기 [X] 누르려 하면 슥 피해버리는 킹받는 창)
        const msg = ERROR_POPUP_TEXTS[Math.floor(Math.random() * ERROR_POPUP_TEXTS.length)];
        const boxW = 148;
        const boxH = 68;
        enemies.push({
          type: 'errorPopup',
          x: 100 + Math.random() * Math.max(120, w - 200),
          y: 80 + Math.random() * Math.max(100, h - 180),
          vx: (Math.random() > 0.5 ? 1 : -1) * (55 + Math.random() * 45),
          vy: (Math.random() > 0.5 ? 1 : -1) * (40 + Math.random() * 35),
          w: boxW,
          h: boxH,
          radius: 52,
          hp: 2,
          maxHp: 2,
          points: 150,
          title: msg.title,
          body: msg.body,
          dodgeCooldown: 0,
          flashTimer: 0
        });
      }
    }

    function spawnMosquito() {
      const w = state.width;
      const h = state.height;
      const fromLeft = Math.random() > 0.5;
      enemies.push({
        type: 'mosquito',
        x: fromLeft ? -25 : w + 25,
        y: 70 + Math.random() * (h - 150),
        vx: (fromLeft ? 1 : -1) * (125 + Math.random() * 75),
        vy: (Math.random() - 0.5) * 90,
        radius: 22,
        hp: 1,
        maxHp: 1,
        points: 100,
        phase: Math.random() * Math.PI * 2,
        taunt: MOSQUITO_TAUNTS[Math.floor(Math.random() * MOSQUITO_TAUNTS.length)],
        tauntTimer: 3.2,
        flashTimer: 0
      });
    }

    function spawnBossHornet() {
      const w = state.width;
      const h = state.height;
      const hasBoss = enemies.some((e) => e.type === 'boss');
      if (hasBoss) return;

      enemies.push({
        type: 'boss',
        x: w * 0.5,
        y: h * 0.35,
        vx: 110,
        vy: 75,
        radius: 46,
        hp: 12,
        maxHp: 12,
        points: 1000,
        phase: 0,
        taunt: BOSS_TAUNTS[Math.floor(Math.random() * BOSS_TAUNTS.length)],
        tauntTimer: 4.0,
        flashTimer: 0
      });

      addFloatingText('⚠️ 왕건이 대왕벌 출현!!', w * 0.5, h * 0.22, '#fb7185', 22);
    }

    /**
     * ============================================================================
     * 5. 무기 타격 & 연쇄 감전 & 콤보/피버 처리 로직
     * ============================================================================
     */
    function performSlap(x, y) {
      if (!state.started) return;
      if (state.attackCooldown > 0) return;

      const weapon = WEAPONS[state.activeWeapon];
      state.attackCooldown = weapon.cooldown;
      state.slapAnimTimer = 0.16;
      state.slapAngle = (Math.random() - 0.5) * 0.45;

      // 무기별 사운드 & 충격파 연출
      if (weapon.id === 'newspaper') {
        audio.playSlap(false);
      } else if (weapon.id === 'slipper') {
        audio.playSlap(true);
      } else if (weapon.id === 'electric') {
        audio.playElectricZap(0);
      } else if (weapon.id === 'hammer') {
        audio.playSqueakyHammer();
      }

      shockwaves.push({
        x,
        y,
        r: 12,
        maxR: weapon.radius * 1.15,
        color: weapon.color,
        life: 0.24,
        maxLife: 0.24
      });

      // 타격 범위 내 적 탐색
      let hitTargets = [];
      for (const enemy of enemies) {
        const dist = Math.hypot(enemy.x - x, enemy.y - y);
        if (dist <= weapon.radius + enemy.radius) {
          hitTargets.push(enemy);
        }
      }

      // [전기 모기채 특수 능력] 1마리라도 맞추면 주변 170px 내 적에게 최대 4연쇄 번개 전이!
      if (weapon.id === 'electric' && hitTargets.length > 0) {
        const primary = hitTargets[0];
        let chainCount = 0;
        for (const other of enemies) {
          if (hitTargets.includes(other)) continue;
          const d = Math.hypot(other.x - primary.x, other.y - primary.y);
          if (d < 175 && chainCount < 4) {
            hitTargets.push(other);
            chainCount++;
            lightningBolts.push({
              x1: primary.x,
              y1: primary.y,
              x2: other.x,
              y2: other.y,
              life: 0.22
            });
          }
        }
        if (chainCount > 0) {
          audio.playElectricZap(chainCount);
        }
      }

      // 명중 처리
      if (hitTargets.length > 0) {
        let killedInThisSwing = 0;
        const killedGroupIds = new Set();

        // 신문지는 정중앙 정밀 타격 시 치명타(2배 데미지)
        const isCrit = weapon.id === 'newspaper' && Math.random() < 0.45;
        const dmg = isCrit ? weapon.damage * 2 : weapon.damage;

        for (const target of hitTargets) {
          target.hp -= dmg;
          target.flashTimer = 0.12;

          // 대왕 뿅망치 넉백
          if (weapon.id === 'hammer') {
            const angle = Math.atan2(target.y - y, target.x - x);
            target.vx += Math.cos(angle) * 260;
            target.vy += Math.sin(angle) * 260;
          }

          if (target.hp <= 0) {
            killedInThisSwing++;
            if (target.type === 'fly') {
              killedGroupIds.add(target.groupId);
            }
            handleEnemyDefeat(target, isCrit);
          } else {
            // 보스나 에러창 1타 피격 시 흔들림 & 킹받는 반응
            triggerScreenShake(5, 0.1);
            addFloatingText(
              target.type === 'boss' ? `아야! (-${dmg})` : '어딜 때려! ㅋ',
              target.x,
              target.y - target.radius - 8,
              '#fde047',
              15
            );
          }
        }

        // 죽은 적 배열에서 제거
        enemies = enemies.filter((e) => e.hp > 0);

        // 콤보 증가 및 멀티킬 보너스
        state.combo += killedInThisSwing > 0 ? killedInThisSwing : 1;
        state.comboTimer = 2.6;

        // 초파리 떼 전멸(싹쓸이) 체크
        for (const gid of killedGroupIds) {
          const remainingInGroup = enemies.some((e) => e.groupId === gid);
          if (!remainingInGroup && killedInThisSwing >= 4) {
            const sweepBonus = 350 * (state.isFever ? 2 : 1);
            state.score += sweepBonus;
            addFloatingText(`🌪️ 초파리 싹쓸이 쾌감! +${sweepBonus}`, x, y - 46, '#4ade80', 21);
            state.hitStopTimer = 0.045; // 45ms 짜릿한 히트스톱!
          }
        }

        // 대량 동시 처치 또는 보스 처치 시 히트스톱 & 강한 화면 진동
        if (killedInThisSwing >= 3 || weapon.id === 'hammer') {
          state.hitStopTimer = 0.04;
          triggerScreenShake(10, 0.18);
        } else {
          triggerScreenShake(5, 0.1);
        }

        addFloatingText(
          isCrit ? '💥 치명타 참교육!' : weapon.hitWord,
          x,
          y - 20,
          weapon.color,
          isCrit ? 22 : 18
        );
      } else {
        // 헛스윙 시 살짝 먼지 파티클만 생성
        spawnParticles(x, y, 5, '#94a3b8');
      }

      updateHud();
    }

    function handleEnemyDefeat(enemy, isCrit) {
      state.kills++;

      // 피버 게이지 충전
      if (!state.isFever) {
        state.feverGauge = Math.min(100, state.feverGauge + (enemy.type === 'boss' ? 100 : 9));
        if (state.feverGauge >= 100) {
          activateFeverTime();
        }
      }

      // 점수 계산 (콤보 + 피버 2배 배율)
      const comboMult = 1 + Math.min(3.0, state.combo * 0.1);
      const feverMult = state.isFever ? 2 : 1;
      const critMult = isCrit ? 1.5 : 1;
      const earned = Math.round(enemy.points * comboMult * feverMult * critMult);
      state.score += earned;

      // 벽에 납작해진 만화풍 데칼("X_X") 또는 산산조각 에러 픽셀 남기기
      if (enemy.type === 'errorPopup') {
        splatDecals.push({
          kind: 'errorShatter',
          x: enemy.x,
          y: enemy.y,
          w: enemy.w,
          h: enemy.h,
          life: 3.5,
          maxLife: 3.5
        });
        spawnParticles(enemy.x, enemy.y, 22, '#38bdf8');
        spawnParticles(enemy.x, enemy.y, 14, '#fb7185');
      } else {
        splatDecals.push({
          kind: 'bugPancake',
          x: enemy.x,
          y: enemy.y,
          r: enemy.radius * 1.15,
          angle: Math.random() * Math.PI * 2,
          life: 4.5,
          maxLife: 4.5
        });
        spawnParticles(enemy.x, enemy.y, enemy.type === 'boss' ? 32 : 12, '#fde047');
      }

      addFloatingText(`+${earned}`, enemy.x + 14, enemy.y - 10, '#ffffff', 15);

      // 왕건이 대왕벌 보스 처치 시 즉시 피버 타임 발동!
      if (enemy.type === 'boss') {
        state.hitStopTimer = 0.055;
        triggerScreenShake(16, 0.32);
        activateFeverTime();
        addFloatingText('👑 대왕벌 참교육 완료!!', enemy.x, enemy.y - 38, '#fde047', 24);
      }

      // 15킬마다 보스 등장 체크
      if (state.kills >= state.nextBossKillThreshold) {
        state.nextBossKillThreshold += 15;
        spawnBossHornet();
      }
    }

    function activateFeverTime() {
      state.isFever = true;
      state.feverTimer = 6.0;
      state.feverGauge = 100;
      arenaWrapper.classList.add('fever-mode');
      audio.playFeverFanfare();
      addFloatingText('🔥 FEVER TIME! 점수 2배 & 대량 출몰! 🔥', state.width * 0.5, state.height * 0.45, '#fde047', 24);

      // 피버 타임 기념 추가 타겟 즉시 소환
      spawnWave();
      spawnWave();
    }

    function triggerScreenShake(power, duration) {
      state.shakePower = Math.max(state.shakePower, power);
      state.shakeTimer = Math.max(state.shakeTimer, duration);
    }

    function spawnParticles(x, y, count, color) {
      for (let i = 0; i < count; i++) {
        const angle = Math.random() * Math.PI * 2;
        const speed = 60 + Math.random() * 190;
        particles.push({
          x,
          y,
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed,
          size: 3 + Math.random() * 4,
          color,
          life: 0.35 + Math.random() * 0.25,
          maxLife: 0.6
        });
      }
    }

    function addFloatingText(text, x, y, color = '#fde047', size = 18) {
      const clampedX = Math.max(85, Math.min(state.width - 85, x));
      const clampedY = Math.max(35, Math.min(state.height - 25, y));
      floatingTexts.push({
        text,
        x: clampedX,
        y: clampedY,
        vy: -48,
        color,
        size,
        life: 0.85,
        maxLife: 0.85
      });
    }

    function updateHud() {
      scoreValEl.textContent = state.score.toLocaleString();
      comboValEl.textContent = `${state.combo}x`;
      killValEl.textContent = state.kills;

      const pct = Math.round(state.feverGauge);
      feverFillEl.style.width = `${pct}%`;
      if (state.isFever) {
        feverHeaderEl.classList.add('active');
        feverTextEl.textContent = `FEVER! ${state.feverTimer.toFixed(1)}s`;
      } else {
        feverHeaderEl.classList.remove('active');
        feverTextEl.textContent = `${pct}%`;
      }
    }

    /**
     * ============================================================================
     * 6. 메인 업데이트 & 렌더링 루프 (방 배경, 말풍선, 만화풍 납작 데칼, 무기 애니메이션)
     * ============================================================================
     */
    function update(dt) {
      state.time += dt;

      // 타격감용 히트스톱(Momentary Freeze Frame) 처리
      if (state.hitStopTimer > 0) {
        state.hitStopTimer -= dt;
        return;
      }

      if (state.attackCooldown > 0) {
        state.attackCooldown = Math.max(0, state.attackCooldown - dt);
      }

      if (state.slapAnimTimer > 0) {
        state.slapAnimTimer = Math.max(0, state.slapAnimTimer - dt);
      }

      if (state.shakeTimer > 0) {
        state.shakeTimer = Math.max(0, state.shakeTimer - dt);
        if (state.shakeTimer === 0) state.shakePower = 0;
      }

      // 콤보 타이머 감소
      if (state.combo > 0) {
        state.comboTimer -= dt;
        if (state.comboTimer <= 0) {
          state.combo = 0;
          updateHud();
        }
      }

      // 피버 타임 타이머 관리
      if (state.isFever) {
        state.feverTimer -= dt;
        state.feverGauge = Math.max(0, (state.feverTimer / 6.0) * 100);
        if (state.feverTimer <= 0) {
          state.isFever = false;
          state.feverGauge = 0;
          arenaWrapper.classList.remove('fever-mode');
        }
        updateHud();
      }

      // 적 스폰 타이머
      if (state.started) {
        state.spawnTimer -= dt;
        const maxEnemies = state.isFever ? 26 : 16;
        if (state.spawnTimer <= 0 && enemies.length < maxEnemies) {
          spawnWave();
          state.spawnTimer = state.isFever ? 0.55 : 1.05;
        }
      }

      // 적 이동 및 패턴 업데이트
      const margin = 45;
      for (const e of enemies) {
        e.phase += dt * 7;
        if (e.flashTimer > 0) e.flashTimer = Math.max(0, e.flashTimer - dt);

        if (e.type === 'mosquito') {
          // 지그재그 비행
          e.x += e.vx * dt;
          e.y += (e.vy + Math.sin(e.phase * 1.4) * 95) * dt;

          // 마우스 커서 근처에 오면 킹받는 "위잉~" 소리 재생
          if (Math.hypot(e.x - state.pointerX, e.y - state.pointerY) < 95) {
            audio.playMosquitoBuzz();
          }
        } else if (e.type === 'fly') {
          // 군집 비행 + 미세 진동
          e.x += (e.vx + Math.cos(e.phase * 2.3) * 55) * dt;
          e.y += (e.vy + Math.sin(e.phase * 2.3) * 55) * dt;
        } else if (e.type === 'errorPopup') {
          // 야생 에러 팝업창: 커서가 닫기 [X] 버튼에 다가가면 슥 회피!
          if (e.dodgeCooldown > 0) e.dodgeCooldown -= dt;
          const distToCursor = Math.hypot(e.x - state.pointerX, e.y - state.pointerY);
          if (distToCursor < 78 && e.dodgeCooldown <= 0 && Math.random() < 0.14) {
            const awayAngle = Math.atan2(e.y - state.pointerY, e.x - state.pointerX);
            e.vx = Math.cos(awayAngle) * 195;
            e.vy = Math.sin(awayAngle) * 195;
            e.dodgeCooldown = 0.65;
            addFloatingText('못 닫지롱~ ㅋ', e.x, e.y - 42, '#38bdf8', 13);
          }
          e.x += e.vx * dt;
          e.y += e.vy * dt;
          // 마찰력 감속
          e.vx *= 0.992;
          e.vy *= 0.992;
        } else if (e.type === 'boss') {
          e.x += e.vx * dt;
          e.y += (e.vy + Math.sin(e.phase * 0.8) * 60) * dt;
        }

        // 화면 벽 반사 처리
        if (e.x < margin) {
          e.x = margin;
          e.vx = Math.abs(e.vx);
        } else if (e.x > state.width - margin) {
          e.x = state.width - margin;
          e.vx = -Math.abs(e.vx);
        }

        if (e.y < margin + 15) {
          e.y = margin + 15;
          e.vy = Math.abs(e.vy);
        } else if (e.y > state.height - margin) {
          e.y = state.height - margin;
          e.vy = -Math.abs(e.vy);
        }
      }

      // 벽에 붙은 납작 데칼 서서히 페이드아웃
      for (let i = splatDecals.length - 1; i >= 0; i--) {
        splatDecals[i].life -= dt;
        if (splatDecals[i].life <= 0) splatDecals.splice(i, 1);
      }

      // 충격파 링 업데이트
      for (let i = shockwaves.length - 1; i >= 0; i--) {
        const sw = shockwaves[i];
        sw.life -= dt;
        const progress = 1 - sw.life / sw.maxLife;
        sw.r = 12 + (sw.maxR - 12) * (1 - Math.pow(1 - progress, 3));
        if (sw.life <= 0) shockwaves.splice(i, 1);
      }

      // 번개 아크 업데이트
      for (let i = lightningBolts.length - 1; i >= 0; i--) {
        lightningBolts[i].life -= dt;
        if (lightningBolts[i].life <= 0) lightningBolts.splice(i, 1);
      }

      // 파티클 업데이트
      for (let i = particles.length - 1; i >= 0; i--) {
        const p = particles[i];
        p.x += p.vx * dt;
        p.y += p.vy * dt;
        p.vy += 280 * dt;
        p.life -= dt;
        if (p.life <= 0) particles.splice(i, 1);
      }

      // 플로팅 텍스트 업데이트
      for (let i = floatingTexts.length - 1; i >= 0; i--) {
        const ft = floatingTexts[i];
        ft.y += ft.vy * dt;
        ft.life -= dt;
        if (ft.life <= 0) floatingTexts.splice(i, 1);
      }
    }

    function render() {
      const w = state.width;
      const h = state.height;

      ctx.save();

      // 화면 흔들림(Screen Shake) 적용
      if (state.shakeTimer > 0) {
        const dx = (Math.random() - 0.5) * state.shakePower * 2;
        const dy = (Math.random() - 0.5) * state.shakePower * 2;
        ctx.translate(dx, dy);
      }

      // 1. 아늑한 자취방 야간 배경 + 창문 & 모니터 실루엣
      drawCozyRoomBackground(w, h);

      // 2. 벽에 납작해진 벌레 실루엣 ("X_X") & 산산조각 픽셀 데칼
      for (const dec of splatDecals) {
        const alpha = Math.min(0.85, (dec.life / dec.maxLife) * 1.1);
        ctx.save();
        ctx.globalAlpha = alpha;
        ctx.translate(dec.x, dec.y);

        if (dec.kind === 'bugPancake') {
          ctx.rotate(dec.angle);
          // 납작하게 눌린 만화풍 실루엣
          ctx.fillStyle = '#0f172a';
          ctx.beginPath();
          ctx.ellipse(0, 0, dec.r, dec.r * 0.68, 0, 0, Math.PI * 2);
          ctx.fill();

          // "X_X" 기절한 눈 표시
          ctx.strokeStyle = '#fde047';
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.moveTo(-7, -3); ctx.lineTo(-3, 2);
          ctx.moveTo(-3, -3); ctx.lineTo(-7, 2);
          ctx.moveTo(3, -3); ctx.lineTo(7, 2);
          ctx.moveTo(7, -3); ctx.lineTo(3, 2);
          ctx.stroke();
        } else {
          // 에러 팝업 깨진 픽셀 잔해
          ctx.fillStyle = '#38bdf8';
          ctx.fillRect(-24, -12, 16, 10);
          ctx.fillRect(10, 4, 18, 12);
          ctx.fillStyle = '#fb7185';
          ctx.fillRect(-8, 8, 14, 9);
        }
        ctx.restore();
      }

      // 3. 적 엔티티(모기, 초파리, 에러 팝업, 왕건이 대왕벌) 렌더링
      for (const e of enemies) {
        drawEnemy(e);
      }

      // 4. 충격파 링 렌더링
      for (const sw of shockwaves) {
        const alpha = Math.max(0, sw.life / sw.maxLife);
        ctx.save();
        ctx.globalAlpha = alpha;
        ctx.strokeStyle = sw.color;
        ctx.lineWidth = 4 * alpha;
        ctx.beginPath();
        ctx.arc(sw.x, sw.y, sw.r, 0, Math.PI * 2);
        ctx.stroke();
        ctx.restore();
      }

      // 5. 전기 모기채 연쇄 번개 아크 렌더링
      for (const bolt of lightningBolts) {
        const alpha = Math.max(0, bolt.life / 0.22);
        ctx.save();
        ctx.globalAlpha = alpha;
        ctx.strokeStyle = '#38bdf8';
        ctx.lineWidth = 3.5;
        ctx.shadowColor = '#38bdf8';
        ctx.shadowBlur = 12;

        ctx.beginPath();
        ctx.moveTo(bolt.x1, bolt.y1);
        const midX = (bolt.x1 + bolt.x2) * 0.5 + (Math.random() - 0.5) * 34;
        const midY = (bolt.y1 + bolt.y2) * 0.5 + (Math.random() - 0.5) * 34;
        ctx.lineTo(midX, midY);
        ctx.lineTo(bolt.x2, bolt.y2);
        ctx.stroke();
        ctx.restore();
      }

      // 6. 파티클 & 타격감 플로팅 텍스트
      for (const p of particles) {
        ctx.globalAlpha = Math.max(0, p.life / p.maxLife);
        ctx.fillStyle = p.color;
        ctx.fillRect(p.x - p.size * 0.5, p.y - p.size * 0.5, p.size, p.size);
      }
      ctx.globalAlpha = 1;

      ctx.textAlign = 'center';
      for (const ft of floatingTexts) {
        const alpha = Math.min(1, (ft.life / ft.maxLife) * 1.4);
        ctx.save();
        ctx.globalAlpha = alpha;
        ctx.font = `900 ${ft.size}px "Black Han Sans", "Noto Sans KR", sans-serif`;
        ctx.lineWidth = 4;
        ctx.strokeStyle = '#090b10';
        ctx.strokeText(ft.text, ft.x, ft.y);
        ctx.fillStyle = ft.color;
        ctx.fillText(ft.text, ft.x, ft.y);
        ctx.restore();
      }

      // 7. 커스텀 무기 커서 & 타격 범위 가이드 렌더링
      if (state.started && state.pointerX >= 0 && state.pointerY >= 0) {
        drawWeaponCursor(state.pointerX, state.pointerY);
      }

      ctx.restore();
    }

    function drawCozyRoomBackground(w, h) {
      // 은은한 벽지 그라데이션
      const wallGrad = ctx.createLinearGradient(0, 0, 0, h);
      wallGrad.addColorStop(0, '#1e2436');
      wallGrad.addColorStop(1, '#141824');
      ctx.fillStyle = wallGrad;
      ctx.fillRect(0, 0, w, h);

      // 밤하늘 창문 프레임
      const winW = Math.min(260, w * 0.34);
      const winH = Math.min(170, h * 0.36);
      const winX = w * 0.14;
      const winY = h * 0.13;

      ctx.fillStyle = '#0b101d';
      ctx.beginPath();
      ctx.roundRect(winX, winY, winW, winH, 10);
      ctx.fill();

      // 창문 밖 별빛
      for (const s of bgStars) {
        const sx = winX + s.x * winW;
        const sy = winY + s.y * winH;
        const alpha = 0.3 + 0.7 * Math.abs(Math.sin(state.time * 2 + s.phase));
        ctx.fillStyle = `rgba(254, 240, 138, ${alpha})`;
        ctx.beginPath();
        ctx.arc(sx, sy, s.r, 0, Math.PI * 2);
        ctx.fill();
      }

      // 창틀 십자 바
      ctx.strokeStyle = '#2d354d';
      ctx.lineWidth = 5;
      ctx.strokeRect(winX, winY, winW, winH);
      ctx.beginPath();
      ctx.moveTo(winX + winW * 0.5, winY);
      ctx.lineTo(winX + winW * 0.5, winY + winH);
      ctx.stroke();

      // 하단 책상 & 코딩 중인 듀얼 모니터 실루엣
      const deskY = h - 38;
      ctx.fillStyle = '#26201d';
      ctx.fillRect(0, deskY, w, 38);
      ctx.fillStyle = '#3b312c';
      ctx.fillRect(0, deskY, w, 4);

      // 모니터 화면 불빛
      const monW = 130;
      const monH = 76;
      const monX = w * 0.72 - monW * 0.5;
      const monY = deskY - monH - 12;

      ctx.fillStyle = '#0f172a';
      ctx.beginPath();
      ctx.roundRect(monX, monY, monW, monH, 6);
      ctx.fill();
      ctx.strokeStyle = '#334155';
      ctx.lineWidth = 3;
      ctx.stroke();

      // 모니터 안 가짜 코드 줄무늬
      ctx.fillStyle = '#38bdf8';
      ctx.fillRect(monX + 12, monY + 14, 42, 4);
      ctx.fillStyle = '#fde047';
      ctx.fillRect(monX + 20, monY + 24, 65, 4);
      ctx.fillStyle = '#fb7185';
      ctx.fillRect(monX + 20, monY + 34, 34, 4);
      ctx.fillStyle = '#4ade80';
      ctx.fillRect(monX + 12, monY + 44, 52, 4);

      // 모니터 스탠드
      ctx.fillStyle = '#334155';
      ctx.fillRect(monX + monW * 0.5 - 8, monY + monH, 16, 12);
    }

    function drawEnemy(e) {
      ctx.save();
      ctx.translate(e.x, e.y);

      const isFlashing = e.flashTimer > 0;

      if (e.type === 'mosquito') {
        // 날개 파닥임
        const wingY = Math.sin(e.phase * 4) * 6;
        ctx.fillStyle = 'rgba(226, 232, 240, 0.7)';
        ctx.beginPath();
        ctx.ellipse(-6, -10 + wingY, 10, 5, -0.4, 0, Math.PI * 2);
        ctx.ellipse(6, -10 - wingY, 10, 5, 0.4, 0, Math.PI * 2);
        ctx.fill();

        // 몸통
        ctx.fillStyle = isFlashing ? '#ffffff' : '#334155';
        ctx.beginPath();
        ctx.ellipse(0, 2, 13, 9, 0, 0, Math.PI * 2);
        ctx.fill();

        // 뾰족한 주둥이 (진행 방향)
        const dir = e.vx >= 0 ? 1 : -1;
        ctx.strokeStyle = '#fb7185';
        ctx.lineWidth = 2.5;
        ctx.beginPath();
        ctx.moveTo(dir * 12, 2);
        ctx.lineTo(dir * 24, 5);
        ctx.stroke();

        // 킹받는 선글라스
        ctx.fillStyle = '#090b10';
        ctx.fillRect(dir > 0 ? 1 : -11, -4, 10, 5);
        ctx.fillStyle = '#38bdf8';
        ctx.fillRect(dir > 0 ? 3 : -9, -3, 3, 2);

        if (e.taunt) {
          drawSpeechBubble(e.taunt, 0, -26);
        }
      } else if (e.type === 'fly') {
        // 초파리 날개 & 동글동글 몸통
        const wingOffset = Math.sin(e.phase * 5) * 3;
        ctx.fillStyle = 'rgba(255, 255, 255, 0.75)';
        ctx.beginPath();
        ctx.arc(-4, -6 + wingOffset, 4.5, 0, Math.PI * 2);
        ctx.arc(4, -6 - wingOffset, 4.5, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = isFlashing ? '#ffffff' : '#1e293b';
        ctx.beginPath();
        ctx.arc(0, 0, 7.5, 0, Math.PI * 2);
        ctx.fill();

        // 빨간 겹눈
        ctx.fillStyle = '#ef4444';
        ctx.beginPath();
        ctx.arc(-3, -1, 2.5, 0, Math.PI * 2);
        ctx.arc(3, -1, 2.5, 0, Math.PI * 2);
        ctx.fill();

        if (e.taunt) {
          drawSpeechBubble(e.taunt, 0, -20);
        }
      } else if (e.type === 'errorPopup') {
        // 클래식 레트로 Windows 에러 팝업창
        const hw = e.w * 0.5;
        const hh = e.h * 0.5;

        // 그림자
        ctx.fillStyle = 'rgba(0, 0, 0, 0.45)';
        ctx.fillRect(-hw + 4, -hh + 4, e.w, e.h);

        // 창 몸체
        ctx.fillStyle = isFlashing ? '#fde047' : '#e2e8f0';
        ctx.fillRect(-hw, -hh, e.w, e.h);
        ctx.strokeStyle = '#0f172a';
        ctx.lineWidth = 2;
        ctx.strokeRect(-hw, -hh, e.w, e.h);

        // 파란 타이틀바
        ctx.fillStyle = '#1d4ed8';
        ctx.fillRect(-hw + 2, -hh + 2, e.w - 4, 18);

        ctx.fillStyle = '#ffffff';
        ctx.font = '800 10px "Noto Sans KR", sans-serif';
        ctx.textAlign = 'left';
        ctx.fillText(e.title, -hw + 7, -hh + 14);

        // 가짜 [X] 닫기 버튼
        ctx.fillStyle = '#ef4444';
        ctx.fillRect(hw - 17, -hh + 4, 13, 13);
        ctx.fillStyle = '#ffffff';
        ctx.textAlign = 'center';
        ctx.fillText('X', hw - 10.5, -hh + 14);

        // 에러 아이콘 + 본문
        ctx.fillStyle = '#dc2626';
        ctx.beginPath();
        ctx.arc(-hw + 20, 8, 9, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = '#ffffff';
        ctx.font = '900 12px sans-serif';
        ctx.fillText('!', -hw + 20, 12);

        ctx.fillStyle = '#0f172a';
        ctx.font = '700 11px "Noto Sans KR", sans-serif';
        ctx.textAlign = 'left';
        ctx.fillText(e.body, -hw + 35, 12);
      } else if (e.type === 'boss') {
        // 왕건이 대왕벌 보스
        const wingFlap = Math.sin(e.phase * 3.5) * 10;
        ctx.fillStyle = 'rgba(255, 255, 255, 0.78)';
        ctx.beginPath();
        ctx.ellipse(-22, -26 + wingFlap, 24, 12, -0.35, 0, Math.PI * 2);
        ctx.ellipse(22, -26 - wingFlap, 24, 12, 0.35, 0, Math.PI * 2);
        ctx.fill();

        // 노랑-검정 줄무늬 거대 몸통
        ctx.fillStyle = isFlashing ? '#ffffff' : '#facc15';
        ctx.beginPath();
        ctx.ellipse(0, 4, 38, 28, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.lineWidth = 3;
        ctx.strokeStyle = '#090b10';
        ctx.stroke();

        // 줄무늬
        ctx.fillStyle = '#090b10';
        ctx.fillRect(-16, -20, 8, 48);
        ctx.fillRect(6, -20, 8, 48);

        // 화난 눈썹 & 선글라스
        ctx.fillStyle = '#ef4444';
        ctx.beginPath();
        ctx.arc(-14, -4, 6, 0, Math.PI * 2);
        ctx.arc(14, -4, 6, 0, Math.PI * 2);
        ctx.fill();

        // 보스 체력바
        const barW = 84;
        const hpRatio = Math.max(0, e.hp / e.maxHp);
        ctx.fillStyle = '#090b10';
        ctx.fillRect(-barW * 0.5, 38, barW, 8);
        ctx.fillStyle = '#fb7185';
        ctx.fillRect(-barW * 0.5 + 1, 39, (barW - 2) * hpRatio, 6);

        drawSpeechBubble(e.taunt, 0, -48);
      }

      ctx.restore();
    }

    function drawSpeechBubble(text, x, y) {
      ctx.save();
      ctx.font = '700 11px "Noto Sans KR", sans-serif';
      const padX = 8;
      const textW = ctx.measureText(text).width;
      const boxW = textW + padX * 2;
      const boxH = 22;

      ctx.fillStyle = 'rgba(255, 255, 255, 0.94)';
      ctx.beginPath();
      ctx.roundRect(x - boxW * 0.5, y - boxH, boxW, boxH, 7);
      ctx.fill();

      // 말풍선 꼬리
      ctx.beginPath();
      ctx.moveTo(x - 4, y);
      ctx.lineTo(x + 4, y);
      ctx.lineTo(x, y + 5);
      ctx.closePath();
      ctx.fill();

      ctx.fillStyle = '#0f172a';
      ctx.textAlign = 'center';
      ctx.fillText(text, x, y - 7);
      ctx.restore();
    }

    function drawWeaponCursor(x, y) {
      const weapon = WEAPONS[state.activeWeapon];
      const isSlapping = state.slapAnimTimer > 0;

      ctx.save();
      ctx.translate(x, y);

      // 타격 범위 가이드 점선 링
      ctx.strokeStyle = isSlapping ? weapon.color : 'rgba(255, 255, 255, 0.28)';
      ctx.setLineDash([5, 5]);
      ctx.lineWidth = isSlapping ? 2.5 : 1.5;
      ctx.beginPath();
      ctx.arc(0, 0, weapon.radius, 0, Math.PI * 2);
      ctx.stroke();
      ctx.setLineDash([]);

      // 내리치는 회전 애니메이션
      const swingRot = isSlapping ? -0.55 + state.slapAngle : 0.25;
      const scale = isSlapping ? 1.18 : 1.0;
      ctx.rotate(swingRot);
      ctx.scale(scale, scale);

      if (weapon.id === 'newspaper') {
        // 돌돌 만 신문지
        ctx.fillStyle = '#e2e8f0';
        ctx.strokeStyle = '#0f172a';
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.roundRect(-10, -48, 20, 62, 6);
        ctx.fill();
        ctx.stroke();

        // 신문 인쇄 라인
        ctx.fillStyle = '#64748b';
        ctx.fillRect(-6, -38, 12, 3);
        ctx.fillRect(-6, -30, 12, 3);
        ctx.fillRect(-6, -22, 8, 3);
      } else if (weapon.id === 'slipper') {
        // 국룰 삼선 슬리퍼
        ctx.fillStyle = '#1e293b';
        ctx.strokeStyle = '#60a5fa';
        ctx.lineWidth = 2.5;
        ctx.beginPath();
        ctx.roundRect(-22, -42, 44, 74, 18);
        ctx.fill();
        ctx.stroke();

        // 흰색 삼선 스트라이프
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(-20, -18, 40, 5);
        ctx.fillRect(-20, -9, 40, 5);
        ctx.fillRect(-20, 0, 40, 5);
      } else if (weapon.id === 'electric') {
        // 전기 모기채 (라켓 헤드 + 손잡이)
        ctx.fillStyle = '#0284c7';
        ctx.fillRect(-5, 16, 10, 28);

        ctx.fillStyle = 'rgba(56, 189, 248, 0.2)';
        ctx.strokeStyle = '#38bdf8';
        ctx.lineWidth = 3.5;
        ctx.beginPath();
        ctx.ellipse(0, -12, 26, 32, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();

        // 라켓 격자 그물
        ctx.strokeStyle = 'rgba(186, 230, 253, 0.65)';
        ctx.lineWidth = 1;
        ctx.beginPath();
        ctx.moveTo(-12, -38); ctx.lineTo(-12, 14);
        ctx.moveTo(0, -42); ctx.lineTo(0, 18);
        ctx.moveTo(12, -38); ctx.lineTo(12, 14);
        ctx.moveTo(-24, -12); ctx.lineTo(24, -12);
        ctx.stroke();
      } else if (weapon.id === 'hammer') {
        // 대왕 뿅망치
        ctx.fillStyle = '#fde047';
        ctx.fillRect(-5, 10, 10, 36);

        ctx.fillStyle = '#fb7185';
        ctx.strokeStyle = '#ffe4e6';
        ctx.lineWidth = 2.5;
        ctx.beginPath();
        ctx.roundRect(-34, -24, 68, 36, 10);
        ctx.fill();
        ctx.stroke();

        // 주름 장식
        ctx.fillStyle = '#fde047';
        ctx.fillRect(-26, -24, 8, 36);
        ctx.fillRect(18, -24, 8, 36);
      }

      ctx.restore();
    }

    /**
     * ============================================================================
     * 7. 입력 이벤트 바인딩 & 애니메이션 루프
     * ============================================================================
     */
    function getArenaCoords(e) {
      const rect = arenaWrapper.getBoundingClientRect();
      return {
        x: e.clientX - rect.left,
        y: e.clientY - rect.top
      };
    }

    arenaWrapper.addEventListener('pointermove', (e) => {
      const pos = getArenaCoords(e);
      state.pointerX = pos.x;
      state.pointerY = pos.y;
    });

    arenaWrapper.addEventListener('pointerleave', () => {
      state.pointerX = -200;
      state.pointerY = -200;
    });

    arenaWrapper.addEventListener('pointerdown', (e) => {
      if (!state.started) return;
      e.preventDefault();
      audio.init();
      const pos = getArenaCoords(e);
      state.pointerX = pos.x;
      state.pointerY = pos.y;
      performSlap(pos.x, pos.y);
    });

    function selectWeapon(id) {
      if (!WEAPONS[id]) return;
      state.activeWeapon = id;
      weaponCards.forEach((card) => {
        card.classList.toggle('active', card.dataset.weapon === id);
      });
    }

    weaponCards.forEach((card) => {
      card.addEventListener('click', () => selectWeapon(card.dataset.weapon));
    });

    window.addEventListener('keydown', (e) => {
      if (e.key === '1') selectWeapon('newspaper');
      else if (e.key === '2') selectWeapon('slipper');
      else if (e.key === '3') selectWeapon('electric');
      else if (e.key === '4') selectWeapon('hammer');
    });

    muteBtn.addEventListener('click', () => {
      const muted = audio.toggleMute();
      muteBtn.classList.toggle('muted', muted);
      muteBtn.textContent = muted ? '🔇 효과음 OFF' : '🔊 효과음 ON';
    });

    startBtn.addEventListener('click', () => {
      audio.init();
      state.started = true;
      startOverlay.classList.add('hidden');
      spawnWave();
      spawnWave();
    });

    let lastTimestamp = 0;
    function gameLoop(timestamp) {
      if (!lastTimestamp) lastTimestamp = timestamp;
      const dt = Math.min(0.05, (timestamp - lastTimestamp) / 1000);
      lastTimestamp = timestamp;

      update(dt);
      render();

      requestAnimationFrame(gameLoop);
    }

    window.addEventListener('load', () => {
      resizeCanvas();
      requestAnimationFrame(gameLoop);
    });
  </script>
</body>
</html>