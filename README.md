# FF-2019
Only to enjoy old vibes
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>2019 Pro Mobile Royale</title>

<style>
body { margin:0; overflow:hidden; background:#111; }
canvas { display:block; background:#2b2b2b; }

#shootBtn{
position:fixed;
bottom:80px;
right:40px;
width:75px;
height:75px;
border-radius:50%;
background:red;
color:white;
font-size:18px;
border:none;
}

#healthBar{
position:fixed;
top:10px;
left:10px;
width:200px;
height:20px;
background:grey;
}

#healthFill{
height:100%;
width:100%;
background:lime;
}

#kills{
position:fixed;
top:40px;
left:10px;
color:white;
font-family:Arial;
}

#endScreen{
position:fixed;
top:50%;
left:50%;
transform:translate(-50%,-50%);
color:white;
font-size:28px;
display:none;
}
</style>
</head>
<body>

<div id="healthBar"><div id="healthFill"></div></div>
<div id="kills">Kills: 0</div>
<div id="endScreen"></div>

<canvas id="gameCanvas"></canvas>
<button id="shootBtn">FIRE</button>

<script>
const canvas=document.getElementById("gameCanvas");
const ctx=canvas.getContext("2d");
canvas.width=window.innerWidth;
canvas.height=window.innerHeight;

let player={
x:canvas.width/2,
y:canvas.height/2,
size:25,
health:100
};

let enemies=[];
let bullets=[];
let kills=0;

for(let i=0;i<6;i++){
enemies.push({
x:Math.random()*canvas.width,
y:Math.random()*canvas.height,
size:25,
speed:1
});
}

let touchX=player.x;
let<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>2019 Mobile Battle Royale</title>

<style>
body {
    margin: 0;
    overflow: hidden;
    background: #111;
}

canvas {
    display: block;
    background: #2b2b2b;
}

#shootBtn {
    position: fixed;
    bottom: 80px;
    right: 40px;
    width: 70px;
    height: 70px;
    border-radius: 50%;
    background: red;
    color: white;
    font-size: 18px;
    border: none;
}

#healthBar {
    position: fixed;
    top: 10px;
    left: 10px;
    width: 200px;
    height: 20px;
    background: grey;
}

#healthFill {
    height: 100%;
    width: 100%;
    background: lime;
}

#gameOver {
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    color: white;
    font-size: 30px;
    display: none;
}
</style>
</head>
<body><!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mobile Battle Royale</title>

<style>
body {
    margin: 0;
    overflow: hidden;
    background: #111;
}

canvas {
    background: #2e2e2e;
    display: block;
}

#shootBtn {
    position: fixed;
    bottom: 80px;
    right: 40px;
    width: 70px;
    height: 70px;
    border-radius: 50%;
    background: red;
    color: white;
    font-size: 18px;
    border: none;
}

#info {
    position: fixed;
    top: 10px;
    left: 10px;
    color: white;
    font-family: Arial;
}
</style>
</head>
<body>

<div id="info">
Health: <span id="health">100</span> |
Enemies: <span id="enemyCount">5</span>
</div>

<canvas id="gameCanvas"></canvas>
<button id="shootBtn">FIRE</button>

<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let player = {
    x: canvas.width/2,
    y: canvas.height/2,
    size: 25,
    health: 100
};

let enemies = [];

for(let i=0;i<5;i++){
    enemies.push({
        x: Math.random()*canvas.width,
        y: Math.random()*canvas.height,
        size: 25
    });
}

document.getElementById("enemyCount").innerText = enemies.length;

let touchX = player.x;
let touchY = player.y;

canvas.addEventListener("touchmove", function(e){
    let rect = canvas.getBoundingClientRect();
    touchX = e.touches[0].clientX - rect.left;
    touchY = e.touches[0].clientY - rect.top;
});

document.getElementById("shootBtn").addEventListener("click", function(){
    enemies = enemies.filter(enemy=>{
        let dx = enemy.x - player.x;
        let dy = enemy.y - player.y;
        let dist = Math.sqrt(dx*dx + dy*dy);
        return dist > 80;
    });

    document.getElementById("enemyCount").innerText = enemies.length;
});

function update(){
    ctx.clearRect(0,0,canvas.width,canvas.height);

    // Move player toward touch
    player.x += (touchX - player.x) * 0.1;
    player.y += (touchY - player.y) * 0.1;

    // Player
    ctx.fillStyle = "lime";
    ctx.fillRect(player.x, player.y, player.size, player.size);

    // Enemies
    ctx.fillStyle = "red";
    enemies.forEach(enemy=>{
        ctx.fillRect(enemy.x, enemy.y, enemy.size, enemy.size);
    });

    requestAnimationFrame(update);
}

update();
</script>

</body>
</html><!DOCTYPE html>
<html>
<head>
    <title>2019 Battle Royale</title>
    <style>
        body {
            margin: 0;
            overflow: hidden;
            background: #1b1b1b;
        }

        canvas {
            background: #2e2e2e;
            display: block;
            margin: auto;
        }

        #info {
            position: absolute;
            color: white;
            font-family: Arial;
            top: 10px;
            left: 10px;
        }
    </style>
</head>
<body>

<div id="info">
    Health: <span id="health">100</span> |
    Enemies: <span id="enemyCount">5</span>
</div>

<canvas id="gameCanvas" width="800" height="500"></canvas>

<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

let player = {
    x: 400,
    y: 250,
    size: 20,
    speed: 5,
    health: 100
};

let enemies = [];

for(let i=0;i<5;i++){
    enemies.push({
        x: Math.random()*800,
        y: Math.random()*500,
        size: 20
    });
}

document.addEventListener("keydown", movePlayer);
canvas.addEventListener("click", shoot);

function movePlayer(e){
    if(e.key === "w") player.y -= player.speed;
    if(e.key === "s") player.y += player.speed;
    if(e.key === "a") player.x -= player.speed;
    if(e.key === "d") player.x += player.speed;
}

function shoot(e){
    enemies = enemies.filter(enemy => {
        let dx = enemy.x - player.x;
        let dy = enemy.y - player.y;
        let distance = Math.sqrt(dx*dx + dy*dy);
        return distance > 40;
    });
    document.getElementById("enemyCount").innerText = enemies.length;
}

function update(){
    ctx.clearRect(0,0,800,500);

    // Player
    ctx.fillStyle = "green";
    ctx.fillRect(player.x, player.y, player.size, player.size);

    // Enemies
    ctx.fillStyle = "red";
    enemies.forEach(enemy=>{
        ctx.fillRect(enemy.x, enemy.y, enemy.size, enemy.size);
    });

    requestAnimationFrame(update);
}

update();
</script>

</body>
</html>
