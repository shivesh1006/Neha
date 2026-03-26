<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <title>For Neha ❤️</title>  
  
  <style>  
    body {  
      margin: 0;  
      padding: 0;  
      text-align: center;  
      font-family: 'Comic Sans MS', cursive;  
      background: black;  
      color: white;  
      overflow: hidden;  
    }  
  
    h1 {  
      margin-top: 70px;  
      font-size: 2em;  
      padding: 0 15px;  
    }  
  
    .btn {  
      padding: 14px 26px;  
      font-size: 18px;  
      border: none;  
      border-radius: 30px;  
      cursor: pointer;  
      margin: 10px;  
    }  
  
    #yesBtn {  
      background-color: #ff4d4d;  
      color: white;  
    }  
  
    #noBtn {  
      background-color: #444;  
      position: absolute;  
      color: white;  
    }  
  
    #story, #proposal {  
      display: none;  
      padding: 20px;  
      font-size: 1.4em;  
    }  
  
    #proposal {  
      font-size: 1.8em;  
      font-weight: bold;  
    }  
  
    canvas {  
      position: fixed;  
      top: 0;  
      left: 0;  
    }  
  </style>  
</head>  
  
<body>  
  
  <h1 id="question">Neha, do you miss me? ❤️</h1>  
  
  <button id="yesBtn" class="btn">Yes 💖</button>  
  <button id="noBtn" class="btn">No 😜</button>  
  
  <div id="story">  
    Every moment with you feels magical ✨<br><br>  
    You are my happiness, my peace, my everything 💖<br><br>  
    Life feels incomplete without you 🥺  
  </div>  
  
  <div id="proposal">  
    Neha ❤️<br><br>  
    Will you be mine forever? 💍  
  </div>  
  
  <canvas id="fireworks"></canvas>  
  
  <!-- Music -->  
  <audio id="bgMusic" loop>  
    <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mpeg">  
  </audio>  
  
  <script>  
    const noBtn = document.getElementById("noBtn");  
    const yesBtn = document.getElementById("yesBtn");  
    const story = document.getElementById("story");  
    const proposal = document.getElementById("proposal");  
    const question = document.getElementById("question");  
    const music = document.getElementById("bgMusic");  
  
    function moveNoButton() {  
      const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);  
      const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);  
      noBtn.style.left = x + "px";  
      noBtn.style.top = y + "px";  
    }  
  
    noBtn.addEventListener("mouseover", moveNoButton);  
    noBtn.addEventListener("touchstart", moveNoButton);  
  
    yesBtn.addEventListener("click", () => {  
      question.style.display = "none";  
      yesBtn.style.display = "none";  
      noBtn.style.display = "none";  
  
      story.style.display = "block";  
      music.play();  
  
      setTimeout(() => {  
        story.style.display = "none";  
        proposal.style.display = "block";  
        startFireworks();  
      }, 4000);  
    });  
  
    // 🎆 FIREWORKS  
    const canvas = document.getElementById("fireworks");  
    const ctx = canvas.getContext("2d");  
  
    canvas.width = window.innerWidth;  
    canvas.height = window.innerHeight;  
  
    let particles = [];  
  
    function createFirework() {  
      const x = Math.random() * canvas.width;  
      const y = Math.random() * canvas.height / 2;  
  
      for (let i = 0; i < 50; i++) {  
        particles.push({  
          x: x,  
          y: y,  
          angle: Math.random() * 2 * Math.PI,  
          speed: Math.random() * 5 + 2,  
          radius: 2  
        });  
      }  
    }  
  
    function animateFireworks() {  
      ctx.fillStyle = "rgba(0,0,0,0.2)";  
      ctx.fillRect(0, 0, canvas.width, canvas.height);  
  
      particles.forEach((p, index) => {  
        p.x += Math.cos(p.angle) * p.speed;  
        p.y += Math.sin(p.angle) * p.speed;  
        p.speed *= 0.95;  
  
        ctx.beginPath();  
        ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);  
        ctx.fillStyle = "hsl(" + Math.random() * 360 + ",100%,50%)";  
        ctx.fill();  
  
        if (p.speed < 0.5) {  
          particles.splice(index, 1);  
        }  
      });  
  
      requestAnimationFrame(animateFireworks);  
    }  
  
    function startFireworks() {  
      setInterval(createFirework, 800);  
      animateFireworks();  
    }  
  </script>  
  
</body>  
</html>  
