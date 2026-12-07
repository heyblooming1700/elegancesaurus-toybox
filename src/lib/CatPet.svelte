<script>
  import { onMount } from 'svelte';

  let { onNotify = () => {} } = $props();

  let wrapperEl = $state(null);
  let width = $state(400);
  let height = $state(540);

  let scaleX = $derived(width > 0 ? width / 400 : 1);
  let scaleY = $derived(height > 0 ? height / 540 : 1);

  // --- Simple HUD State (Single Mode Button) ---
  const MODES = ['pinch', 'vortex', 'mitosis'];
  let toolMode = $state('pinch');

  function cycleMode() {
    toolMode = MODES[(MODES.indexOf(toolMode) + 1) % MODES.length];
    const labels = {
      pinch: 'Mode: Rub Head / Pinch Cheeks',
      vortex: 'Mode: Spaghetti Vortex (Hold anywhere)',
      mitosis: 'Mode: Slime Mitosis (Pull cheeks hard!)'
    };
    onNotify(labels[toolMode], 1500);
  }

  // --- Render State ---
  let bodyPath = $state('');
  let earLeftPoints = $state('');
  let earRightPoints = $state('');
  let tailPath = $state('');
  let headOffset = $state({ x: 0, y: 0 });
  let catShiftX = $state(0);
  let vortexVisual = $state({ active: false, x: 200, y: 270, angle: 0 });
  let miniBlobs = $state([]);

  let expr = $state('chill');
  let tormentCount = $state(0);
  let angerStreak = $state(0);

  let isMelted = $state(false);
  let stormedOff = $state(false);

  // 16 radial 2D spring points (fixed wobbly pudding physics)
  const NUM_POINTS = 16;
  const CENTER_X = 200;
  const CENTER_Y = 275;
  const FLOOR_Y = 355;

  const points = Array.from({ length: NUM_POINTS }, (_, i) => {
    const angle = (i / NUM_POINTS) * Math.PI * 2 - Math.PI / 2;
    const isBottom = Math.sin(angle) > 0;
    const baseRx = isBottom ? 114 : 84;
    const baseRy = isBottom ? 88 : 104;
    const flatBottom = isBottom ? Math.pow(Math.sin(angle), 2) * 16 : 0;

    const bx = CENTER_X + baseRx * Math.cos(angle);
    const by = CENTER_Y + (baseRy - flatBottom) * Math.sin(angle);

    return {
      angle,
      baseX: bx,
      baseY: by,
      currX: bx,
      currY: by,
      velX: 0,
      velY: 0
    };
  });

  const pointer = {
    x: 200,
    y: 275,
    prevX: 200,
    prevY: 275,
    speed: 0,
    inside: false,
    isDown: false
  };

  const petting = {
    active: false
  };

  const pinch = {
    active: false,
    grabX: 200,
    grabY: 275,
    grabAngle: 0,
    pullX: 0,
    pullY: 0
  };

  // --- Web Audio API Procedural Sound Engine ---
  let audioCtx = null;
  let purrGain = null;
  let purrOsc = null;
  let purrLfo = null;
  let vortexOsc = null;
  let vortexGain = null;

  function initAudio() {
    if (audioCtx) {
      if (audioCtx.state === 'suspended') audioCtx.resume();
      return;
    }
    try {
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();

      purrOsc = audioCtx.createOscillator();
      purrOsc.type = 'sawtooth';
      purrOsc.frequency.value = 52;

      const filter = audioCtx.createBiquadFilter();
      filter.type = 'lowpass';
      filter.frequency.value = 135;

      purrLfo = audioCtx.createOscillator();
      purrLfo.type = 'sine';
      purrLfo.frequency.value = 26;

      const lfoGain = audioCtx.createGain();
      lfoGain.gain.value = 0.08;

      purrGain = audioCtx.createGain();
      purrGain.gain.value = 0;

      purrLfo.connect(lfoGain);
      lfoGain.connect(purrGain.gain);
      purrOsc.connect(filter);
      filter.connect(purrGain);
      purrGain.connect(audioCtx.destination);

      purrOsc.start();
      purrLfo.start();

      vortexOsc = audioCtx.createOscillator();
      vortexOsc.type = 'triangle';
      vortexOsc.frequency.value = 180;

      vortexGain = audioCtx.createGain();
      vortexGain.gain.value = 0;

      vortexOsc.connect(vortexGain);
      vortexGain.connect(audioCtx.destination);
      vortexOsc.start();
    } catch {}
  }

  function setPurrVolume(vol, pitch = 52) {
    if (!audioCtx || !purrGain || !purrOsc) return;
    const now = audioCtx.currentTime;
    purrOsc.frequency.setTargetAtTime(pitch, now, 0.1);
    purrGain.gain.setTargetAtTime(vol, now, 0.08);
  }

  function setVortexSound(active, stretchRatio = 0) {
    if (!audioCtx || !vortexGain || !vortexOsc) return;
    const now = audioCtx.currentTime;
    if (active) {
      vortexOsc.frequency.setTargetAtTime(190 + stretchRatio * 480, now, 0.05);
      vortexGain.gain.setTargetAtTime(0.09, now, 0.05);
    } else {
      vortexGain.gain.setTargetAtTime(0, now, 0.06);
    }
  }

  function playSynthFx(type) {
    initAudio();
    if (!audioCtx) return;
    try {
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();

      if (type === 'hiss') {
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(760, now);
        osc.frequency.exponentialRampToValueAtTime(280, now + 0.22);
        gain.gain.setValueAtTime(0.14, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.24);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start(now);
        osc.stop(now + 0.25);
      } else if (type === 'megaHiss') {
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(940, now);
        osc.frequency.exponentialRampToValueAtTime(420, now + 0.14);
        osc.frequency.setValueAtTime(880, now + 0.15);
        osc.frequency.exponentialRampToValueAtTime(210, now + 0.36);
        gain.gain.setValueAtTime(0.2, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.38);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start(now);
        osc.stop(now + 0.4);
      } else if (type === 'melt') {
        osc.type = 'sine';
        osc.frequency.setValueAtTime(420, now);
        osc.frequency.exponentialRampToValueAtTime(180, now + 0.35);
        gain.gain.setValueAtTime(0.12, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.36);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start(now);
        osc.stop(now + 0.38);
      } else if (type === 'split') {
        osc.type = 'sine';
        osc.frequency.setValueAtTime(320, now);
        osc.frequency.exponentialRampToValueAtTime(880, now + 0.09);
        gain.gain.setValueAtTime(0.18, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.11);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start(now);
        osc.stop(now + 0.12);
      } else if (type === 'merge') {
        osc.type = 'sine';
        osc.frequency.setValueAtTime(520, now);
        osc.frequency.exponentialRampToValueAtTime(190, now + 0.12);
        gain.gain.setValueAtTime(0.14, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.13);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start(now);
        osc.stop(now + 0.14);
      }
    } catch {}
  }

  function updatePointerCoords(e) {
    if (!wrapperEl) return;
    const rect = wrapperEl.getBoundingClientRect();
    const relX = (e.clientX - rect.left) / scaleX;
    const relY = (e.clientY - rect.top) / scaleY;

    if (relX >= 0 && relX <= 400 && relY >= 0 && relY <= 540) {
      if (!pointer.inside) {
        pointer.prevX = relX;
        pointer.prevY = relY;
      }
      pointer.x = relX;
      pointer.y = relY;
      pointer.inside = true;
    } else {
      pointer.inside = false;
    }
  }

  let annoyedTimer = 0;
  let happyTimer = 0;
  let petDuration = 0;
  let meltHoldTimer = 0;
  let offscreenTimer = 0;
  let blobIdCounter = 0;

  function isPointerOnTail(px, py) {
    if (stormedOff || isMelted) return false;
    const tailCenterX = CENTER_X + 122 + catShiftX;
    const tailCenterY = CENTER_Y + 15;
    return Math.hypot(px - tailCenterX, py - tailCenterY) < 46;
  }

  function registerTorment(customMsg = null) {
    tormentCount += 1;
    angerStreak += 1;
    isMelted = false;
    petDuration = 0;
    happyTimer = 0;

    if (angerStreak >= 3) {
      annoyedTimer = 2.0;
      playSynthFx('megaHiss');
      onNotify(customMsg || `RAGE x${angerStreak}!! STOP IT NOW!!`, 1500);
    } else {
      annoyedTimer = 1.25;
      playSynthFx('hiss');
      onNotify(customMsg || 'HISS!! Stop pinching!', 1200);
    }
  }

  function triggerTailStormOff() {
    tormentCount += 1;
    angerStreak += 2;
    pinch.active = false;
    petting.active = false;
    pinch.pullX = 0;
    pinch.pullY = 0;
    vortexVisual.active = false;
    setVortexSound(false);
    setPurrVolume(0);

    stormedOff = true;
    offscreenTimer = 2.6;
    annoyedTimer = 2.6;
    playSynthFx('megaHiss');
    onNotify('MYAAA!! DO NOT TOUCH THE TAIL!! (Left the chat)', 1800);
  }

  function handlePointerDown(e) {
    initAudio();
    updatePointerCoords(e);
    pointer.isDown = true;

    if (stormedOff) return;

    if (isPointerOnTail(pointer.x, pointer.y)) {
      triggerTailStormOff();
      return;
    }

    if (toolMode === 'vortex') {
      isMelted = false;
      petDuration = 0;
      vortexVisual = { active: true, x: pointer.x, y: pointer.y, angle: 0 };
      setPurrVolume(0);
      return;
    }

    const catX = CENTER_X + catShiftX;
    const dx = pointer.x - catX;
    const dy = pointer.y - CENTER_Y;
    const dist = Math.hypot(dx, dy);

    if (isMelted && Math.abs(dx) < 165 && Math.abs(pointer.y - FLOOR_Y) < 60) {
      petting.active = true;
      meltHoldTimer = 1.2;
      return;
    }

    if (dist < 130) {
      const isCrownArea = dy < -22 && Math.abs(dx) < 76;

      if (isCrownArea) {
        petting.active = true;
        annoyedTimer = 0;
      } else {
        isMelted = false;
        petDuration = 0;
        pinch.active = true;
        pinch.grabX = pointer.x;
        pinch.grabY = pointer.y;
        pinch.grabAngle = Math.atan2(dy, dx);
        pinch.pullX = 0;
        pinch.pullY = 0;
        setPurrVolume(0);
      }
    }
  }

  function handlePointerMove(e) {
    updatePointerCoords(e);
  }

  function releaseInteraction() {
    if (petting.active) {
      petting.active = false;
      if (!isMelted) {
        happyTimer = 0.45;
      }
    }

    if (vortexVisual.active) {
      vortexVisual.active = false;
      setVortexSound(false);
      registerTorment('MYAA!! Stop sucking me in!');
    }

    if (pinch.active) {
      const stretchDist = Math.hypot(pinch.pullX, pinch.pullY);
      pinch.active = false;
      pinch.pullX = 0;
      pinch.pullY = 0;

      if (stretchDist > 14) {
        registerTorment();
      }
    }
  }

  function handlePointerUp(e) {
    pointer.isDown = false;
    releaseInteraction();
    if (e.pointerType === 'touch') {
      pointer.inside = false;
    }
  }

  function buildClosedCatPath(pts) {
    const n = pts.length;
    let d = `M ${pts[0].x.toFixed(1)} ${pts[0].y.toFixed(1)}`;

    for (let i = 0; i < n; i++) {
      const p0 = pts[(i - 1 + n) % n];
      const p1 = pts[i];
      const p2 = pts[(i + 1) % n];
      const p3 = pts[(i + 2) % n];

      const cp1x = p1.x + (p2.x - p0.x) / 6;
      const cp1y = p1.y + (p2.y - p0.y) / 6;
      const cp2x = p2.x - (p3.x - p1.x) / 6;
      const cp2y = p2.y - (p3.y - p1.y) / 6;

      d += ` C ${cp1x.toFixed(1)} ${cp1y.toFixed(1)}, ${cp2x.toFixed(1)} ${cp2y.toFixed(1)}, ${p2.x.toFixed(1)} ${p2.y.toFixed(1)}`;
    }

    return d + ' Z';
  }

  onMount(() => {
    let lastTime = performance.now();
    let rafId;

    const PUDDING_K = 135;
    const PUDDING_DAMP = 4.6;
    const PUDDING_MAX_PULL = 120;

    const tick = (now) => {
      const dt = Math.min((now - lastTime) / 1000, 0.05);
      lastTime = now;
      const t = now / 1000;

      const vx = (pointer.x - pointer.prevX) / Math.max(dt, 0.001);
      const vy = (pointer.y - pointer.prevY) / Math.max(dt, 0.001);
      pointer.speed = Math.hypot(vx, vy);
      pointer.prevX = pointer.x;
      pointer.prevY = pointer.y;

      if (stormedOff) {
        offscreenTimer -= dt;
        catShiftX += (-460 - catShiftX) * Math.min(1, dt * 8.5);
        if (offscreenTimer <= 0) {
          stormedOff = false;
          annoyedTimer = 1.2;
        }
      } else {
        catShiftX += (0 - catShiftX) * Math.min(1, dt * 6.5);
      }

      let rageShake = { x: 0, y: 0 };

      if (stormedOff) {
        expr = 'megaAngry';
        rageShake = { x: (Math.random() - 0.5) * 10, y: (Math.random() - 0.5) * 8 };
      } else if (vortexVisual.active) {
        vortexVisual.x = pointer.x;
        vortexVisual.y = pointer.y;
        vortexVisual.angle = (vortexVisual.angle + dt * 540) % 360;
        expr = 'spaghetti';
        rageShake = { x: (Math.random() - 0.5) * 4, y: (Math.random() - 0.5) * 4 };
      } else if (pinch.active) {
        expr = 'pinched';

        const rawDx = pointer.x - pinch.grabX;
        const rawDy = pointer.y - pinch.grabY;
        const rawDist = Math.hypot(rawDx, rawDy);

        if (toolMode === 'mitosis' && rawDist > 95 && miniBlobs.length < 4) {
          pinch.active = false;
          pinch.pullX = 0;
          pinch.pullY = 0;
          playSynthFx('split');

          const angle = Math.atan2(rawDy, rawDx);
          miniBlobs.push({
            id: ++blobIdCounter,
            x: pointer.x,
            y: pointer.y,
            vx: Math.cos(angle) * 190 + (Math.random() - 0.5) * 80,
            vy: Math.sin(angle) * 190 - 80,
            r: 22 + Math.random() * 6,
            age: 0
          });

          registerTorment('MITOSIS! A piece split off!');
        } else if (rawDist > PUDDING_MAX_PULL) {
          const ratio = PUDDING_MAX_PULL / rawDist;
          pinch.pullX = rawDx * ratio;
          pinch.pullY = rawDy * ratio;
        } else {
          pinch.pullX = rawDx;
          pinch.pullY = rawDy;
        }
      } else if (petting.active) {
        const hitRadius = isMelted ? 165 : 135;
        const hitCenterY = isMelted ? FLOOR_Y - 15 : CENTER_Y - 20;
        const distToHead = Math.hypot(pointer.x - (CENTER_X + catShiftX), pointer.y - hitCenterY);

        if (distToHead < hitRadius) {
          happyTimer = 0.4;
          // Keep accumulating smoothly even if speed dips briefly during direction changes
          if (pointer.speed > 8) {
            petDuration += dt;
            meltHoldTimer = 1.2;

            // Threshold set to 1.35s so perceived melt time feels like ~2 seconds
            if (petDuration >= 1.35 && !isMelted) {
              isMelted = true;
              angerStreak = 0;
              playSynthFx('melt');
              onNotify('Melted into a happy pudding puddle...', 1500);
            }
          }
        }

        if (isMelted) {
          expr = 'melted';
          setPurrVolume(0.11, 42);
        } else {
          expr = 'happy';
          setPurrVolume(0.085, 54);
        }
      } else if (annoyedTimer > 0) {
        annoyedTimer -= dt;
        const isMega = angerStreak >= 3;
        expr = isMega ? 'megaAngry' : 'annoyed';

        if (isMega) {
          rageShake = {
            x: (Math.random() - 0.5) * 13,
            y: (Math.random() - 0.5) * 9
          };
        } else if (annoyedTimer > 0.8) {
          rageShake = {
            x: (Math.random() - 0.5) * 8,
            y: (Math.random() - 0.5) * 5
          };
        }

        if (annoyedTimer <= 0) {
          expr = 'chill';
        }
      } else {
        petDuration = Math.max(0, petDuration - dt * 0.7);
        if (isMelted) {
          meltHoldTimer -= dt;
          if (meltHoldTimer <= 0) {
            isMelted = false;
          }
        }

        if (isMelted) {
          expr = 'melted';
          setPurrVolume(0.09, 42);
        } else if (happyTimer > 0) {
          happyTimer -= dt;
          expr = 'happy';
          setPurrVolume(0.06, 54);
        } else {
          expr = 'chill';
          setPurrVolume(0);
        }
      }

      const breath = Math.sin(t * 2.4) * 3.0;
      const worldPts = [];
      let totalVortexStretch = 0;

      for (let i = 0; i < NUM_POINTS; i++) {
        const pt = points[i];
        let targetX = pt.baseX + Math.cos(pt.angle) * breath;
        let targetY = pt.baseY + Math.sin(pt.angle) * breath;

        if (isMelted) {
          const dxFromCenter = pt.baseX - CENTER_X;
          const puddleRipple = Math.sin(t * 3.5 + i * 0.9) * 3.5;
          targetX = CENTER_X + dxFromCenter * 1.48 + puddleRipple;
          const heightRatio = Math.max(0, (FLOOR_Y - pt.baseY) / 180);
          targetY = FLOOR_Y - 12 - heightRatio * 24 + Math.cos(t * 3 + i) * 2;
        }

        if (vortexVisual.active) {
          const dx = pointer.x - (targetX + catShiftX);
          const dy = pointer.y - targetY;
          const dist = Math.max(20, Math.hypot(dx, dy));
          const pullStrength = Math.min(0.78, 130 / dist);

          const swirlX = -dy * 0.22;
          const swirlY = dx * 0.22;

          targetX += dx * pullStrength + swirlX * pullStrength;
          targetY += dy * pullStrength + swirlY * pullStrength;
          totalVortexStretch += pullStrength;
        } else if (pinch.active) {
          let angleDiff = pt.angle - pinch.grabAngle;
          while (angleDiff > Math.PI) angleDiff -= Math.PI * 2;
          while (angleDiff < -Math.PI) angleDiff += Math.PI * 2;

          const weight = Math.exp(-(angleDiff * angleDiff) / (2 * 0.58 * 0.58));
          targetX += pinch.pullX * weight;
          targetY += pinch.pullY * weight;
        } else if (petting.active && !isMelted) {
          const d = Math.hypot(pointer.x - (targetX + catShiftX), pointer.y - targetY);
          if (d < 85) {
            const squish = (1 - d / 85) * 16;
            targetY += squish;
            targetX += (pointer.x - (CENTER_X + catShiftX)) * 0.08;
          }
        }

        const k = pinch.active || vortexVisual.active ? 210 : isMelted ? 55 : PUDDING_K;
        const damp = pinch.active || vortexVisual.active ? 15 : isMelted ? 8.5 : PUDDING_DAMP;

        const ax = (targetX - pt.currX) * k - pt.velX * damp;
        const ay = (targetY - pt.currY) * k - pt.velY * damp;

        pt.velX += ax * dt;
        pt.velY += ay * dt;
        pt.currX += pt.velX * dt;
        pt.currY += pt.velY * dt;

        worldPts.push({ x: pt.currX + catShiftX, y: pt.currY });
      }

      if (vortexVisual.active) {
        setVortexSound(true, Math.min(1, totalVortexStretch / (NUM_POINTS * 0.6)));
      }

      bodyPath = buildClosedCatPath(worldPts);

      for (let i = miniBlobs.length - 1; i >= 0; i--) {
        const b = miniBlobs[i];
        b.age += dt;
        b.vy += 260 * dt;
        b.x += b.vx * dt;
        b.y += b.vy * dt;

        if (b.x < 35) { b.x = 35; b.vx = Math.abs(b.vx) * 0.85; }
        if (b.x > 365) { b.x = 365; b.vx = -Math.abs(b.vx) * 0.85; }
        if (b.y < 35) { b.y = 35; b.vy = Math.abs(b.vy) * 0.85; }
        if (b.y > 495) { b.y = 495; b.vy = -Math.abs(b.vy) * 0.82; }

        if (b.age > 0.9 && !stormedOff) {
          const toCenterX = CENTER_X + catShiftX - b.x;
          const toCenterY = (isMelted ? FLOOR_Y - 20 : CENTER_Y) - b.y;
          const dist = Math.hypot(toCenterX, toCenterY);

          b.vx += (toCenterX / Math.max(1, dist)) * 340 * dt;
          b.vy += (toCenterY / Math.max(1, dist)) * 340 * dt;

          if (dist < 82) {
            for (const pt of points) {
              pt.velX += (Math.random() - 0.5) * 90;
              pt.velY += (Math.random() - 0.5) * 90;
            }
            playSynthFx('merge');
            miniBlobs.splice(i, 1);
          }
        }
      }

      const topDeltaX = worldPts[0].x - (points[0].baseX + catShiftX);
      const topDeltaY = worldPts[0].y - points[0].baseY;
      headOffset = {
        x: topDeltaX * 0.6 + catShiftX + rageShake.x,
        y: topDeltaY * 0.72 + rageShake.y
      };

      const earFlatten =
        expr === 'melted'
          ? 24
          : expr === 'happy'
            ? 14
            : expr === 'annoyed' || expr === 'megaAngry'
              ? 19
              : expr === 'pinched' || expr === 'spaghetti'
                ? -12
                : 0;

      const lx = CENTER_X - 50 + headOffset.x;
      const ly = CENTER_Y - 78 + headOffset.y;
      earLeftPoints = `${lx - 21},${ly + 22} ${lx - 17 - earFlatten * 0.85},${ly - 32 + earFlatten} ${lx + 23},${ly + 8}`;

      const rx = CENTER_X + 50 + headOffset.x;
      const ry = CENTER_Y - 78 + headOffset.y;
      earRightPoints = `${rx - 23},${ry + 8} ${rx + 17 + earFlatten * 0.85},${ry - 32 + earFlatten} ${rx + 21},${ry + 22}`;

      const tailSpeed =
        expr === 'annoyed' || expr === 'megaAngry' || expr === 'spaghetti'
          ? 14.0
          : expr === 'pinched'
            ? 8.5
            : expr === 'happy'
              ? 4.2
              : expr === 'melted'
                ? 1.2
                : 2.0;
      const tailAmp =
        expr === 'annoyed' || expr === 'megaAngry' || expr === 'spaghetti'
          ? 44
          : expr === 'melted'
            ? 10
            : 24;
      const tailSwayX = Math.sin(t * tailSpeed) * tailAmp;
      const tailSwayY = Math.cos(t * tailSpeed * 0.5) * 10;

      const tailBaseX = worldPts[5].x - 10;
      const tailBaseY = worldPts[5].y - 10;
      const tailTipY = isMelted ? tailBaseY - 12 : tailBaseY - 64 + tailSwayY;
      tailPath = `M ${tailBaseX.toFixed(1)} ${tailBaseY.toFixed(1)} Q ${(tailBaseX + 52).toFixed(1)} ${(tailBaseY - 8).toFixed(1)}, ${(tailBaseX + 46 + tailSwayX).toFixed(1)} ${tailTipY.toFixed(1)}`;

      rafId = requestAnimationFrame(tick);
    };

    rafId = requestAnimationFrame(tick);
    return () => {
      cancelAnimationFrame(rafId);
      setPurrVolume(0);
      setVortexSound(false);
    };
  });
