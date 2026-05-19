<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>IO1: The Sentinel — Retro Gameboy Landing Page</title>
  <style>
    :root {
      --shell: #d8d6b2;
      --shell-dark: #aaa67f;
      --screen-bezel: #5d6070;
      --screen: #9bbc0f;
      --screen-dark: #0f380f;
      --screen-mid: #306230;
      --screen-light: #c4e76b;
      --button: #7b1f47;
      --button-dark: #4f1430;
      --text: #182d16;
      --terminal-blue: #9edcff;
      --warning-red: #ff355e;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background:
        radial-gradient(circle at 50% 0%, rgba(28,40,52,0.35) 0%, rgba(6,8,10,0) 35%),
        #020303;
      font-family: "Courier New", monospace;
      color: var(--text);
      overflow-x: hidden;
      transition: background 2.2s ease, filter 1.8s ease;
      position: relative;
    }

    body.system-off {
      background: #000;
    }

    body::before {
      content: "";
      position: fixed;
      inset: 0;
      pointer-events: none;
      background-image:
        radial-gradient(circle at 12% 18%, rgba(155,188,15,0.9) 0 1px, transparent 1.5px),
        radial-gradient(circle at 72% 22%, rgba(155,188,15,0.7) 0 1px, transparent 1.5px),
        radial-gradient(circle at 88% 74%, rgba(155,188,15,0.75) 0 1px, transparent 1.5px),
        radial-gradient(circle at 26% 82%, rgba(155,188,15,0.65) 0 1px, transparent 1.5px),
        radial-gradient(circle at 54% 58%, rgba(155,188,15,0.55) 0 1px, transparent 1.5px),
        radial-gradient(circle at 40% 30%, rgba(155,188,15,0.45) 0 1px, transparent 1.5px);
      opacity: 0.35;
      z-index: -1;
      animation: starPulse 7s ease-in-out infinite alternate;
    }

    @keyframes starPulse {
      from {
        opacity: 0.18;
      }
      to {
        opacity: 0.42;
      }
    }

    .page-wrap {
      width: min(1060px, 96vw);
      display: grid;
      grid-template-columns: 430px 1fr;
      gap: 2rem;
      align-items: start;
      padding: 2rem 0;
      transition: opacity 1.5s ease;
    }

    body.system-off .page-wrap {
      opacity: 0.06;
    }

    .gameboy {
      margin-top: -1rem;
      background: linear-gradient(145deg, var(--shell), #efedca 55%, var(--shell-dark));
      border: 5px solid #817e63;
      border-radius: 28px 28px 70px 28px;
      padding: 1.8rem;
      box-shadow:
        0 30px 80px rgba(0,0,0,0.55),
        inset -10px -10px 0 rgba(0,0,0,0.08),
        inset 8px 8px 0 rgba(255,255,255,0.45);
      position: relative;
    }

    .brand-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 0.8rem;
      color: #333;
      font-size: 0.78rem;
      letter-spacing: 0.08em;
    }

    .power {
      display: flex;
      align-items: center;
      gap: 0.35rem;
      font-size: 0.65rem;
    }

    .power-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: #b01633;
      box-shadow: 0 0 10px #ff355e;
      transition: opacity 1.5s ease, box-shadow 1.5s ease;
    }

    body.system-off .power-dot {
      opacity: 0;
      box-shadow: none;
    }

    .screen-bezel {
      background: var(--screen-bezel);
      padding: 1.2rem 1rem 1.6rem;
      border-radius: 16px 16px 34px 16px;
      box-shadow: inset 0 0 0 4px rgba(0,0,0,0.22);
    }

    .screen-label {
      color: #c5c8d5;
      font-size: 0.64rem;
      letter-spacing: 0.12em;
      margin-bottom: 0.5rem;
      display: flex;
      justify-content: space-between;
    }

    .screen {
      width: 100%;
      height: 240px;
      background:
        linear-gradient(rgba(255,255,255,0.08) 50%, rgba(0,0,0,0.06) 50%),
        var(--screen);
      background-size: 100% 4px;
      border: 5px solid #23292f;
      position: relative;
      overflow: hidden;
      box-shadow: inset 0 0 25px rgba(0,0,0,0.35);
    }

    .screen::after {
      content: "";
      position: absolute;
      inset: 0;
      pointer-events: none;
      background: radial-gradient(circle at center, transparent 45%, rgba(0,0,0,0.18) 100%);
      z-index: 5;
    }

    canvas {
      width: 100%;
      height: 100%;
      image-rendering: pixelated;
      display: block;
    }

    .screen-overlay {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 1rem;
      background: rgba(155,188,15,0.88);
      z-index: 4;
    }

    .screen-overlay.hidden {
      display: none;
    }

    .screen-overlay h1,
    .screen-overlay h2 {
      margin: 0 0 0.8rem;
      font-size: 1.05rem;
      text-transform: uppercase;
      line-height: 1.2;
    }

    .screen-overlay p {
      margin: 0.25rem 0;
      font-size: 0.72rem;
      line-height: 1.35;
      max-width: 270px;
    }

    .pixel-button {
      margin-top: 1rem;
      border: 3px solid var(--screen-dark);
      background: var(--screen-light);
      color: var(--screen-dark);
      font-family: inherit;
      font-weight: bold;
      padding: 0.45rem 0.75rem;
      cursor: pointer;
      box-shadow: 4px 4px 0 var(--screen-dark);
      text-transform: uppercase;
    }

    .pixel-button:active {
      transform: translate(3px, 3px);
      box-shadow: 1px 1px 0 var(--screen-dark);
    }

    .shutdown-overlay {
      position: fixed;
      inset: 0;
      z-index: 20;
      background: #000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 2.4s ease;
    }

    .shutdown-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    .shutdown-button {
      display: none;
      margin-top: 1.2rem;
      border: 2px solid #9bbc0f;
      background: #020303;
      color: #9bbc0f;
      font-family: inherit;
      font-weight: bold;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      padding: 0.75rem 1rem;
      cursor: pointer;
      box-shadow: 0 0 18px rgba(155,188,15,0.25);
    }

    .shutdown-button.visible {
      display: inline-block;
    }

    .final-pulse {
      position: fixed;
      top: 50%;
      left: 50%;
      width: 10px;
      height: 10px;
      transform: translate(-50%, -50%);
      border-radius: 50%;
      background: #9b001c;
      box-shadow: 0 0 18px #ff355e;
      opacity: 0;
      z-index: 21;
      transition: opacity 1s ease;
    }

    .final-pulse.visible {
      opacity: 1;
    }

    .controls {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1rem;
      margin-top: 1.5rem;
      align-items: center;
    }

    .dpad {
      width: 115px;
      height: 115px;
      position: relative;
    }

    .dpad::before,
    .dpad::after {
      content: "";
      position: absolute;
      background: #282828;
      border-radius: 7px;
      box-shadow: inset -4px -4px 0 rgba(0,0,0,0.35);
    }

    .dpad::before {
      width: 38px;
      height: 110px;
      left: 38px;
      top: 0;
    }

    .dpad::after {
      height: 38px;
      width: 110px;
      left: 0;
      top: 36px;
    }

    .button-cluster {
      display: flex;
      justify-content: flex-end;
      gap: 1rem;
      transform: rotate(-18deg);
    }

    .round-button {
      width: 54px;
      height: 54px;
      background: radial-gradient(circle at 35% 35%, #a83c68, var(--button));
      border-radius: 50%;
      border: 4px solid var(--button-dark);
      box-shadow: 0 6px 0 var(--button-dark);
    }

    .speaker {
      position: absolute;
      right: 26px;
      bottom: 22px;
      display: grid;
      grid-template-columns: repeat(5, 5px);
      gap: 7px;
      transform: rotate(-15deg);
    }

    .speaker span {
      height: 42px;
      background: rgba(0,0,0,0.32);
      border-radius: 10px;
    }

    .landing-info {
      background: rgba(255,255,255,0.06);
      border: 1px solid rgba(255,255,255,0.14);
      color: #e8f5ff;
      padding: 1.6rem;
      border-radius: 24px;
      backdrop-filter: blur(14px);
      box-shadow: 0 20px 70px rgba(0,0,0,0.35);
      transition: opacity 1.2s ease, border-color 1.2s ease, background 1.2s ease;
    }

    .landing-info.unlocked {
      border-color: rgba(155,188,15,0.75);
      background: rgba(10,25,18,0.72);
    }

    .kicker {
      color: #9bbc0f;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      font-size: 0.75rem;
      margin-bottom: 0.75rem;
    }

    .landing-info h2 {
      margin: 0 0 1rem;
      font-size: clamp(2rem, 5vw, 4rem);
      line-height: 0.95;
      text-transform: uppercase;
    }

    .landing-info p {
      color: #bdd0dc;
      font-size: 1rem;
      line-height: 1.65;
      max-width: 560px;
      white-space: pre-line;
    }

    .locked-content {
      margin-top: 1.5rem;
      padding: 1rem;
      border: 1px dashed rgba(155,188,15,0.55);
      background: rgba(155,188,15,0.08);
      border-radius: 14px;
      transition: filter 0.8s ease, opacity 0.8s ease, transform 0.8s ease;
    }

    .locked-content.locked {
      filter: blur(4px);
      opacity: 0.45;
      user-select: none;
      pointer-events: none;
    }

    .locked-content:not(.locked) {
      filter: none;
      opacity: 1;
      transform: translateY(-2px);
    }

    .status-line {
      margin-top: 1rem;
      color: #9bbc0f;
      font-size: 0.9rem;
    }

    .archive-link {
      display: none;
      margin-top: 1rem;
      color: #101820;
      background: #9bbc0f;
      border: 0;
      padding: 0.65rem 0.9rem;
      font-family: inherit;
      font-weight: bold;
      cursor: pointer;
      box-shadow: 4px 4px 0 rgba(0,0,0,0.5);
    }

    .archive-link.visible {
      display: inline-block;
    }

    @media (max-width: 900px) {
      body {
        align-items: flex-start;
      }

      .page-wrap {
        grid-template-columns: 1fr;
        width: min(440px, 94vw);
      }
    }
  </style>
</head>
<body>
  <main class="page-wrap">
    <section class="gameboy" aria-label="Retro Gameboy game interface">
      <div class="brand-row">
        <strong>RETRO ESCAPE SYSTEM</strong>
        <div class="power"><span class="power-dot"></span> POWER</div>
      </div>

      <div class="screen-bezel">
        <div class="screen-label">
          <span>DOT MATRIX WITH STEREO SOUND</span>
          <span>IO-01</span>
        </div>

        <div class="screen">
          <canvas id="game" width="320" height="240"></canvas>

          <div id="startOverlay" class="screen-overlay">
            <h1>IO1: The Sentinel</h1>
            <p id="startText">Loading recovered navigational simulation...</p>
            <p><strong>SPACEBAR</strong> / TAP SCREEN TO JUMP</p>
            <button id="startButton" class="pixel-button">Begin Sequence</button>
          </div>

          <div id="winOverlay" class="screen-overlay hidden">
            <h2>Escape Confirmed</h2>
            <p>You were successful in your escape from Earth.</p>
            <p>Good luck finding a new home.</p>
            <button id="againButton" class="pixel-button">Reinitialise</button>
          </div>
        </div>
      </div>

      <div class="controls" aria-hidden="true">
        <div class="dpad"></div>
        <div class="button-cluster">
          <div class="round-button"></div>
          <div class="round-button"></div>
        </div>
      </div>

      <div class="speaker" aria-hidden="true">
        <span></span><span></span><span></span><span></span><span></span>
      </div>
    </section>

    <section id="landingInfo" class="landing-info">
      <div id="kicker" class="kicker">Transmission Locked</div>
      <h2>Welcome to I/O 1 &ldquo;The Sentinel&rdquo;</h2>
      <p>
Good evening.

You are about to initiate the I/O 1 Sentinel navigational sequence.

Before access can be granted to the classified archive materials, you will be required to demonstrate basic evasive capability.

A series of unidentified black monolithic objects are currently moving toward your position.

Their origin remains uncertain.

Their intentions are not.

Successfully avoid three incoming objects and the top secret I/O files will be unlocked for review.

I hope you will complete the sequence successfully.
      </p>

      <div id="introContent" class="locked-content locked">
        <h3>The I/O Project Monologue</h3>
        <p><strong>SYSTEM NOTICE:</strong> Archive access has been granted. When you are ready to terminate the Sentinel system, please press SPACEBAR or tap the screen to begin shutdown.</p>
        <p>
I started this project in September 2024 as an investigation into the relationship between three ideas: First Nature, the natural environment; Second Nature, the built environment; and Third Nature, the digital world.

Across the project, I developed these ideas through three connected phases using research, experimentation, and reflection.

In the first phase, The Sentinel, I explored industrialisation, environmental collapse, and the idea of humanity escaping Earth. Through my research, I came to see this as unrealistic and overly dependent on technology, so the phase became a critical rejection of that possibility.

In the second phase, Building the Hypogeal Landscape, I shifted from looking outward to looking inward, exploring underground environments, architecture, and sustainability. I researched architectural history to investigate how structures could exist in balance with nature rather than dominate it.

In the final phase, Aerial Intersection: The Ionospheric Woodpecker, I explored the boundary between Earth and space through the ionosphere. I became interested in how it functions both as protection and as a technological communication interface.

I also researched the Duga radar system during the Cold War, using it as both a visual and conceptual influence to explore surveillance, control, and the relationship between nature and technology.

Overall, the project is an investigation into humanity’s relationship with technology, political systems, and environmental change, while also attempting to demonstrate a transparent and responsible use of AI within the creative process.
        </p>
      </div>

      <div id="statusLine" class="status-line">Status: Intro locked. Complete the escape sequence.</div>
      <button id="archiveButton" class="archive-link">Access Classified Archive</button>
    </section>
  </main>

  <div id="shutdownOverlay" class="shutdown-overlay" aria-hidden="true"></div>
  <div id="finalPulse" class="final-pulse" aria-hidden="true"></div>
  <button id="shutdownButton" class="shutdown-button">System Shutdown</button>

  <script>
    const canvas = document.getElementById("game");
    const ctx = canvas.getContext("2d");

    const startOverlay = document.getElementById("startOverlay");
    const startText = document.getElementById("startText");
    const winOverlay = document.getElementById("winOverlay");
    const startButton = document.getElementById("startButton");
    const againButton = document.getElementById("againButton");
    const introContent = document.getElementById("introContent");
    const statusLine = document.getElementById("statusLine");
    const landingInfo = document.getElementById("landingInfo");
    const kicker = document.getElementById("kicker");
    const archiveButton = document.getElementById("archiveButton");
    const shutdownOverlay = document.getElementById("shutdownOverlay");
    const finalPulse = document.getElementById("finalPulse");
    const shutdownButton = document.getElementById("shutdownButton");

    const groundY = 190;
    let running = false;
    let won = false;
    let booted = false;
    let shutdownStarted = false;
    let frame = 0;
    let clearedObstacles = 0;
    let obstacleTimer = 0;
    let mode = "boot";

    const player = {
      x: 52,
      y: groundY - 26,
      width: 22,
      height: 26,
      vy: 0,
      gravity: 0.72,
      jumpPower: -12,
      grounded: true
    };

    let obstacles = [];
    let stars = [];
    let bootLines = [];
    let bootIndex = 0;
    let bootTimer = 0;
    let halTimer = 0;
    let halMessageIndex = 0;
    let completionTimer = null;
    let rewardTimer = null;
    let awaitingShutdownInput = false;
    let shutdownTimers = [];

    const bootSequence = [
      "I/O BIOS 01.84",
      "CHECKING MEMORY... OK",
      "CALIBRATING COSMIC MAP... OK",
      "MONOLITH TRACKING ARRAY... ACTIVE",
      "CLASSIFIED ARCHIVE... SEALED",
      "SENTINEL SIMULATION READY"
    ];

    const halMessages = [
      "THE SENTINEL SEQUENCE IS NOW COMPLETE.",
      "YOUR RESPONSES HAVE BEEN RECORDED.",
      "FURTHER SURVIVAL PROBABILITIES REMAIN UNCERTAIN.",
      "GOOD LUCK FINDING A NEW HOME.",
      "GOODBYE."
    ];

    function clearSequenceTimers() {
      if (completionTimer) clearTimeout(completionTimer);
      if (rewardTimer) clearTimeout(rewardTimer);
      awaitingShutdownInput = false;
      shutdownTimers.forEach(timer => clearTimeout(timer));
      completionTimer = null;
      rewardTimer = null;
      shutdownTimers = [];
    }

    function resetGame() {
      clearSequenceTimers();
      running = false;
      won = false;
      booted = false;
      shutdownStarted = false;
      frame = 0;
      clearedObstacles = 0;
      obstacleTimer = 0;
      bootIndex = 0;
      bootTimer = 0;
      halTimer = 0;
      halMessageIndex = 0;
      mode = "boot";
      bootLines = [];
      player.y = groundY - player.height;
      player.vy = 0;
      player.grounded = true;
      obstacles = [];
      stars = Array.from({ length: 30 }, () => ({
        x: Math.random() * canvas.width,
        y: Math.random() * 138 + 8,
        size: Math.random() > 0.7 ? 2 : 1
      }));
      introContent.classList.add("locked");
      landingInfo.classList.remove("unlocked");
      archiveButton.classList.remove("visible");
      shutdownOverlay.classList.remove("active");
      finalPulse.classList.remove("visible");
      shutdownButton.classList.remove("visible");
      document.body.classList.remove("system-off");
      kicker.textContent = "Transmission Locked";
      statusLine.textContent = "Status: Intro locked. Complete the escape sequence.";
      winOverlay.classList.add("hidden");
      startOverlay.classList.remove("hidden");
      startOverlay.querySelector("h1").textContent = "IO1: The Sentinel";
      startText.textContent = "Loading recovered navigational simulation...";
      startButton.textContent = "Begin Sequence";
      draw();
    }

    function startGame() {
      if (won || shutdownStarted) return;
      running = true;
      startOverlay.classList.add("hidden");
      winOverlay.classList.add("hidden");
      if (!booted) {
        mode = "boot";
      } else {
        mode = "game";
      }
      requestAnimationFrame(loop);
    }

    function jump() {
      if (!running || mode !== "game") return;
      if (player.grounded) {
        player.vy = player.jumpPower;
        player.grounded = false;
      }
    }

    function spawnObstacle() {
      if (clearedObstacles + obstacles.length >= 3) return;
      obstacles.push({
        x: canvas.width + 20,
        y: groundY - 48,
        width: 18,
        height: 48,
        speed: 3.15,
        passed: false
      });
    }

    function updateBoot() {
      bootTimer++;
      if (bootTimer % 28 === 0 && bootIndex < bootSequence.length) {
        bootLines.push(bootSequence[bootIndex]);
        bootIndex++;
      }
      if (bootIndex >= bootSequence.length && bootTimer > 205) {
        booted = true;
        mode = "game";
        statusLine.textContent = "Status: Navigation active. Avoid three monoliths.";
      }
    }

    function updateGame() {
      obstacleTimer++;

      player.y += player.vy;
      player.vy += player.gravity;

      if (player.y >= groundY - player.height) {
        player.y = groundY - player.height;
        player.vy = 0;
        player.grounded = true;
      }

      if (obstacleTimer > 92) {
        spawnObstacle();
        obstacleTimer = 0;
      }

      obstacles.forEach(obstacle => {
        obstacle.x -= obstacle.speed;
        if (!obstacle.passed && obstacle.x + obstacle.width < player.x) {
          obstacle.passed = true;
          clearedObstacles++;
          statusLine.textContent = `Status: ${clearedObstacles}/3 monoliths evaded.`;
        }
      });

      obstacles = obstacles.filter(obstacle => obstacle.x + obstacle.width > -20);

      for (const obstacle of obstacles) {
        if (isColliding(player, obstacle)) {
          crashReset();
          return;
        }
      }

      if (clearedObstacles >= 3 && obstacles.length === 0) {
        completeGame();
      }
    }

    function updateHal() {
      halTimer++;
      if (halTimer % 115 === 0 && halMessageIndex < halMessages.length - 1) {
        halMessageIndex++;
      }
      if (halTimer > 680 && !shutdownStarted) {
        startShutdown();
      }
    }

    function update() {
      frame++;
      if (mode === "boot") updateBoot();
      if (mode === "game") updateGame();
      if (mode === "hal") updateHal();
    }

    function isColliding(a, b) {
      return (
        a.x < b.x + b.width &&
        a.x + a.width > b.x &&
        a.y < b.y + b.height &&
        a.y + a.height > b.y
      );
    }

    function crashReset() {
      running = false;
      obstacles = [];
      clearedObstacles = 0;
      obstacleTimer = 0;
      player.y = groundY - player.height;
      player.vy = 0;
      player.grounded = true;
      mode = "game";
      startOverlay.classList.remove("hidden");
      startOverlay.querySelector("h1").textContent = "Impact Recorded";
      startText.textContent = "The sequence failed. Reinitialise and attempt evasive correction.";
      startButton.textContent = "Retry Navigation";
      statusLine.textContent = "Status: Impact detected. Intro still locked.";
      draw();
    }

    function completeGame() {
      running = false;
      won = true;
      mode = "hal";
      introContent.classList.remove("locked");
      landingInfo.classList.add("unlocked");
      archiveButton.classList.add("visible");
      shutdownButton.classList.add("visible");
      kicker.textContent = "Transmission Unlocked";
      statusLine.textContent = "Status: Archive unlocked. Awaiting manual shutdown command.";
      winOverlay.classList.remove("hidden");
      introContent.scrollIntoView({ behavior: "smooth", block: "center" });
      completionTimer = setTimeout(() => {
        if (!won || shutdownStarted) return;
        winOverlay.classList.add("hidden");
      }, 2600);
      awaitingShutdownInput = true;
    }

    function startShutdown() {
      shutdownStarted = true;
      statusLine.textContent = "Status: System shutdown initiated.";
      shutdownOverlay.classList.add("active");
      shutdownTimers.push(setTimeout(() => finalPulse.classList.add("visible"), 1700));
      shutdownTimers.push(setTimeout(() => finalPulse.classList.remove("visible"), 4100));
      shutdownTimers.push(setTimeout(() => document.body.classList.add("system-off"), 2200));
      
    }

    function drawBoot() {
      ctx.fillStyle = "#9bbc0f";
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      ctx.fillStyle = "#0f380f";
      ctx.font = "12px Courier New";
      ctx.fillText("RECOVERED TRAINING DEVICE", 14, 24);
      ctx.fillText("-------------------------", 14, 40);
      bootLines.forEach((line, index) => {
        ctx.fillText(`> ${line}`, 14, 62 + index * 20);
      });
      if (frame % 40 < 20) {
        ctx.fillRect(14, 205, 8, 12);
      }
    }

    function drawGame() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.fillStyle = "#9bbc0f";
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.fillStyle = "#306230";
      stars.forEach(star => {
        const x = (star.x - frame * 0.25) % canvas.width;
        ctx.fillRect(x < 0 ? x + canvas.width : x, star.y, star.size, star.size);
      });

      ctx.fillStyle = "#4f7f2a";
      ctx.beginPath();
      ctx.arc(242, 250, 150, Math.PI, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#306230";
      ctx.fillRect(0, groundY, canvas.width, 6);
      ctx.fillRect(0, groundY + 12, canvas.width, 3);

      ctx.fillStyle = "#0f380f";
      ctx.fillRect(player.x, player.y, player.width, player.height);
      ctx.fillRect(player.x + 5, player.y - 8, 12, 8);
      ctx.fillStyle = "#9bbc0f";
      ctx.fillRect(player.x + 6, player.y + 6, 10, 6);

      if (!player.grounded || frame % 18 < 9) {
        ctx.fillStyle = "#306230";
        ctx.fillRect(player.x + 7, player.y + player.height, 8, 8);
      }

      obstacles.forEach(obstacle => {
        ctx.fillStyle = "#0a120a";
        ctx.fillRect(obstacle.x, obstacle.y, obstacle.width, obstacle.height);
        ctx.fillStyle = "#0f380f";
        ctx.fillRect(obstacle.x + 3, obstacle.y + 3, 3, obstacle.height - 6);
        ctx.fillStyle = "#9bbc0f";
        if (frame % 24 < 12) ctx.fillRect(obstacle.x + 6, obstacle.y + 7, 2, 2);
      });

      ctx.fillStyle = "#0f380f";
      ctx.font = "12px Courier New";
      ctx.fillText(`MONOLITHS: ${clearedObstacles}/3`, 12, 20);
      ctx.fillText("SPACE = JUMP", 190, 20);
    }

    function drawHal() {
      ctx.fillStyle = "#0f380f";
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      const pulse = 7 + Math.sin(frame / 10) * 3;
      const cx = canvas.width / 2;
      const cy = 82;

      ctx.fillStyle = "#306230";
      ctx.fillRect(72, 24, 176, 120);
      ctx.fillStyle = "#9bbc0f";
      ctx.fillRect(82, 34, 156, 100);
      ctx.fillStyle = "#0f380f";
      ctx.fillRect(92, 44, 136, 80);

      ctx.fillStyle = "#306230";
      ctx.beginPath();
      ctx.arc(cx, cy, 35, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#9bbc0f";
      ctx.beginPath();
      ctx.arc(cx, cy, 22, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#0f380f";
      ctx.beginPath();
      ctx.arc(cx, cy, pulse, 0, Math.PI * 2);
      ctx.fill();

      if (frame % 18 < 9) {
        ctx.fillStyle = "#306230";
        ctx.fillRect(cx - 32, 150, 64, 5);
        ctx.fillRect(cx - 22, 160, 44, 5);
      }

      ctx.fillStyle = "#9bbc0f";
      ctx.font = "10px Courier New";
      wrapText(halMessages[halMessageIndex], 24, 190, 272, 13);
    }

    function wrapText(text, x, y, maxWidth, lineHeight) {
      const words = text.split(" ");
      let line = "";
      for (let n = 0; n < words.length; n++) {
        const testLine = line + words[n] + " ";
        const metrics = ctx.measureText(testLine);
        if (metrics.width > maxWidth && n > 0) {
          ctx.fillText(line, x, y);
          line = words[n] + " ";
          y += lineHeight;
        } else {
          line = testLine;
        }
      }
      ctx.fillText(line, x, y);
    }

    function draw() {
      if (mode === "boot") drawBoot();
      if (mode === "game") drawGame();
      if (mode === "hal") drawHal();
    }

    function loop() {
      if (!running) return;
      update();
      draw();
      requestAnimationFrame(loop);
    }

    document.addEventListener("keydown", event => {
      if (event.code === "Space") {
        event.preventDefault();

        if (awaitingShutdownInput && won && !shutdownStarted) {
          awaitingShutdownInput = false;
          mode = "hal";
          running = true;
          requestAnimationFrame(loop);
          return;
        }

        if (!running && !won) startGame();
        jump();
      }
    });

    canvas.addEventListener("pointerdown", () => {
      if (awaitingShutdownInput && won && !shutdownStarted) {
        awaitingShutdownInput = false;
        mode = "hal";
        running = true;
        requestAnimationFrame(loop);
        return;
      }

      if (!running && !won) startGame();
      jump();
    });

    startButton.addEventListener("click", () => {
      startGame();
    });

    againButton.addEventListener("click", resetGame);

    archiveButton.addEventListener("click", () => {
      introContent.scrollIntoView({ behavior: "smooth", block: "center" });
    });

    shutdownButton.addEventListener("click", () => {
      if (awaitingShutdownInput && won && !shutdownStarted) {
        awaitingShutdownInput = false;
        mode = "hal";
        running = true;
        requestAnimationFrame(loop);
      }
    });

    resetGame();
  </script>
</body>
</html>
