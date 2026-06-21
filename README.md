<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Happy Birthday, Simran! 🎈</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Caveat:wght@600&family=Lora:ital,wght@0,400;0,500;1,400&family=Poppins:wght@400;600&display=swap" rel="stylesheet">
  
  <style>
    :root {
      --primary-gradient: linear-gradient(180deg, #ecdcf9 0%, #d8bbf2 50%, #b289db 100%);
      --card-bg: rgba(255, 255, 255, 0.88);
      --text-dark: #2c1a3d; 
      --text-muted: #6b5287;
      --olivia-purple: #8f63c2;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background: var(--primary-gradient);
      font-family: 'Poppins', sans-serif;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      color: var(--text-dark);
      overflow-x: hidden;
      padding: 20px;
    }

    .mobile-wrapper {
      width: 100%;
      max-width: 390px;
      min-height: 700px;
      display: flex;
      position: relative;
    }

    .card {
      width: 100%;
      background: var(--card-bg);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border-radius: 32px;
      padding: 35px 24px;
      box-shadow: 0 12px 45px rgba(58, 27, 92, 0.2);
      border: 1px solid rgba(255, 255, 255, 0.5);
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      justify-content: space-between;
      position: absolute;
      top: 0;
      left: 0;
      height: 100%;
      opacity: 0;
      transform: scale(0.95);
      pointer-events: none;
      transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1);
    }

    .card.active {
      opacity: 1;
      transform: scale(1);
      pointer-events: auto;
    }

    h1 {
      font-family: 'Lora', serif;
      font-weight: 500;
      font-size: 1.6rem;
      letter-spacing: -0.5px;
      line-height: 1.3;
      color: var(--text-dark);
    }

    .luck-charm {
      font-family: 'Lora', serif;
      font-weight: 500;
      font-size: 1.5rem;
      line-height: 1.4;
      margin-top: 4px;
      color: var(--olivia-purple);
    }

    .surprise-note {
      font-family: 'Caveat', cursive;
      font-size: 1.45rem;
      color: var(--text-muted);
      margin-top: 14px;
    }

    .favorite-charm {
      font-family: 'Lora', serif;
      font-weight: 400;
      font-size: 1.15rem;
      color: var(--olivia-purple);
      margin-top: 4px;
      line-height: 1.4;
    }

    .cursive {
      font-family: 'Caveat', cursive;
      font-size: 2.2rem;
      color: var(--olivia-purple);
      line-height: 1.2;
    }

    .galaxy-img {
      width: 100%;
      max-height: 280px;
      object-fit: cover;
      border-radius: 20px;
      box-shadow: 0 8px 30px rgba(71, 35, 112, 0.25);
      margin: 15px 0;
      border: 1px solid rgba(255, 255, 255, 0.3);
    }

    .destiny-rect-btn {
      background: #2c1a3d;
      border: none;
      padding: 16px 40px;
      border-radius: 16px;
      font-family: 'Poppins', sans-serif;
      font-weight: 600;
      font-size: 0.85rem;
      letter-spacing: 2px;
      color: #f7f3fb;
      cursor: pointer;
      box-shadow: 0 6px 25px rgba(44, 26, 61, 0.3);
      transition: all 0.3s ease;
      text-transform: uppercase;
      width: 95%;
      margin-bottom: 5px;
    }

    .destiny-rect-btn:hover {
      background: #3f2756;
      transform: translateY(-2px);
    }

    .avatar-img {
      width: 85px;
      height: 85px;
      border-radius: 50%;
      object-fit: cover;
      border: 3px solid #ebdcf9;
      box-shadow: 0 4px 15px rgba(44, 26, 61, 0.12);
    }

    .simple-message-box {
      background: rgba(255, 255, 255, 0.5);
      border: 1px solid rgba(44, 26, 61, 0.08);
      border-radius: 20px;
      padding: 20px 16px;
      margin: 15px 0;
      text-align: left;
      max-height: 340px;
      overflow-y: auto;
    }

    .message-p {
      font-size: 0.88rem;
      line-height: 1.6;
      color: var(--text-dark);
      margin-bottom: 12px;
    }
    .message-p:last-child {
      margin-bottom: 0;
    }

    .song-selection-container {
      width: 100%;
      display: flex;
      flex-direction: column;
      gap: 14px;
      margin: 15px 0;
    }

    .song-option-card {
      background: white;
      border: 1px solid rgba(143, 99, 194, 0.15);
      border-radius: 20px;
      padding: 12px;
      display: flex;
      align-items: center;
      gap: 15px;
      cursor: pointer;
      transition: all 0.3s ease;
      box-shadow: 0 4px 15px rgba(44, 26, 61, 0.04);
    }

    .song-option-card:hover {
      border-color: var(--olivia-purple);
      background: #fbf8fe;
      transform: translateY(-2px);
    }

    .song-thumb {
      width: 65px;
      height: 65px;
      object-fit: cover;
      border-radius: 12px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }

    .song-meta {
      text-align: left;
    }
    .song-name { font-size: 0.95rem; font-weight: 600; color: var(--text-dark); }
    .song-subtitle { font-size: 0.75rem; color: var(--text-muted); margin-top: 1px; }

    .nav-btn {
      background: white;
      border: 1px solid rgba(44, 26, 61, 0.1);
      padding: 14px 35px;
      border-radius: 25px;
      font-weight: 600;
      font-size: 0.82rem;
      letter-spacing: 1px;
      color: var(--text-dark);
      cursor: pointer;
      box-shadow: 0 4px 15px rgba(0,0,0,0.03);
      transition: all 0.3s ease;
      text-transform: uppercase;
      width: 100%;
    }

    .nav-btn:hover {
      background: #fafafa;
      transform: translateY(-2px);
    }

    .photo-frame {
      background: white;
      padding: 12px 12px 28px 12px;
      box-shadow: 0 10px 35px rgba(44, 26, 61, 0.12);
      transform: rotate(-1.5deg);
      margin: 15px 0;
      border-radius: 4px;
      width: 100%;
      max-width: 260px;
    }
    .photo-frame img {
      width: 100%;
      height: 280px;
      object-fit: cover;
      border-radius: 2px;
    }
    
    .hint-text {
      font-size: 0.72rem;
      letter-spacing: 2px;
      color: var(--text-muted);
      text-transform: uppercase;
      margin-bottom: 10px;
    }
  </style>
