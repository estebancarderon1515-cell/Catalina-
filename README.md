<!DOCTYPE html><html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Catalina ❤️</title>
<style>
    body {
        margin: 0;
        height: 100vh;
        display: flex;
        justify-content: center;
        align-items: center;
        font-family: Arial, sans-serif;
        text-align: center;
        overflow: hidden;
        background: linear-gradient(45deg, #ff9a9e, #fad0c4, #ffdde1);
        background-size: 400% 400%;
        animation: gradientMove 8s ease infinite;
        position: relative;
    }@keyframes gradientMove {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
}

.heart {
    position: absolute;
    color: rgba(255, 0, 85, 0.4);
    animation: float 6s linear infinite, pulse 1.5s infinite alternate;
    user-select: none;
}

@keyframes float {
    0% {
        transform: translateY(100vh) rotate(0deg);
        opacity: 0;
    }
    50% { opacity: 1; }
    100% {
        transform: translateY(-10vh) rotate(360deg);
        opacity: 0;
    }
}

@keyframes pulse {
    from { transform: scale(1); }
    to { transform: scale(1.3); }
}

.container {
    background: white;
    padding: 30px;
    border-radius: 20px;
    box-shadow: 0 0 25px rgba(255,0,120,0.4);
    z-index: 10;
    animation: fadeIn 2s ease;
    position: relative;
}

@keyframes fadeIn {
    from { opacity: 0; transform: translateY(40px); }
    to { opacity: 1; transform: translateY(0); }
}

h1 {
    color: #ff2e63;
    animation: textGlow 2s infinite alternate;
}

@keyframes textGlow {
    from { text-shadow: 0 0 5px #ff2e63; }
    to { text-shadow: 0 0 20px #ff2e63; }
}

button {
    margin: 10px;
    padding: 12px 30px;
    font-size: 18px;
    border: none;
    border-radius: 12px;
    cursor: pointer;
    transition: 0.3s;
    position: relative;
}

button:hover {
    transform: scale(1.1);
}

#yesBtn {
    background-color: #28a745;
    color: white;
}

#noBtn {
    background-color: #dc3545;
    color: white;
    position: absolute;
}

.finalText {
    animation: zoomIn 2s ease;
}

@keyframes zoomIn {
    from { transform: scale(0.5); opacity: 0; }
    to { transform: scale(1); opacity: 1; }
}

</style>
</head>
<body><!-- Música --><iframe width="0" height="0" src="https://www.youtube.com/embed/0yr75-gxVtM?autoplay=1&loop=1&playlist=0yr75-gxVtM" frameborder="0" allow="autoplay"></iframe><div class="container" id="box">
    <h1>Catalina, ¿quieres ser mi Valentín? ❤️</h1>
    <button id="yesBtn">Sí</button>
    <button id="noBtn">No</button>
</div><script>
let yesSize = 18;

const yesBtn = document.getElementById("yesBtn");
const noBtn = document.getElementById("noBtn");
const box = document.getElementById("box");

// Botón NO se escapa
noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * (box.clientWidth - noBtn.offsetWidth);
    const y = Math.random() * (box.clientHeight - noBtn.offsetHeight);

    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";

    yesSize += 5;
    yesBtn.style.fontSize = yesSize + "px";
});

// Cuando diga que sí
 yesBtn.addEventListener("click", () => {
    document.body.innerHTML = `
    <iframe width="0" height="0" src="https://www.youtube.com/embed/0yr75-gxVtM?autoplay=1&loop=1&playlist=0yr75-gxVtM" frameborder="0" allow="autoplay"></iframe>
    <div class="finalText" style="display:flex;flex-direction:column;justify-content:center;align-items:center;height:100vh;text-align:center;">
        <h1 style='color:#ff2e63;font-size:45px'>Sabía que dirías que sí ❤️🥰</h1>
        <p style='font-size:24px'>Hecho por Esteban, tu amado y cómplice 💕</p>
    </div>`;
});

// Corazones flotando
function createHeart() {
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerText = "❤️";

    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (Math.random() * 30 + 15) + "px";
    heart.style.animationDuration = (Math.random() * 3 + 3) + "s";

    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    }, 6000);
}

setInterval(createHeart, 150);
</script></body>
</html># Catalina-
Love❤️
