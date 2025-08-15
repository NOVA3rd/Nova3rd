<html lang="en">
<head>
<meta charset="UTF-8">
<title>Starry Night</title>
<style>
    body {
        margin: 0;
        height: 100vh;
        background-color: black;
        color: limegreen;
        font-family: monospace;
        overflow: hidden;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        text-align: center;
    }
    #stars {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        z-index: -1;
    }
    h1 {
        font-size: 3em;
        text-shadow: 0 0 10px limegreen;
    }
    p {
        font-size: 1.2em;
    }
    .invest-btn {
        background-color: limegreen;
        color: black;
        font-weight: bold;
        padding: 15px 30px;
        font-size: 1.2em;
        border: none;
        cursor: pointer;
        margin-top: 20px;
        border-radius: 8px;
        box-shadow: 0 0 15px limegreen;
        transition: all 0.3s ease;
    }
    .invest-btn:hover {
        background-color: black;
        color: limegreen;
        box-shadow: 0 0 25px limegreen;
    }
</style>
</head>
<body>
<canvas id="stars"></canvas>

<h1>🚀 Hello, Space!</h1>
<p>Welcome to the glowing star field of <strong>NovemberAlien (NOVA)</strong>.</p>

<!-- Investment button -->
<a href="https://metamask.app.link/dapp/basescan.org/token/0x59DeA48A1752DE27da295e859894a0E0021AF58f" target="_blank">
    <button class="invest-btn">💰 Invest in NOVA</button>
</a>

<script>
    const canvas = document.getElementById("stars");
    const ctx = canvas.getContext("2d");

    // Set canvas size
    function resizeCanvas() {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
    }
    resizeCanvas();
    window.addEventListener("resize", resizeCanvas);

    // Create stars
    const stars = [];
    function createStars() {
        stars.length = 0; // clear old stars on resize
        for (let i = 0; i < 150; i++) {
            stars.push({
                x: Math.random() * canvas.width,
                y: Math.random() * canvas.height,
                radius: Math.random() * 2 + 0.5,
                speed: Math.random() * 0.4 + 0.2
            });
        }
    }
    createStars();
    window.addEventListener("resize", createStars);

    // Animate stars
    function drawStars() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = "white";
        stars.forEach(star => {
            ctx.beginPath();
            ctx.arc(star.x, star.y, star.radius, 0, Math.PI * 2);
            ctx.fill();
            star.y += star.speed;
            if (star.y > canvas.height) {
                star.y = 0;
                star.x = Math.random() * canvas.width;
            }
        });
        requestAnimationFrame(drawStars);
    }

    drawStars();
</script>
</body>
</html>