</head>
<body>

  <div class="mobile-wrapper">

    <div class="card active" id="card-1">
      <div>
        <p class="hint-text">🦋 customized for you 🦋</p>
        <h1>happy Birthday</h1>
        <div class="luck-charm">to my official luck charm 🍀</div>
        <p class="surprise-note">are you ready to see your birthday surprise?</p>
      </div>

      <img src="https://images.nasa.gov/images/m83.jpg" onerror="this.src='https://images.unsplash.com/photo-1462331940025-496dfbfc7564?w=500'" class="galaxy-img" alt="Birthday Surprise Galaxy">

      <button class="destiny-rect-btn" onclick="navigateTo(2)">
        Unlock The Destiny
      </button>
    </div>

    <div class="card" id="card-2">
      <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?w=150" class="avatar-img" alt="Simran's Portrait">
      
      <div>
        <h1>Happy Birthday, Simran! 🎂</h1>
        <div class="favorite-charm">forever my favorite lucky charm 🍀💜</div>
      </div>

      <div class="simple-message-box">
        <p class="message-p">Today is completely about you! 🌟</p>
        <p class="message-p">Thank you for bringing so much fun, witty banter, and pink-heart energy into my life. Balancing a tough B.Tech AI degree alongside a fast-paced corporate grind at Flipkart is legendary—even if you humbly claim 'I just do it, I don't know how.' 🫡</p>
        <p class="message-p">I hope this custom digital corner makes you smile on your special day. Make sure you don't skip your birthday meals today! 🍕</p>
        <p class="message-p">Flip forward to look at our memories!</p>
      </div>

      <button class="nav-btn" onclick="navigateTo(3)">Read to see our memories →</button>
    </div>

    <div class="card" id="card-3">
      <div>
        <p class="hint-text">🎶 Background Vibe 🎶</p>
        <h1 style="font-size: 1.4rem; margin-top: 5px;">Which track sets the vibe for our memories?</h1>
      </div>

      <div class="song-selection-container">
        <div class="song-option-card" onclick="selectAndPlay('sadi_sun.mp3', 1)">
          <img src="1000009154.jpg" onerror="this.src='1000009154.JPG'" class="song-thumb" alt="Sadi Sun preview">
          <div class="song-meta">
            <p class="song-name">Sadi Sun</p>
            <p class="song-subtitle">Tap to play & view item photo</p>
          </div>
        </div>

        <div class="song-option-card" onclick="selectAndPlay('440_volt.mp3', 2)">
          <img src="1000009155.jpg" onerror="this.src='1000009155.JPG'" class="song-thumb" alt="440 Volt preview">
          <div class="song-meta">
            <p class="song-name">440 Volt</p>
            <p class="song-subtitle">Tap to play & view item photo</p>
          </div>
        </div>
      </div>

      <p class="hint-text" style="color: var(--text-muted); font-size: 0.68rem;">Picking a song will open its matching layout</p>
      <audio id="bgSong" loop></audio>
    </div>

    <div class="card" id="card-4">
      <h1>Our Memories</h1>
      <p class="cursive">favorite moments</p>

      <div class="photo-frame">
        <img id="memoryDisplayImage" src="1000009154.jpg" onerror="this.onerror=null; this.src=this.src.slice(-4)==='.jpg'?this.src.replace('.jpg','.JPG'):this.src;" alt="Memory Photo Grid Asset">
      </div>

      <p class="message-text" style="font-style: italic; color: var(--text-muted)">
        "Cheers to more late-night talks, endless inside jokes, and beautiful adventures together."
      </p>

      <button class="nav-btn" onclick="navigateTo(1)">← START OVER</button>
    </div>

  </div>

  <script>
    // Safe image fallback error checker function
    document.querySelectorAll('img').forEach(img => {
      if(img.getAttribute('src') && img.getAttribute('src').includes('100000')) {
        img.addEventListener('error', function() {
          let currentSrc = this.src;
          if(currentSrc.endsWith('.jpg')) {
            this.src = currentSrc.replace('.jpg', '.JPG');
          }
        });
      }
    });

    function navigateTo(cardNumber) {
      document.querySelectorAll('.card').forEach(card => {
        card.classList.remove('active');
      });
      document.getElementById(`card-${cardNumber}`).classList.add('active');
    }

    function selectAndPlay(audioSrc, optionIndex) {
      const audio = document.getElementById('bgSong');
      const targetDisplayImage = document.getElementById('memoryDisplayImage');
      
      audio.src = audioSrc;
      if (optionIndex === 1) {
         targetDisplayImage.src = "1000009154.jpg";
      } else {
         targetDisplayImage.src = "1000009155.jpg";
      }
      
      audio.play().catch(err => {
        // Fallback for strict browser behaviors: Try alternate uppercase mp3 filenames if needed
        let altSrc = audioSrc.endsWith('.mp3') ? audioSrc.replace('.mp3', '.MP3') : audioSrc;
        audio.src = altSrc;
        audio.play().catch(e => console.log("Audio files missing from repository folder."));
      });

      navigateTo(4);
    }
  </script>
</body>
</html>
