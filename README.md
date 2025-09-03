<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Happy Birthday Zuaa 🎉</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff758c, #ff7eb3);
      display: flex;
      justify-content: center;
      align-items: center;
      flex-direction: column;
      font-family: 'Poppins', sans-serif;
      color: white;
      text-align: center;
      overflow: hidden;
    }

    h1 {
      font-size: 50px;
      margin: 0;
      animation: glow 2s infinite alternate;
    }

    @keyframes glow {
      from { text-shadow: 0 0 10px #fff, 0 0 20px #ff00cc; }
      to { text-shadow: 0 0 20px #ff9900, 0 0 40px #ff00cc; }
    }

    p {
      font-size: 22px;
      margin: 20px 0;
      line-height: 1.6;
    }

    img {
      width: 250px;
      height: 250px;
      border-radius: 50%;
      object-fit: cover;
      border: 5px solid white;
      box-shadow: 0 0 20px #fff;
      margin-top: 20px;
      animation: float 3s ease-in-out infinite;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-15px); }
    }

    .footer {
      position: absolute;
      bottom: 20px;
      font-size: 18px;
      color: #fff;
    }

    /* Balloons */
    .balloon {
      position: absolute;
      bottom: -150px;
      width: 80px;
      height: 100px;
      border-radius: 50%;
      background: rgba(255,255,255,0.8);
      animation: rise 10s linear infinite;
    }

    .balloon::after {
      content: "";
      position: absolute;
      width: 2px;
      height: 50px;
      background: white;
      top: 100px;
      left: 50%;
      transform: translateX(-50%);
    }

    @keyframes rise {
      0% { transform: translateY(0) scale(1); opacity: 1; }
      100% { transform: translateY(-120vh) scale(0.8); opacity: 0; }
    }

    /* Hearts */
    .heart {
      position: absolute;
      width: 20px;
      height: 20px;
      background: red;
      transform: rotate(45deg);
      animation: floatUp 6s linear infinite;
    }

    .heart::before,
    .heart::after {
      content: "";
      position: absolute;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: red;
    }

    .heart::before { top: -10px; left: 0; }
    .heart::after { left: -10px; top: 0; }

    @keyframes floatUp {
      0% { transform: translateY(0) scale(1) rotate(45deg); opacity: 1; }
      100% { transform: translateY(-100vh) scale(0.5) rotate(45deg); opacity: 0; }
    }
  </style>
</head>
<body>
  <h1>🎂 Happy Birthday Zuaa 🎀👾</h1>
  <p>
    May Allah bless you with endless happiness ✨ <br>
    And please, mere sath hamesha rehna ❤️ <br>
    Mekoww kabhi chor ke na jana 🥺
  </p>
  <img src="your-photo.jpg" alt="Birthday Girl">
  <div class="footer">Made with ❤️ by Shayan</div>

  <!-- Balloons -->
  <div class="balloon" style="left:10%; background:#ffcc00; animation-delay: 0s;"></div>
  <div class="balloon" style="left:30%; background:#ff66cc; animation-delay: 2s;"></div>
  <div class="balloon" style="left:50%; background:#00ccff; animation-delay: 4s;"></div>
  <div class="balloon" style="left:70%; background:#66ff66; animation-delay: 6s;"></div>
  <div class="balloon" style="left:90%; background:#ff4444; animation-delay: 8s;"></div>

  <!-- Hearts -->
  <div class="heart" style="left:20%; animation-delay: 1s;"></div>
  <div class="heart" style="left:40%; animation-delay: 3s;"></div>
  <div class="heart" style="left:60%; animation-delay: 5s;"></div>
  <div class="heart" style="left:80%; animation-delay: 7s;"></div>
</body>
</html>
