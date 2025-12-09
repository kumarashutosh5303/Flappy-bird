<!DOCTYPE html>
<html>
<head>
    <title>Flappy Bird Game</title>
    <style>
        body {
            margin: 0;
            overflow: hidden;
            background: #70c5ce;
            font-family: Arial, sans-serif;
        }

        #gameContainer {
            width: 400px;
            height: 600px;
            background: #70c5ce;
            border: 2px solid #000;
            margin: 20px auto;
            position: relative;
            overflow: hidden;
        }

        #bird {
            width: 40px;
            height: 30px;
            background: yellow;
            border-radius: 50%;
            position: absolute;
            top: 250px;
            left: 50px;
        }

        .pipe {
            position: absolute;
            width: 60px;
            background: green;
        }

        #score {
            position: absolute;
            top: 10px;
            left: 10px;
            color: #fff;
            font-size: 24px;
            font-weight: bold;
        }

        #gameOver {
            position: absolute;
            top: 40%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 32px;
            color: red;
            display: none;
            text-align: center;
        }

        #restartBtn {
            margin-top: 20px;
            padding: 10px 20px;
            background: black;
            color: white;
            border: none;
            cursor: pointer;
            display: none;
        }
    </style>
</head>
<body>

<div id="gameContainer">
    <div id="score">0</div>
    <div id="bird"></div>
    <div id="gameOver">
        Game Over <br>
        <button id="restartBtn">Restart</button>
    </div>
</div>

<script>
    const gameContainer = document.getElementById("gameContainer");
    const bird = document.getElementById("bird");
    const scoreDisplay = document.getElementById("score");
    const gameOverText = document.getElementById("gameOver");
    const restartBtn = document.getElementById("restartBtn");

    let birdY = 250;
    let gravity = 2;
    let velocity = 0;
    let isGameOver = false;
    let score = 0;

    function startGame() {
        isGameOver = false;
        score = 0;
        birdY = 250;
        velocity = 0;

        scoreDisplay.textContent = score;
        gameOverText.style.display = "none";
        restartBtn.style.display = "none";

        let pipes = document.querySelectorAll(".pipe");
        pipes.forEach(p => p.remove());

        requestAnimationFrame(update);
        setInterval(createPipes, 2000);
    }

    document.addEventListener("keydown", flap);
    document.addEventListener("click", flap);

    function flap() {
        if (!isGameOver) velocity = -20;
    }

    function createPipes() {
        if (isGameOver) return;

        let gap = 150;
        let topHeight = Math.random() * 300 + 50;
        let bottomHeight = 600 - (topHeight + gap);

        let topPipe = document.createElement("div");
        topPipe.classList.add("pipe");
        topPipe.style.height = topHeight + "px";
        topPipe.style.top = "0px";
        topPipe.style.left = "400px";

        let bottomPipe = document.createElement("div");
        bottomPipe.classList.add("pipe");
        bottomPipe.style.height = bottomHeight + "px";
        bottomPipe.style.bottom = "0px";
        bottomPipe.style.left = "400px";

        gameContainer.appendChild(topPipe);
        gameContainer.appendChild(bottomPipe);
    }

    function update() {
        if (isGameOver) return;

        velocity += gravity;
        birdY += velocity;

        bird.style.top = birdY + "px";

        if (birdY > 570 || birdY < 0) {
            endGame();
        }

        let pipes = document.querySelectorAll(".pipe");
        pipes.forEach(pipe => {
            let pipeX = parseInt(pipe.style.left);
            pipeX -= 3;
            pipe.style.left = pipeX + "px";

            if (pipeX < -60) pipe.remove();

            // Collision detection
            let birdRect = bird.getBoundingClientRect();
            let pipeRect = pipe.getBoundingClientRect();

            if (!(birdRect.right < pipeRect.left ||
                  birdRect.left > pipeRect.right ||
                  birdRect.bottom < pipeRect.top ||
                  birdRect.top > pipeRect.bottom)) {
                endGame();
            }

            // Scoring
            if (pipeX === 50) {
                score++;
                scoreDisplay.textContent = score;
            }
        });

        requestAnimationFrame(update);
    }

    function endGame() {
        isGameOver = true;
        gameOverText.style.display = "block";
        restartBtn.style.display = "inline-block";
    }

    restartBtn.addEventListener("click", startGame);

    startGame();
</script>

</body>
</html>
