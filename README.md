<DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Secret Santa 2026 | Elkjop BASIS Team</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  font-family: "Segoe UI", Arial, sans-serif;
  background: radial-gradient(circle at top, #21664d, #092e2a 55%, #071820);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow-x: hidden;
}

.card {
  width: 94%;
  max-width: 540px;
  margin: 35px auto;
  padding: 30px 22px;
  background: rgba(255,255,255,0.1);
  border: 1px solid rgba(255,255,255,0.25);
  border-radius: 26px;
  text-align: center;
  backdrop-filter: blur(14px);
  box-shadow: 0 20px 65px rgba(0,0,0,0.45);
  position: relative;
  z-index: 2;
}

.lights {
  font-size: 25px;
  letter-spacing: 4px;
  filter: drop-shadow(0 0 9px gold);
  margin-bottom: 12px;
}

.santa {
  font-size: 78px;
  animation: float 3s ease-in-out infinite;
}

h1 {
  color: #ffdf83;
  font-size: 36px;
  margin: 10px 0;
}

h2 {
  color: #fff0c4;
}

p {
  color: #e5f3eb;
  line-height: 1.6;
}

.welcome {
  width: 100%;
  background: rgba(255,255,255,0.08);
  border-radius: 18px;
  padding: 24px 18px;
  margin: 22px 0;
  text-align: center;
}

.welcome-title {
  font-size: clamp(19px, 5vw, 25px);
  line-height: 1.5;
  font-weight: 700;
  color: #ffdf83;
  margin: 0 0 20px;
  text-align: center;
}

.welcome-title span {
  display: block;
}

.welcome p {
  margin: 12px 0;
}

.welcome strong {
  color: #ffdf83;
}

.countdown {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 8px;
  margin: 20px 0;
}

.time-box {
  background: rgba(0,0,0,0.25);
  padding: 13px 4px;
  border-radius: 12px;
  border: 1px solid rgba(255,255,255,0.15);
}

.time-box span {
  display: block;
  font-size: clamp(19px, 5vw, 26px);
  color: #ffdf83;
  font-weight: bold;
}

.time-box small {
  font-size: 11px;
  color: #d4e7db;
}

select, input {
  width: 100%;
  padding: 15px;
  margin: 10px 0;
  border-radius: 12px;
  border: none;
  font-size: 16px;
  background: white;
  color: #18332d;
}

button {
  width: 100%;
  padding: 15px;
  margin-top: 15px;
  border: none;
  border-radius: 12px;
  background: linear-gradient(120deg, #ed4352, #a5162d);
  color: white;
  font-size: 17px;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 7px 20px rgba(0,0,0,0.25);
}

button:hover {
  filter: brightness(1.12);
}

button:disabled {
  opacity: 0.6;
  cursor: wait;
}

.hidden {
  display: none !important;
}

.gift {
  display: inline-block;
  width: auto;
  background: none;
  box-shadow: none;
  font-size: 125px;
  padding: 5px;
  animation: shake 1.8s infinite;
}

.reveal-countdown {
  font-size: 95px;
  font-weight: bold;
  color: #ffdf83;
  text-shadow: 0 0 25px gold;
  margin: 25px 0;
  animation: countdownPop 0.8s ease-in-out;
}

.result {
  background: rgba(255,255,255,0.12);
  border-radius: 20px;
  padding: 25px 15px;
  animation: appear 0.8s;
}

.recipient {
  color: #ffdf83;
  font-size: 27px;
  font-weight: bold;
  overflow-wrap: anywhere;
  margin: 20px 0;
}

.delivery {
  background: rgba(0,0,0,0.25);
  padding: 18px;
  margin: 18px 0;
  border-radius: 14px;
  text-align: center;
}

.delivery h3 {
  color: #ffdf83;
  margin: 0 0 12px;
}

.delivery p {
  margin: 12px 0;
}

.delivery strong {
  color: #ffdf83;
}

.snow {
  position: fixed;
  top: -25px;
  z-index: 1;
  pointer-events: none;
  animation: fall linear infinite;
}

.error {
  color: #ffb7b7;
  min-height: 22px;
}

.note {
  font-size: 12px;
  color: #c4d9d2;
  margin-top: 25px;
}

@keyframes float {
  50% { transform: translateY(-12px); }
}

@keyframes shake {
  20% { transform: rotate(-9deg); }
  40% { transform: rotate(9deg); }
  60% { transform: rotate(-6deg); }
  80% { transform: rotate(6deg); }
}

@keyframes countdownPop {
  0% { transform: scale(0.4); opacity: 0; }
  50% { transform: scale(1.3); opacity: 1; }
  100% { transform: scale(1); opacity: 1; }
}

@keyframes appear {
  from { opacity: 0; transform: scale(0.7); }
  to { opacity: 1; transform: scale(1); }
}

@keyframes fall {
  to { transform: translateY(110vh); }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation: none !important;
  }
}
</style>
</head>

<body>

