<!DOCTYPE html>
<html lang="en">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<title>SecretSanta | For Internal Team</title>

<style>

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    font-family: 'Trebuchet MS', Arial, sans-serif;
    color: #253348;
    background:
        radial-gradient(circle at 10% 15%, #fff7ac, transparent 30%),
        radial-gradient(circle at 90% 20%, #ff9cb3, transparent 35%),
        linear-gradient(135deg, #9ceaff, #fff4ce 55%, #ffc4d5);
    overflow-x: hidden;
}

/* Main Container */

.wrap {
    max-width: 1050px;
    margin: auto;
    padding: 30px 18px 55px;
    position: relative;
    z-index: 1;
}

/* Header */

.header {
    text-align: center;
}

.pill {
    display: inline-block;
    padding: 9px 18px;
    border-radius: 30px;
    background: white;
    color: #d83c63;
    font-weight: bold;
    box-shadow: 0 6px 16px #d15b6c24;
}

.header h1 {
    font-size: clamp(2.6rem, 7vw, 5.2rem);
    margin: 12px 0;
    color: #e63059;
    text-shadow:
        3px 4px 0 white,
        5px 7px 0 #ffb956;
}

.header p {
    font-size: 1.1rem;
}

/* Christmas Decorations */

.scene {
    display: flex;
    justify-content: center;
    gap: 15px;
    align-items: center;
    font-size: clamp(2.5rem, 9vw, 6rem);
}

.scene span {
    animation: bob 2.5s ease-in-out infinite;
}

.scene span:nth-child(2) {
    animation-delay: .5s;
}

.scene span:nth-child(3) {
    animation-delay: 1s;
}

@keyframes bob {
    50% {
        transform: translateY(-12px) rotate(5deg);
    }
}

/* Main Card */

.panel {
    max-width: 560px;
    margin: 20px auto;
    background: rgba(255,255,255,.94);
    border: 4px solid white;
    border-radius: 28px;
    padding: 26px;
    box-shadow: 0 20px 60px #a6326335;
    text-align: center;
}

.panel h2 {
    color: #d92754;
}

/* Progress Steps */

.steps {
    display: flex;
    justify-content: center;
    gap: 8px;
    margin: 15px 0;
    flex-wrap: wrap;
}

.steps span {
    background: #ffe2ea;
    color: #b42b51;
    padding: 7px 11px;
    border-radius: 20px;
    font-size: .82rem;
    font-weight: bold;
}

.steps .active {
    background: #e7335c;
    color: white;
}

/* Form */

label {
    display: block;
    text-align: left;
    margin: 15px 0 5px;
    font-weight: bold;
}

select,
input {
    width: 100%;
    padding: 14px;
    border: 2px solid #ffd0dd;
    border-radius: 12px;
    font-size: 1rem;
    background: white;
}

button {
    font: inherit;
    cursor: pointer;
    border: none;
    border-radius: 14px;
    padding: 15px 22px;
    font-weight: bold;
}

.primary {
    width: 100%;
    background: linear-gradient(100deg, #ff416b, #ff8c38);
    color: white;
    margin-top: 18px;
    box-shadow: 0 8px 0 #b9234a;
}

.primary:hover {
    filter: brightness(1.08);
}

.primary:active {
    transform: translateY(4px);
    box-shadow: 0 4px 0 #b9234a;
}

.secondary {
    background: #e8f9ff;
    color: #146c8d;
    margin-top: 18px;
}

/* Mystery Gift */

.gift {
    display: block;
    margin: 18px auto;
    font-size: 110px;
    background: transparent;
    line-height: 1.25;
    filter: drop-shadow(0 13px 7px #ae49644a);
    animation: wiggle 2s infinite;
}

@keyframes wiggle {

    0%, 85%, 100% {
        transform: rotate(0);
    }

    89% {
        transform: rotate(-10deg);
    }

    94% {
        transform: rotate(10deg);
    }
}

/* Countdown */

.count {
    font-size: 6rem;
    font-weight: 900;
    color: #f43f63;
    text-shadow: 4px 5px #ffd65c;
    animation: pop .8s ease-in-out;
}

@keyframes pop {

    0% {
        transform: scale(.3);
        opacity: .3;
    }

    60% {
        transform: scale(1.2);
    }

    100% {
        transform: scale(1);
        opacity: 1;
    }
}

/* Reveal */

.reveal {
    font-size: 2rem;
    font-weight: bold;
    color: #d92754;
    padding: 16px;
    background: #fff2b4;
    border-radius: 16px;
}

.note {
    font-size: .82rem;
    color: #665f6a;
    line-height: 1.5;
}

.error {
    color: #bc1746;
    min-height: 1.2em;
    font-weight: bold;
}

.hidden {
    display: none !important;
}

/* Snowfall */

.snow {
    position: fixed;
    top: -35px;
    pointer-events: none;
    animation: fall linear infinite;
    opacity: .65;
    z-index: 0;
}

@keyframes fall {
    to {
        transform: translateY(110vh) rotate(250deg);
    }
}

/* Confetti */

.confetti {
    position: fixed;
    top: -20px;
    pointer-events: none;
    z-index: 5;
    animation: confetti 3s linear forwards;
}

@keyframes confetti {
    to {
        transform: translateY(110vh) rotate(700deg);
        opacity: 0;
    }
}

/* Footer */

.footer {
    text-align: center;
    font-size: .85rem;
    color: #79445d;
}

/* Mobile */

@media(max-width:420px) {

    .panel {
        padding: 18px;
    }

    .scene {
        gap: 4px;
    }
}

</style>

</head>

<body>

<div class="wrap">

<header class="header">

<div class="pill">
✨ FOR INTERNAL TEAM • DEMO ✨
</div>

<h1>🎅 Secret Santa 🎄</h1>

<p>Unwrap a little magic this Christmas!</p>

<div class="scene" aria-hidden="true">
    <span>🎄</span>
    <span>🛷</span>
    <span>🎁</span>
</div>

</header>


<main class="panel">

<div class="steps">

<span id="s1" class="active">
1 • Sign in
</span>

<span id="s2">
2 • Gift box
</span>

<span id="s3">
3 • Surprise!
</span>

</div>


<!-- LOGIN PAGE -->

<section id="login">

<h2>🎟️ Your Festive Entry</h2>

<p>Pick your name and enter your secret PIN.</p>

<label for="person">Your Name</label>

<select id="person">
<option value="">Choose your name</option>
</select>

<label for="pin">Your PIN</label>

<input
    id="pin"
    type="password"
    inputmode="numeric"
    maxlength="6"
    placeholder="Enter 6-digit PIN"
>

<p class="error" id="error" role="alert"></p>

<button
    class="primary"
    id="enter"
    type="button">

Let's Go! ✨

</button>

<p class="note">
Demo PIN for all members:
<strong>123456</strong>
</p>

</section>


<!-- GIFT PAGE -->

<section id="giftPage" class="hidden">

<h2 id="greeting"></h2>

<p>
Your surprise is waiting!
Tap the mystery gift!
</p>

<button
    class="gift"
    id="openGift"
    type="button"
    aria-label="Open mystery gift">

🎁

</button>

<p class="note">
Ready for a magical countdown?
</p>

<button
    class="secondary"
    id="back1"
    type="button">

← Change Name

</button>

</section>


<!-- COUNTDOWN PAGE -->

<section
    id="countPage"
    class="hidden"
    aria-live="polite">

<h2>Opening Your Surprise...</h2>

<div id="count" class="count">
3
</div>

<p>✨ Magic is happening ✨</p>

</section>


<!-- RESULT PAGE -->

<section id="resultPage" class="hidden">

<h2>🎉 Ho Ho Ho!</h2>

<p>You are Secret Santa for...</p>

<div class="reveal" id="recipient"></div>

<p>
🎁 Time to spread some Christmas cheer!
</p>

<p class="note">
Gift delivery details will appear here
in the secure final version.
</p>

<button
    class="secondary"
    id="back2"
    type="button">

← Back to Start

</button>

</section>

</main>

<p class="footer">
🎄 Made with joy for our team • Demo Version 🎄
</p>

</div>


<script>

/* SAMPLE PARTICIPANTS */

const people = [
    "Member 1",
    "Member 2",
    "Member 3",
    "Member 4",
    "Member 5",
    "Member 6",
    "Member 7",
    "Member 8",
    "Member 9"
];


/* SAMPLE SECRET SANTA ASSIGNMENTS */

const assignments = {};

people.forEach((person, index) => {

    assignments[person] =
        people[(index + 1) % people.length];

});


/* VARIABLES */

let currentUser = "";

let busy = false;


/* ELEMENT HELPER */

function get(id) {
    return document.getElementById(id);
}


/* POPULATE DROPDOWN */

people.forEach(person => {

    const option = document.createElement("option");

    option.value = person;

    option.textContent = person;

    get("person").appendChild(option);

});


/* PAGE NAVIGATION */

function showPage(page, step) {

    const pages = [
        "login",
        "giftPage",
        "countPage",
        "resultPage"
    ];

    pages.forEach(id => {

        get(id).classList.toggle(
            "hidden",
            id !== page
        );

    });

    for (let i = 1; i <= 3; i++) {

        get("s" + i).classList.toggle(
            "active",
            i === step
        );

    }

}


/* LOGIN */

function login() {

    const name = get("person").value;

    const pin = get("pin").value;

    if (!people.includes(name) || pin !== "123456") {

        get("error").textContent =
            "Please select a name and enter demo PIN 123456.";

        return;

    }

    currentUser = name;

    get("error").textContent = "";

    get("greeting").textContent =
        "Hello, " + name + "! 🎅";

    showPage("giftPage", 2);

}


/* RESET */

function reset() {

    currentUser = "";

    busy = false;

    get("pin").value = "";

    get("error").textContent = "";

    showPage("login", 1);

}


/* GIFT REVEAL WITH COUNTDOWN */

async function revealGift() {

    if (busy || !currentUser) {
        return;
    }

    busy = true;

    showPage("countPage", 2);

    for (let number = 3; number >= 1; number--) {

        get("count").textContent = number;

        get("count").style.animation = "none";

        void get("count").offsetWidth;

        get("count").style.animation =
            "pop .8s ease-in-out";

        await new Promise(resolve =>
            setTimeout(resolve, 950)
        );

    }

    get("recipient").textContent =
        "🎁 " + assignments[currentUser] + " 🎁";

    showPage("resultPage", 3);

    celebrate();

    busy = false;

}


/* CONFETTI CELEBRATION */

function celebrate() {

    for (let i = 0; i < 65; i++) {

        const confetti = document.createElement("span");

        confetti.className = "confetti";

        const symbols = [
            "🎉",
            "✨",
            "🎊",
            "⭐"
        ];

        confetti.textContent =
            symbols[i % symbols.length];

        confetti.style.left =
            Math.random() * 100 + "%";

        confetti.style.animationDelay =
            Math.random() * 0.8 + "s";

        confetti.style.fontSize =
            (12 + Math.random() * 20) + "px";

        document.body.appendChild(confetti);

        setTimeout(() => {

            confetti.remove();

        }, 4000);

    }

}


/* SNOWFALL */

function createSnow() {

    for (let i = 0; i < 36; i++) {

        const snow = document.createElement("span");

        snow.className = "snow";

        const flakes = [
            "❄",
            "✦",
            "❅"
        ];

        snow.textContent =
            flakes[i % flakes.length];

        snow.style.left =
            Math.random() * 100 + "%";

        snow.style.animationDuration =
            (7 + Math.random() * 10) + "s";

        snow.style.animationDelay =
            (-Math.random() * 16) + "s";

        snow.style.fontSize =
            (12 + Math.random() * 18) + "px";

        document.body.appendChild(snow);

    }

}


/* BUTTON EVENTS */

get("enter").addEventListener(
    "click",
    login
);

get("openGift").addEventListener(
    "click",
    revealGift
);

get("back1").addEventListener(
    "click",
    reset
);

get("back2").addEventListener(
    "click",
    reset
);


/* ENTER KEY LOGIN */

get("pin").addEventListener(
    "keydown",
    function(event) {

        if (event.key === "Enter") {
            login();
        }

    }
);


/* START SNOWFALL */

createSnow();

</script>

</body>
</html>
