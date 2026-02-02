<!DOCTYPE html>
<html lang="he">
<head>
  <meta charset="UTF-8">
  <title>ולנטיין 💖</title>
  <style>
    body {margin:0;min-height:100vh;background:linear-gradient(#ffd6e7,#ffeef5);display:flex;justify-content:center;align-items:center;font-family:Arial,direction:rtl;}
    .card {background:white;width:90%;max-width:420px;border-radius:30px;padding:40px 25px;text-align:center;box-shadow:0 15px 40px rgba(0,0,0,0.15);position:relative;}
    .heart {font-size:60px;margin-bottom:15px;}
    h1 {color:#ff2f6d;font-size:26px;margin-bottom:20px;}
    .from {color:#ff2f6d;font-weight:bold;margin:15px 0;}
    .date {color:#ff7aa2;margin-bottom:30px;}
    .buttons {position:relative;height:80px;}
    .yes {background:linear-gradient(135deg,#ff2f6d,#ff6fa5);color:white;border:none;border-radius:30px;padding:15px 35px;font-size:20px;cursor:pointer;box-shadow:0 8px 20px rgba(255,47,109,0.4);}
    .no {position:absolute;background:#e0e0e0;color:#555;border:none;border-radius:20px;padding:12px 25px;font-size:18px;cursor:pointer;left:10px;top:0;}
    .message {font-size:18px;color:#ff4f87;display:none;margin-top:20px;}
  </style>
</head>
<body>
  <div class="card">
    <div class="heart">💖</div>
    <h1>אלישבע רוצה להיות הדייט שלי ליום האהבה?</h1>
    <div class="from">💝 מעידו החבר החמוד</div>
    <div class="date">💗 14.2.2026</div>
    <div class="buttons">
      <button class="yes" onclick="showMessage()">💖 כן 💖</button>
      <button class="no" id="noBtn">לא</button>
    </div>
    <div class="message" id="msg">נראה לי שאת יודעת מה התשובה הנכונה 😉</div>
  </div>
  <script>
    const noBtn = document.getElementById("noBtn");
    noBtn.addEventListener("mouseenter", moveButton);
    noBtn.addEventListener("click", moveButton);
    function moveButton() {
      const card = document.querySelector(".card");
      const maxX = card.clientWidth - noBtn.offsetWidth - 20;
      const maxY = 60;
      const x = Math.random() * maxX;
      const y = Math.random() * maxY;
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }
    function showMessage() { document.getElementById("msg").style.display = "block"; }
  </script>
</body>
</html>