<div class="card">

  <div class="lights">🔴🟡🟢🔴🟡🟢</div>
  <div class="santa">🎅</div>

  <h1>Secret Santa 2026</h1>

  <div class="welcome">
    <h2 class="welcome-title">
      <span>🎄 Welcome to Secret Santa 🎄</span>
      <span>Elkjop BASIS Team!</span>
    </h2>

    <p>
      Wishing everyone a very
      <strong>Merry Christmas in advance!</strong> ❤️
    </p>

    <p>
      Thank you all for joining our Secret Santa celebration.
      Let's spread happiness, share surprises, and make
      this Christmas memorable!
    </p>

    <p>
      🎁 A little gift, a little mystery,
      and lots of Christmas magic!
    </p>
  </div>

  <h2>⏳ Countdown to Christmas</h2>

  <div class="countdown">
    <div class="time-box">
      <span id="days">00</span>
      <small>Days</small>
    </div>

    <div class="time-box">
      <span id="hours">00</span>
      <small>Hours</small>
    </div>

    <div class="time-box">
      <span id="minutes">00</span>
      <small>Minutes</small>
    </div>

    <div class="time-box">
      <span id="seconds">00</span>
      <small>Seconds</small>
    </div>
  </div>

  <p id="countdownMessage">🎅 Santa is on the way!</p>

  <!-- Login -->

  <section id="login">
    <h2>🎁 Let the Secret Santa Fun Begin!</h2>

    <p>Select your name and enter your PIN.</p>

    <select id="name">
      <option value="">🎄 Select Your Name</option>
    </select>

    <input
      id="pin"
      type="password"
      inputmode="numeric"
      maxlength="9"
      placeholder="Enter your 9-digit PIN"
      autocomplete="off"
    >

    <button type="button" id="loginButton">
      🎁 Enter Santa's Workshop
    </button>

    <p class="error" id="error" role="alert"></p>
  </section>

  <!-- Gift reveal -->

  <section id="giftScreen" class="hidden">
    <h2 id="personalWelcome"></h2>

    <p>
      Santa has prepared a special mystery gift for you!
      <br>
      Tap the gift box to discover your person.
    </p>

    <button
      type="button"
      class="gift"
      id="gift"
      aria-label="Open mystery gift"
    >🎁</button>

    <div
      id="revealCountdown"
      class="hidden"
      aria-live="polite"
    ></div>

    <p>✨ Tap to reveal ✨</p>
  </section>

  <!-- Result -->

  <section id="resultScreen" class="hidden">
    <div class="result">
      <h2>🎉 Ho Ho Ho! 🎉</h2>

      <p>You are the Secret Santa for:</p>

      <div class="recipient" id="recipient"></div>

      <div class="delivery">
        <h3>📍 Gift Delivery Information</h3>

        <p>
          🎄 Congratulations! You've discovered
          your Secret Santa recipient!
        </p>

        <p>
          To send your surprise gift, please refer to the
          <strong>
            Secret Santa Address &amp; Contact Details Excel Sheet
          </strong>
          shared internally with our team.
        </p>

        <p>
          🎁 Keep your recipient a secret and make
          their Christmas special! ❤️
        </p>
      </div>

      <p>🎁 Make their Christmas magical!</p>

      <p>
        🤫 Keep it a secret!
        Your kindness is the real gift. ❤️
      </p>
    </div>

    <button type="button" id="finish">
      🔒 Finish & Hide My Result
    </button>
  </section>

  <p class="note">
    🎄 Made with ❤️ for the Elkjop BASIS Team.
    <br>
    Wishing everyone a magical Christmas!
  </p>

</div>

<script>

/*
  ELKJOP BASIS TEAM
  SECRET SANTA 2026

  Single-file GitHub Pages version.
  PINs and assignments are visible in source code.
  Personal addresses and phone numbers are not included.
*/

const members = [
  { name: "Gulhane, Shrikal", pin: "583921746" },
  { name: "Karmakar, Gobindo", pin: "746208391" },
  { name: "Gosala, Anitha", pin: "291835647" },
  { name: "Sudhir Khubalkar, Pooja", pin: "864172593" },
  { name: "Jaiswal, Neeraj", pin: "375906284" },
  { name: "Kummetha, Mohammad Rafi", pin: "928461735" },
  { name: "Nalluri, Aishwarya", pin: "617384952" },
  { name: "Thakur, Aditya", pin: "452819673" },
  { name: "Kumar, Vikas", pin: "839275416" }
];

const assignments = {
  "Gulhane, Shrikal": "Kummetha, Mohammad Rafi",
  "Karmakar, Gobindo": "Gosala, Anitha",
  "Gosala, Anitha": "Kumar, Vikas",
  "Sudhir Khubalkar, Pooja": "Jaiswal, Neeraj",
  "Jaiswal, Neeraj": "Gulhane, Shrikal",
  "Kummetha, Mohammad Rafi": "Sudhir Khubalkar, Pooja",
  "Nalluri, Aishwarya": "Thakur, Aditya",
  "Thakur, Aditya": "Karmakar, Gobindo",
  "Kumar, Vikas": "Nalluri, Aishwarya"
};

let currentUser = "";

const $ = id => document.getElementById(id);

/* Populate participants */

members.forEach(member => {
  const option = document.createElement("option");
  option.value = member.name;
  option.textContent = member.name;
  $("name").appendChild(option);
});

