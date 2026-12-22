<Elkjop BASIS Team>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Secret Santa 2026</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  min-height: 100vh;
  font-family: Arial, sans-serif;
  color: white;
  text-align: center;
  background: linear-gradient(135deg, #083b2d, #125b45, #7d1529);
  display: flex;
  justify-content: center;
  align-items: center;
  overflow-x: hidden;
}
.card {
  width: 92%;
  max-width: 440px;
  padding: 30px 22px;
  background: rgba(255,255,255,.12);
  border: 1px solid rgba(255,255,255,.25);
  border-radius: 22px;
  box-shadow: 0 15px 40px #0005;
}
h1 { color: #ffdf78; }
input, select, button {
  width: 100%;
  padding: 13px;
  margin: 9px 0;
  border: none;
  border-radius: 10px;
  font-size: 16px;
}
button {
  background: #ffd166;
  color: #302008;
  font-weight: bold;
  cursor: pointer;
}
button:hover { background: #ffe39a; }
.gift {
  font-size: 100px;
  cursor: pointer;
  margin: 20px 0;
  animation: bounce 1.8s infinite;
}
@keyframes bounce {
  0%,100% { transform: translateY(0); }
  50% { transform: translateY(-15px); }
}
.hidden { display: none; }
#result {
  color: #ffe58a;
  font-size: 24px;
  font-weight: bold;
}
.snow {
  position: fixed;
  top: -30px;
  pointer-events: none;
  animation: fall linear infinite;
}
@keyframes fall {
  to { transform: translateY(110vh); }
}
small { color: #eee; }
</style>
</head>
<body>

<div class="card">
  <h1>🎅 Secret Santa 2026 🎄</h1>
  <p>Let the Christmas magic begin!</p>

  <div id="login">
    <h3>Who are you?</h3>
    <select id="name">
      <option value="">Select your name</option>
    </select>
    <input id="pin" type="password"
      placeholder="Enter Demo PIN">
    <button onclick="login()">Continue 🎄</button>
    <p id="error" role="alert"></p>
    <small>Demo PIN: 1234</small>
  </div>

  <div id="giftPage" class="hidden">
    <h2>Hello, <span id="welcome"></span>! 🎅</h2>
    <p>Tap the mystery gift to reveal your person!</p>
    <div class="gift" onclick="reveal()"
         role="button" tabindex="0"
         onkeydown="if(event.key==='Enter')reveal()">
      🎁
    </div>
    <p id="result" aria-live="polite"></p>
    <button onclick="logout()">Back</button>
  </div>

  <p><small>Made with ❤️ for our team</small></p>
</div>

<script>
// Sample names. Replace later with actual names.
const people = [
  "Member 1", "Member 2", "Member 3",
  "Member 4", "Member 5", "Member 6",
  "Member 7", "Member 8", "Member 9"
];

// Fixed demo assignments: everyone gives and
// receives one gift, and nobody gets themselves.
const assignments = {};
people.forEach((person, i) => {
  assignments[person] = people[(i + 1) % people.length];
});

let currentUser = "";

const select = document.getElementById("name");
people.forEach(person => {
  const option = document.createElement("option");
  option.value = person;
  option.textContent = person;
  select.appendChild(option);
});

function login() {
  const name = select.value;
  const pin = document.getElementById("pin").value;
  const error = document.getElementById("error");

  if (!name || pin !== "1234") {
    error.textContent = "Select a name and enter the demo PIN.";
    return;
  }

  currentUser = name;
  error.textContent = "";
  document.getElementById("welcome").textContent = name;
  document.getElementById("login").classList.add("hidden");
  document.getElementById("giftPage").classList.remove("hidden");
}

function reveal() {
  if (!currentUser) return;
  document.getElementById("result").textContent =
    "🎉 You are buying a gift for " +
    assignments[currentUser] + "! 🎁";
}

function logout() {
  currentUser = "";
  document.getElementById("pin").value = "";
  document.getElementById("result").textContent = "";
  document.getElementById("giftPage").classList.add("hidden");
  document.getElementById("login").classList.remove("hidden");
}

// Decorative snowfall
for (let i = 0; i < 25; i++) {
  const snow = document.createElement("span");
  snow.className = "snow";
  snow.textContent = "❄";
  snow.style.left = Math.random() * 100 + "%";
  snow.style.animationDuration = (5 + Math.random() * 8) + "s";
  snow.style.animationDelay = (-Math.random() * 12) + "s";
  snow.style.opacity = .3 + Math.random() * .6;
  document.body.appendChild(snow);
}
</script>

</body>
</html>
