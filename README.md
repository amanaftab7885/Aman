# Aman
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Lovely Wife 💖</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(to right, #ffe6eb, #f7b7c4);
      color: #333;
      text-align: center;
    }

    header {
      padding: 50px 20px;
    }

    h1 {
      font-size: 3rem;
      color: #b30059;
    }

    h2 {
      color: #800040;
    }

    .card {
      background: white;
      max-width: 900px;
      margin: 25px auto;
      padding: 35px;
      border-radius: 22px;
      box-shadow: 0 12px 28px rgba(0,0,0,0.15);
    }

    ul {
      list-style: none;
      padding: 0;
    }

    li {
      font-size: 1.1rem;
      margin: 12px 0;
    }

    button {
      background: #b30059;
      color: white;
      border: none;
      padding: 12px 28px;
      font-size: 1rem;
      border-radius: 25px;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background: #800040;
    }

    footer {
      margin: 40px 0;
      font-size: 0.9rem;
      color: #555;
    }

    .hidden {
      display: none;
      margin-top: 20px;
      font-style: italic;
      color: #b30059;
    }
  </style>
</head>
<body>

  <header>
    <h1>To My Lovely Wife 💕</h1>
    <p>You are my heart, my home, and my forever dream.</p>
  </header>

  <div class="card">
    <h2>🌷 Her Beautiful Personality</h2>
    <ul>
      <li>💖 Kind, compassionate, and emotionally strong</li>
      <li>✨ Modern in thinking yet graceful in values</li>
      <li>🌸 Elegant, confident, and naturally charming</li>
      <li>🤍 Caring soul who loves deeply</li>
    </ul>
  </div>

  <div class="card">
    <h2>🌸 Her Interests & Style</h2>
    <ul>
      <li>👗 Modern yet modest (covering) dressing with elegance</li>
      <li>🍲 Loves cooking delicious desi food with love</li>
      <li>🚗 Has a graceful interest in beautiful cars</li>
      <li>☕ Enjoys calm moments and meaningful talks</li>
    </ul>
  </div>

  <div class="card">
    <h2>🌍 Her Dreams & Aspirations</h2>
    <ul>
      <li>❄️ To visit peaceful northern areas and nature’s beauty</li>
      <li>🏰 To experience the magic of Disneyland</li>
      <li>🤲 To serve and bring smiles to children in an orphanage</li>
      <li>🌟 To live a life full of purpose, kindness, and joy</li>
    </ul>
  </div>

  <div class="card">
    <h2>💌 A Message From My Heart</h2>
    <p>
      Your dreams are my dreams.  
      Your happiness is my greatest success.
    </p>
    <button onclick="showMessage()">Click for a Promise 💝</button>
    <p id="secret" class="hidden">
      I promise to walk with you to every place you dream of ❤️
    </p>
  </div>

  <footer>
    Made with love, respect, and endless prayers 🌹
  </footer>

  <script>
    function showMessage() {
      document.getElementById("secret").style.display = "block";
    }
  </script>

</body>
</html>
