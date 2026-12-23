<!Ekjop BASIS Team>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Secret Santa 2026 🎅</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  font-family: 'Segoe UI', Arial, sans-serif;
  background: linear-gradient(135deg, #071c20, #124638, #071c20);
  color: white;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow-x: hidden;
}

.snowflake {
  position: fixed;
  top: -20px;
  color: white;
  pointer-events: none;
  animation: snowfall linear infinite;
  z-index: 1;
}

@keyframes snowfall {
  to {
    transform: translateY(110vh);
  }
}

.container {
  width: 92%;
  max-width: 480px;
  padding: 35px 25px;
  background: rgba(255,255,255,0.09);
  backdrop-filter: blur(15px);
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 25px;
  text-align: center;
  box-shadow: 0 20px 60px rgba(0,0,0,0.4);
  position: relative;
  z-index: 2;
}

h1 {
  color: #ffd76a;
  font-size: 34px;
  margin-bottom: 10px;
}

.subtitle {
  color: #d7e9df;
  line-height: 1.6;
}

.santa {
  font-size: 75px;
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  50% { transform: translateY(-12px); }
}

select, input {
  width: 100%;
  padding: 15px;
  margin-top: 15px;
  border-radius: 12px;
  border: none;
  font-size: 16px;
  background: white;
  color: #222;
}

button {
  width: 100%;
  padding: 15px;
  margin-top: 20px;
  border: none;
  border-radius: 12px;
  background: linear-gradient(135deg, #e639
