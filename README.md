<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gabriel ❤️ Mara</title>

<style>
body {
    margin: 0;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #ff758c, #ff7eb3);
    font-family: 'Segoe UI', sans-serif;
    overflow: hidden;
    text-align: center;
    color: white;
}

.container {
    background: rgba(255,255,255,0.15);
    backdrop-filter: blur(10px);
    padding: 50px;
    border-radius: 25px;
    box-shadow: 0 15px 40px rgba(0,0,0,0.3);
    z-index: 10;
}

h1 {
    font-size: 32px;
}

button {
    padding: 15px 35px;
    font-size: 20px;
    border: none;
    border-radius: 12px;
    cursor: pointer;
    margin: 15px;
    transition: 0.3s;
}

#yesBtn {
    background: #ff2e63;
    color: white;
}

#yesBtn:hover {
    transform: scale(1.2);
}

#noBtn {
    background: #222;
    color: white;
    position: absolute;
}

.message {
    display: none;
    font-size: 24px;
    margin-top: 20px;
    animation: fadeIn 1s ease-in-out;
}

@keyframes fadeIn {
    from {opacity: 0;}
    to {opacity: 1;}
}

.heart {
    position: absolute;
    font-size: 20px;
    animation: float 5s linear infinite;
}

@keyframes float {
    0% { transform: translateY(100vh); opacity: 0; }
    50% { opacity: 1; }
    100% { transform: translateY(-10vh); opacity: 0; }
}

/* Polaroid style */
.polaroid {
    position: absolute;
    width: 160px;
    background: white;
    padding: 10px 10px 30px 10px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.4);
    transform: rotate(0deg) scale(0);
    opacity: 0;
    animation: popIn 1s forwards, fadeOut 8s forwards;
    border-radius: 6px;
}

.polaroid img {
    width: 100%;
    border-radius: 4px;
}

@keyframes popIn {
    to {
        transform: scale(1) rotate(var(--rotation));
        opacity: 1;
    }
}

@keyframes fadeOut {
    0% {opacity:1;}
    80% {opacity:1;}
    100% {opacity:0; transform: scale(0.5) rotate(var(--rotation));}
}
</style>
</head>

<body>

<audio id="bgMusic" loop>
    <source src="thinking-out-loud.mp3" type="audio/mpeg">
</audio>

<div class="container">
    <h1> Aceita sair comigo e fingir que é o nosso primeiro encontro de novo? ✨ <br>
    😌💕💍</h1>

    <button id="yesBtn">YES 💖</button>
    <button id="noBtn">NO 🙈</button>

    <div class="message" id="message">
        Missão concluída: ela escolheu sair comigo ❤️🍷✨  
</div>

<script>
const noBtn = document.getElementById("noBtn");
const yesBtn = document.getElementById("yesBtn");
const message = document.getElementById("message");
const music = document.getElementById("bgMusic");

const funnyTexts = [
    "Too slow 😏",
    "Try harder",
    "Almost! 😂",
    "You can't catch me 😝",
    "Nice try 💀",

];

// Fotos (nomes dos arquivos)
const photos = [
    "Foto1.jpg",
    "Foto2.jpg",
    "Foto3.jpg",
    "Foto4.jpg",
    "Foto5.jpg",
    "Foto6.jpg",
    "Foto7.jpg",
    "Foto8.jpg"
];

// Música no primeiro clique
document.body.addEventListener("click", function() {
    music.play();
}, { once: true });

// Botão NÃO foge
noBtn.addEventListener("mouseover", function() {
    const x = Math.random() * (window.innerWidth - 120);
    const y = Math.random() * (window.innerHeight - 60);
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
    noBtn.innerText = funnyTexts[Math.floor(Math.random() * funnyTexts.length)];
});

// Mostrar mensagem ao clicar SIM
yesBtn.addEventListener("click", function() {
    message.style.display = "block";
});

// Criar corações
setInterval(() => {
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "❤️";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (Math.random() * 20 + 10) + "px";
    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 5000);
}, 300);

// Polaroids pipocando
setInterval(() => {
    const polaroid = document.createElement("div");
    polaroid.classList.add("polaroid");

    const img = document.createElement("img");
    img.src = photos[Math.floor(Math.random() * photos.length)];
    polaroid.appendChild(img);

    const x = Math.random() * (window.innerWidth - 200);
    const y = Math.random() * (window.innerHeight - 200);
    const rotation = (Math.random() * 20 - 10) + "deg";

    polaroid.style.left = x + "px";
    polaroid.style.top = y + "px";
    polaroid.style.setProperty("--rotation", rotation);

    document.body.appendChild(polaroid);

    setTimeout(() => polaroid.remove(), 8000);

}, 2000);
</script>

</body>
</html>