</script>

<svelte:window onpointerup={handlePointerUp} onpointercancel={handlePointerUp} />

<section class="toy-stage">
  <div class="toy-meta">
    <div class="meta-top">
      <span class="toy-code">TOY #02</span>
      <span class="pet-counter">
        TORMENTS: {tormentCount} {angerStreak >= 3 ? '[MAX RAGE]' : ''}
      </span>
    </div>
    <h1>Gooey Cyber Cat</h1>
    <p>
      {#if stormedOff}
        You touched the tail! It stormed off-screen...
      {:else if isMelted}
        Completely melted into a pudding puddle...
      {:else if toolMode === 'vortex'}
        Hold anywhere to suck the cat into a vortex!
      {:else if toolMode === 'mitosis'}
        Pull cheeks past the limit to split off mini cats!
      {:else}
        Rub forehead (2s to melt), pull cheeks to pinch, NEVER touch tail.
      {/if}
    </p>
  </div>

  <div
    class="cat-arena"
    class:pinching={pinch.active || vortexVisual.active || petting.active}
    bind:this={wrapperEl}
    bind:clientWidth={width}
    bind:clientHeight={height}
    onpointermove={handlePointerMove}
    onpointerdown={handlePointerDown}
    onpointerleave={() => (pointer.inside = false)}
    role="application"
    aria-label="Interactive Cyber Cat"
  >
    <svg class="cat-stage" viewBox="0 0 400 540">
      <defs>
        <filter id="cat-gooey-outline" x="-25%" y="-25%" width="150%" height="150%">
          <feGaussianBlur in="SourceGraphic" stdDeviation="4.5" result="BLUR" />
          <feColorMatrix
            in="BLUR"
            mode="matrix"
            values="1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 24 -9"
            result="GOOEY"
          />
          <feMorphology in="GOOEY" operator="dilate" radius="1.6" result="DILATED" />
          <feComposite in="DILATED" in2="GOOEY" operator="out" result="OUTLINE" />
          <feFlood flood-color="var(--point-blue)" result="COLOR" />
          <feComposite in="COLOR" in2="OUTLINE" operator="in" />
        </filter>
      </defs>

      <!-- 1. Gooey Silhouette Layer -->
      <g filter="url(#cat-gooey-outline)">
        <path d={bodyPath} fill="#fff" />
        <polygon points={earLeftPoints} fill="#fff" />
        <polygon points={earRightPoints} fill="#fff" />
        <path
          d={tailPath}
          fill="none"
          stroke="#fff"
          stroke-width="18"
          stroke-linecap="round"
        />

        {#each miniBlobs as blob (blob.id)}
          <circle cx={blob.x} cy={blob.y} r={blob.r} fill="#fff" />
        {/each}
      </g>

      <!-- 2. Facial Expressions & Effects Layer -->
      <g
        class="cat-face"
        transform="translate({CENTER_X + headOffset.x}, {CENTER_Y - 32 + headOffset.y})"
      >
        {#if expr === 'melted'}
          <path d="M -38 -6 Q -26 4, -14 -6" fill="none" stroke="var(--point-blue)" stroke-width="2" stroke-linecap="round" />
          <path d="M 14 -6 Q 26 4, 38 -6" fill="none" stroke="var(--point-blue)" stroke-width="2" stroke-linecap="round" />
        {:else if expr === 'happy'}
          <path d="M -36 -4 Q -26 -16, -16 -4" fill="none" stroke="var(--point-blue)" stroke-width="2" stroke-linecap="round" />
          <path d="M 16 -4 Q 26 -16, 36 -4" fill="none" stroke="var(--point-blue)" stroke-width="2" stroke-linecap="round" />
        {:else if expr === 'pinched'}
          <path d="M -36 -11 L -20 -4 L -36 3" fill="none" stroke="var(--point-blue)" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" />
          <path d="M 36 -11 L 20 -4 L 36 3" fill="none" stroke="var(--point-blue)" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" />
        {:else if expr === 'spaghetti'}
          <circle cx="-26" cy="-5" r="7" fill="none" stroke="var(--point-blue)" stroke-width="1.6" stroke-dasharray="6 3" />
          <circle cx="26" cy="-5" r="7" fill="none" stroke="var(--point-blue)" stroke-width="1.6" stroke-dasharray="6 3" />
        {:else if expr === 'megaAngry'}
          <path d="M -44 -15 L -14 -1 L -36 7 Z" fill="var(--point-blue)" />
          <path d="M 44 -15 L 14 -1 L 36 7 Z" fill="var(--point-blue)" />
          <g transform="translate(46, -34)">
            <path d="M -8 -2 L -2 -2 L -2 -8" fill="none" stroke="var(--point-blue)" stroke-width="1.6" />
            <path d="M 8 -2 L 2 -2 L 2 -8" fill="none" stroke="var(--point-blue)" stroke-width="1.6" />
            <path d="M -8 4 L -2 4 L -2 10" fill="none" stroke="var(--point-blue)" stroke-width="1.6" />
            <path d="M 8 4 L 2 4 L 2 10" fill="none" stroke="var(--point-blue)" stroke-width="1.6" />
          </g>
        {:else if expr === 'annoyed'}
          <path d="M -40 -12 L -15 -2 L -34 5 Z" fill="var(--point-blue)" />
          <path d="M 40 -12 L 15 -2 L 34 5 Z" fill="var(--point-blue)" />
        {:else}
          <circle cx="-26" cy="-5" r="4.5" fill="var(--point-blue)" />
          <circle cx="26" cy="-5" r="4.5" fill="var(--point-blue)" />
        {/if}

        <polygon points="-4,6 4,6 0,11" fill="var(--point-blue)" />

        {#if expr === 'megaAngry'}
          <polygon points="-14,24 14,24 0,10" fill="none" stroke="var(--point-blue)" stroke-width="2" />
        {:else if expr === 'annoyed'}
          <polygon points="-11,21 11,21 0,11" fill="none" stroke="var(--point-blue)" stroke-width="1.8" />
        {:else if expr === 'spaghetti'}
          <ellipse cx="0" cy="17" rx="6" ry="8" fill="none" stroke="var(--point-blue)" stroke-width="1.8" />
        {:else if expr === 'pinched'}
          <path d="M -10 17 Q -5 12, 0 17 T 10 17" fill="none" stroke="var(--point-blue)" stroke-width="1.8" stroke-linecap="round" />
        {:else if expr === 'melted'}
          <path d="M -14 15 Q -7 21, 0 15 T 14 15" fill="none" stroke="var(--point-blue)" stroke-width="1.8" stroke-linecap="round" />
        {:else}
          <path d="M -9 16 Q -4 20, 0 13 Q 4 20, 9 16" fill="none" stroke="var(--point-blue)" stroke-width="1.6" stroke-linecap="round" />
        {/if}

        <line x1="-50" y1="4" x2="-70" y2="0" stroke="var(--point-blue)" stroke-width="1.2" opacity="0.75" />
        <line x1="-48" y1="12" x2="-68" y2="15" stroke="var(--point-blue)" stroke-width="1.2" opacity="0.75" />
        <line x1="50" y1="4" x2="70" y2="0" stroke="var(--point-blue)" stroke-width="1.2" opacity="0.75" />
        <line x1="48" y1="12" x2="68" y2="15" stroke="var(--point-blue)" stroke-width="1.2" opacity="0.75" />
      </g>

      {#each miniBlobs as blob (blob.id)}
        <circle cx={blob.x - 5} cy={blob.y - 2} r="2" fill="var(--point-blue)" />
        <circle cx={blob.x + 5} cy={blob.y - 2} r="2" fill="var(--point-blue)" />
      {/each}

      {#if vortexVisual.active}
        <g transform="translate({vortexVisual.x}, {vortexVisual.y}) rotate({vortexVisual.angle})">
          <circle cx="0" cy="0" r="16" fill="none" stroke="var(--point-blue)" stroke-width="1.2" stroke-dasharray="8 6" />
          <circle cx="0" cy="0" r="7" fill="none" stroke="var(--point-blue)" stroke-width="1.2" stroke-dasharray="4 4" />
        </g>
      {/if}
    </svg>
  </div>

  <!-- Single Bottom Mode Control Button -->
  <div class="hud-controls">
    <button type="button" class="hud-btn" onclick={cycleMode}>
      Mode: {toolMode.toUpperCase()}
    </button>
  </div>
</section>

<style>
  .toy-stage {
    flex-grow: 1;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    user-select: none;
  }

  .toy-meta {
    margin-top: 4px;
  }

  .meta-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .toy-code,
  .pet-counter {
    font-size: 0.72rem;
    font-weight: 800;
    color: var(--point-blue);
    letter-spacing: 0.08em;
  }

  .toy-meta h1 {
    font-size: 1.35rem;
    margin: 4px 0;
    color: var(--text-main);
  }

  .toy-meta p {
    font-size: 0.85rem;
    opacity: 0.75;
    margin: 0;
  }

  .cat-arena {
    flex-grow: 1;
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: grab;
    touch-action: none;
  }

  .cat-arena.pinching {
    cursor: grabbing;
  }

  .cat-stage {
    width: 100%;
    height: 100%;
    max-height: 390px;
    display: block;
    overflow: visible;
  }

  .hud-controls {
    display: flex;
    margin-top: auto;
  }

  .hud-btn {
    width: 100%;
    background: var(--bg-card);
    border: 1px solid var(--point-blue);
    color: var(--point-blue);
    padding: 11px 8px;
    font-size: 0.8rem;
    font-weight: 700;
    cursor: pointer;
    transition: background-color 0.15s, color 0.15s;
    white-space: nowrap;
  }

  .hud-btn:hover {
    background: var(--point-blue);
    color: var(--bg-main);
  }
</style>