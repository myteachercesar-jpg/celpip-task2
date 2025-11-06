<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CELPIP Speaking Task 2 | Inglés para Profesionales</title>
  <style>
    body {
      font-family: "Poppins", sans-serif;
      background: linear-gradient(135deg, #e3f2fd, #f1f8e9);
      margin: 0;
      padding: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
    }

    .container {
      background: #ffffff;
      border-radius: 20px;
      padding: 40px;
      max-width: 650px;
      width: 90%;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
      text-align: center;
      position: relative;
      overflow: hidden;
    }

    .brand {
      display: flex;
      flex-direction: column;
      align-items: center;
      margin-bottom: 25px;
    }

    .brand img {
      width: 120px;
      height: 120px;
      object-fit: contain;
      margin-bottom: 10px;
    }

    .brand h1 {
      font-size: 1.6rem;
      color: #0077b6;
      margin: 0;
    }

    h2 {
      color: #333;
      margin-top: 10px;
    }

    p {
      font-size: 1rem;
      line-height: 1.5;
      color: #444;
      margin-bottom: 15px;
    }

    button {
      margin: 10px;
      padding: 12px 25px;
      border: none;
      border-radius: 8px;
      background-color: #0077b6;
      color: white;
      font-size: 16px;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    button:hover:not(:disabled) {
      background-color: #005b8f;
    }

    button:disabled {
      background-color: #ccc;
      cursor: not-allowed;
    }

    .timer {
      font-size: 20px;
      font-weight: bold;
      margin: 15px 0;
      color: #0077b6;
    }

    audio {
      margin-top: 15px;
      width: 100%;
    }

    footer {
      margin-top: 25px;
      font-size: 0.9rem;
      color: #666;
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="brand">
      <img src="https://files.oaiusercontent.com/file-cVi4qKxnh94aMfVn8TBY4AV3?se=2025-11-06T21%3A00%3A00Z&sp=r&sv=2022-11-02&sr=b&rscd=inline%3B%20filename%3Dingles-profesionales-logo.png" alt="Inglés para Profesionales Logo">
      <h1>Inglés para Profesionales</h1>
      <p>by Cesar Zarza</p>
    </div>

    <h2>CELPIP Speaking Task 2: Giving Advice</h2>
    <p id="prompt">
      Your friend is planning to buy a new phone but isn’t sure whether to choose a cheaper model or a more expensive one with better features. 
      Advise your friend on what to do. 
      You have <strong>30 seconds</strong> to prepare and <strong>60 seconds</strong> to speak.
    </p>

    <div class="timer" id="timer">Preparation Time: 00:30</div>

    <button id="startBtn">Start Preparation</button>
    <button id="recordBtn" disabled>🎙 Start Recording</button>
    <button id="stopBtn" disabled>⏹ Stop Recording</button>

    <div id="audioPlayback"></div>

    <footer>© 2025 Inglés para Profesionales | Powered by Cesar Zarza</footer>
  </div>

  <script>
    let prepTime = 30;
    let speakTime = 60;
    let timer;
    let mediaRecorder;
    let audioChunks = [];

    const timerEl = document.getElementById("timer");
    const startBtn = document.getElementById("startBtn");
    const recordBtn = document.getElementById("recordBtn");
    const stopBtn = document.getElementById("stopBtn");
    const audioPlayback = document.getElementById("audioPlayback");

    function startPreparation() {
      startBtn.disabled = true;
      timerEl.textContent = `Preparation Time: 00:${prepTime < 10 ? "0" + prepTime : prepTime}`;
      timer = setInterval(() => {
        prepTime--;
        timerEl.textContent = `Preparation Time: 00:${prepTime < 10 ? "0" + prepTime : prepTime}`;
        if (prepTime <= 0) {
          clearInterval(timer);
          timerEl.textContent = "Start Speaking Now!";
          recordBtn.disabled = false;
        }
      }, 1000);
    }

    async function startRecording() {
      recordBtn.disabled = true;
      stopBtn.disabled = false;
      timerEl.textContent = `Speaking Time: 01:00`;

      const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
      mediaRecorder = new MediaRecorder(stream);
      audioChunks = [];

      mediaRecorder.ondataavailable = event => {
        audioChunks.push(event.data);
      };

      mediaRecorder.onstop = () => {
        const audioBlob = new Blob(audioChunks, { type: "audio/mp3" });
        const audioUrl = URL.createObjectURL(audioBlob);
        const audio = document.createElement("audio");
        audio.controls = true;
        audio.src = audioUrl;
        audioPlayback.innerHTML = "<h3>Your Recording:</h3>";
        audioPlayback.appendChild(audio);
      };

      mediaRecorder.start();

      let speakSeconds = speakTime;
      timer = setInterval(() => {
        speakSeconds--;
        const min = String(Math.floor(speakSeconds / 60)).padStart(2, '0');
        const sec = String(speakSeconds % 60).padStart(2, '0');
        timerEl.textContent = `Speaking Time: ${min}:${sec}`;
        if (speakSeconds <= 0) {
          stopRecording();
        }
      }, 1000);
    }

    function stopRecording() {
      stopBtn.disabled = true;
      clearInterval(timer);
      timerEl.textContent = "Time's up! Recording stopped.";
      mediaRecorder.stop();
    }

    startBtn.onclick = startPreparation;
    recordBtn.onclick = startRecording;
    stopBtn.onclick = stopRecording;
  </script>
</body>
</html>
