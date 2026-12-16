<script>
  import { onMount } from 'svelte';

  /**
   * ============================================================================
   * 지옥의 카페 알바: 진상 러시 (HELL CAFE: KAREN RUSH)
   * ============================================================================
   */

  // --- 1. PROCEDURAL WEB AUDIO ENGINE ---
  class SoundEngine {
    constructor() {
      this.ctx = null;
      this.muted = false;
    }

    init() {
      if (!this.ctx) {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (AudioCtx) this.ctx = new AudioCtx();
      }
      if (this.ctx && this.ctx.state === 'suspended') {
        this.ctx.resume();
      }
    }

    toggleMute() {
      this.muted = !this.muted;
      return this.muted;
    }

    playTone(freq, endFreq, duration, type = 'sine', vol = 0.09) {
      if (this.muted) return;
      this.init();
      if (!this.ctx) return;
      try {
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, now);
        if (endFreq !== freq) {
          osc.frequency.exponentialRampToValueAtTime(Math.max(20, endFreq), now + duration);
        }
        gain.gain.setValueAtTime(vol, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + duration);
      } catch (e) {}
    }

    playNoise(duration, filterFreq = 1000, vol = 0.12) {
      if (this.muted) return;
      this.init();
      if (!this.ctx) return;
      try {
        const bufferSize = this.ctx.sampleRate * duration;
        const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < bufferSize; i++) data[i] = Math.random() * 2 - 1;

        const noise = this.ctx.createBufferSource();
        noise.buffer = buffer;

        const filter = this.ctx.createBiquadFilter();
        filter.type = 'bandpass';
        filter.frequency.setValueAtTime(filterFreq, this.ctx.currentTime);

        const gain = this.ctx.createGain();
        gain.gain.setValueAtTime(vol, this.ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + duration);

        noise.connect(filter);
        filter.connect(gain);
        gain.connect(this.ctx.destination);
        noise.start();
      } catch (e) {}
    }

    sfxClick() {
      this.playTone(540, 720, 0.05, 'triangle', 0.07);
    }
    sfxPour() {
      this.playNoise(0.08, 1300, 0.06);
    }
    sfxTrash() {
      this.playTone(260, 120, 0.1, 'sawtooth', 0.08);
    }
    sfxSuccess() {
      this.playTone(783.99, 1046.5, 0.12, 'triangle', 0.11);
      setTimeout(() => this.playTone(1046.5, 1318.5, 0.16, 'sine', 0.1), 70);
    }
    sfxError() {
      this.playTone(190, 95, 0.24, 'sawtooth', 0.16);
      setTimeout(() => this.playTone(140, 75, 0.22, 'square', 0.12), 110);
    }
    sfxBell() {
      this.playTone(1320, 1300, 0.22, 'sine', 0.11);
      setTimeout(() => this.playTone(1760, 1740, 0.26, 'sine', 0.11), 100);
    }
    sfxChange() {
      this.playTone(620, 880, 0.12, 'square', 0.09);
      setTimeout(() => this.playTone(880, 560, 0.16, 'square', 0.09), 110);
    }
    sfxCool() {
      this.playNoise(0.32, 2200, 0.12);
    }
    sfxOverheat() {
      this.playTone(440, 220, 0.25, 'sawtooth', 0.14);
      setTimeout(() => this.playTone(440, 220, 0.25, 'sawtooth', 0.14), 170);
    }
    sfxSpill() {
      this.playNoise(0.24, 520, 0.15);
    }
    sfxWipe() {
      this.playNoise(0.09, 1700, 0.08);
    }
    sfxCoupon() {
      const notes = [523.25, 659.25, 783.99, 1046.5];
      notes.forEach((n, i) => setTimeout(() => this.playTone(n, n * 1.02, 0.16, 'sine', 0.1), i * 55));
    }
  }

  const audio = new SoundEngine();

  // --- 2. LABELS & MENU POOLS ---
  const LIQUID_LABELS = { none: '액체 없음', water: '물', milk: '우유', oat: '오트밀크' };
  const ICE_LABELS = { none: '없음', light: '적게', normal: '보통', extra: '많이' };

  const NORMAL_RECIPES = [
    {
      name: '직장인 김대리',
      avatar: '🧑‍💼',
      quote: '아아 한 잔 빠르게요~',
      pay: 4500,
      order: { temp: 'ICE', shots: 2, decaf: 0, matcha: false, tea: false, liquid: 'water', ice: 'normal', syrup: 0, whip: false, straw: true }
    },
    {
      name: '추위 타는 단골',
      avatar: '🧣',
      quote: '따뜻한 아메리카노 주세요.',
      pay: 4500,
      order: { temp: 'HOT', shots: 2, decaf: 0, matcha: false, tea: false, liquid: 'water', ice: 'none', syrup: 0, whip: false, straw: true }
    },
    {
      name: '대학생 박씨',
      avatar: '🎓',
      quote: '아이스 카페라떼 하나요!',
      pay: 5200,
      order: { temp: 'ICE', shots: 2, decaf: 0, matcha: false, tea: false, liquid: 'milk', ice: 'normal', syrup: 0, whip: false, straw: true }
    },
    {
      name: '당 충전 중인 이양',
      avatar: '🧑‍💻',
      quote: '아이스 바닐라 라떼(시럽 2)요!',
      pay: 5800,
      order: { temp: 'ICE', shots: 2, decaf: 0, matcha: false, tea: false, liquid: 'milk', ice: 'normal', syrup: 2, whip: false, straw: true }
    },
    {
      name: '말차 러버',
      avatar: '🧤',
      quote: '따뜻한 말차 라떼, 시럽 1이요.',
      pay: 5900,
      order: { temp: 'HOT', shots: 0, decaf: 0, matcha: true, tea: false, liquid: 'milk', ice: 'none', syrup: 1, whip: false, straw: true }
    },
    {
      name: '식후 산책객',
      avatar: '🚶',
      quote: '시원한 홍차 얼음 많이요!',
      pay: 4800,
      order: { temp: 'ICE', shots: 0, decaf: 0, matcha: false, tea: true, liquid: 'water', ice: 'extra', syrup: 1, whip: false, straw: true }
    },
    {
      name: '휘핑 마니아',
      avatar: '🧁',
      quote: '라떼에 시럽 1, 휘핑 올려주세요!',
      pay: 6100,
      order: { temp: 'ICE', shots: 2, decaf: 0, matcha: false, tea: false, liquid: 'milk', ice: 'normal', syrup: 1, whip: true, straw: true }
    }
  ];

  const JINSANG_RECIPES = [
    {
      name: '카페인 예민 빌런',
      avatar: '🤨',
      quote: '일반1+디카페인1 반반, 시럽 딱 반 펌프요~',
      pay: 7200,
      rush: false,
      order: { temp: 'ICE', shots: 1, decaf: 1, matcha: false, tea: false, liquid: 'water', ice: 'light', syrup: 0.5, whip: false, straw: true }
    },
    {
      name: '환경부 신고러',
      avatar: '🌱',
      quote: '오트밀크 라떼! 빨대 주면 진짜 신고함!',
      pay: 7500,
      rush: true,
      order: { temp: 'ICE', shots: 2, decaf: 0, matcha: false, tea: false, liquid: 'oat', ice: 'extra', syrup: 0, whip: false, straw: false }
    },
    {
      name: '미지근한 뜨아 진상',
      avatar: '😤',
      quote: '뜨아인데 바로 마시게 얼음 적게 넣어줘요!',
      pay: 6800,
      rush: false,
      order: { temp: 'HOT', shots: 2, decaf: 0, matcha: false, tea: false, liquid: 'water', ice: 'light', syrup: 0, whip: false, straw: true }
    },
    {
      name: '수혈 급한 야근러',
      avatar: '🧟',
      quote: '잠 깨게 4샷 때려붓고 얼음 많이! 빨리!',
      pay: 8500,
      rush: true,
      order: { temp: 'ICE', shots: 4, decaf: 0, matcha: false, tea: false, liquid: 'water', ice: 'extra', syrup: 0, whip: false, straw: true }
    },
    {
      name: '인스타 풀옵션 빌런',
      avatar: '📸',
      quote: '말차+오트+시럽2+휘핑! 근데 빨대는 빼줘요!',
      pay: 8800,
      rush: false,
      order: { temp: 'ICE', shots: 0, decaf: 0, matcha: true, tea: false, liquid: 'oat', ice: 'light', syrup: 2, whip: true, straw: false }
    },
    {
      name: '얼음 빼고 가득 진상',
      avatar: '🙄',
      quote: '아이스인데 얼음 빼요! 양 적으면 민원 넣음!',
      pay: 6900,
      rush: true,
      order: { temp: 'ICE', shots: 2, decaf: 0, matcha: false, tea: false, liquid: 'water', ice: 'none', syrup: 0, whip: false, straw: true }
    },
    {
      name: '당뇨 직전 홍차왕',
      avatar: '👑',
      quote: '홍차+우유+시럽2+휘핑! 빨대도 꼭 꽂아줘요!',
      pay: 7900,
      rush: false,
      order: { temp: 'ICE', shots: 0, decaf: 0, matcha: false, tea: true, liquid: 'milk', ice: 'normal', syrup: 2, whip: true, straw: true }
    },
    {
      name: '이중주차 급발진남',
      avatar: '🚗',
      quote: '디카페인2+오트+시럽0.5+휘핑! 차 뺐다 꼈다 해요!',
      pay: 8400,
      rush: true,
      order: { temp: 'ICE', shots: 0, decaf: 2, matcha: false, tea: false, liquid: 'oat', ice: 'normal', syrup: 0.5, whip: true, straw: true }
    },
    {
      name: '샷 강박 아줌마',
      avatar: '💅',
      quote: '일반 3샷에 우유 말고 오트, 시럽 0.5, 빨대 X!',
      pay: 8200,
      rush: true,
      order: { temp: 'ICE', shots: 3, decaf: 0, matcha: false, tea: false, liquid: 'oat', ice: 'normal', syrup: 0.5, whip: false, straw: false }
    }
  ];

  // --- 3. HELPERS ---
  function emptyCup() {
    return {
      temp: '',
      shots: 0,
      decaf: 0,
      matcha: false,
      tea: false,
      liquid: 'none',
      ice: 'none',
      syrup: 0,
      whip: false,
      straw: true
    };
  }

  function cloneOrder(ord) {
    return { ...ord };
  }

  function getLiquidLabel(liq) {
    return LIQUID_LABELS[liq] || '없음';
  }

  function getIceLabel(ice) {
    return ICE_LABELS[ice] || '없음';
  }

  function getCupColor(c) {
    if (c.matcha && (c.liquid === 'milk' || c.liquid === 'oat')) return '#5e9f4d';
    if (c.matcha) return '#396f30';
    if (c.tea && (c.liquid === 'milk' || c.liquid === 'oat')) return '#be8254';
    if (c.tea) return '#b45309';
    const hasCoffee = c.shots > 0 || c.decaf > 0;
    if (hasCoffee && c.liquid === 'milk') return '#c5996e';
    if (hasCoffee && c.liquid === 'oat') return '#d4b387';
    if (hasCoffee && c.liquid === 'water') return '#341e15';
    if (hasCoffee) return '#201009';
    if (c.liquid === 'milk') return '#f8fafc';
    if (c.liquid === 'oat') return '#e7dac0';
    if (c.liquid === 'water') return 'rgba(125, 211, 252, 0.55)';
    return 'transparent';
  }

  function getCupFillPct(c) {
    if (c.liquid !== 'none') return c.temp === 'HOT' ? 78 : 82;
    if (c.shots > 0 || c.decaf > 0) return Math.min(48, 18 + (c.shots + c.decaf) * 8);
    if (c.matcha || c.tea) return 28;
    return 0;
  }

  function getMismatchReason(c, o) {
    if (!c.temp) return 'HOT / ICE 컵부터 선택하세요!';
    if (c.temp !== o.temp) return `온도 틀림! ${o.temp}로 달라고요!`;
    if (c.shots !== o.shots) return `일반 샷 틀림! (${o.shots}샷이어야 함)`;
    if (c.decaf !== o.decaf) return `디카페인 틀림! (${o.decaf}샷이어야 함)`;
    if (c.matcha !== o.matcha) return o.matcha ? '말차 파우더 빼먹었잖아!' : '말차 왜 넣었어요?!';
    if (c.tea !== o.tea) return o.tea ? '홍차 티백이 빠졌잖아!' : '홍차 왜 넣었어요?!';
    if (c.liquid !== o.liquid) return `${LIQUID_LABELS[o.liquid]} 넣으라니까요!`;
    if (c.ice !== o.ice) return `얼음 양 틀림! (${ICE_LABELS[o.ice]})`;
    if (c.syrup !== o.syrup) return `시럽 ${o.syrup}펌프라고 했죠!`;
    if (c.whip !== o.whip) return o.whip ? '휘핑크림 안 올렸잖아!' : '휘핑 빼달라고 했잖아요!';
    if (c.straw !== o.straw) return o.straw ? '빨대 꽂아줘야죠!' : '환경보호!! 빨대 빼라니까!!';
    return null;
  }

  // --- 4. GAME STATE (Svelte 5 Non-Runes Reactive State) ---
  let running = false;
  let paused = false;
  let gameOver = false;
  let won = false;
  let endReason = '';
  let difficulty = 'hell'; // 'hell' | 'nightmare'

  let timeLeft = 120;
  let maxTime = 120;
  let mental = 4;
  let maxMental = 4;
  let coupons = 3;
  let sales = 0;
  let combo = 0;
  let maxCombo = 0;
  let servedCount = 0;
  let failedCount = 0;
  let isPeakRush = false;

  let machineHeat = 0; // 0 ~ 100
  let overheatTimer = 0;
  let coolCooldown = 0;

  let spillHitsLeft = 0; // > 0 covers deck until wiped 3 times
  let spillTimer = 16;

  let spawnTimer = 2.5;
  let nextCustId = 1;
  let slots = [null, null, null];
  let slotFeedback = ['', '', ''];
  let slotFeedbackTimers = [0, 0, 0];

  let cup = emptyCup();
  let screenShake = 0;
  let muted = false;

  let toastMsg = '';
  let toastColor = 'amber';
  let toastTimer = 0;

  let rafId = null;
  let lastTs = 0;

  // --- 5. TOAST & FEEDBACK ---
  function showToast(msg, color = 'amber', dur = 2.2) {
    toastMsg = msg;
    toastColor = color;
    toastTimer = dur;
  }

  function setSlotFeedback(idx, msg) {
    slotFeedback[idx] = msg;
    slotFeedbackTimers[idx] = 1.6;
    slotFeedback = [...slotFeedback];
  }

  // --- 6. GAME START / END / PAUSE ---
  function startGame(diff) {
    audio.init();
    audio.sfxSuccess();

    difficulty = diff;
    const isNightmare = diff === 'nightmare';

    running = true;
    paused = false;
    gameOver = false;
    won = false;
    endReason = '';

    maxTime = isNightmare ? 100 : 120;
    timeLeft = maxTime;
    maxMental = isNightmare ? 3 : 4;
    mental = maxMental;
    coupons = isNightmare ? 2 : 3;
    sales = 0;
    combo = 0;
    maxCombo = 0;
    servedCount = 0;
    failedCount = 0;
    isPeakRush = false;

    machineHeat = 0;
    overheatTimer = 0;
    coolCooldown = 0;
    spillHitsLeft = 0;
    spillTimer = isNightmare ? 11 : 17;

    spawnTimer = isNightmare ? 2.6 : 3.8;
    slots = [null, null, null];
    slotFeedback = ['', '', ''];
    slotFeedbackTimers = [0, 0, 0];
    cup = emptyCup();
    screenShake = 0;

    // Immediate opening rush: 2 customers spawn right away!
    spawnCustomer(0, false);
    spawnCustomer(1, true);
    if (isNightmare) spawnCustomer(2, true);

    showToast(
      isNightmare ? '🔥 폐업직전 악몽 모드 개시! 진짜 죽을 수도 있음!' : '☕ 지옥의 점심 영업 시작! 룰 확인하고 1·2·3 제출!',
      'rose',
      2.6
    );
  }

  function returnToMenu() {
    running = false;
    gameOver = false;
    paused = false;
  }

  function togglePause() {
    if (!running || gameOver) return;
    paused = !paused;
  }

  function toggleSound() {
    muted = audio.toggleMute();
  }

  function finishGame(didWin, reason) {
    won = didWin;
    endReason = reason;
    gameOver = true;
    running = false;
    if (didWin) audio.sfxCoupon();
    else audio.sfxOverheat();
  }

  function getGrade() {
    if (!won) return 'F (해고)';
    if (servedCount >= 18 && mental === maxMental) return 'S (전설의 알바왕)';
    if (servedCount >= 14) return 'A (점장 승진 각)';
    if (servedCount >= 9) return 'B (겨우 최저임금)';
    return 'C (사장님 뒷목 잡음)';
  }

  // --- 7. CUSTOMER SPAWNER & MUTATIONS ---
  function spawnCustomer(forcedSlot = -1, forceJinsang = false) {
    const emptyIndices = slots.map((s, i) => (s === null ? i : -1)).filter((i) => i !== -1);
    if (emptyIndices.length === 0) return;

    const slotIdx = forcedSlot !== -1 && slots[forcedSlot] === null ? forcedSlot : emptyIndices[Math.floor(Math.random() * emptyIndices.length)];
    const isNightmare = difficulty === 'nightmare';

    const jinsangChance = isNightmare ? 0.85 : isPeakRush ? 0.82 : 0.56;
    const isJinsang = forceJinsang || Math.random() < jinsangChance;

    const pool = isJinsang ? JINSANG_RECIPES : NORMAL_RECIPES;
    const base = pool[Math.floor(Math.random() * pool.length)];

    const isRush = Boolean(base.rush) || (isPeakRush && Math.random() < 0.35);
    const isChanger = isJinsang && Math.random() < (isNightmare ? 0.52 : 0.36);
    const needsGreeting = Math.random() < (isNightmare ? 0.36 : 0.25);

    const basePatienceSec = isRush ? (isNightmare ? 15 : 19) : isJinsang ? (isNightmare ? 19 : 24) : isNightmare ? 22 : 27;
    const greetingMax = isNightmare ? 3.8 : 4.8;

    const cust = {
      id: nextCustId++,
      name: base.name,
      avatar: base.avatar,
      quote: base.quote,
      pay: base.pay,
      isJinsang,
      isRush,
      isChanger,
      hasChanged: false,
      needsGreeting,
      greetingTimer: greetingMax,
      greetingMax,
      order: cloneOrder(base.order),
      patience: 100,
      maxTime: basePatienceSec,
      freezeTimer: 0,
      angerShake: 0
    };

    slots[slotIdx] = cust;
    slots = [...slots];

    if (needsGreeting) {
      audio.sfxBell();
    }
  }

  function mutateCustomerOrder(c) {
    c.hasChanged = true;
    c.angerShake = 0.65;
    c.patience = Math.max(c.patience, 46); // Fair buffer so player can react!
    const o = c.order;

    let changeText = '';
    const roll = Math.random();
    if (o.straw && roll < 0.32) {
      o.straw = false;
      changeText = '빨대 빼주세요!!';
    } else if (!o.whip && o.liquid !== 'water' && roll < 0.55) {
      o.whip = true;
      changeText = '휘핑 추가요!!';
    } else if (o.liquid === 'milk' && roll < 0.72) {
      o.liquid = 'oat';
      changeText = '오트밀크로 변경!!';
    } else if (o.temp === 'ICE' && o.ice !== 'none' && roll < 0.85) {
      o.ice = 'none';
      changeText = '얼음 빼주세요!!';
    } else if (o.syrup !== 0.5) {
      o.syrup = 0.5;
      changeText = '시럽 0.5펌프로!!';
    } else {
      o.straw = !o.straw;
      changeText = o.straw ? '빨대 다시 주세요!!' : '빨대 빼주세요!!';
    }

    c.quote = `아 맞다! 취소! ${changeText}`;
    audio.sfxChange();
    showToast(`⚠️ [${c.name}] 주문 말 바꿈!! "${changeText}"`, 'amber', 2.4);
  }

  // --- 8. PLAYER ACTIONS (CUP BUILDING & SERVING) ---
  function guardDeck() {
    if (!running || paused || gameOver) return false;
    if (overheatTimer > 0) {
      showToast('🔥 머신 과열로 잠김! 잠시 대기!', 'rose', 1.2);
      audio.sfxError();
      return false;
    }
    if (spillHitsLeft > 0) {
      showToast('💦 쏟은 음료부터 3번 클릭해서 닦아!', 'sky', 1.2);
      audio.sfxError();
      return false;
    }
    return true;
  }

  function addHeat(amount) {
    machineHeat = Math.min(100, machineHeat + amount);
    if (machineHeat >= 100 && overheatTimer <= 0) {
      overheatTimer = 3.8;
      screenShake = 0.45;
      audio.sfxOverheat();
      showToast('💥 에스프레소 머신 폭발 직전! 3.8초간 과열 정지!', 'rose', 2.6);
    }
  }

  function setTemp(t) {
    if (!guardDeck()) return;
    audio.sfxClick();
    if (t === 'HOT') {
      cup = { ...cup, temp: 'HOT', ice: 'none' };
    } else {
      cup = { ...cup, temp: 'ICE', ice: cup.ice === 'none' ? 'normal' : cup.ice };
    }
  }

  function addShot() {
    if (!guardDeck()) return;
    audio.sfxPour();
    const next = cup.shots >= 4 ? 0 : cup.shots + 1;
    cup = { ...cup, shots: next };
    if (next > 0) addHeat(9);
  }

  function addDecaf() {
    if (!guardDeck()) return;
    audio.sfxPour();
    const next = cup.decaf >= 2 ? 0 : cup.decaf + 1;
    cup = { ...cup, decaf: next };
    if (next > 0) addHeat(10);
  }

  function toggleMatcha() {
    if (!guardDeck()) return;
    audio.sfxClick();
    cup = { ...cup, matcha: !cup.matcha };
  }

  function toggleTea() {
    if (!guardDeck()) return;
    audio.sfxClick();
    cup = { ...cup, tea: !cup.tea };
  }

  function setLiquid(liq) {
    if (!guardDeck()) return;
    audio.sfxPour();
    cup = { ...cup, liquid: liq };
  }

  function setIce(iceAmt) {
    if (!guardDeck()) return;
    audio.sfxClick();
    cup = { ...cup, ice: iceAmt };
  }

  function cycleSyrup() {
    if (!guardDeck()) return;
    audio.sfxClick();
    const steps = [0, 0.5, 1, 2];
    const nextIdx = (steps.indexOf(cup.syrup) + 1) % steps.length;
    cup = { ...cup, syrup: steps[nextIdx] };
  }

  function toggleWhip() {
    if (!guardDeck()) return;
    audio.sfxClick();
    cup = { ...cup, whip: !cup.whip };
  }

  function toggleStraw() {
    if (!guardDeck()) return;
    audio.sfxClick();
    cup = { ...cup, straw: !cup.straw };
  }

  function trashCup() {
    if (!running || paused || gameOver) return;
    audio.sfxTrash();
    cup = emptyCup();
    showToast('🗑️ 컵 폐기 완료! 다시 제조!', 'slate', 0.9);
  }

  function coolMachine() {
    if (!running || paused || gameOver) return;
    if (coolCooldown > 0) return;
    machineHeat = Math.max(0, machineHeat - 52);
    if (overheatTimer > 0) overheatTimer = Math.max(0, overheatTimer - 2.0);
    coolCooldown = 2.6;
    audio.sfxCool();
    showToast('❄️ 머신 급속 쿨링! 과열 해소!', 'sky', 1.2);
  }

  function wipeSpill() {
    if (!running || paused || gameOver || spillHitsLeft <= 0) return;
    audio.sfxWipe();
    spillHitsLeft -= 1;
    if (spillHitsLeft === 0) {
      showToast('✨ 바닥 닦기 완료! 제조 재개!', 'emerald', 1.1);
    }
  }

  function greetCustomer(idx) {
    if (!running || paused || gameOver) return;
    const c = slots[idx];
    if (!c || !c.needsGreeting) return;
    c.needsGreeting = false;
    c.patience = Math.min(100, c.patience + 12);
    audio.sfxClick();
    setSlotFeedback(idx, '네~! 주문 확인! (+12% 인내심)');
    slots = [...slots];
  }

  function useCoupon() {
    if (!running || paused || gameOver) return;
    if (coupons <= 0) {
      showToast('🎟️ 서비스 쿠폰 다 떨어짐!', 'rose', 1.2);
      audio.sfxError();
      return;
    }

    let targetIdx = -1;
    let lowest = 999;
    slots.forEach((c, i) => {
      if (c && c.patience < lowest) {
        lowest = c.patience;
        targetIdx = i;
      }
    });

    if (targetIdx === -1) return;

    coupons -= 1;
    const c = slots[targetIdx];
    c.patience = 100;
    c.freezeTimer = 4.2;
    c.needsGreeting = false;
    audio.sfxCoupon();
    setSlotFeedback(targetIdx, '🎁 쿠폰 진정! 4초 정지!');
    showToast(`🎟️ [${c.name}]에게 서비스 쿠폰 지급! (남은 쿠폰: ${coupons}장)`, 'emerald', 1.8);
    slots = [...slots];
  }

  function serveSlot(idx) {
    if (!running || paused || gameOver) return;
    const c = slots[idx];
    if (!c) return;

    if (c.needsGreeting) {
      audio.sfxError();
      setSlotFeedback(idx, '📢 인사 팝업부터 눌러야지!!');
      showToast('📢 예의 강요 진상! 빨간 대답 버튼부터 누르고 줘!', 'rose', 1.6);
      return;
    }

    const mismatch = getMismatchReason(cup, c.order);
    if (mismatch) {
      // Wrong drink penalty!
      mental -= 1;
      combo = 0;
      failedCount += 1;
      screenShake = 0.55;
      audio.sfxError();
      setSlotFeedback(idx, `❌ ${mismatch}`);
      showToast(`💥 오제조!! "${mismatch}" (멘탈 -1)`, 'rose', 2.4);
      cup = emptyCup();

      if (mental <= 0) {
        finishGame(false, `잘못된 음료 제출로 멘탈이 박살 났습니다! ("${mismatch}")`);
      }
      return;
    }

    // Perfect Drink Served!
    combo += 1;
    if (combo > maxCombo) maxCombo = combo;
    servedCount += 1;

    const tip = Math.round((c.patience / 100) * 1500) + (combo - 1) * 300;
    const earned = c.pay + tip;
    sales += earned;

    addHeat(14);
    audio.sfxSuccess();
    setSlotFeedback(idx, `✅ 완벽! +${earned.toLocaleString()}원 (${combo}콤보)`);
    slots[idx] = null;
    slots = [...slots];
    cup = emptyCup();
  }

  // --- 9. 60FPS SIMULATION LOOP ---
  function update(dt) {
    if (toastTimer > 0) {
      toastTimer = Math.max(0, toastTimer - dt);
      if (toastTimer === 0) toastMsg = '';
    }
    if (screenShake > 0) screenShake = Math.max(0, screenShake - dt * 1.8);

    for (let i = 0; i < 3; i++) {
      if (slotFeedbackTimers[i] > 0) {
        slotFeedbackTimers[i] = Math.max(0, slotFeedbackTimers[i] - dt);
        if (slotFeedbackTimers[i] === 0) {
          slotFeedback[i] = '';
          slotFeedback = [...slotFeedback];
        }
      }
    }

    if (!running || paused || gameOver) return;

    const isNightmare = difficulty === 'nightmare';

    // 1. Shift Clock & Peak Rush Transition
    timeLeft = Math.max(0, timeLeft - dt);
    if (!isPeakRush && timeLeft <= maxTime * 0.5) {
      isPeakRush = true;
      audio.sfxChange();
      showToast('🔥🔥 점심 피크 러시 돌입!! 진상 비율 85% 폭증!!', 'rose', 2.8);
    }
    if (timeLeft <= 0) {
      finishGame(true, '지옥의 점심 피크를 버텨내고 무사히 퇴근했습니다!');
      return;
    }

    // 2. Machine Heat & Cool Cooldown
    if (overheatTimer > 0) {
      overheatTimer = Math.max(0, overheatTimer - dt);
      if (overheatTimer === 0) {
        machineHeat = 45;
        showToast('⚡ 머신 재가동! 쿨링 챙겨!', 'sky', 1.4);
      }
    } else {
      machineHeat = Math.max(0, machineHeat - 4.5 * dt);
    }
    if (coolCooldown > 0) coolCooldown = Math.max(0, coolCooldown - dt);

    // 3. Floor Spill Random Hazard
    if (spillHitsLeft === 0) {
      spillTimer -= dt;
      if (spillTimer <= 0) {
        spillHitsLeft = 3;
        spillTimer = isNightmare ? 12 + Math.random() * 6 : 18 + Math.random() * 7;
        audio.sfxSpill();
        showToast('💦 앗! 우유 엎질러짐! 웅덩이를 3번 클릭해서 닦아!', 'sky', 2.4);
      }
    }

    // 4. Customer Spawning
    spawnTimer -= dt;
    if (spawnTimer <= 0) {
      spawnCustomer();
      const baseGap = isNightmare ? (isPeakRush ? 2.5 : 3.9) : isPeakRush ? 3.3 : 5.2;
      spawnTimer = baseGap + Math.random() * 1.4;
    }

    // 5. Update Customers (Patience, Greeting Timer, Order Changer)
    let changedSlots = false;
    for (let i = 0; i < 3; i++) {
      const c = slots[i];
      if (!c) continue;

      if (c.angerShake > 0) {
        c.angerShake = Math.max(0, c.angerShake - dt);
        changedSlots = true;
      }

      if (c.freezeTimer > 0) {
        c.freezeTimer = Math.max(0, c.freezeTimer - dt);
        changedSlots = true;
        continue;
      }

      // Greeting countdown
      if (c.needsGreeting) {
        c.greetingTimer -= dt;
        changedSlots = true;
        if (c.greetingTimer <= 0) {
          mental -= 1;
          combo = 0;
          failedCount += 1;
          screenShake = 0.6;
          audio.sfxError();
          setSlotFeedback(i, '😡 인사도 안 하네! 본사 민원!');
          showToast(`💥 [${c.name}] 인사 불발 폭발! (멘탈 -1)`, 'rose', 2.3);
          slots[i] = null;
          if (mental <= 0) {
            slots = [...slots];
            finishGame(false, '알바 태도 불량 민원 폭주로 즉시 해고되었습니다!');
            return;
          }
          continue;
        }
      }

      // Patience drain
      const drainMult = (isPeakRush ? 1.28 : 1.0) * (c.isRush ? 1.25 : 1.0);
      c.patience -= (100 / c.maxTime) * drainMult * dt;
      changedSlots = true;

      // Order mutation trigger!
      if (c.isChanger && !c.hasChanged && c.patience < 65) {
        mutateCustomerOrder(c);
      }

      // Out of patience -> Rage quit!
      if (c.patience <= 0) {
        mental -= 1;
        combo = 0;
        failedCount += 1;
        screenShake = 0.6;
        audio.sfxError();
        setSlotFeedback(i, '⭐ 별점 1점 테러!!');
        showToast(`💥 [${c.name}] 인내심 폭발! 별점 1점 테러! (멘탈 -1)`, 'rose', 2.3);
        slots[i] = null;
        if (mental <= 0) {
          slots = [...slots];
          finishGame(false, '연속 별점 1점 컴플레인으로 매장이 터져 해고되었습니다!');
          return;
        }
      }
    }

    if (changedSlots) {
      slots = [...slots];
    }
  }

  function loop(ts) {
    if (!lastTs) lastTs = ts;
    const dt = Math.min(0.05, (ts - lastTs) / 1000);
    lastTs = ts;

    update(dt);
    rafId = requestAnimationFrame(loop);
  }

  function handleKeydown(e) {
    if (!running || gameOver) return;
    if (e.code === 'Space' || e.code === 'KeyP') {
      e.preventDefault();
      togglePause();
      return;
    }
    if (paused) return;

    if (e.code === 'Digit1') serveSlot(0);
    else if (e.code === 'Digit2') serveSlot(1);
    else if (e.code === 'Digit3') serveSlot(2);
    else if (e.code === 'KeyQ') useCoupon();
    else if (e.code === 'KeyE') coolMachine();
    else if (e.code === 'KeyR') trashCup();
  }

  onMount(() => {
    window.addEventListener('keydown', handleKeydown);
    rafId = requestAnimationFrame(loop);

    return () => {
      cancelAnimationFrame(rafId);
      window.removeEventListener('keydown', handleKeydown);
    };
  });
