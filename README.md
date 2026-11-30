
<!DOCTYPE html>
<html lang="ta">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>வளைகாப்பு அழைப்பிதழ்</title>

<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+Tamil:wght@400;500;600;700&family=Great+Vibes&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  background: #fff8ef;
  color: #623d27;
  font-family: 'Noto Serif Tamil', serif;
  overflow-x: hidden;
}

section {
  position: relative;
  padding: 70px 20px;
  text-align: center;
  overflow: hidden;
}

.hero {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background:
    radial-gradient(circle, #fff9e8, #f5d6b3, #dba77c);
  border: 12px solid #b88635;
  outline: 5px solid #f9e5a9;
  outline-offset: -20px;
}

.hero::before,
.hero::after {
  content: "❀";
  position: absolute;
  font-size: 80px;
  color: #b88635;
  animation: flowerSpin 12s linear infinite;
}

.hero::before {
  top: 35px;
  left: 30px;
}

.hero::after {
  bottom: 35px;
  right: 30px;
}

@keyframes flowerSpin {
  to { transform: rotate(360deg); }
}

.eyebrow {
  font-size: 18px;
  color: #9c542c;
  animation: fadeIn 2s ease;
}

.title {
  font-size: clamp(32px, 8vw, 55px);
  color: #8b1e46;
  margin: 25px 0;
  animation: slideDown 1.5s ease;
}

.subtitle {
  font-size: 23px;
  color: #a56b22;
  animation: fadeIn 2.5s ease;
}

.names {
  font-size: clamp(25px, 7vw, 40px);
  color: #6d253a;
  line-height: 2;
  margin: 20px 0;
  animation: slideUp 2s ease;
}

.bangles {
  margin: 25px auto;
  display: flex;
  justify-content: center;
  gap: 10px;
}

.bangle {
  width: 38px;
  height: 100px;
  border: 8px solid #d6a237;
  border-radius: 50%;
  box-shadow: 0 0 15px #d6a237;
  animation: bangleFloat 3s ease-in-out infinite;
}

.bangle:nth-child(2) {
  border-color: #c94473;
  animation-delay: .3s;
}

.bangle:nth-child(3) {
  border-color: #3f8b61;
  animation-delay: .6s;
}

.bangle:nth-child(4) {
  border-color: #e2ad42;
  animation-delay: .9s;
}

.bangle:nth-child(5) {
  border-color: #c94473;
  animation-delay: 1.2s;
}

@keyframes bangleFloat {
  0%,100% { transform: translateY(0) rotate(-5deg); }
  50% { transform: translateY(-12px) rotate(5deg); }
}

.button {
  display: inline-block;
  padding: 12px 28px;
  border-radius: 40px;
  background: #8b1e46;
  color: white;
  text-decoration: none;
  border: none;
  margin-top: 20px;
  font-size: 16px;
  font-family: inherit;
  cursor: pointer;
}

.card {
  max-width: 550px;
  margin: auto;
  padding: 30px 20px;
  background: rgba(255,255,255,.65);
  border: 2px solid #d6a237;
  border-radius: 25px;
  box-shadow: 0 10px 30px rgba(120,65,25,.12);
}

.heading {
  font-size: 32px;
  color: #8b1e46;
  margin-bottom: 25px;
}

.content {
  font-size: 19px;
  line-height: 2.1;
}

.date {
  font-size: 27px;
  color: #9b5c1c;
  margin: 20px 0;
}

.photo {
  width: 100%;
  max-width: 350px;
  aspect-ratio: 3/4;
  object-fit: cover;
  border-radius: 20px;
  border: 6px solid #d6a237;
  margin: 20px auto;
}

.photo-placeholder {
  width: 100%;
  max-width: 350px;
  height: 380px;
  margin: 20px auto;
  border-radius: 20px;
  border: 3px dashed #b88635;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f5e4ce;
  color: #9b5c1c;
  padding: 20px;
}

.countdown {
  display: flex;
  justify-content: center;
  gap: 12px;
  flex-wrap: wrap;
  margin-top: 30px;
}

.timebox {
  background: #8b1e46;
  color: white;
  padding: 15px;
  min-width: 75px;
  border-radius: 15px;
}

.timebox strong {
  display: block;
  font-size: 25px;
}

.timebox span {
  font-size: 13px;
}

.reveal {
  opacity: 0;
  transform: translateY(40px);
  transition: opacity 1s ease, transform 1s ease;
}

.reveal.show {
  opacity: 1;
  transform: translateY(0);
}

.divider {
  font-size: 32px;
  color: #c28b35;
  margin: 25px 0;
}

footer {
  background: #8b1e46;
  color: #fff4d8;
  padding: 40px 20px;
  text-align: center;
  font-size: 18px;
}

.music {
  position: fixed;
  right: 18px;
  bottom: 18px;
  z-index: 99;
  background: #8b1e46;
  color: white;
  border: 2px solid #e4bd6b;
  border-radius: 50%;
  width: 55px;
  height: 55px;
  font-size: 22px;
  cursor: pointer;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideDown {
  from { opacity: 0; transform: translateY(-40px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes slideUp {
  from { opacity: 0; transform: translateY(40px); }
  to { opacity: 1; transform: translateY(0); }
}

@media(max-width:480px) {
  section {
    padding: 55px 16px;
  }

  .content {
    font-size: 17px;
  }

  .hero {
    border-width: 8px;
  }

  .hero::before,
  .hero::after {
    font-size: 50px;
  }
}
</style>
</head>

<body>

<!-- OPENING -->
<section class="hero">

  <p class="eyebrow">அன்புடன் அழைக்கிறோம்</p>

  <div class="bangles">
    <div class="bangle"></div>
    <div class="bangle"></div>
    <div class="bangle"></div>
    <div class="bangle"></div>
    <div class="bangle"></div>
  </div>

  <h1 class="title">வளைகாப்பு விழா</h1>

  <p class="subtitle">எங்கள் இல்லத்தின் மகிழ்ச்சியான தருணம்</p>

  <div class="names">
    <span>பெயர் 1</span>
    <br>
    <span>பெயர் 2</span>
  </div>

  <div class="divider">❀ ❀ ❀</div>

  <p class="eyebrow">எங்கள் அன்பான அழைப்பை ஏற்று</p>
  <p class="eyebrow">வருகை தந்து சிறப்பிக்க வேண்டுகிறோம்</p>

  <a href="#invitation" class="button">அழைப்பிதழைக் காண</a>

</section>

<!-- INVITATION -->
<section id="invitation" class="reveal">

  <div class="card">

    <h2 class="heading">அன்பான அழைப்பு</h2>

    <p class="content">
      இறைவனின் அருளாலும்<br>
      பெரியோர்களின் ஆசியாலும்<br>
      எங்கள் இல்லத்தில் நடைபெறும்
    </p>

    <div class="divider">❀</div>

    <h2 class="title">வளைகாப்பு விழா</h2>

    <p class="content">
      எங்கள் அன்பு மகள் / மருமகளின்<br>
      வளைகாப்பு விழாவில் கலந்து கொண்டு<br>
      தங்களின் அன்பான ஆசிகளையும்<br>
      வாழ்த்துகளையும் வழங்குமாறு<br>
      அன்புடன் அழைக்கிறோம்.
    </p>

  </div>

</section>

<!-- PHOTO -->
<section class="reveal">

  <h2 class="heading">அன்புடன்</h2>

  <!-- Replace this box with your photo -->
  <div class="photo-placeholder">
    <p>உங்கள் புகைப்படத்தை இங்கே சேர்க்கவும்</p>
  </div>

  <div class="divider">❀ ❀ ❀</div>

</section>

<!-- DATE -->
<section class="reveal">

  <div class="card">

    <h2 class="heading">விழா நாள்</h2>

    <p class="date">தேதி : 00 / 00 / 2027</p>

    <p class="content">
      நாள் : கிழமை<br>
      நேரம் : காலை / மாலை 00:00
    </p>

    <div class="divider">❀</div>

    <div class="countdown" id="countdown">

      <div class="timebox">
        <strong id="days">00</strong>
        <span>நாட்கள்</span>
      </div>

      <div class="timebox">
        <strong id="hours">00</strong>
        <span>மணி</span>
      </div>

      <div class="timebox">
        <strong id="minutes">00</strong>
        <span>நிமிடங்கள்</span>
      </div>

      <div class="timebox">
        <strong id="seconds">00</strong>
        <span>விநாடிகள்</span>
      </div>

    </div>

  </div>

</section>

<!-- VENUE -->
<section class="reveal">

  <div class="card">

    <h2 class="heading">விழா நடைபெறும் இடம்</h2>

    <p class="content">
      மண்டபத்தின் பெயர்<br>
      தெரு / ஊர் / நகரம்
    </p>

    <a class="button"
       href="https://maps.google.com/"
       target="_blank">
       Google Maps வழி
    </a>

  </div>

</section>

<!-- FAMILY -->
<section class="reveal">

  <div class="card">

    <h2 class="heading">அன்புடன் அழைப்பவர்கள்</h2>

    <p class="content">
      பெற்றோர் பெயர்கள்<br>
      குடும்பத்தினர் மற்றும் உறவினர்கள்
    </p>

    <div class="divider">❀ ❀ ❀</div>

    <p class="content">
      உங்கள் வருகையே எங்களுக்கு மகிழ்ச்சி<br>
      உங்கள் ஆசிகளே எங்களுக்கு அருள்
    </p>

  </div>

</section>

<footer>

  <p>நல்வரவு</p>

  <div class="divider">❀</div>

  <p>அன்புடன் வரவேற்கிறோம்</p>

</footer>

<!-- MUSIC BUTTON -->
<button class="music" id="musicButton" onclick="toggleMusic()">
  ♪
</button>

<audio id="bgMusic" loop>
  <!-- Add your own music URL here -->
  <!-- Example: <source src="music.mp3" type="audio/mpeg"> -->
</audio>

<script>

// SCROLL ANIMATION
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if(entry.isIntersecting) {
      entry.target.classList.add('show');
    }
  });
}, { threshold: 0.15 });

document.querySelectorAll('.reveal').forEach(el => {
  observer.observe(el);
});

// COUNTDOWN
// CHANGE THIS DATE AND TIME
const eventDate = new Date("2027-01-15T10:00:00");

function updateCountdown() {

  const now = new Date();
  const difference = eventDate - now;

  if(difference <= 0) {
    document.getElementById("countdown").innerHTML =
      "விழா நாள் வந்துவிட்டது!";
    return;
  }

  const days = Math.floor(difference / (1000 * 60 * 60 * 24));
  const hours = Math.floor((difference / (1000 * 60 * 60)) % 24);
  const minutes = Math.floor((difference / (1000 * 60)) % 60);
  const seconds = Math.floor((difference / 1000) % 60);

  document.getElementById("days").textContent = days;
  document.getElementById("hours").textContent = hours;
  document.getElementById("minutes").textContent = minutes;
  document.getElementById("seconds").textContent = seconds;
}

updateCountdown();
setInterval(updateCountdown, 1000);

// MUSIC
function toggleMusic() {

  const music = document.getElementById("bgMusic");
  const button = document.getElementById("musicButton");

  if(music.paused) {
    music.play().then(() => {
      button.textContent = "♫";
    }).catch(() => {
      button.textContent = "♪";
    });
  } else {
    music.pause();
    button.textContent = "♪";
  }
}

</script>

</body>
</html>
