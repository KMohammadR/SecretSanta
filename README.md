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
  display: grid;
  place-items: center;
  background: radial-gradient(
    circle at top,
    #21664d,
    #092e2a 55%,
    #071820
  );
  color: white;
  font-family: "Segoe UI", Arial, sans-serif;
  overflow-x: hidden;
}

.card {
  width: min(94%, 530px);
  margin: 30px auto;
  padding: 30px 23px;
  border-radius: 26px;
  background: rgba(255,255,255,0.1);
  border: 1px solid rgba(255,255,255,0.25);
  box-shadow: 0 20px 60px rgba(0,0,0,0.45);
  text-align: center;
  position: relative;
  z-index: 2;
  backdrop-filter: blur(12px);
}

.lights {
  font-size: 26px;
  filter: drop-shadow(0 0 10px gold);
}

.santa {
  font-size: 75px;
  animation: bob 3s infinite;
}

h1 {
  color: #ffdf83;
  font-size: 35px;
}

h2 {
  color: #fff0c4;
}

p {
  line-height: 1.6;
  color: #e5f3eb;
}

.welcome,
.result {
  background: rgba(255,255,255,0.08);
  padding: 16px;
  border-radius: 18px;
  margin: 16px 0;
}

.countdown {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 7px;
}

.countdown div {
  background: rgba(0,0,0,0.3);
  padding: 12px 2px;
  border-radius: 12px;
}

.countdown b {
  display: block;
  font-size: clamp(19px, 5vw, 28px);
  color: #ffdf83;
}

.countdown small {
  font-size: 11px;
}

select,
input,
button {
  width: 100%;
  padding: 15px;
  border-radius: 12px;
  border: none;
  font: inherit;
  margin-top: 12px;
}

select,
input {
  background: white;
  color: #18332d;
}

button {
  background: linear-gradient(
    120deg,
    #ed4352,
    #a5162d
  );
  color: white;
  font-weight: bold;
  cursor: pointer;
}

button:disabled {
  opacity: 0.6;
}

.gift {
  font-size: 120px;
  width: auto;
  background: none;
  animation: shake 1.7s infinite;
}

.gift.opening {
  animation: pop 1s forwards;
}

.hidden {
  display: none;
}

.recipient {
  color: #ffdf83;
  font-size: 26px;
  font-weight: bold;
  overflow-wrap: anywhere;
}

.detail {
  background: #092d36;
  padding: 12px;
  margin: 12px 0;
  border-radius: 12px;
  overflow-wrap: anywhere;
}

.address {
  white-space: pre-wrap;
}

.error {
  color: #ffb7b7;
  min-height: 25px;
}

.snow {
  position: fixed;
  top: -25px;
  pointer-events: none;
  animation: fall linear infinite;
}

.note {
  font-size: 12px;
  color: #c4d9d2;
}

@keyframes bob {
  50% {
    transform: translateY(-12px);
  }
}

@keyframes shake {
  20%, 60% {
    transform: rotate(-9deg);
  }

  40%, 80% {
    transform: rotate(9deg);
  }
}

@keyframes pop {
  50% {
    transform: scale(1.4);
  }

  100% {
    transform: scale(0);
    opacity: 0;
  }
}

@keyframes fall {
  to {
    transform: translateY(110vh);
  }
}

@media (prefers-reduced-motion: reduce) {
  * {
    animation: none !important;
  }
}
</style>
</head>

<body>