</script>

<div class="flex flex-col h-screen w-screen overflow-hidden bg-stone-950 text-stone-100 select-none {screenShake > 0 ? 'shake-screen' : ''}">
  <!-- TOP STATUS BAR -->
  <header class="z-20 shrink-0 px-3 py-2 sm:px-5 bg-stone-900/95 border-b border-stone-700/80 flex flex-wrap items-center justify-between gap-2">
    <div class="flex items-center gap-2 sm:gap-3">
      <div class="flex items-center gap-1.5 bg-stone-950 px-3 py-1 rounded-lg border {isPeakRush ? 'border-rose-500 peak-glow' : 'border-amber-500/40'}">
        <span class="text-xs text-stone-400">{isPeakRush ? '🔥 피크타임' : '퇴근까지'}</span>
        <span class="font-display font-black text-base {timeLeft < 25 ? 'text-rose-400 animate-pulse' : 'text-amber-300'}">{timeLeft.toFixed(1)}s</span>
      </div>

      <div class="flex items-center gap-1.5 bg-stone-950 px-3 py-1 rounded-lg border border-rose-500/35">
        <span class="text-xs text-stone-400">멘탈</span>
        <span class="text-sm tracking-wider">
          {#each Array(maxMental) as _, i}
            {i < mental ? '🧠' : '💀'}
          {/each}
        </span>
      </div>

      <div class="hidden sm:flex items-center gap-1.5 bg-stone-950 px-3 py-1 rounded-lg border border-emerald-500/35">
        <span class="text-xs text-stone-400">매출</span>
        <span class="font-display font-bold text-sm text-emerald-300">{sales.toLocaleString()}원</span>
      </div>

      {#if combo >= 2}
        <div class="px-2 py-0.5 rounded-full bg-amber-500/20 border border-amber-400 text-amber-300 font-black text-xs animate-bounce">
          {combo} 콤보!
        </div>
      {/if}
    </div>

    <div class="flex items-center gap-1.5">
      <span class="hidden md:inline-block text-xs text-stone-400 mr-1">서빙 <b class="text-stone-100">{servedCount}잔</b></span>
      <button onclick={togglePause} class="px-2.5 py-1 rounded-lg bg-stone-800 hover:bg-stone-700 border border-stone-600 text-xs font-bold">
        {paused ? '▶' : '⏸'}
      </button>
      <button onclick={toggleSound} class="px-2.5 py-1 rounded-lg bg-stone-800 hover:bg-stone-700 border border-stone-600 text-xs font-bold">
        {muted ? '🔇' : '🔊'}
      </button>
    </div>
  </header>

  <!-- TOAST BANNER -->
  {#if toastMsg}
    <div class="pointer-events-none fixed top-14 left-1/2 -translate-x-1/2 z-40 px-5 py-2 rounded-full font-black text-xs sm:text-sm shadow-2xl border whitespace-nowrap toast-pop
      {toastColor === 'rose' ? 'bg-rose-950/95 border-rose-400 text-rose-200' : ''}
      {toastColor === 'amber' ? 'bg-amber-950/95 border-amber-400 text-amber-200' : ''}
      {toastColor === 'sky' ? 'bg-sky-950/95 border-sky-400 text-sky-200' : ''}
      {toastColor === 'emerald' ? 'bg-emerald-950/95 border-emerald-400 text-emerald-200' : ''}
      {toastColor === 'slate' ? 'bg-stone-900/95 border-stone-500 text-stone-200' : ''}">
      {toastMsg}
    </div>
  {/if}

  <!-- MAIN CUSTOMER COUNTER (3 SLOTS) -->
  <main class="relative flex-1 min-h-0 p-2 sm:p-4 bg-[radial-gradient(ellipse_at_top,_#29211d,_#14110f)] flex flex-col justify-center overflow-hidden">
    <div class="max-w-6xl w-full mx-auto grid grid-cols-3 gap-2 sm:gap-4 h-full max-h-[340px]">
      {#each slots as c, idx}
        <div class="relative rounded-2xl border p-2.5 sm:p-3 flex flex-col justify-between transition-all overflow-hidden
          {c ? (c.hasChanged ? 'bg-amber-950/50 border-amber-400 ring-2 ring-amber-400/50' : c.isJinsang ? 'bg-rose-950/35 border-rose-500/60' : 'bg-stone-900/90 border-stone-600/80') : 'bg-stone-900/40 border-dashed border-stone-700/60'}
          {c && c.angerShake > 0 ? 'shake-card' : ''}">

          {#if c}
            <!-- Patience Bar & Tags -->
            <div class="space-y-1.5">
              <div class="flex items-center justify-between gap-1 text-[10px] sm:text-xs font-bold">
                <div class="flex items-center gap-1 min-w-0">
                  <span class="px-1.5 py-0.5 rounded bg-stone-800 text-amber-300 font-mono">[{idx + 1}]</span>
                  <span class="text-lg sm:text-xl leading-none">{c.avatar}</span>
                  <span class="truncate text-stone-100">{c.name}</span>
                </div>
                <div class="flex items-center gap-1 shrink-0">
                  {#if c.isRush}
                    <span class="px-1.5 py-0.5 rounded bg-rose-600/30 border border-rose-400/60 text-rose-200 text-[9px] sm:text-[10px]">⚡급발진</span>
                  {/if}
                  {#if c.hasChanged}
                    <span class="px-1.5 py-0.5 rounded bg-amber-500/30 border border-amber-300 text-amber-200 text-[9px] sm:text-[10px] animate-pulse">말바꿈!</span>
                  {/if}
                  {#if c.freezeTimer > 0}
                    <span class="px-1.5 py-0.5 rounded bg-pink-500/30 border border-pink-300 text-pink-200 text-[9px] sm:text-[10px]">쿠폰중</span>
                  {/if}
                </div>
              </div>

              <!-- Patience Progress Bar -->
              <div class="w-full h-2.5 bg-stone-950 rounded-full overflow-hidden border border-stone-700">
                <div
                  class="h-full transition-all duration-75
                    {c.freezeTimer > 0 ? 'bg-pink-400' : c.patience < 30 ? 'bg-rose-500 animate-pulse' : c.patience < 60 ? 'bg-amber-400' : 'bg-emerald-400'}"
                  style="width: {Math.max(0, Math.min(100, c.patience))}%"
                ></div>
              </div>

              <!-- Speech Quote -->
              <div class="text-[11px] sm:text-xs font-semibold leading-tight px-2 py-1 rounded-lg bg-stone-950/75 border border-stone-800 {c.hasChanged ? 'text-amber-300' : c.isJinsang ? 'text-rose-200' : 'text-stone-200'}">
                "{c.quote}"
              </div>

              <!-- Exact Recipe Checklist Pills -->
              <div class="flex flex-wrap gap-1 pt-0.5">
                <span class="px-1.5 py-0.5 rounded font-black text-[10px] sm:text-[11px] {c.order.temp === 'HOT' ? 'bg-rose-600/80 text-white' : 'bg-sky-600/80 text-white'}">
                  {c.order.temp}
                </span>

                {#if c.order.shots > 0}
                  <span class="px-1.5 py-0.5 rounded bg-amber-900/90 border border-amber-500/50 text-amber-200 font-bold text-[10px] sm:text-[11px]">
                    일반 {c.order.shots}샷
                  </span>
                {/if}
                {#if c.order.decaf > 0}
                  <span class="px-1.5 py-0.5 rounded bg-emerald-900/90 border border-emerald-500/50 text-emerald-200 font-bold text-[10px] sm:text-[11px]">
                    디카페인 {c.order.decaf}샷
                  </span>
                {/if}
                {#if c.order.matcha}
                  <span class="px-1.5 py-0.5 rounded bg-lime-900/90 border border-lime-500/50 text-lime-200 font-bold text-[10px] sm:text-[11px]">
                    말차
                  </span>
                {/if}
                {#if c.order.tea}
                  <span class="px-1.5 py-0.5 rounded bg-orange-900/90 border border-orange-500/50 text-orange-200 font-bold text-[10px] sm:text-[11px]">
                    홍차
                  </span>
                {/if}

                <span class="px-1.5 py-0.5 rounded bg-stone-800 border border-stone-600 text-stone-100 font-bold text-[10px] sm:text-[11px]">
                  {getLiquidLabel(c.order.liquid)}
                </span>

                <span class="px-1.5 py-0.5 rounded bg-cyan-950/90 border border-cyan-500/40 text-cyan-200 font-bold text-[10px] sm:text-[11px]">
                  얼음 {getIceLabel(c.order.ice)}
                </span>

                {#if c.order.syrup > 0}
                  <span class="px-1.5 py-0.5 rounded bg-yellow-900/90 border border-yellow-400/60 text-yellow-200 font-black text-[10px] sm:text-[11px]">
                    시럽 {c.order.syrup}
                  </span>
                {/if}

                {#if c.order.whip}
                  <span class="px-1.5 py-0.5 rounded bg-fuchsia-900/90 border border-fuchsia-400/60 text-fuchsia-200 font-black text-[10px] sm:text-[11px]">
                    휘핑 O
                  </span>
                {/if}

                {#if !c.order.straw}
                  <span class="px-1.5 py-0.5 rounded bg-rose-600 text-white font-black text-[10px] sm:text-[11px] animate-pulse">
                    🚫 빨대 X
                  </span>
                {/if}
              </div>
            </div>

            <!-- Serve Button -->
            <button
              onclick={() => serveSlot(idx)}
              class="mt-2 w-full py-2 sm:py-2.5 rounded-xl font-black text-xs sm:text-sm bg-gradient-to-r from-amber-500 to-orange-500 hover:from-amber-400 hover:to-orange-400 text-stone-950 shadow-md active:scale-95 transition-transform"
            >
              [{idx + 1}] 음료 제출하기 ({c.pay.toLocaleString()}원)
            </button>

            <!-- Greeting Demand Trap Overlay (Sibling div, not nested inside button) -->
            {#if c.needsGreeting}
              <div class="absolute inset-0 bg-rose-950/90 backdrop-blur-[2px] flex flex-col items-center justify-center p-3 text-center z-10 border-2 border-rose-400 rounded-2xl">
                <div class="text-2xl animate-bounce mb-1">📢</div>
                <div class="text-xs sm:text-sm font-black text-rose-200 mb-1">"저기요! 주문 들었어요?!"</div>
                <div class="text-[11px] font-mono text-amber-300 mb-2">남은 시간: {c.greetingTimer.toFixed(1)}s</div>
                <button
                  onclick={() => greetCustomer(idx)}
                  class="px-4 py-2 rounded-xl bg-rose-500 hover:bg-rose-400 text-white font-black text-xs sm:text-sm shadow-lg animate-pulse active:scale-95"
                >
                  네~! 주문 받았습니다!
                </button>
              </div>
            {/if}
          {:else}
            <div class="h-full flex flex-col items-center justify-center text-stone-600 gap-1">
              <span class="text-2xl opacity-50">🛎️</span>
              <span class="text-xs font-bold">손님 대기중...</span>
              {#if slotFeedback[idx]}
                <span class="mt-2 px-2 py-1 rounded bg-stone-900 border border-stone-700 text-[11px] font-bold text-amber-300 text-center">
                  {slotFeedback[idx]}
                </span>
              {/if}
            </div>
          {/if}

          <!-- Transient Feedback Badge for active slot -->
          {#if c && slotFeedback[idx]}
            <div class="pointer-events-none absolute top-11 left-1/2 -translate-x-1/2 z-20 px-2.5 py-1 rounded-full bg-stone-950/95 border border-amber-400 text-[11px] font-black text-amber-300 whitespace-nowrap shadow-lg">
              {slotFeedback[idx]}
            </div>
          {/if}
        </div>
      {/each}
    </div>

    <!-- Pause Overlay -->
    {#if paused}
      <div class="absolute inset-0 bg-stone-950/75 backdrop-blur-sm z-30 flex items-center justify-center">
        <div class="bg-stone-900 border border-stone-600 rounded-2xl p-6 text-center shadow-2xl">
          <h2 class="text-2xl font-black mb-2">잠깐 숨 고르기</h2>
          <p class="text-xs text-stone-400 mb-4">화장실 갔다 와도 진상은 기다려주지 않지만 지금은 멈췄어.</p>
          <button onclick={togglePause} class="px-6 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-stone-950 font-black text-sm">
            알바 복귀하기
          </button>
        </div>
      </div>
    {/if}

    <!-- START OVERLAY -->
    {#if !running && !gameOver}
      <div class="fixed inset-0 bg-stone-950/92 backdrop-blur-md z-50 flex items-center justify-center p-4">
        <div class="max-w-xl w-full bg-stone-900 rounded-3xl p-6 sm:p-7 border border-amber-500/40 shadow-2xl text-center">
          <div class="inline-block px-3 py-1 rounded-full bg-rose-500/15 border border-rose-400/50 text-rose-300 text-xs font-bold tracking-widest mb-2">
            EXTREME PART-TIME SIMULATOR
          </div>
          <h1 class="text-3xl sm:text-4xl font-black text-transparent bg-clip-text bg-gradient-to-r from-amber-300 via-orange-400 to-rose-400 mb-1">
            지옥의 카페 알바
          </h1>
          <p class="font-display text-xs text-stone-400 tracking-widest mb-4">HELL CAFE: KAREN RUSH</p>

          <div class="bg-stone-950/90 rounded-2xl p-3.5 text-left text-xs text-stone-300 space-y-1.5 mb-5 border border-stone-800 leading-relaxed">
            <div><b class="text-amber-300">1. 제조 & 제출:</b> 아래 버튼으로 <b>온도 → 원액/샷 → 액체 → 얼음 → 옵션</b> 맞추고 손님 카드(<code>1·2·3</code>)로 제출!</div>
            <div><b class="text-rose-300">2. 진상 주의:</b> 갑자기 <b>말 바꾸기</b>, <b>빨대 빼기</b>, <b>시럽 0.5</b>, <b>인사 강요 팝업</b> 폭탄이 쏟아집니다.</div>
            <div><b class="text-sky-300">3. 돌발 방해:</b> <b>머신 과열(<code>E</code>)</b>은 쿨링으로 식히고, <b>바닥 쏟음</b>은 3번 클릭해서 닦으세요!</div>
            <div><b class="text-pink-300">4. 치트키(<code>Q</code>):</b> 서비스 쿠폰은 가장 화난 손님을 100%로 진정 + 4초 멈춥니다.</div>
          </div>

          <div class="grid grid-cols-2 gap-3">
            <button onclick={() => startGame('hell')} class="py-3.5 px-4 rounded-2xl bg-gradient-to-br from-amber-500 to-orange-600 hover:from-amber-400 hover:to-orange-500 text-stone-950 font-black text-sm sm:text-base shadow-lg active:scale-95 transition-transform">
              지옥 모드 (120초)
              <span class="block text-[11px] font-semibold text-stone-950/80 mt-0.5">멘탈 4 · 쿠폰 3장</span>
            </button>
            <button onclick={() => startGame('nightmare')} class="py-3.5 px-4 rounded-2xl bg-gradient-to-br from-rose-600 to-purple-700 hover:from-rose-500 hover:to-purple-600 text-white font-black text-sm sm:text-base shadow-lg active:scale-95 transition-transform">
              악몽 모드 (100초)
              <span class="block text-[11px] font-semibold text-rose-100/90 mt-0.5">멘탈 3 · 진상 85% 폭주</span>
            </button>
          </div>
        </div>
      </div>
    {/if}

    <!-- GAME OVER / CLEAR MODAL -->
    {#if gameOver}
      <div class="fixed inset-0 bg-stone-950/92 backdrop-blur-md z-50 flex items-center justify-center p-4">
        <div class="max-w-md w-full bg-stone-900 rounded-3xl p-6 sm:p-7 border border-stone-700 shadow-2xl text-center">
          <div class="inline-block px-3 py-1 rounded-full text-xs font-bold mb-2 {won ? 'bg-emerald-500/20 text-emerald-300 border border-emerald-400/40' : 'bg-rose-500/20 text-rose-300 border border-rose-400/40'}">
            {won ? 'SHIFT COMPLETE' : 'FIRED'}
          </div>
          <h2 class="text-3xl font-black mb-2 {won ? 'text-emerald-300' : 'text-rose-400'}">
            {won ? '기적의 퇴근 성공!' : '당일 해고되었습니다...'}
          </h2>
          <p class="text-xs sm:text-sm text-stone-300 mb-5">{endReason}</p>

          <div class="grid grid-cols-3 gap-2 bg-stone-950 p-3.5 rounded-2xl border border-stone-800 mb-5 text-center">
            <div>
              <div class="text-[10px] text-stone-400">총 매출</div>
              <div class="font-display font-bold text-sm text-emerald-300 mt-0.5">{sales.toLocaleString()}원</div>
            </div>
            <div class="border-x border-stone-800">
              <div class="text-[10px] text-stone-400">서빙 / 실패</div>
              <div class="font-display font-bold text-sm text-amber-300 mt-0.5">{servedCount} / {failedCount}</div>
            </div>
            <div>
              <div class="text-[10px] text-stone-400">평가 등급</div>
              <div class="font-bold text-xs text-cyan-300 mt-1">{getGrade()}</div>
            </div>
          </div>

          <button onclick={returnToMenu} class="w-full py-3.5 rounded-2xl bg-gradient-to-r from-amber-500 to-rose-500 hover:from-amber-400 hover:to-rose-400 text-white font-black text-base shadow-lg">
            다시 출근하기
          </button>
        </div>
      </div>
    {/if}
  </main>

  <!-- BOTTOM BARISTA WORKSTATION -->
  <footer class="relative shrink-0 bg-stone-900 border-t-2 border-stone-700 p-2.5 sm:p-3 z-20">
    <div class="max-w-6xl mx-auto grid grid-cols-12 gap-2.5 items-stretch">
      
      <!-- LIVE CUP PREVIEW (Cols 1-2) -->
      <div class="col-span-4 md:col-span-2 bg-stone-950 rounded-2xl border border-stone-700 p-2 flex flex-col items-center justify-between">
        <div class="text-[10px] font-bold text-stone-400">내 컵 상태</div>

        <!-- Visual Cup Graphic -->
        <div class="relative w-16 h-20 flex items-end justify-center my-1">
          <!-- HOT Steam -->
          {#if cup.temp === 'HOT'}
            <div class="absolute -top-3 left-4 text-xs opacity-80 steam-anim">~</div>
            <div class="absolute -top-4 left-8 text-xs opacity-70 steam-anim" style="animation-delay: 0.4s">~</div>
          {/if}

          <!-- Straw -->
          {#if cup.straw}
            <div class="absolute -top-2 right-4 w-1.5 h-16 bg-emerald-400 rounded-full rotate-12 z-10 border border-stone-900"></div>
          {/if}

          <!-- Whip Cream Dome -->
          {#if cup.whip}
            <div class="absolute top-2 w-12 h-5 bg-white rounded-t-full z-20 shadow-inner border border-stone-200"></div>
          {/if}

          <!-- Cup Body -->
          <div class="relative w-14 h-16 rounded-b-xl rounded-t-sm border-2 {cup.temp === 'HOT' ? 'border-rose-400/90' : cup.temp === 'ICE' ? 'border-sky-400/90' : 'border-stone-600'} bg-stone-900/60 overflow-hidden z-10 flex items-end">
            <!-- Liquid Layer -->
            <div
              class="w-full transition-all duration-150 relative"
              style="height: {getCupFillPct(cup)}%; background: {getCupColor(cup)};"
            >
              <!-- Ice Cubes -->
              {#if cup.ice !== 'none'}
                {@const iceCount = cup.ice === 'extra' ? 6 : cup.ice === 'normal' ? 4 : 2}
                {#each Array(iceCount) as _, k}
                  <div
                    class="absolute w-2.5 h-2.5 bg-white/75 border border-sky-200 rounded-[2px] ice-bob"
                    style="top: {4 + (k % 2) * 10}px; left: {6 + (k * 9) % 34}px; animation-delay: {k * 0.2}s;"
                  ></div>
                {/each}
              {/if}
            </div>
          </div>
        </div>

        <!-- Text Summary of Cup -->
        <div class="text-[9px] sm:text-[10px] text-center font-bold text-stone-300 leading-tight">
          <div class="{cup.temp === 'HOT' ? 'text-rose-300' : cup.temp === 'ICE' ? 'text-sky-300' : 'text-stone-500'}">
            {cup.temp || '컵 미선택'} · {getLiquidLabel(cup.liquid)}
          </div>
          <div class="text-amber-300">
            {#if cup.shots > 0}일반{cup.shots} {/if}
            {#if cup.decaf > 0}디카{cup.decaf} {/if}
            {#if cup.matcha}말차 {/if}
            {#if cup.tea}홍차 {/if}
            {#if cup.shots === 0 && cup.decaf === 0 && !cup.matcha && !cup.tea}원액없음{/if}
          </div>
          <div class="text-stone-400">
            얼음:{getIceLabel(cup.ice)} · 시럽:{cup.syrup} · {cup.straw ? '빨대O' : '빨대X'}
          </div>
        </div>
      </div>

      <!-- INGREDIENT BUTTON DECK (Cols 3-9) -->
      <div class="col-span-8 md:col-span-8 flex flex-col justify-between gap-1.5">
        <!-- Row 1: Temp & Bases -->
        <div class="grid grid-cols-6 gap-1.5">
          <button onclick={() => setTemp('HOT')} class="deck-btn py-2 rounded-xl font-black text-xs {cup.temp === 'HOT' ? 'bg-rose-600 text-white ring-2 ring-rose-300' : 'bg-stone-800 hover:bg-stone-700 text-rose-200 border border-stone-600'}">
            🔥 HOT
          </button>
          <button onclick={() => setTemp('ICE')} class="deck-btn py-2 rounded-xl font-black text-xs {cup.temp === 'ICE' ? 'bg-sky-600 text-white ring-2 ring-sky-300' : 'bg-stone-800 hover:bg-stone-700 text-sky-200 border border-stone-600'}">
            🧊 ICE
          </button>
          <button onclick={addShot} class="deck-btn py-2 rounded-xl font-bold text-xs {cup.shots > 0 ? 'bg-amber-700 text-white ring-2 ring-amber-400' : 'bg-stone-800 hover:bg-stone-700 text-amber-200 border border-stone-600'}">
            ☕ 일반샷 ({cup.shots})
          </button>
          <button onclick={addDecaf} class="deck-btn py-2 rounded-xl font-bold text-xs {cup.decaf > 0 ? 'bg-emerald-700 text-white ring-2 ring-emerald-400' : 'bg-stone-800 hover:bg-stone-700 text-emerald-200 border border-stone-600'}">
            🌿 디카 ({cup.decaf})
          </button>
          <button onclick={toggleMatcha} class="deck-btn py-2 rounded-xl font-bold text-xs {cup.matcha ? 'bg-lime-700 text-white ring-2 ring-lime-400' : 'bg-stone-800 hover:bg-stone-700 text-lime-200 border border-stone-600'}">
            🍵 말차 {cup.matcha ? 'O' : ''}
          </button>
          <button onclick={toggleTea} class="deck-btn py-2 rounded-xl font-bold text-xs {cup.tea ? 'bg-orange-700 text-white ring-2 ring-orange-400' : 'bg-stone-800 hover:bg-stone-700 text-orange-200 border border-stone-600'}">
            🍂 홍차 {cup.tea ? 'O' : ''}
          </button>
        </div>

        <!-- Row 2: Liquids & Ice -->
        <div class="grid grid-cols-7 gap-1.5">
          <button onclick={() => setLiquid('water')} class="deck-btn py-2 rounded-xl font-bold text-xs {cup.liquid === 'water' ? 'bg-sky-700 text-white ring-2 ring-sky-300' : 'bg-stone-800 hover:bg-stone-700 text-stone-200 border border-stone-600'}">
            💧 물
          </button>
          <button onclick={() => setLiquid('milk')} class="deck-btn py-2 rounded-xl font-bold text-xs {cup.liquid === 'milk' ? 'bg-stone-100 text-stone-950 ring-2 ring-white' : 'bg-stone-800 hover:bg-stone-700 text-stone-200 border border-stone-600'}">
            🥛 우유
          </button>
          <button onclick={() => setLiquid('oat')} class="deck-btn py-2 rounded-xl font-bold text-xs {cup.liquid === 'oat' ? 'bg-amber-200 text-stone-950 ring-2 ring-amber-400' : 'bg-stone-800 hover:bg-stone-700 text-stone-200 border border-stone-600'}">
            🌾 오트
          </button>

          <button onclick={() => setIce('none')} class="deck-btn py-2 rounded-xl font-bold text-[11px] {cup.ice === 'none' ? 'bg-cyan-700 text-white ring-2 ring-cyan-300' : 'bg-stone-800 hover:bg-stone-700 text-cyan-200 border border-stone-600'}">
            얼음 없음
          </button>
          <button onclick={() => setIce('light')} class="deck-btn py-2 rounded-xl font-bold text-[11px] {cup.ice === 'light' ? 'bg-cyan-700 text-white ring-2 ring-cyan-300' : 'bg-stone-800 hover:bg-stone-700 text-cyan-200 border border-stone-600'}">
            얼음 적게
          </button>
          <button onclick={() => setIce('normal')} class="deck-btn py-2 rounded-xl font-bold text-[11px] {cup.ice === 'normal' ? 'bg-cyan-700 text-white ring-2 ring-cyan-300' : 'bg-stone-800 hover:bg-stone-700 text-cyan-200 border border-stone-600'}">
            얼음 보통
          </button>
          <button onclick={() => setIce('extra')} class="deck-btn py-2 rounded-xl font-bold text-[11px] {cup.ice === 'extra' ? 'bg-cyan-700 text-white ring-2 ring-cyan-300' : 'bg-stone-800 hover:bg-stone-700 text-cyan-200 border border-stone-600'}">
            얼음 많이
          </button>
        </div>

        <!-- Row 3: Tricky Options & Trash -->
        <div class="grid grid-cols-4 gap-1.5">
          <button onclick={cycleSyrup} class="deck-btn py-2 rounded-xl font-bold text-xs {cup.syrup > 0 ? 'bg-yellow-600 text-stone-950 ring-2 ring-yellow-300' : 'bg-stone-800 hover:bg-stone-700 text-yellow-200 border border-stone-600'}">
            🍯 시럽: {cup.syrup}펌프
          </button>
          <button onclick={toggleWhip} class="deck-btn py-2 rounded-xl font-bold text-xs {cup.whip ? 'bg-fuchsia-600 text-white ring-2 ring-fuchsia-300' : 'bg-stone-800 hover:bg-stone-700 text-fuchsia-200 border border-stone-600'}">
            ☁️ 휘핑: {cup.whip ? 'O' : 'X'}
          </button>
          <button onclick={toggleStraw} class="deck-btn py-2 rounded-xl font-black text-xs {cup.straw ? 'bg-emerald-700 text-white border border-emerald-400' : 'bg-rose-700 text-white ring-2 ring-rose-300'}">
            {cup.straw ? '🥤 빨대: O' : '🚫 빨대: X'}
          </button>
          <button onclick={trashCup} class="deck-btn py-2 rounded-xl font-bold text-xs bg-stone-800 hover:bg-rose-900 text-stone-300 hover:text-rose-200 border border-stone-600">
            🗑️ [R] 버리기
          </button>
        </div>
      </div>

      <!-- UTILITY PANEL: MACHINE HEAT, COOLING, COUPON (Cols 11-12) -->
      <div class="col-span-12 md:col-span-2 grid grid-cols-2 md:grid-cols-1 gap-1.5">
        <button
          onclick={coolMachine}
          disabled={coolCooldown > 0}
          class="deck-btn rounded-xl p-2 flex flex-col items-center justify-center border disabled:opacity-50
            {overheatTimer > 0 ? 'bg-rose-900 border-rose-400 animate-pulse' : machineHeat > 70 ? 'bg-orange-950 border-orange-400' : 'bg-stone-950 border-stone-700 hover:bg-stone-800'}"
        >
          <div class="w-full flex justify-between text-[10px] font-bold mb-1">
            <span class="{overheatTimer > 0 ? 'text-rose-200' : 'text-sky-300'}">[E] 쿨링</span>
            <span class="font-mono text-stone-300">{overheatTimer > 0 ? `잠김 ${overheatTimer.toFixed(1)}s` : `${Math.floor(machineHeat)}%`}</span>
          </div>
          <div class="w-full h-2 bg-stone-800 rounded-full overflow-hidden">
            <div
              class="h-full transition-all duration-100 {overheatTimer > 0 ? 'bg-rose-500' : machineHeat > 70 ? 'bg-orange-400' : 'bg-sky-400'}"
              style="width: {Math.min(100, machineHeat)}%"
            ></div>
          </div>
        </button>

        <button
          onclick={useCoupon}
          disabled={coupons <= 0}
          class="deck-btn rounded-xl p-2 flex flex-col items-center justify-center bg-gradient-to-b from-pink-950/90 to-stone-900 hover:from-pink-900 border border-pink-500/50 disabled:opacity-40"
        >
          <span class="text-[10px] font-bold text-pink-300">[Q] 서비스 쿠폰</span>
          <span class="text-xs font-black text-pink-100 mt-0.5">🎟️ 진상 진정 ({coupons}장)</span>
        </button>
      </div>
    </div>

    <!-- FLOOR SPILL HAZARD OVERLAY -->
    {#if spillHitsLeft > 0}
      <div class="absolute inset-0 bg-stone-950/65 backdrop-blur-[2px] z-30 flex items-center justify-center p-3">
        <button
          onclick={wipeSpill}
          class="spill-pop px-8 py-5 rounded-3xl bg-sky-100 hover:bg-white text-stone-950 border-4 border-sky-400 shadow-2xl flex flex-col items-center gap-1 active:scale-95 transition-transform"
        >
          <span class="text-3xl">💦🧽</span>
          <span class="font-black text-base sm:text-lg">앗! 음료 쏟음! 작업대 마비!</span>
          <span class="text-xs font-bold text-sky-700">여기 {spillHitsLeft}번 더 클릭해서 닦아!</span>
        </button>
      </div>
    {/if}
  </footer>
</div>

<style>
  :global(*) {
    box-sizing: border-box;
    user-select: none;
    -webkit-user-select: none;
  }
  :global(html),
  :global(body) {
    margin: 0;
    padding: 0;
    width: 100%;
    height: 100%;
    overflow: hidden;
    background-color: #0c0a09;
    font-family: 'Noto Sans KR', sans-serif;
  }
  .font-display {
    font-family: 'Orbitron', 'Noto Sans KR', sans-serif;
  }
  .deck-btn {
    transition: transform 0.06s ease, filter 0.12s ease;
  }
  .deck-btn:active:not(:disabled) {
    transform: translateY(2px) scale(0.96);
  }
  @keyframes shakeCard {
    0%, 100% { transform: translateX(0); }
    20% { transform: translateX(-5px) rotate(-0.8deg); }
    40% { transform: translateX(5px) rotate(0.8deg); }
    60% { transform: translateX(-4px); }
    80% { transform: translateX(4px); }
  }
  .shake-card {
    animation: shakeCard 0.35s ease-in-out infinite;
  }
  @keyframes shakeScreen {
    0%, 100% { transform: translate(0, 0); }
    25% { transform: translate(-4px, 3px); }
    50% { transform: translate(4px, -3px); }
    75% { transform: translate(-3px, -2px); }
  }
  .shake-screen {
    animation: shakeScreen 0.18s linear;
  }
  @keyframes steamRise {
    0% { transform: translateY(0) scale(0.9); opacity: 0; }
    50% { opacity: 0.85; }
    100% { transform: translateY(-10px) scale(1.2); opacity: 0; }
  }
  .steam-anim {
    animation: steamRise 1.3s ease-in-out infinite;
  }
  @keyframes iceBob {
    0%, 100% { transform: translateY(0) rotate(0deg); }
    50% { transform: translateY(3px) rotate(8deg); }
  }
  .ice-bob {
    animation: iceBob 1.8s ease-in-out infinite;
  }
  @keyframes toastPop {
    0% { transform: translate(-50%, -8px) scale(0.95); opacity: 0; }
    100% { transform: translate(-50%, 0) scale(1); opacity: 1; }
  }
  .toast-pop {
    animation: toastPop 0.16s ease-out;
  }
  @keyframes spillPop {
    0% { transform: scale(0.6) rotate(-5deg); opacity: 0; }
    100% { transform: scale(1) rotate(0deg); opacity: 1; }
  }
  .spill-pop {
    animation: spillPop 0.18s cubic-bezier(0.2, 1.4, 0.4, 1);
  }
  @keyframes peakGlow {
    0%, 100% { box-shadow: 0 0 8px rgba(244, 63, 94, 0.5); }
    50% { box-shadow: 0 0 18px rgba(244, 63, 94, 0.95); }
  }
  .peak-glow {
    animation: peakGlow 0.9s infinite ease-in-out;
  }
</style>