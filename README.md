<!Elkjop BASIS Team>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Secret Santa 2026 🎅</title>
<style>
*{box-sizing:border-box}
body{
  margin:0;min-height:100vh;overflow-x:hidden;
  font-family:"Segoe UI",Arial,sans-serif;
  background:radial-gradient(circle at top,#236b50,#092d2b 55%,#07171e);
  color:white;display:flex;align-items:center;justify-content:center
}
.card{
  width:92%;max-width:490px;margin:35px auto;padding:30px 24px;
  background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.25);
  border-radius:25px;text-align:center;backdrop-filter:blur(12px);
  box-shadow:0 20px 60px rgba(0,0,0,.45);position:relative;z-index:2
}
.lights{
  font-size:25px;letter-spacing:5px;
  filter:drop-shadow(0 0 8px gold)
}
.santa{font-size:75px;animation:float 3s infinite ease-in-out}
h1{color:#ffdf83;font-size:36px;margin:10px 0}
h2{color:#fff3cb}
p{line-height:1.6;color:#e5f3eb}
select,input{
  width:100%;padding:15px;margin:10px 0;border:0;
  border-radius:12px;font-size:16px;background:white;color:#18332d
}
button{
  width:100%;padding:15px;margin-top:15px;border:0;border-radius:12px;
  background:linear-gradient(120deg,#ed4352,#a5162d);
  color:white;font-size:17px;font-weight:bold;cursor:pointer;
  box-shadow:0 7px 20px rgba(0,0,0,.25)
}
button:hover{filter:brightness(1.12)}
button:disabled{opacity:.6;cursor:wait}
.hidden{display:none}
.gift{
  display:inline-block;width:auto;background:none;box-shadow:none;
  font-size:125px;padding:5px;animation:shake 1.8s infinite
}
.gift.opening{animation:openGift 1s forwards}
.result{
  background:rgba(255,255,255,.12);border-radius:20px;
  padding:25px 15px;animation:appear .8s
}
.recipient{
  color:#ffdf83;font-size:26px;font-weight:bold;
  overflow-wrap:anywhere;margin:20px 0
}
.snow{
  position:fixed;top:-25px;z-index:1;pointer-events:none;
  animation:fall linear infinite;color:white
}
.error{color:#ffb7b7;min-height:22px}
.note{font-size:12px;color:#c4d9d2;margin-top:25px}
@keyframes float{50%{transform:translateY(-12px)}}
@keyframes shake{
  20%{transform:rotate(-9deg)}
  40%{transform:rotate(9deg)}
  60%{transform:rotate(-6deg)}
  80%{transform:rotate(6deg)}
}
@keyframes openGift{
  50%{transform:scale(1.4) rotate(15deg)}
  100%{transform:scale(0);opacity:0}
}
@keyframes appear{
  from{opacity:0;transform:scale(.7)}
  to{opacity:1;transform:scale(1)}
}
@keyframes fall{to{transform:translateY(110vh)}}
@media(prefers-reduced-motion:reduce){
  *,*:before,*:after{animation:none!important}
}
</style>
</head>

<body>
<div class="card">
  <div class="lights">🔴🟡🟢🔴🟡🟢</div>
  <div class="santa">🎅</div>

  <h1>Secret Santa 2026</h1>
  <p>🎄 A little mystery, a little magic,<br>
  and a whole lot of Christmas happiness! 🎁</p>

  <section id="login">
    <h2>Welcome, Santa!</h2>
    <p>Select your name and enter the demo PIN.</p>

    <select id="name">
      <option value="">🎄 Select Your Name</option>
    </select>

    <input id="pin" type="password"
      inputmode="numeric" maxlength="4"
      placeholder="Enter PIN" autocomplete="off">

    <button type="button" id="loginButton">
      🎁 Enter Santa's Workshop
    </button>
    <p class="error" id="error" role="alert"></p>
  </section>

  <section id="giftScreen" class="hidden">
    <h2 id="welcome"></h2>
    <p>Santa has prepared a mystery gift for you!</p>
    <p>Tap the gift box to reveal your person.</p>

    <button type="button" class="gift" id="gift"
      aria-label="Open mystery gift">🎁</button>

    <p>✨ Tap to reveal ✨</p>
  </section>

  <section id="resultScreen" class="hidden">
    <div class="result">
      <h2>🎉 Ho Ho Ho! 🎉</h2>
      <p>You are the Secret Santa for:</p>
      <div class="recipient" id="recipient"></div>
      <p>🎁 Make their Christmas magical!</p>
      <p>🤫 Keep it a secret!</p>
    </div>

    <button type="button" id="finish">
      🔒 Finish & Hide My Result
    </button>
  </section>

  <p class="note">
    🎄 Christmas is better when we share happiness! ❤️<br>
    Local demo only. Assignments are not shared across devices.
  </p>
</div>

<script>
const members = [
  "Gulhane, Shrikal",
  "Karmakar, Gobindo",
  "Gosala, Anitha",
  "Sudhir Khubalkar, Pooja",
  "Jaiswal, Neeraj",
  "Kummetha, Mohammad Rafi",
  "Nalluri, Aishwarya",
  "Thakur, Aditya",
  "Kumar, Vikas"
];

const DEMO_PIN = "1234";
const STORAGE_KEY = "secretSanta2026Assignments";

let currentUser = "";
let assignments = {};

const $ = id => document.getElementById(id);

members.forEach(member => {
  const option = document.createElement("option");
  option.value = member;
  option.textContent = member;
  $("name").appendChild(option);
});

function randomInt(max) {
  const values = new Uint32Array(1);
  const range = 4294967296;
  const limit = range - (range % max);

  do {
    crypto.getRandomValues(values);
  } while (values[0] >= limit);

  return values[0] % max;
}

function shuffle(items) {
  const result = [...items];

  for (let i = result.length - 1; i > 0; i--) {
    const j = randomInt(i + 1);
    [result[i], result[j]] = [result[j], result[i]];
  }

  return result;
}

function createDraw() {
  let shuffled;

  do {
    shuffled = shuffle(members);
  } while (
    shuffled.some((member, index) => member === members[index])
  );

  const draw = {};

  members.forEach((member, index) => {
    draw[member] = shuffled[index];
  });

  return draw;
}

function validDraw(draw) {
  if (!draw || typeof draw !== "object") return false;

  const recipients = members.map(member => draw[member]);

  return (
    Object.keys(draw).length === members.length &&
    members.every(member =>
      typeof draw[member] === "string" &&
      draw[member] !== member &&
      members.includes(draw[member])
    ) &&
    new Set(recipients).size === members.length
  );
}

function getDraw() {
  try {
    const saved = localStorage.getItem(STORAGE_KEY);

    if (saved) {
      const parsed = JSON.parse(saved);
      if (validDraw(parsed)) return parsed;
    }
  } catch (error) {
    console.warn("Could not load saved draw.");
  }

  const draw = createDraw();

  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(draw));
  } catch (error) {
    console.warn("Could not save draw.");
  }

  return draw;
}

assignments = getDraw();

function showScreen(id) {
  ["login", "giftScreen", "resultScreen"].forEach(screen => {
    $(screen).classList.toggle("hidden", screen !== id);
  });
}

$("loginButton").addEventListener("click", () => {
  const name = $("name").value;
  const pin = $("pin").value.trim();

  $("error").textContent = "";

  if (!members.includes(name)) {
    $("error").textContent = "Please select your name.";
    return;
  }

  if (pin !== DEMO_PIN) {
    $("error").textContent = "Incorrect demo PIN. Try 1234.";
    return;
  }

  currentUser = name;
  $("pin").value = "";

  $("welcome").textContent =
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
    $("recipient").textContent = assignments[currentUser];
    showScreen("resultScreen");
    celebrate();
  }, 1100);
});

$("finish").addEventListener("click", () => {
  currentUser = "";
  $("name").value = "";
  $("pin").value = "";
  $("recipient").textContent = "";
  $("error").textContent = "";
  showScreen("login");
});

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
  const emojis = ["🎉", "✨", "🎄", "🎁", "⭐"];

  for (let i = 0; i < 25; i++) {
    const item = document.createElement("span");
    item.textContent = emojis[randomInt(emojis.length)];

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
