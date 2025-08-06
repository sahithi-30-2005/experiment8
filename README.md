# experiment8
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Mini Spotify Clone</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      background-color: #121212;
      font-family: 'Segoe UI', sans-serif;
      color: white;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }

    .player {
      background-color: #1e1e1e;
      padding: 30px;
      border-radius: 20px;
      width: 320px;
      text-align: center;
      box-shadow: 0 0 10px rgba(0,0,0,0.6);
    }

    .cover {
      width: 100%;
      border-radius: 10px;
    }

    h2 {
      margin: 15px 0 5px;
    }

    p {
      margin: 0 0 15px;
      color: #aaa;
    }

    #play {
      background-color: #1db954;
      border: none;
      color: white;
      padding: 12px 24px;
      border-radius: 50px;
      font-size: 16px;
      cursor: pointer;
      margin-bottom: 10px;
    }

    #play:hover {
      background-color: #1ed760;
    }

    .progress-container {
      background: #333;
      border-radius: 10px;
      overflow: hidden;
      height: 6px;
      margin-top: 10px;
    }

    .progress {
      height: 100%;
      width: 0%;
      background-color: #1db954;
    }
  </style>
</head>
<body>

  <div class="player">
    <img src="https://i.scdn.co/image/ab67616d0000b2738c650de8f8924a4beaca43b0" alt="Cover" class="cover">
    <h2>Blinding Lights</h2>
    <p>The Weeknd</p>
    <button id="play">Play ▶️</button>
    <div class="progress-container">
      <div class="progress" id="progressBar"></div>
    </div>
    <audio id="audio" src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3"></audio>
  </div>

  <script>
    const playBtn = document.getElementById('play');
    const audio = document.getElementById('audio');
    const progressBar = document.getElementById('progressBar');

    let isPlaying = false;

    playBtn.addEventListener('click', () => {
      if (isPlaying) {
        audio.pause();
        playBtn.textContent = 'Play ▶️';
      } else {
        audio.play();
        playBtn.textContent = 'Pause ⏸️';
      }
      isPlaying = !isPlaying;
    });

    audio.addEventListener('timeupdate', () => {
      const percent = (audio.currentTime / audio.duration) * 100;
      progressBar.style.width = percent + '%';
    });

    audio.addEventListener('ended', () => {
      playBtn.textContent = 'Play ▶️';
      isPlaying = false;
    });
  </script>

</body>
</html>
