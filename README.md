<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>🎬 Watch Together</title>
  <link rel="manifest" href="manifest.json" />
  <style>
    * {
      box-sizing: border-box;
    }
    body, html {
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', sans-serif;
      background: #f9f9f9;
      color: #222;
      transition: background 0.3s, color 0.3s;
    }
    body.dark {
      background: #111;
      color: #ddd;
    }
    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 15px 20px;
      background: #1e90ff;
      color: #fff;
      font-size: 1.2rem;
    }
    .dark header {
      background: #222;
    }

    main {
      max-width: 960px;
      margin: auto;
      padding: 20px;
    }

    .section-buttons {
      text-align: center;
      margin-bottom: 20px;
    }

    button, input, select {
      padding: 10px 14px;
      margin: 6px;
      border: none;
      border-radius: 6px;
      font-size: 0.95rem;
      transition: background 0.3s, transform 0.2s;
      cursor: pointer;
    }

    button {
      background: #1e90ff;
      color: #fff;
    }

    button:hover {
      background: #187bcd;
      transform: scale(1.05);
    }

    input[type="text"], input[type="file"] {
      border: 1px solid #ccc;
      background: #fff;
      width: calc(100% - 24px);
    }

    .dark input, .dark select {
      background: #333;
      color: #ddd;
      border-color: #555;
    }

    iframe, video {
      width: 100%;
      max-width: 800px;
      height: 420px;
      margin: 20px auto;
      display: block;
      background: black;
      border-radius: 8px;
    }

    .section {
      display: none;
      background: #fff;
      padding: 20px;
      margin-bottom: 20px;
      border-radius: 8px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    }
    .dark .section {
      background: #1a1a1a;
    }

    .chat {
      background: #fafafa;
      border-radius: 8px;
      padding: 15px;
      margin-top: 20px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    }
    .dark .chat {
      background: #1a1a1a;
    }

    #messages {
      height: 160px;
      overflow-y: auto;
      background: #f0f0f0;
      border: 1px solid #ccc;
      padding: 10px;
      margin-bottom: 10px;
      border-radius: 6px;
    }

    .dark #messages {
      background: #222;
      border-color: #444;
    }

    .message {
      margin: 6px 0;
    }

    .nickname {
      font-weight: bold;
      color: #1e90ff;
    }

    .active-list {
      background: #eee;
      padding: 10px;
      border-radius: 6px;
      margin-top: 10px;
    }
    .dark .active-list {
      background: #2a2a2a;
    }

    ul {
      margin: 0;
      padding: 0 0 0 15px;
    }
  </style>
