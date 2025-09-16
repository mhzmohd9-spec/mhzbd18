<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Happy 18th Birthday!</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #fceabb, #f8b500);
      font-family: Arial, sans-serif;
      perspective: 1500px; /* depth for 3D */
    }

    .card {
      width: 340px;
      height: 440px;
      position: relative;
      transform-style: preserve-3d;
      transition: transform 1s ease, scale 0.6s ease;
      cursor: pointer;
    }

    /* When clicked: flip + pop out */
    .card.is-flipped {
      transform: rotateY(180deg) scale(1.15);
    }

    .side {
      position: absolute;
      width: 100%;
      height: 100%;
      backface-visibility: hidden;
      border-radius: 14px;
      box-shadow: 0 12px 24px rgba(0,0,0,0.3);
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      padding: 20px;
      background: white;
    }

    .front {
      font-size: 2em;
      font-weight: bold;
      color: #444;
    }

    .back {
      transform: rotateY(180deg);
      text-align: center;
      padding: 20px;
      background: #fff9f0;
    }

    .back h1 {
      font-size: 1.8em;
      margin: 0.3em 0;
      color: #222;
    }

    .back h2 {
      font-size: 1.2em;
      margin: 0.5em 0;
      color: #666;
    }

    .cake {
      font-size: 5em;
      margin-top: 15px;
      animation: bounce 1s infinite alternate;
    }

    @keyframes bounce {
      from { transform: translateY(0); }
      to { transform: translateY(-12px); }
    }

    /* Pop-in animation when card first appears */
    @keyframes popIn {
      0% { transform: scale(0) rotateY(-90deg); opacity: 0; }
      100% { transform: scale(1) rotateY(0); opacity: 1; }
    }

    .card {
      animation: popIn 1s ease forwards;
    }
  </style>
</head>
<body>
  <div class="card" id="card">
    <div class="side front">
      🎁 Tap to Open
    </div>
    <div class="side back">
      <h1>Happy 18th Birthday!</h1>
      <h2>To My Love ❤️</h2>
      <div class="cake">🎂</div>
    </div>
  </div>

  <script>
    const card = document.getElementById("card");
    card.addEventListener("click", () => {
      card.classList.toggle("is-flipped");
    });
  </script>
</body>
</html>
