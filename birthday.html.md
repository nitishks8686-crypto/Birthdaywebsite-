<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>  
  
  <!-- WhatsApp Preview -->  
  <title>For You ✨</title>  
  <meta property="og:title" content="Happy Birthday Jiya 💖">  
  <meta property="og:description" content="A small surprise made just for you">  
  <meta property="og:type" content="website">  
  
  <style>  
    :root {  
      --bg: #0a0d1a;  
      --text: #f5f6ff;  
      --muted: #a5aad6;  
      --accent: #ff7ad9;  
      --accent2: #8f7aff;  
      --radius: 28px;  
    }  
  
    * { box-sizing: border-box; }  
  
    body {  
      margin: 0;  
      font-family: system-ui, -apple-system, Segoe UI, sans-serif;  
      background: radial-gradient(900px 600px at top left, #1a1f40, var(--bg));  
      color: var(--text);  
      overflow-x: hidden;  
    }  
  
    section {  
      min-height: 100vh;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      padding: 24px;  
    }  
  
    .card {  
      width: 100%;  
      max-width: 720px;  
      background: linear-gradient(180deg, rgba(255,255,255,0.08), rgba(255,255,255,0.02));  
      backdrop-filter: blur(18px);  
      border-radius: var(--radius);  
      padding: 48px 36px;  
      text-align: center;  
      box-shadow: 0 40px 120px rgba(0,0,0,0.6);  
      animation: fadeUp 1.2s ease forwards;  
    }  
  
    h1 {  
      font-size: clamp(2.2rem, 4vw, 3.2rem);  
      margin-bottom: 16px;  
    }  
  
    h2 {  
      font-size: clamp(1.6rem, 3vw, 2.2rem);  
      margin-bottom: 14px;  
    }  
  
    p {  
      color: var(--muted);  
      line-height: 1.7;  
      font-size: 1.05rem;  
      margin-bottom: 18px;  
    }  
  
    .accent {  
      color: var(--accent);  
      text-shadow: 0 0 20px rgba(255,122,217,0.6);  
    }  
  
    .btn {  
      display: inline-block;  
      margin-top: 26px;  
      padding: 14px 30px;  
      border-radius: 999px;  
      background: linear-gradient(135deg, var(--accent), var(--accent2));  
      color: #0a0d1a;  
      font-weight: 600;  
      text-decoration: none;  
      box-shadow: 0 0 40px rgba(255,122,217,0.6);  
      transition: transform 0.4s ease;  
    }  
  
    .btn:hover {  
      transform: translateY(-2px) scale(1.03);  
    }  
  
    .timeline {  
      text-align: left;  
      margin-top: 20px;  
    }  
  
    .moment {  
      padding: 16px 20px;  
      margin-bottom: 14px;  
      background: rgba(255,255,255,0.05);  
      border-left: 3px solid var(--accent2);  
      border-radius: 16px;  
    }  
  
    .moment strong {  
      color: var(--accent);  
    }  
  
    footer {  
      text-align: center;  
      padding: 32px 20px;  
      color: var(--muted);  
      font-size: 0.9rem;  
    }  
  
    .particle {  
      position: fixed;  
      width: 6px;  
      height: 6px;  
      border-radius: 50%;  
      background: var(--accent);  
      opacity: 0.25;  
      animation: float 14s linear infinite;  
    }  
  
    @keyframes float {  
      from { transform: translateY(110vh); }  
      to { transform: translateY(-20vh); }  
    }  
  
    @keyframes fadeUp {  
      from { opacity: 0; transform: translateY(24px); }  
      to { opacity: 1; transform: translateY(0); }  
    }  
  </style>  
</head>  
  
<body>  
  
<script>  
  const herName = "Jiya";  
  const yourName = "Nitish";  
</script>  
  
<script>  
  for (let i = 0; i < 35; i++) {  
    const p = document.createElement("div");  
    p.className = "particle";  
    p.style.left = Math.random() * 100 + "vw";  
    p.style.animationDelay = Math.random() * 10 + "s";  
    document.body.appendChild(p);  
  }  
</script>  
  
<section>  
  <div class="card">  
    <h1>Happy Birthday, <span class="accent" id="n1"></span> 🎂</h1>  
    <p>  
      This is not a normal birthday message.    
      It is a small journey made only for you.  
    </p>  
    <a href="#story" class="btn">Start</a>  
  </div>  
</section>  
  
<section id="story">  
  <div class="card">  
    <h2>Why You Matter</h2>  
    <p>  
      Some people make life softer just by being there.    
      They listen, understand, and stay real.  
    </p>  
    <p>  
      You are that person.  
    </p>  
    <a href="#memories" class="btn">Continue</a>  
  </div>  
</section>  
  
<section id="memories">  
  <div class="card">  
    <h2>Little Things I Appreciate</h2>  
    <div class="timeline">  
      <div class="moment">  
        <strong>Your smile</strong><br>  
        It changes the mood without trying.  
      </div>  
      <div class="moment">  
        <strong>Our random talks</strong><br>  
        They always feel easy and honest.  
      </div>  
      <div class="moment">  
        <strong>Your presence</strong><br>  
        Quiet support that means a lot.  
      </div>  
    </div>  
    <a href="#final" class="btn">One Last Page</a>  
  </div>  
</section>  
  
<section id="final">  
  <div class="card">  
    <h2>A Wish for You</h2>  
    <p>  
      I hope this year gives you confidence, peace,    
      and happiness that feels natural.  
    </p>  
    <p>  
      Never doubt your value.    
      You matter more than you realize.  
    </p>  
    <h2 class="accent">Happy Birthday, Jiya ✨</h2>  
    <p>  
      With care,<br>  
      <strong id="n2"></strong>  
    </p>  
  </div>  
</section>  
  
<footer>  
  Made with care, just for you 💖  
</footer>  
  
<script>  
  document.getElementById("n1").textContent = herName;  
  document.getElementById("n2").textContent = yourName;  
</script>  
  
</body>  
</html>  
