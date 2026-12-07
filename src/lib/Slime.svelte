<script>
  import { onMount } from 'svelte';

  let { onNotify = () => {} } = $props();

  let wrapperEl = $state(null);
  let width = $state(400);
  let height = $state(680);

  let scaleX = $derived(width > 0 ? width / 400 : 1);
  let scaleY = $derived(height > 0 ? height / 680 : 1);

  // --- 1. Ceiling Wave State ---
  let wavePath = $state('');
  let ceilingDrops = $state([]);

  // --- 2. Central Interactive Slime Blob State ---
  let slimePath = $state('');
  let bubbles = $state([]);
  let squishCount = $state(0);

  const NUM_POINTS = 20;
  const SLIME_CX = 200;
  const SLIME_CY = 370;

  // 20 radial 2D spring points (heavier bottom-weighted pudding silhouette)
  const points = Array.from({ length: NUM_POINTS }, (_, i) => {
    const angle = (i / NUM_POINTS) * Math.PI * 2 - Math.PI / 2;
    const isBottom = Math.sin(angle) > 0;
    const rx = isBottom ? 112 : 94;
    const ry = isBottom ? 84 : 102;
    const flatBottom = isBottom ? Math.pow(Math.sin(angle), 2) * 14 : 0;

    const bx = SLIME_CX + rx * Math.cos(angle);
    const by = SLIME_CY + (ry - flatBottom) * Math.sin(angle);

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

  // Pointer & grab physics state
  const pointer = {
    x: 200,
    y: 370,
    prevX: 200,
    prevY: 370,
    speed: 0,
    inside: false,
    isDown: false,
    intensity: 0
  };

  const grab = {
    active: false,
    startX: 200,
    startY: 370,
    grabAngle: 0,
    pullX: 0,
    pullY: 0
  };

  // --- Web Audio API Procedural Sound Synthesizer ---
  let audioCtx = null;

  function playSlimeSfx(type) {
    try {
      if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      if (audioCtx.state === 'suspended') audioCtx.resume();
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();

      if (type === 'grab') {
        // Sticky suction sound when grabbing the slime
        osc.type = 'sine';
        osc.frequency.setValueAtTime(180, now);
        osc.frequency.exponentialRampToValueAtTime(340, now + 0.08);
        gain.gain.setValueAtTime(0.14, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.09);
        osc.start(now);
        osc.stop(now + 0.1);
      } else if (type === 'boing') {
        // Elastic pudding recoil sound on release
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(220, now);
        osc.frequency.exponentialRampToValueAtTime(520, now + 0.09);
        osc.frequency.exponentialRampToValueAtTime(190, now + 0.24);
        gain.gain.setValueAtTime(0.18, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.26);
        osc.start(now);
        osc.stop(now + 0.27);
      } else if (type === 'poke') {
        // Light droplet sound on quick poke
        const pitch = 380 + Math.random() * 180;
        osc.type = 'sine';
        osc.frequency.setValueAtTime(pitch, now);
        osc.frequency.exponentialRampToValueAtTime(pitch * 1.6, now + 0.06);
        gain.gain.setValueAtTime(0.12, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.07);
        osc.start(now);
        osc.stop(now + 0.08);
      }

      osc.connect(gain);
      gain.connect(audioCtx.destination);
    } catch {}
  }

  function updateCoords(e) {
    if (!wrapperEl) return;
    const rect = wrapperEl.getBoundingClientRect();
    const relX = (e.clientX - rect.left) / scaleX;
    const relY = (e.clientY - rect.top) / scaleY;

    if (relX >= 0 && relX <= 400 && relY >= 0 && relY <= 680) {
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

  function handlePointerDown(e) {
    updateCoords(e);
    pointer.isDown = true;

    const dx = pointer.x - SLIME_CX;
    const dy = pointer.y - SLIME_CY;
    const dist = Math.hypot(dx, dy);

    // Trigger grab or poke impulse when clicking within the central slime radius
    if (dist < 125) {
      grab.active = true;
      grab.startX = pointer.x;
      grab.startY = pointer.y;
      grab.grabAngle = Math.atan2(dy, dx);
      grab.pullX = 0;
      grab.pullY = 0;
      squishCount += 1;
      playSlimeSfx('grab');

      // Apply inward radial impulse around the poked point
      for (const pt of points) {
        const d = Math.hypot(pointer.x - pt.currX, pointer.y - pt.currY);
        if (d < 85) {
          const push = (1 - d / 85) * 95;
          pt.velX -= Math.cos(pt.angle) * push;
          pt.velY -= Math.sin(pt.angle) * push;
        }
      }
    }
  }

  function handlePointerMove(e) {
    updateCoords(e);
  }

  function handlePointerUp(e) {
    pointer.isDown = false;
    if (grab.active) {
      const stretched = Math.hypot(grab.pullX, grab.pullY);
      grab.active = false;
      grab.pullX = 0;
      grab.pullY = 0;
      playSlimeSfx(stretched > 18 ? 'boing' : 'poke');
    }
    if (e.pointerType === 'touch') {
      pointer.inside = false;
    }
  }

  // --- Ceiling Wave Equations ---
  function getBaseWaveY(x, t) {
    const baseLine = 68;
    const swell1 = 7 * Math.sin(x * 0.015 + t * 2.2);
    const swell2 = 5 * Math.sin(x * 0.025 - t * 2.8 + 1.2);
    const ripple = 2.5 * Math.sin(x * 0.05 + t * 4.4);
    return baseLine + swell1 + swell2 + ripple;
  }

  function getCeilingDeformY(x, t, dripState) {
    let totalOffset = 0;

    if (pointer.intensity > 0.001) {
      const pdx = x - pointer.x;
      const cursorMask = Math.exp(-(pdx * pdx) / (2 * 52 * 52));
      const localAgitation =
        18 * Math.sin(x * 0.045 - t * 5.2) +
        10 * Math.cos(x * 0.08 + t * 6.5);
      totalOffset += (localAgitation + 12) * cursorMask * pointer.intensity;
    }

    if (dripState.phase !== 'idle') {
      const ddx = x - dripState.x;
      const sigma = dripState.phase === 'stretching' ? 24 : 32;
      const dripMask = Math.exp(-(ddx * ddx) / (2 * sigma * sigma));
      totalOffset += dripState.offsetY * dripMask;
    }

    return totalOffset;
  }

  function buildCeilingPath(t, dripState) {
    const pts = [];
    for (let x = -20; x <= 420; x += 10) {
      pts.push({ x, y: getBaseWaveY(x, t) + getCeilingDeformY(x, t, dripState) });
    }
    pts.reverse();

    let d = `M -20 -50 L 420 -50 L ${pts[0].x.toFixed(1)} ${pts[0].y.toFixed(1)}`;
    for (let i = 0; i < pts.length - 1; i++) {
      const p0 = pts[Math.max(0, i - 1)];
      const p1 = pts[i];
      const p2 = pts[i + 1];
      const p3 = pts[Math.min(pts.length - 1, i + 2)];

      const cp1x = p1.x + (p2.x - p0.x) / 6;
      const cp1y = p1.y + (p2.y - p0.y) / 6;
      const cp2x = p2.x - (p3.x - p1.x) / 6;
      const cp2y = p2.y - (p3.y - p1.y) / 6;
      d += ` C ${cp1x.toFixed(1)} ${cp1y.toFixed(1)}, ${cp2x.toFixed(1)} ${cp2y.toFixed(1)}, ${p2.x.toFixed(1)} ${p2.y.toFixed(1)}`;
    }
    return d + ' Z';
  }

  // --- Closed Catmull-Rom Spline for Central Slime ---
  function buildClosedSlimePath(pts) {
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
    let dropIdCounter = 0;
    let bubbleIdCounter = 0;
    let bubbleSpawnTimer = 0;
    let rafId;

    const dripState = {
      phase: 'idle',
      timer: 0,
      x: 200,
      offsetY: 0,
      attachedDropId: null
    };

    const tick = (now) => {
      const dt = Math.min((now - lastTime) / 1000, 0.05);
      lastTime = now;
      const t = now / 1000;

      const vx = (pointer.x - pointer.prevX) / Math.max(dt, 0.001);
      const vy = (pointer.y - pointer.prevY) / Math.max(dt, 0.001);
      pointer.speed = Math.hypot(vx, vy);
      pointer.prevX = pointer.x;
      pointer.prevY = pointer.y;

      // Ceiling wave reacts strongly when cursor is in the upper region (y < 230)
      const isNearCeiling = pointer.inside && pointer.y < 230;
      const targetIntensity = isNearCeiling ? 1 : 0;
      pointer.intensity += (targetIntensity - pointer.intensity) * Math.min(1, dt * 8);

      // A. Ceiling Drip Physics Update
      dripState.timer += dt;
      if (dripState.phase === 'idle') {
        dripState.offsetY = 0;
        if (isNearCeiling && dripState.timer >= 0.25) {
          dripState.phase = 'stretching';
          dripState.timer = 0;
          dripState.x = Math.max(25, Math.min(375, pointer.x));
          dripState.attachedDropId = null;
        }
      } else if (dripState.phase === 'stretching') {
        const stretchDur = 0.72;
        const p = Math.min(1, dripState.timer / stretchDur);
        if (isNearCeiling) {
          const clampedTargetX = Math.max(25, Math.min(375, pointer.x));
          dripState.x += (clampedTargetX - dripState.x) * Math.min(1, dt * 9);
        }
        const easePull = p * p * (2.2 - 1.2 * p);
        dripState.offsetY = 115 * easePull;

        const currentTipY = getBaseWaveY(dripState.x, t) + dripState.offsetY;
        if (p >= 0.45 && dripState.attachedDropId === null) {
          const newId = ++dropIdCounter;
          dripState.attachedDropId = newId;
          ceilingDrops.push({
            id: newId,
            x: dripState.x,
            y: currentTipY - 8,
            r: 12 + Math.random() * 2.5,
            scale: 0.55,
            vy: 0,
            falling: false
          });
        }
        if (dripState.attachedDropId !== null) {
          const dObj = ceilingDrops.find((d) => d.id === dripState.attachedDropId);
          if (dObj) {
            const grow = Math.min(1, (p - 0.45) / 0.55);
            dObj.x = dripState.x;
            dObj.y = currentTipY - 6 + grow * 6;
            dObj.scale = 0.55 + grow * 0.45;
          }
        }
        if (p >= 1) {
          if (dripState.attachedDropId !== null) {
            const dObj = ceilingDrops.find((d) => d.id === dripState.attachedDropId);
            if (dObj) {
              dObj.falling = true;
              dObj.vy = 200;
              dObj.scale = 1;
            }
          }
          dripState.phase = 'recoiling';
          dripState.timer = 0;
          dripState.attachedDropId = null;
        }
      } else if (dripState.phase === 'recoiling') {
        const rt = dripState.timer;
        dripState.offsetY = 115 * Math.exp(-6.8 * rt) * Math.cos(15.5 * rt);
        if (rt >= 0.65) {
          dripState.phase = 'idle';
          dripState.timer = 0;
          dripState.offsetY = 0;
        }
      }

      wavePath = buildCeilingPath(t, dripState);

      for (let i = ceilingDrops.length - 1; i >= 0; i--) {
        const drop = ceilingDrops[i];
        if (drop.falling) {
          drop.vy += 1080 * dt;
          drop.y += drop.vy * dt;
        }
        // Absorb falling drops into the central slime blob on contact
        if (drop.falling && Math.hypot(drop.x - SLIME_CX, drop.y - SLIME_CY) < 92) {
          for (const pt of points) {
            if (Math.sin(pt.angle) < 0) {
              pt.velY += 65;
            }
          }
          ceilingDrops.splice(i, 1);
          continue;
        }
        if (drop.y > 740) {
          ceilingDrops.splice(i, 1);
        }
      }

      // B. Central Pudding Slime 2D Spring Physics Update
      if (grab.active) {
        const rawDx = pointer.x - grab.startX;
        const rawDy = pointer.y - grab.startY;
        const rawDist = Math.hypot(rawDx, rawDy);
        const maxPull = 135;

        if (rawDist > maxPull) {
          grab.pullX = (rawDx / rawDist) * maxPull;
          grab.pullY = (rawDy / rawDist) * maxPull;
        } else {
          grab.pullX = rawDx;
          grab.pullY = rawDy;
        }
      }

      const distToSlime = Math.hypot(pointer.x - SLIME_CX, pointer.y - SLIME_CY);
      const isRubbingSlime = pointer.inside && !grab.active && distToSlime < 120 && pointer.speed > 25;

      // Spawn rising internal bubbles when rubbing or stretching
      if (isRubbingSlime || grab.active) {
        bubbleSpawnTimer += dt;
        if (bubbleSpawnTimer > 0.16 && bubbles.length < 10) {
          bubbleSpawnTimer = 0;
          bubbles.push({
            id: ++bubbleIdCounter,
            x: SLIME_CX + (Math.random() - 0.5) * 110,
            y: SLIME_CY + 20 + Math.random() * 35,
            r: 3 + Math.random() * 4.5,
            vy: 35 + Math.random() * 30,
            life: 1.0
          });
        }
      }

      const worldPts = [];
      let totalPush = 0;

      // Compute hover indentation first to preserve volume via lateral bulge
      const pushes = points.map((pt) => {
        if (pointer.inside && !grab.active) {
          const d = Math.hypot(pointer.x - pt.baseX, pointer.y - pt.baseY);
          if (d < 78) {
            const p = (1 - d / 78) * 24;
            totalPush += p;
            return p;
          }
        }
        return 0;
      });

      const bulge = (totalPush / NUM_POINTS) * 0.85;

      for (let i = 0; i < NUM_POINTS; i++) {
        const pt = points[i];
        // Subtle idle dual-wave breathing motion
        const organicWave =
          Math.sin(t * 2.5 + i * 0.7) * 3.5 +
          Math.cos(t * 1.8 - i * 1.1) * 2.5;

        let targetX = pt.baseX + Math.cos(pt.angle) * (organicWave + (pushes[i] === 0 ? bulge : 0));
        let targetY = pt.baseY + Math.sin(pt.angle) * (organicWave + (pushes[i] === 0 ? bulge : 0));

        if (grab.active) {
          let angleDiff = pt.angle - grab.grabAngle;
          while (angleDiff > Math.PI) angleDiff -= Math.PI * 2;
          while (angleDiff < -Math.PI) angleDiff += Math.PI * 2;

          const weight = Math.exp(-(angleDiff * angleDiff) / (2 * 0.62 * 0.62));
          targetX += grab.pullX * weight;
          targetY += grab.pullY * weight;
        } else if (pushes[i] > 0) {
          targetX -= Math.cos(pt.angle) * pushes[i];
          targetY -= Math.sin(pt.angle) * pushes[i];
        }

        // Wobbly pudding spring constants
        const k = grab.active ? 210 : 125;
        const damp = grab.active ? 15 : 4.4;

        const ax = (targetX - pt.currX) * k - pt.velX * damp;
        const ay = (targetY - pt.currY) * k - pt.velY * damp;

        pt.velX += ax * dt;
        pt.velY += ay * dt;
        pt.currX += pt.velX * dt;
        pt.currY += pt.velY * dt;

        worldPts.push({ x: pt.currX, y: pt.currY });
      }

      slimePath = buildClosedSlimePath(worldPts);

      // Update internal rising bubbles
      for (let i = bubbles.length - 1; i >= 0; i--) {
        const b = bubbles[i];
        b.y -= b.vy * dt;
        b.x += Math.sin(t * 6 + b.id) * 18 * dt;
        b.life -= dt * 0.85;
        if (b.life <= 0) {
          bubbles.splice(i, 1);
        }
      }

      rafId = requestAnimationFrame(tick);
    };

    rafId = requestAnimationFrame(tick);
    return () => cancelAnimationFrame(rafId);
  });
</script>

<svelte:window
  onpointermove={handlePointerMove}
  onpointerup={handlePointerUp}
  onpointercancel={handlePointerUp}
/>

<section
  class="slime-stage"
  class:grabbing={grab.active}
  bind:this={wrapperEl}
  bind:clientWidth={width}
  bind:clientHeight={height}
  onpointerdown={handlePointerDown}
  onpointerleave={() => (pointer.inside = false)}
  role="application"
  aria-label="Interactive Cyber Slime"
>
  <!-- 1. Gooey-filtered Ceiling Wave + Central Pudding Slime -->
  <svg class="slime-svg" viewBox="0 0 {width} {height}">
    <defs>
      <filter id="slime-gooey-outline" x="-20%" y="-20%" width="140%" height="140%">
        <feGaussianBlur in="SourceGraphic" stdDeviation="4.4" result="BLUR" />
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

    <g filter="url(#slime-gooey-outline)">
      <g transform="scale({scaleX}, {scaleY})">
        <!-- Ceiling wave -->
        <path fill="#fff" d={wavePath} />
        <!-- Central pudding slime -->
        <path fill="#fff" d={slimePath} />
      </g>

      <!-- Falling ceiling drops (merge seamlessly into central slime on contact) -->
      {#each ceilingDrops as drop (drop.id)}
        <circle
          cx={drop.x * scaleX}
          cy={drop.y * scaleY}
          r={drop.r * drop.scale}
          fill="#fff"
        />
      {/each}
    </g>

    <!-- 2. Specular Highlight & Rising Internal Bubbles -->
    <g transform="scale({scaleX}, {scaleY})" pointer-events="none">
      <path
        d="M 142 325 Q 155 295, 188 290"
        fill="none"
        stroke="var(--point-blue)"
        stroke-width="2"
        stroke-linecap="round"
        opacity="0.65"
      />
      <circle cx="135" cy="338" r="2.2" fill="var(--point-blue)" opacity="0.65" />

      {#each bubbles as b (b.id)}
        <circle
          cx={b.x}
          cy={b.y}
          r={b.r}
          fill="none"
          stroke="var(--point-blue)"
          stroke-width="1.2"
          opacity={b.life * 0.75}
        />
      {/each}
    </g>
  </svg>

  <!-- 3. Top HUD Meta Text -->
  <div class="toy-meta">
    <div class="meta-top">
      <span class="toy-code">TOY #01</span>
      <span class="pet-counter">SQUISHES: {squishCount}</span>
    </div>
    <h1>Gooey Cyber Slime</h1>
    <p>Poke, rub, or pull the slime to stretch it.</p>
  </div>
</section>

<style>
  .slime-stage {
    position: absolute;
    inset: 0;
    overflow: hidden;
    user-select: none;
    touch-action: none;
    cursor: grab;
  }

  .slime-stage.grabbing {
    cursor: grabbing;
  }

  .slime-svg {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    display: block;
  }

  .toy-meta {
    position: relative;
    z-index: 5;
    padding: 80px 20px 0;
    pointer-events: none;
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
</style>