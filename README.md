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
  background: radial-gradient(
    circle at top,
    #21664d,
    #092e2a 55%,
    #071820
  );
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

/* Improved welcome section */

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

select,
input {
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
  background: linear-gradient(
    120deg,
    #ed4352,
    #a5162d
  );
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
  display: none;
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

.gift.opening {
  animation: openGift 1s forwards;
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
  padding: 16px;
  margin: 15px 0;
  border-radius: 14px;
  text-align: left;
  overflow-wrap: anywhere;
}

.delivery h3 {
  color: #ffdf83;
  margin: 0 0 10px;
}

.delivery p {
  margin: 8px 0;
  white-space: pre-wrap;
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

@keyframes openGift {
  50% { transform: scale(1.4) rotate(15deg); }
  100% { transform: scale(0); opacity: 0; }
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

    <p>✨ Tap to reveal ✨</p>

  </section>

  <section id="resultScreen" class="hidden">

    <div class="result">

      <h2>🎉 Ho Ho Ho! 🎉</h2>

      <p>You are the Secret Santa for:</p>

      <div class="recipient" id="recipient"></div>

      <div class="delivery">

        <h3>📍 Delivery Details</h3>

        <p id="deliveryAddress"></p>

        <h3>📞 Contact Number</h3>

        <p id="contactNumber"></p>

      </div>

      <p>
        🎁 Make their Christmas magical!
      </p>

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

  Public GitHub Pages version.
  PINs and assignments are visible in source code.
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

/*
  FIXED SECRET SANTA ASSIGNMENTS

  Shrikal buys for Rafi.
  Everyone receives one gift.
  Nobody buys for themselves.
*/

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

/*
  DELIVERY DETAILS

  Replace the placeholders only if participants
  have agreed to publish their personal information.

  These values are publicly visible on GitHub Pages.
*/

const deliveryDetails = {
  "Gulhane, Shrikal": {
    address: "ADD_ADDRESS_HERE",
    phone: "ADD_CONTACT_HERE"
  },

  "Karmakar, Gobindo": {
    address: "ADD_ADDRESS_HERE",
    phone: "ADD_CONTACT_HERE"
  },

  "Gosala, Anitha": {
    address: "ADD_ADDRESS_HERE",
    phone: "ADD_CONTACT_HERE"
  },

  "Sudhir Khubalkar, Pooja": {
    address: "ADD_ADDRESS_HERE",
    phone: "ADD_CONTACT_HERE"
  },

  "Jaiswal, Neeraj": {
    address: "ADD_ADDRESS_HERE",
    phone: "ADD_CONTACT_HERE"
  },

  "Kummetha, Mohammad Rafi": {
    address: "ADD_ADDRESS_HERE",
    phone: "ADD_CONTACT_HERE"
  },

  "Nalluri, Aishwarya": {
    address: "ADD_ADDRESS_HERE",
    phone: "ADD_CONTACT_HERE"
  },

  "Thakur, Aditya": {
    address: "ADD_ADDRESS_HERE",
    phone: "ADD_CONTACT_HERE"
  },

  "Kumar, Vikas": {
    address: "ADD_ADDRESS_HERE",
    phone: "ADD_CONTACT_HERE"
  }
};

let currentUser = "";

const $ = id => document.getElementById(id);

members.forEach(member => {
  const option = document.createElement("option");
  option.value = member.name;
  option.textContent = member.name;
  $("name").appendChild(option);
});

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

function showScreen(id) {
  ["login", "giftScreen", "resultScreen"].forEach(screen => {
    $(screen).classList.toggle("hidden", screen !== id);
  });
}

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

  $("gift").classList.remove("opening");
  $("gift").disabled = false;

  showScreen("giftScreen");
});

$("gift").addEventListener("click", () => {
  if (!currentUser || $("gift").disabled) return;

  $("gift").disabled = true;
  $("gift").classList.add("opening");

  setTimeout(() => {
    const recipient = assignments[currentUser];
    const details = deliveryDetails[recipient];

    $("recipient").textContent = recipient;

    $("deliveryAddress").textContent =
      details ? details.address : "Not available";

    $("contactNumber").textContent =
      details ? details.phone : "Not available";

    showScreen("resultScreen");
    celebrate();
  }, 1100);
});

$("finish").addEventListener("click", () => {
  currentUser = "";
  $("name").value = "";
  $("pin").value = "";
  $("recipient").textContent = "";
  $("deliveryAddress").textContent = "";
  $("contactNumber").textContent = "";
  $("error").textContent = "";
  showScreen("login");
});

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