</head>
<body>
  <header>
    <div>🎬 Watch Together β</div>
    <div>
      <button id="themeBtn">🌓 Theme</button>
      <button id="musicBtn">🎵 Music</button>
    </div>
  </header>
  <main>
    <div class="section-buttons">
      <button onclick="show('youtube')">YouTube</button>
      <button onclick="show('gallery')">Gallery</button>
      <button onclick="show('room')">Lobby</button>
    </div>

    <div class="section" id="youtubeSection">
      <input type="text" id="youtubeURL" placeholder="Paste YouTube URL..." />
      <button onclick="playYouTube()">▶ Play</button>
      <iframe id="player" frameborder="0" allow="autoplay; encrypted-media"></iframe>
    </div>

    <div class="section" id="gallerySection">
      <input type="file" id="videoFile" accept="video/*" />
      <button onclick="pip()">📺 PiP</button>
      <video id="localVideo" controls></video>
    </div>

    <div class="section" id="roomSection">
      <input type="text" id="nickname" placeholder="Enter Nickname" />
      <button onclick="createRoom()">Create Room</button>
      <input type="text" id="joinCode" placeholder="Room Code" />
      <button onclick="joinRoom()">Join Room</button>
      <div>Your Room: <span id="roomInfo">—</span></div>
      <div class="active-list">
        Active Users:
        <ul id="activeUsers"></ul>
      </div>
    </div>

    <div class="chat" id="chatBox" style="display:none;">
      <div id="messages"></div>
      <input type="text" id="chatInput" placeholder="Type your message... 😊" />
      <button onclick="sendChat()">Send</button>
    </div>
  </main>

  <audio id="bgm" loop src="https://www.bensound.com/bensound-music/bensound-sunny.mp3"></audio>

  <!-- Firebase & YouTube Scripts -->
  <script src="https://www.gstatic.com/firebasejs/9.6.10/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.6.10/firebase-database-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.6.10/firebase-storage-compat.js"></script>
  <script src="https://www.youtube.com/iframe_api"></script>

  <!-- JavaScript Logic -->
  <script>
    const cfg = {
      apiKey: "YOUR_API_KEY",
      authDomain: "YOUR.firebaseapp.com",
      databaseURL: "https://YOUR.firebaseio.com",
      projectId: "YOUR",
      storageBucket: "YOUR.appspot.com"
    };
    firebase.initializeApp(cfg);
    const db = firebase.database(), storage = firebase.storage();
    let room = null, nickname = null, isHost = false;
    let player, localControl = true;

    function show(s) {
      ['youtube', 'gallery', 'room'].forEach(x =>
        document.getElementById(x + 'Section').style.display = x === s ? 'block' : 'none'
      );
    }

    function createRoom() {
      nickname = document.getElementById('nickname').value || 'Anon';
      room = Math.random().toString(36).substr(2, 6).toUpperCase();
      isHost = true;
      db.ref('rooms/' + room).set({ host: nickname });
      joinRoomCommon();
    }

    function joinRoom() {
      nickname = document.getElementById('nickname').value || 'Anon';
      room = document.getElementById('joinCode').value.trim().toUpperCase();
      joinRoomCommon();
    }

    function joinRoomCommon() {
      document.getElementById('roomInfo').innerText = room;
      show('youtube');
      document.getElementById('chatBox').style.display = 'block';
      db.ref('rooms/' + room + '/users/' + nickname).set(true);
      db.ref('rooms/' + room + '/users').on('value', snap => {
        const u = snap.val() || {};
        const ul = document.getElementById('activeUsers');
        ul.innerHTML = '';
        Object.keys(u).forEach(n => ul.innerHTML += '<li>' + n + '</li>');
      });
      db.ref('rooms/' + room + '/video').on('value', snap => {
        const v = snap.val();
        if (v) {
          if (v.type === 'youtube') {
            document.getElementById('player').src = `https://www.youtube.com/embed/${v.id}?enablejsapi=1`;
          } else {
            document.getElementById('localVideo').src = v.url;
            playLocal();
          }
        }
      });
      db.ref('rooms/' + room + '/player').on('value', snap => {
        const state = snap.val()?.state;
        if (player && state !== undefined) {
          localControl = false;
          if (state === 1) player.playVideo(); else if (state === 2) player.pauseVideo();
          setTimeout(() => localControl = true, 100);
        }
      });
      db.ref('rooms/' + room + '/chat').on('child_added', snap => {
        const m = snap.val();
        const d = document.createElement('div');
        d.className = 'message';
        d.innerHTML = `<span class="nickname">${m.name}:</span> ${m.text}`;
        document.getElementById('messages').appendChild(d);
        document.getElementById('messages').scrollTop = 9999;
      });
    }

    function playYouTube() {
      const vid = (document.getElementById('youtubeURL').value.match(/(?:v=|\.be\/)([^&]+)/) || [, ''])[1];
      if (!vid) return alert("Invalid YouTube URL");
      document.getElementById('player').src = `https://www.youtube.com/embed/${vid}?enablejsapi=1`;
      if (room) db.ref('rooms/' + room + '/video').set({ type: 'youtube', id: vid });
    }

    document.getElementById('videoFile').addEventListener('change', async e => {
      const f = e.target.files[0];
      const ref = storage.ref('uploads/' + Date.now() + '_' + f.name);
      await ref.put(f);
      const url = await ref.getDownloadURL();
      document.getElementById('localVideo').src = url;
      playLocal();
      if (room) db.ref('rooms/' + room + '/video').set({ type: 'local', url });
    });

    function pip() {
      document.getElementById('localVideo').requestPictureInPicture();
    }

    function playLocal() {
      const v = document.getElementById('localVideo');
      v.play();
    }

    function sendChat() {
      const t = document.getElementById('chatInput').value.trim();
      if (t && room) db.ref('rooms/' + room + '/chat').push({ name: nickname, text: t });
      document.getElementById('chatInput').value = '';
    }

    document.getElementById('chatInput').addEventListener('keydown', e => {
      if (e.key === 'Enter') sendChat();
    });

    function onYouTubeIframeAPIReady() {
      player = new YT.Player('player', {
        events: {
          'onStateChange': e => {
            if (localControl && room) {
              db.ref('rooms/' + room + '/player').set({ state: e.data });
            }
          }
        }
      });
    }

    document.getElementById('themeBtn').onclick = () => {
      document.body.classList.toggle('dark');
    };

    document.getElementById('musicBtn').onclick = () => {
      const bgm = document.getElementById('bgm');
      bgm.paused ? bgm.play() : bgm.pause();
    };

    document.addEventListener('keydown', e => {
      if (e.code === 'Space') {
        e.preventDefault();
        const v = document.getElementById('localVideo');
        if (v) v.paused ? v.play() : v.pause();
        if (player) {
          const s = player.getPlayerState();
          s === 1 ? player.pauseVideo() : player.playVideo();
        }
      }
    });
  </script>
</body>
</html>
