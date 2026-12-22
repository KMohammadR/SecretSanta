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
    display
