# Eat-5-star-do-nothing
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
  <title>For Madam Jii ❤️</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: system-ui, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
    }
    body {
      background: linear-gradient(145deg, #0b1a33 0%, #1a3a5c 100%);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      margin: 0;
    }
    /* main glass card */
    .app-container {
      width: 100%;
      max-width: 480px;
      min-height: 700px;
      background: rgba(255, 255, 255, 0.08);
      backdrop-filter: blur(18px) saturate(180%);
      -webkit-backdrop-filter: blur(18px) saturate(180%);
      border-radius: 56px;
      box-shadow: 0 30px 60px rgba(0, 0, 0, 0.5), inset 0 0 0 1px rgba(255, 255, 255, 0.2);
      padding: 24px 20px 30px;
      position: relative;
      overflow: hidden;
      transition: all 0.2s;
      border: 1px solid rgba(255, 255, 255, 0.15);
    }
    /* floating hearts background */
    .floating-hearts {
      position: absolute;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }
    .heart-float {
      position: absolute;
      color: rgba(255, 200, 220, 0.25);
      font-size: 1.8rem;
      animation: floatUp 18s infinite linear;
      bottom: -20px;
      user-select: none;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(0.6) rotate(0deg); opacity: 0; }
      10% { opacity: 0.6; }
      90% { opacity: 0.6; }
      100% { transform: translateY(-900px) scale(1.2) rotate(30deg); opacity: 0; }
    }
    /* screens */
    .screen {
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 22px;
      text-align: center;
      position: relative;
      z-index: 2;
      width: 100%;
      min-height: 560px;
      animation: fadeSlide 0.5s ease;
    }
    .screen.active {
      display: flex;
    }
    @keyframes fadeSlide {
      0% { opacity: 0; transform: translateY(18px); }
      100% { opacity: 1; transform: translateY(0); }
    }
    h1, h2, h3, p {
      color: white;
      text-shadow: 0 4px 20px rgba(0,0,0,0.3);
      letter-spacing: 0.02em;
    }
    h1 {
      font-size: 2.8rem;
      font-weight: 700;
      background: linear-gradient(135deg, #f0eaff, #b8d0ff);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      margin-bottom: 6px;
    }
    h2 {
      font-size: 2.0rem;
      font-weight: 600;
      background: linear-gradient(135deg, #f5f0ff, #b4ceff);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }
    .subtitle {
      font-size: 1.2rem;
      color: rgba(255, 255, 255, 0.8);
      font-weight: 300;
    }
    .btn {
      background: rgba(255, 255, 255, 0.12);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      border: 1px solid rgba(255, 255, 255, 0.25);
      padding: 14px 42px;
      border-radius: 60px;
      font-size: 1.3rem;
      font-weight: 600;
      color: white;
      box-shadow: 0 8px 30px rgba(0, 20, 40, 0.4);
      cursor: pointer;
      transition: all 0.2s;
      letter-spacing: 0.5px;
      background: rgba(70, 130, 255, 0.2);
      border-color: rgba(255, 255, 255, 0.4);
    }
    .btn:active {
      transform: scale(0.96);
    }
    .btn-primary {
      background: linear-gradient(145deg, #3a7aff, #1f4fc0);
      border: none;
      color: white;
      box-shadow: 0 10px 30px rgba(30, 80, 255, 0.4);
    }
    .btn-primary:active {
      transform: scale(0.94);
    }
    /* gift grid */
    .gift-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 16px;
      width: 100%;
      max-width: 340px;
      margin: 10px 0;
    }
    .gift-box {
      background: rgba(255, 255, 255, 0.08);
      backdrop-filter: blur(4px);
      border-radius: 32px;
      padding: 20px 6px;
      font-size: 2.6rem;
      border: 1px solid rgba(255, 255, 255, 0.15);
      box-shadow: 0 8px 18px rgba(0,0,0,0.2);
      transition: all 0.15s;
      cursor: pointer;
      aspect-ratio: 1/1;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .gift-box:active {
      transform: scale(0.92);
    }
    .card-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
      width: 100%;
      max-width: 340px;
    }
    .memory-card {
      background: rgba(255, 255, 255, 0.08);
      backdrop-filter: blur(4px);
      border-radius: 28px;
      aspect-ratio: 1/1;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2.6rem;
      border: 1px solid rgba(255,255,255,0.15);
      transition: all 0.15s;
      cursor: pointer;
      box-shadow: 0 6px 14px rgba(0,0,0,0.1);
    }
    .memory-card.matched {
      background: rgba(80, 200, 120, 0.25);
      border-color: #7affb0;
      cursor: default;
      opacity: 0.8;
      transform: scale(0.96);
    }
    .memory-card:active {
      transform: scale(0.94);
    }
    /* star catcher */
    .star-field {
      background: rgba(0, 0, 0, 0.2);
      border-radius: 48px;
      padding: 20px 10px;
      width: 100%;
      max-width: 340px;
      min-height: 200px;
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 12px;
      backdrop-filter: blur(4px);
      border: 1px solid rgba(255,255,255,0.1);
      position: relative;
    }
    .star-item {
      font-size: 2.8rem;
      cursor: pointer;
      transition: all 0.1s;
      filter: drop-shadow(0 0 10px #ffd966);
      animation: twinkle 1.4s infinite alternate;
    }
    .star-item:active {
      transform: scale(0.8);
    }
    @keyframes twinkle {
      0% { transform: scale(0.9); opacity: 0.7; }
      100% { transform: scale(1.2); opacity: 1; }
    }
    .progress-bar {
      width: 100%;
      max-width: 300px;
      height: 12px;
      background: rgba(255,255,255,0.1);
      border-radius: 40px;
      overflow: hidden;
      margin: 4px 0;
    }
    .progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #f9d976, #f39c6d);
      border-radius: 40px;
      transition: width 0.3s;
    }
    .combo-badge {
      background: rgba(255, 215, 0, 0.15);
      padding: 6px 20px;
      border-radius: 60px;
      border: 1px solid rgba(255, 215, 0, 0.3);
      color: #ffe28a;
      font-weight: 600;
    }
    .love-meter {
      width: 100%;
      max-width: 300px;
      height: 28px;
      background: rgba(255, 255, 255, 0.1);
      border-radius: 60px;
      overflow: hidden;
      border: 1px solid rgba(255, 200, 200, 0.2);
    }
    .love-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #ff5e7c, #ff2d55);
      border-radius: 60px;
      transition: width 0.8s cubic-bezier(0.34, 1.56, 0.64, 1);
    }
    .letter-box {
      background: rgba(255, 255, 255, 0.05);
      backdrop-filter: blur(8px);
      border-radius: 40px;
      padding: 24px 18px;
      border: 1px solid rgba(255, 255, 255, 0.1);
      max-height: 300px;
      overflow-y: auto;
      width: 100%;
      text-align: left;
      color: #eef5ff;
      font-size: 0.95rem;
      line-height: 1.6;
    }
    .letter-box p {
      margin-bottom: 12px;
    }
    .typewriter-cursor::after {
      content: '|';
      animation: blink 0.8s infinite;
      color: #b8d0ff;
    }
    @keyframes blink { 0%,100%{ opacity:1; } 50%{ opacity:0; } }
    .escape-btn {
      position: relative;
      transition: all 0.2s;
    }
    input {
      background: rgba(255,255,255,0.06);
      border: 1px solid rgba(255,255,255,0.2);
      padding: 14px 20px;
      border-radius: 60px;
      font-size: 1.2rem;
      color: white;
      width: 100%;
      max-width: 260px;
      backdrop-filter: blur(4px);
      text-align: center;
    }
    input::placeholder {
      color: rgba(255,255,255,0.3);
    }
    .shake {
      animation: shake 0.4s ease;
    }
    @keyframes shake {
      0%,100%{ transform: translateX(0); }
      20%{ transform: translateX(-12px); }
      40%{ transform: translateX(12px); }
      60%{ transform: translateX(-8px); }
      80%{ transform: translateX(8px); }
    }
    .flex-row {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      justify-content: center;
    }
    .confetti-piece {
      position: absolute;
      width: 10px;
      height: 10px;
      border-radius: 2px;
      animation: confettiFall 2s linear forwards;
    }
    @keyframes confettiFall {
      0% { transform: translateY(0) rotate(0deg); opacity: 1; }
      100% { transform: translateY(300px) rotate(720deg); opacity: 0; }
    }
    @media (max-width: 400px) {
      .gift-grid { gap: 10px; }
      .gift-box { font-size: 2rem; }
      .card-grid { gap: 8px; }
      .memory-card { font-size: 2rem; }
    }
  </style>
</head>
<body>
<div class="app-container" id="app">
  <div class="floating-hearts" id="floatingHearts"></div>

  <!-- SCREENS -->
  <!-- 1. Welcome -->
  <div class="screen active" id="screenWelcome">
    <h1>For Madam Jii ❤️</h1>
    <p class="subtitle">I made something special just for you...</p>
    <button class="btn btn-primary" onclick="goToStory()">Start ✨</button>
  </div>

  <!-- 2. Story Intro -->
  <div class="screen" id="screenStory">
    <h2>💙 Story time</h2>
    <div id="typewriterStory" class="letter-box" style="max-height:200px; font-size:1.1rem; text-align:center;"></div>
    <button class="btn btn-primary" onclick="goToRound1()">Next ➜</button>
  </div>

  <!-- 3. Round 1 – Find My Heart -->
  <div class="screen" id="screenRound1">
    <h2>❤️ Find My Heart</h2>
    <p style="color:rgba(255,255,255,0.7);">12 boxes, one heart</p>
    <div class="gift-grid" id="giftGrid"></div>
    <div id="round1Feedback" style="min-height:40px; color:#ffb3b3;"></div>
  </div>

  <!-- 4. Cute conversation (after round1) -->
  <div class="screen" id="screenConv">
    <h2>😊 Cute Chat</h2>
    <p style="color:white; font-size:1.2rem;">"Haye! tum toh dil chura liya 😂❤️"</p>
    <p style="color:rgba(255,255,255,0.6);">Ab agla round...</p>
    <button class="btn btn-primary" onclick="goToRound2()">Memory Match 🧠</button>
  </div>

  <!-- 5. Round 2 – Memory Match -->
  <div class="screen" id="screenRound2">
    <h2>🧠 Memory Match</h2>
    <p style="color:rgba(255,255,255,0.6);">match all pairs</p>
    <div class="card-grid" id="memoryGrid"></div>
    <div id="memoryStatus" style="min-height:30px; color:#b8ffb0;"></div>
  </div>

  <!-- 6. Brightest Star Story -->
  <div class="screen" id="screenStarStory">
    <h2>✨ Brightest Star</h2>
    <div class="letter-box" style="text-align:center; font-size:1rem;">
      <p>Log kehte hain ki har star apni jagah shine karta hai... lekin sach to yeh hai ki sabse pehle nazar hamesha us star par hi jaati hai jo sabse zyada chamakta hai. Meri life me bhi woh brightest star... sirf tum ho, Madam Jii. Aur jaise woh star poore aasman ko roshan karta hai, waise hi tum meri life ko. ✨❤️</p>
    </div>
    <button class="btn btn-primary" onclick="goToRound3()">Catch Stars ⭐</button>
  </div>

  <!-- 7. Round 3 – Catch The Stars -->
  <div class="screen" id="screenRound3">
    <h2>⭐ Catch Stars</h2>
    <div class="star-field" id="starField"></div>
    <div style="display:flex; gap:20px; flex-wrap:wrap; justify-content:center;">
      <span style="color:white;">⭐ <span id="starScore">0</span>/15</span>
      <span class="combo-badge" id="comboDisplay">🔥 0x</span>
    </div>
    <div class="progress-bar"><div class="progress-fill" id="starProgress"></div></div>
    <div id="starMsg" style="min-height:30px; color:#ffe28a;"></div>
  </div>

  <!-- 8. Lucky Gift -->
  <div class="screen" id="screenLucky">
    <h2>🎁 Lucky Gift</h2>
    <p style="color:rgba(255,255,255,0.7);">pick one box</p>
    <div class="gift-grid" id="luckyGrid"></div>
    <div id="luckyResult" style="min-height:40px;"></div>
  </div>

  <!-- 9. Password -->
  <div class="screen" id="screenPassword">
    <h2>🔐 Password</h2>
    <p style="color:rgba(255,255,255,0.6);">Enter the secret word</p>
    <input type="text" id="passwordInput" placeholder="Type here..." autocomplete="off">
    <button class="btn btn-primary" onclick="checkPassword()">Unlock ✨</button>
    <div id="passwordHint" style="min-height:30px; color:#ffb0b0;"></div>
  </div>

  <!-- 10. Spin The Wheel -->
  <div class="screen" id="screenWheel">
    <h2>🎡 Spin The Wheel</h2>
    <div style="display:flex; flex-wrap:wrap; gap:12px; justify-content:center; max-width:320px;">
      <span style="background:rgba(255,255,255,0.05); padding:8px 18px; border-radius:60px;">🤗 Hug</span>
      <span style="background:rgba(255,255,255,0.05); padding:8px 18px; border-radius:60px;">😊 Smile</span>
      <span style="background:rgba(255,255,255,0.05); padding:8px 18px; border-radius:60px;">🌹 Rose</span>
      <span style="background:rgba(255,255,255,0.05); padding:8px 18px; border-radius:60px;">🍫 Chocolate</span>
      <span style="background:rgba(255,255,255,0.05); padding:8px 18px; border-radius:60px;">💌 Secret</span>
    </div>
    <button class="btn btn-primary" onclick="spinWheel()">🎡 Spin</button>
    <div id="wheelResult" style="min-height:50px; font-size:1.4rem; color:#ffe8b0;"></div>
  </div>

  <!-- 11. Love Meter -->
  <div class="screen" id="screenLoveMeter">
    <h2>❤️ Love Meter</h2>
    <div class="love-meter"><div class="love-fill" id="loveFill"></div></div>
    <div id="lovePercent" style="font-size:2.4rem; font-weight:700; color:#ff8099;">9999%</div>
    <p style="color:rgba(255,255,255,0.7);">infinite love ❤️</p>
    <button class="btn btn-primary" onclick="goToLetter()">Read Letter 💌</button>
  </div>

  <!-- 12. Emotional Letter -->
  <div class="screen" id="screenLetter">
    <h2>💌 Emotional Letter</h2>
    <div id="letterTypewriter" class="letter-box" style="max-height:260px;"></div>
    <button class="btn btn-primary" onclick="goToFinalQuestion()">💖 Next</button>
  </div>

  <!-- 13. Final Question -->
  <div class="screen" id="screenFinalQ">
    <h2>Will you always keep smiling? ❤️</h2>
    <div class="flex-row">
      <button class="btn btn-primary" id="yesBtn" onclick="answerYes()">YES</button>
      <button class="btn" id="noBtn" onclick="answerNo()">NO</button>
    </div>
    <div id="finalMsg" style="min-height:40px;"></div>
  </div>

  <!-- 14. Final Screen -->
  <div class="screen" id="screenFinal">
    <div style="font-size:5rem; animation: pulse 1.5s infinite;">❤️</div>
    <h2 style="font-size:1.8rem;">Made with ❤️ only for Madam Jii.</h2>
    <button class="btn btn-primary" onclick="resetAll()">🔄 Replay</button>
  </div>
</div>
<script>
  (function(){
    // ---- floating hearts ----
    const heartsContainer = document.getElementById('floatingHearts');
    for(let i=0;i<14;i++){
      const span = document.createElement('span');
      span.className = 'heart-float';
      span.textContent = ['❤️','💙','💖','✨','🌸','💕'][Math.floor(Math.random()*6)];
      span.style.left = Math.random()*100 + '%';
      span.style.fontSize = (1.2 + Math.random()*2.2) + 'rem';
      span.style.animationDuration = (15 + Math.random()*20) + 's';
      span.style.animationDelay = (Math.random()*20) + 's';
      heartsContainer.appendChild(span);
    }

    // ---- helpers ----
    function showScreen(id){
      document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
      document.getElementById(id).classList.add('active');
    }

    // ---- story typewriter ----
    let storyText = "Tumhari ek muskaan meri poori duniya badal deti hai... 💙 yeh safar tumhare liye hai.";
    function goToStory(){
      showScreen('screenStory');
      const el = document.getElementById('typewriterStory');
      el.innerHTML = '';
      let idx=0;
      function type(){
        if(idx < storyText.length){
          el.innerHTML += storyText[idx];
          idx++;
          setTimeout(type, 40);
        }
      }
      type();
    }

    // ---- round1 ----
    let heartFound = false;
    function goToRound1(){
      showScreen('screenRound1');
      heartFound = false;
      const grid = document.getElementById('giftGrid');
      grid.innerHTML = '';
      const heartIndex = Math.floor(Math.random()*12);
      for(let i=0;i<12;i++){
        const box = document.createElement('div');
        box.className = 'gift-box';
        box.textContent = '🎁';
        box.dataset.index = i;
        box.onclick = function(){
          if(heartFound) return;
          if(i===heartIndex){
            box.textContent = '❤️';
            box.style.background = 'rgba(255,80,80,0.3)';
            heartFound = true;
            document.getElementById('round1Feedback').innerHTML = '💥 Heart explosion! ❤️❤️❤️';
            launchConfetti();
            setTimeout(()=>{ goToConv(); }, 900);
          } else {
            const msgs = ['🤔 kahan hai?', '😅 galat!', '🥺 thoda aur try', '😜 nope!', '💪 almost!'];
            document.getElementById('round1Feedback').textContent = msgs[Math.floor(Math.random()*msgs.length)];
            box.style.transform = 'scale(0.9)';
            setTimeout(()=>{ box.style.transform = ''; }, 200);
          }
        };
        grid.appendChild(box);
      }
    }

    function goToConv(){ showScreen('screenConv'); }
    function goToRound2(){ 
      showScreen('screenRound2');
      initMemory();
    }

    // memory match
    let memoryCards = [];
    let flipped = [];
    let matched = 0;
    function initMemory(){
      const emojis = ['🐶','🐱','🐭','🐹','🐰','🦊','🐻','🐼'];
      const deck = [...emojis, ...emojis];
      for(let i=deck.length-1;i>0;i--){ const j=Math.floor(Math.random()*(i+1)); [deck[i],deck[j]]=[deck[j],deck[i]]; }
      memoryCards = deck;
      flipped = [];
      matched = 0;
      const grid = document.getElementById('memoryGrid');
      grid.innerHTML = '';
      deck.forEach((emoji, idx)=>{
        const card = document.createElement('div');
        card.className = 'memory-card';
        card.textContent = '❓';
        card.dataset.index = idx;
        card.dataset.emoji = emoji;
        card.onclick = function(){
          if(flipped.length===2 || this.classList.contains('matched')) return;
          if(flipped.includes(idx)) return;
          this.textContent = emoji;
          flipped.push(idx);
          if(flipped.length===2){
            const i1=flipped[0], i2=flipped[1];
            const c1=grid.children[i1], c2=grid.children[i2];
            if(memoryCards[i1]===memoryCards[i2] && i1!==i2){
              c1.classList.add('matched'); c2.classList.add('matched');
              matched++;
              document.getElementById('memoryStatus').textContent = '✅ pair matched!';
              flipped = [];
              if(matched===8){
                document.getElementById('memoryStatus').textContent = '🎉 all matched!';
                launchConfetti();
                setTimeout(()=>{ goToStarStory(); }, 700);
              }
            } else {
              document.getElementById('memoryStatus').textContent = '❌ not match';
              setTimeout(()=>{
                c1.textContent='❓'; c2.textContent='❓'; 
                flipped=[];
              }, 500);
            }
          }
        };
        grid.appendChild(card);
      });
    }

    function goToStarStory(){ showScreen('screenStarStory'); }
    function goToRound3(){ 
      showScreen('screenRound3');
      initCatchStars();
    }

    // catch stars
    let starScore=0, combo=0, starTotal=15, starCaught=0;
    function initCatchStars(){
      starScore=0; combo=0; starCaught=0;
      document.getElementById('starScore').textContent='0';
      document.getElementById('comboDisplay').textContent='🔥 0x';
      document.getElementById('starProgress').style.width='0%';
      document.getElementById('starMsg').textContent='';
      const field = document.getElementById('starField');
      field.innerHTML='';
      for(let i=0;i<starTotal;i++){
        const star = document.createElement('span');
        star.className = 'star-item';
        star.textContent = '⭐';
        star.dataset.caught = 'false';
        star.onclick = function(){
          if(this.dataset.caught==='true') return;
          this.dataset.caught='true';
          this.style.opacity='0.3';
          starScore++; starCaught++;
          combo++;
          document.getElementById('starScore').textContent=starScore;
          document.getElementById('comboDisplay').textContent='🔥 '+combo+'x';
          const pct = Math.min(100, (starCaught/starTotal)*100);
          document.getElementById('starProgress').style.width = pct+'%';
          if(starScore>=15){
            document.getElementById('starMsg').textContent='🎉 All stars caught! ✨';
            launchConfetti();
            setTimeout(()=>{ goToLucky(); }, 800);
          }
        };
        field.appendChild(star);
      }
    }

    function goToLucky(){ showScreen('screenLucky'); initLucky(); }

    // lucky gift
    let luckyOpened = false;
    function initLucky(){
      luckyOpened = false;
      const grid = document.getElementById('luckyGrid');
      grid.innerHTML='';
      const roseIndex = Math.floor(Math.random()*5);
      const surprises = ['🪄 magic', '🐣 chick', '🍀 clover', '🌈 rainbow', '💎 gem'];
      for(let i=0;i<5;i++){
        const box = document.createElement('div');
        box.className = 'gift-box';
        box.textContent = '🎁';
        box.onclick = function(){
          if(luckyOpened) return;
          luckyOpened = true;
          if(i===roseIndex){
            box.textContent = '🌹';
            box.style.background='rgba(255,80,120,0.3)';
            document.getElementById('luckyResult').innerHTML = '🌹 A beautiful rose for you!';
            launchConfetti();
          } else {
            box.textContent = surprises[i];
            box.style.background='rgba(255,215,0,0.15)';
            document.getElementById('luckyResult').innerHTML = '😆 '+surprises[i]+'! funny!';
          }
          setTimeout(()=>{ goToPassword(); }, 1000);
        };
        grid.appendChild(box);
      }
    }

    function goToPassword(){ showScreen('screenPassword'); document.getElementById('passwordInput').value=''; document.getElementById('passwordHint').textContent=''; }

    function checkPassword(){
      const input = document.getElementById('passwordInput').value.trim();
      const hint = document.getElementById('passwordHint');
      if(input === 'Madam Jii' || input === 'Madam Jii '){
        hint.textContent = '✅ Unlocked! ✨';
        launchConfetti();
        setTimeout(()=>{ goToWheel(); }, 500);
      } else {
        hint.textContent = '❌ try again... hint: "Madam Jii"';
        document.getElementById('passwordInput').classList.add('shake');
        setTimeout(()=>{ document.getElementById('passwordInput').classList.remove('shake'); }, 400);
      }
    }

    function goToWheel(){ showScreen('screenWheel'); document.getElementById('wheelResult').textContent=''; }
    function spinWheel(){
      const rewards = ['🤗 Hug', '😊 Smile', '🌹 Rose', '🍫 Chocolate', '💌 Secret Message'];
      const pick = rewards[Math.floor(Math.random()*rewards.length)];
      const msgs = {
        '🤗 Hug': '🤗 tight hug for you!',
        '😊 Smile': '😊 your smile is my sunshine!',
        '🌹 Rose': '🌹 a rose for my rose!',
        '🍫 Chocolate': '🍫 sweet like chocolate!',
        '💌 Secret Message': '💌 "You are my favorite!"'
      };
      document.getElementById('wheelResult').innerHTML = pick + ' : ' + msgs[pick];
      launchConfetti();
      setTimeout(()=>{ goToLoveMeter(); }, 1200);
    }

    function goToLoveMeter(){ 
      showScreen('screenLoveMeter');
      const fill = document.getElementById('loveFill');
      fill.style.width = '100%';
      document.getElementById('lovePercent').textContent = '9999%';
    }

    function goToLetter(){ 
      showScreen('screenLetter');
      const letter = `Tumhare liye kuch likhna chahta tha... 💌\n\nTumhari muskaan, tumhari baatein, tumhara hona hi meri zindagi ki sabse khoobsurat cheez hai. Main har din tumhe sochta hoon, aur har pal tumhari yaad aati hai. Tum mere liye sirf ek insaan nahi, ek ehsaas ho. ❤️\n\nTumse milkar mujhe pata chala ki pyaar kya hota hai. Tumhari aankhon mein ek alag si roshni hai, jo meri raahon ko jagmagati hai. Main chahta hoon ki tum hamesha khush raho, chahe main kahi bhi rahoon.\n\nTum meri duniya ho, Madam Jii. 💙`;
      const el = document.getElementById('letterTypewriter');
      el.innerHTML = '';
      let i=0;
      function typeLetter(){
        if(i<letter.length){
          el.innerHTML += letter[i];
          i++;
          setTimeout(typeLetter, 28);
        }
      }
      typeLetter();
    }

    function goToFinalQuestion(){ showScreen('screenFinalQ'); document.getElementById('finalMsg').textContent=''; }
    function answerYes(){
      document.getElementById('finalMsg').innerHTML = '🥰 You made my day ❤️';
      launchConfetti();
      setTimeout(()=>{ showScreen('screenFinal'); }, 900);
    }
    let noAttempts=0;
    function answerNo(){
      const btn = document.getElementById('noBtn');
      noAttempts++;
      if(noAttempts>3){
        document.getElementById('finalMsg').textContent = 'Haha 😂 I knew you\'d click anyway.';
        setTimeout(()=>{ showScreen('screenFinal'); }, 500);
        return;
      }
      const x = Math.random()*120 - 40;
      const y = Math.random()*120 - 40;
      btn.style.transform = `translate(${x}px, ${y}px)`;
      document.getElementById('finalMsg').textContent = '😜 aap toh bade naughty ho!';
    }

    function resetAll(){
      noAttempts=0;
      document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
      showScreen('screenWelcome');
      // reset states
      heartFound=false; luckyOpened=false; matched=0; starScore=0; starCaught=0;
      document.getElementById('noBtn').style.transform='';
    }

    function launchConfetti(){
      const container = document.getElementById('app');
      const colors = ['#ff6b81','#ffb347','#ffda79','#7bed9f','#70a1ff','#e056a0'];
      for(let i=0;i<50;i++){
        const piece = document.createElement('div');
        piece.className = 'confetti-piece';
        piece.style.left = Math.random()*100 + '%';
        piece.style.top = '-10px';
        piece.style.background = colors[Math.floor(Math.random()*colors.length)];
        piece.style.width = (5+Math.random()*8)+'px';
        piece.style.height = (5+Math.random()*8)+'px';
        piece.style.animationDuration = (1.2+Math.random()*1.5)+'s';
        piece.style.animationDelay = (Math.random()*0.6)+'s';
        piece.style.borderRadius = Math.random()>0.5 ? '50%' : '2px';
        container.appendChild(piece);
        setTimeout(()=>piece.remove(), 3000);
      }
    }

    // expose
    window.goToStory = goToStory;
    window.goToRound1 = goToRound1;
    window.goToConv = goToConv;
    window.goToRound2 = goToRound2;
    window.goToStarStory = goToStarStory;
   