<main class="card">

  <div class="lights">
    🔴🟡🟢🔴🟡🟢
  </div>

  <div class="santa">🎅</div>

  <h1>Secret Santa 2026</h1>

  <div class="welcome">

    <h2>
      🎄 Welcome to the Secret Santa
      Elkjop BASIS Team! 🎄
    </h2>

    <p>
      Wishing everyone a very
      Merry Christmas in advance! ❤️
    </p>

    <p>
      Thank you for joining the event.
      Let's spread happiness, surprises,
      and Christmas magic! 🎁
    </p>

  </div>

  <h2>⏳ Countdown to Christmas</h2>

  <div class="countdown">

    <div>
      <b id="days">00</b>
      <small>Days</small>
    </div>

    <div>
      <b id="hours">00</b>
      <small>Hours</small>
    </div>

    <div>
      <b id="minutes">00</b>
      <small>Minutes</small>
    </div>

    <div>
      <b id="seconds">00</b>
      <small>Seconds</small>
    </div>

  </div>

  <p id="countMsg">
    🎅 Santa is on the way!
  </p>

  <!-- LOGIN -->

  <section id="login">

    <h2>🎁 Let the Fun Begin!</h2>

    <label for="name">
      Select your name
    </label>

    <select id="name">
      <option value="">
        🎄 Select Your Name
      </option>
    </select>

    <label for="pin">
      Your private PIN
    </label>

    <input
      id="pin"
      type="password"
      inputmode="numeric"
      maxlength="12"
      autocomplete="off"
      placeholder="Enter your 12-digit PIN"
    >

    <button
      id="enter"
      type="button"
    >
      🎁 Enter Santa's Workshop
    </button>

  </section>

  <!-- GIFT SCREEN -->

  <section
    id="giftScreen"
    class="hidden"
  >

    <h2 id="welcome"></h2>

    <p>
      Santa has a mystery gift for you!
      Tap to reveal.
    </p>

    <button
      id="gift"
      type="button"
      class="gift"
      aria-label="Open mystery gift"
    >
      🎁
    </button>

  </section>

  <!-- RESULT SCREEN -->

  <section
    id="resultScreen"
    class="hidden"
  >

    <div class="result">

      <h2>🎉 Ho Ho Ho!</h2>

      <p>
        You are the Secret Santa for:
      </p>

      <div
        id="recipient"
        class="recipient"
      ></div>

      <div class="detail">

        <strong>
          📍 Delivery address
        </strong>

        <p
          id="address"
          class="address"
        ></p>

      </div>

      <div class="detail">

        <strong>
          📞 Contact number
        </strong>

        <p id="phone"></p>

      </div>

      <p>
        🤫 Keep it a secret! ❤️
      </p>

    </div>

    <button
      id="finish"
      type="button"
    >
      🔒 Finish & Hide Details
    </button>

  </section>

  <p
    id="error"
    class="error"
    role="status"
    aria-live="polite"
  ></p>

  <p class="note">
    🎄 Made with ❤️ for the
    Elkjop BASIS Team.
  </p>

</main>

<script>

/*
  NOVA FINAL
  ELKJOP BASIS TEAM
  SECRET SANTA 2026

  No private PINs, assignments,
  addresses, or phone numbers
  are stored in this HTML.
*/

/*
  IMPORTANT:
  Replace YOUR_PROJECT_REF
  with your actual Supabase
  project reference.
*/

const PROJECT_REF = "YOUR_PROJECT_REF";

const endpoint =
  `https://${PROJECT_REF}.supabase.co/functions/v1/reveal-gift`;

/* Nine participants */