/* Validate assignments */

function validateAssignments() {
  const names = members.map(member => member.name);
  const recipients = names.map(name => assignments[name]);

  return (
    Object.keys(assignments).length === names.length &&
    names.every(name =>
      assignments[name] !== name &&
      names.includes(assignments[name])
    ) &&
    new Set(recipients).size === names.length
  );
}

if (!validateAssignments()) {
  $("error").textContent =
    "Secret Santa assignments are not configured correctly.";
  $("loginButton").disabled = true;
}

/* Screen navigation */

function showScreen(id) {
  ["login", "giftScreen", "resultScreen"].forEach(screen => {
    $(screen).classList.toggle("hidden", screen !== id);
  });
}

/* PIN verification */

$("loginButton").addEventListener("click", () => {
  const name = $("name").value;
  const pin = $("pin").value.trim();

  $("error").textContent = "";

  const member = members.find(member => member.name === name);

  if (!member) {
    $("error").textContent = "Please select your name.";
    return;
  }

  if (pin !== member.pin) {
    $("error").textContent = "Incorrect PIN. Please try again.";
    return;
  }

  currentUser = name;
  $("pin").value = "";

  $("personalWelcome").textContent =
    "Welcome, " + name.split(",").pop().trim() + "! 🎅";

  $("gift").classList.remove("hidden");
  $("gift").disabled = false;

  $("revealCountdown").className = "hidden";
  $("revealCountdown").textContent = "";

  showScreen("giftScreen");
});

/* 3, 2, 1 countdown and gift reveal */

$("gift").addEventListener("click", async () => {
  if (!currentUser || $("gift").disabled) return;

  $("gift").disabled = true;
  $("gift").classList.add("hidden");

  const countdown = $("revealCountdown");
  countdown.classList.remove("hidden");

  for (let number = 3; number >= 1; number--) {
    countdown.textContent = number;

    countdown.className = "reveal-countdown";

    // Restart the pop animation for each number
    void countdown.offsetWidth;

    await new Promise(resolve =>
      setTimeout(resolve, 1000)
    );
  }

  countdown.textContent = "🎉";

  await new Promise(resolve =>
    setTimeout(resolve, 600)
  );

  $("recipient").textContent = assignments[currentUser];

  countdown.classList.add("hidden");

  showScreen("resultScreen");

  celebrate();
});

/* Finish */

$("finish").addEventListener("click", () => {
  currentUser = "";

  $("name").value = "";
  $("pin").value = "";

  $("recipient").textContent = "";
  $("error").textContent = "";

  showScreen("login");
});

/* Christmas countdown */

function updateCountdown() {
  const christmas = new Date("2026-12-25T00:00:00+05:30");
  const difference = christmas - Date.now();

  if (difference <= 0) {
    ["days", "hours", "minutes", "seconds"].forEach(id => {
      $(id).textContent = "00";
    });

    $("countdownMessage").textContent =
      "🎄 Merry Christmas, Elkjop BASIS Team! 🎅❤️";
    return;
  }

  const days = Math.floor(difference / 86400000);
  const hours = Math.floor((difference / 3600000) % 24);
  const minutes = Math.floor((difference / 60000) % 60);
  const seconds = Math.floor((difference / 1000) % 60);

  $("days").textContent = String(days).padStart(2, "0");
  $("hours").textContent = String(hours).padStart(2, "0");
  $("minutes").textContent = String(minutes).padStart(2, "0");
  $("seconds").textContent = String(seconds).padStart(2, "0");
}

updateCountdown();
setInterval(updateCountdown, 1000);

/* Snowfall */

function snowfall() {
  for (let i = 0; i < 45; i++) {
    const snow = document.createElement("span");

    snow.className = "snow";
    snow.textContent = "❄";

    snow.style.left = Math.random() * 100 + "%";
    snow.style.fontSize = (8 + Math.random() * 15) + "px";
    snow.style.opacity = 0.3 + Math.random() * 0.7;
    snow.style.animationDuration =
      (5 + Math.random() * 10) + "s";
    snow.style.animationDelay =
      (-Math.random() * 15) + "s";

    document.body.appendChild(snow);
  }
}

/* Celebration confetti */

function celebrate() {
  const emojis = ["🎉", "✨", "🎄", "🎁", "⭐", "❤️"];

  for (let i = 0; i < 30; i++) {
    const item = document.createElement("span");

    item.textContent =
      emojis[Math.floor(Math.random() * emojis.length)];

    item.style.position = "fixed";
    item.style.left = Math.random() * 100 + "%";
    item.style.top = "-30px";
    item.style.fontSize = "25px";
    item.style.zIndex = "10";
    item.style.pointerEvents = "none";
    item.style.transition = "transform 3s, opacity 3s";

    document.body.appendChild(item);

    requestAnimationFrame(() => {
      item.style.transform =
        `translateY(${window.innerHeight + 80}px) rotate(720deg)`;
      item.style.opacity = "0";
    });

    setTimeout(() => item.remove(), 3200);
  }
}

snowfall();

</script>

</body>
</html>