const people = [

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

const $ = id =>
  document.getElementById(id);

let selected = "";
let pin = "";
let busy = false;

/* Populate names */

for (const name of people) {

  const option =
    document.createElement("option");

  option.value = name;
  option.textContent = name;

  $("name").append(option);

}

/* Screen navigation */

function show(id) {

  for (
    const screen of [
      "login",
      "giftScreen",
      "resultScreen"
    ]
  ) {

    $(screen).classList.toggle(
      "hidden",
      screen !== id
    );

  }

}

/* Christmas countdown */

function countdown() {

  const christmas =
    new Date(
      "2026-12-25T00:00:00+05:30"
    );

  const difference =
    christmas - Date.now();

  if (difference <= 0) {

    [
      "days",
      "hours",
      "minutes",
      "seconds"
    ].forEach(id => {

      $(id).textContent = "00";

    });

    $("countMsg").textContent =
      "🎄 Merry Christmas, Elkjop BASIS Team! 🎅❤️";

    return;

  }

  const values = [

    Math.floor(
      difference / 86400000
    ),

    Math.floor(
      difference / 3600000
    ) % 24,

    Math.floor(
      difference / 60000
    ) % 60,

    Math.floor(
      difference / 1000
    ) % 60

  ];

  [
    "days",
    "hours",
    "minutes",
    "seconds"
  ].forEach((id, index) => {

    $(id).textContent =
      String(values[index]).padStart(
        2,
        "0"
      );

  });

}

countdown();

setInterval(
  countdown,
  1000
);

/* Enter Santa's Workshop */

$("enter").addEventListener(
  "click",
  () => {

    selected =
      $("name").value;

    pin =
      $("pin").value.trim();

    if (
      !selected ||
      !/^\d{12}$/.test(pin)
    ) {

      $("error").textContent =
        "Select your name and enter your 12-digit PIN.";

      return;

    }

    if (
      PROJECT_REF ===
      "YOUR_PROJECT_REF"
    ) {

      $("error").textContent =
        "Website configuration is incomplete.";

      return;

    }

    $("welcome").textContent =
      "Welcome, " +
      selected.split(",").pop().trim() +
      "! 🎅";

    $("pin").value = "";

    $("error").textContent = "";

    show("giftScreen");

  }
);

/* Reveal gift securely */

$("gift").addEventListener(
  "click",
  async () => {

    if (busy) return;

    busy = true;

    const button = $("gift");

    button.disabled = true;

    $("error").textContent =
      "Santa is checking your gift...";

    try {

      const controller =
        new AbortController();

      const timer =
        setTimeout(
          () => controller.abort(),
          15000
        );

      let response;

      try {

        response = await fetch(
          endpoint,
          {

            method: "POST",

            headers: {
              "Content-Type":
                "application/json"
            },

            body: JSON.stringify({
              name: selected,
              pin: pin
            }),

            signal:
              controller.signal

          }
        );

      } finally {

        clearTimeout(timer);

      }

      const data =
        await response.json();

      if (!response.ok) {

        throw new Error(
          data.error ||
          "Could not reveal your gift."
        );

      }

      button.classList.add(
        "opening"
      );

      await new Promise(
        resolve =>
          setTimeout(resolve, 1000)
      );

      $("recipient").textContent =
        data.recipient;

      $("address").textContent =
        data.address;

      $("phone").textContent =
        data.phone;

      pin = "";

      $("error").textContent = "";

      show("resultScreen");

    } catch (error) {

      $("error").textContent =
        error.name === "AbortError"
          ? "Request timed out. Please try again."
          : error.message;

    } finally {

      busy = false;

      button.disabled = false;

      button.classList.remove(
        "opening"
      );

    }

  }
);

/* Finish */

$("finish").addEventListener(
  "click",
  () => {

    selected = "";
    pin = "";

    $("name").value = "";
    $("pin").value = "";

    [
      "recipient",
      "address",
      "phone"
    ].forEach(id => {

      $(id).textContent = "";

    });

    $("error").textContent = "";

    show("login");

  }
);

/* Snowfall */

for (
  let i = 0;
  i < 45;
  i++
) {

  const snow =
    document.createElement("span");

  snow.className = "snow";

  snow.textContent = "❄";

  snow.style.left =
    Math.random() * 100 + "%";

  snow.style.fontSize =
    (8 + Math.random() * 15) + "px";

  snow.style.opacity =
    0.3 + Math.random() * 0.7;

  snow.style.animationDuration =
    (5 + Math.random() * 10) + "s";

  snow.style.animationDelay =
    (-Math.random() * 15) + "s";

  document.body.append(snow);

}

</script>

</body>
</html>
