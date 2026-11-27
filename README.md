```

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Galactic Chicken Invaders</title>

<style>
* { box-sizing: border-box; }

body {
    margin: 0;
    background: #080b18;
    color: white;
    font-family: Arial, sans-serif;
    display: flex;
    flex-direction: column;
    align-items: center;
    min-height: 100vh;
}

h1 {
    color: #ffd166;
    text-shadow: 0 0 15px orange;
    margin: 12px;
    text-align: center;
}

#hud {
    width: min(900px, 96vw);
    display: flex;
    justify-content: space-around;
    flex-wrap: wrap;
    gap: 8px;
    padding: 10px;
    background: #151b35;
    border: 1px solid #36436b;
    border-radius: 10px;
    font-size: 14px;
}

.stat { color: #8ee8ff; }

#game {
    width: min(900px, 96vw);
    height: auto;
    background: #080d20;
    border: 2px solid #52618d;
    border-radius: 8px;
    display: block;
    cursor: crosshair;
    touch-action: none;
}

#heatContainer {
    width: min(900px, 96vw);
    margin: 9px;
    background: #30364c;
    height: 13px;
    border-radius: 10px;
    overflow: hidden;
}

#heat {
    height: 100%;
    width: 0%;
    background: #43e8a4;
    transition: width .1s;
}

#help {
    color: #c3c9df;
    text-align: center;
    font-size: 12px;
    line-height: 1.7;
    padding: 8px;
}

button {
    background: #ffbd4a;
    border: none;
    padding: 10px 20px;
    border-radius: 7px;
    cursor: pointer;
    font-weight: bold;
    margin: 8px;
}

button:hover { background: #ffe09b; }
</style>
</head>

<body>

<h1>🐔 GALACTIC CHICKEN INVADERS</h1>

<div id="hud">
    <span>❤️ Vidas: <b id="lives">3</b></span>
    <span>⭐ Puntos: <b id="score">0</b></span>
    <span>⚡ Arma: <b id="weapon">1</b></span>
    <span>☢ Misiles: <b id="missiles">0</b></span>
    <span>🌊 Oleada: <b id="wave">1</b></span>
</div>

<div id="heatContainer">
    <div id="heat"></div>
</div>

<canvas id="game" width="900" height="650"></canvas>

<div id="help">
    WASD / Flechas: Mover nave |
    ESPACIO / Clic izquierdo: Disparar |
    M / Clic derecho: Misil nuclear<br>
    Esquiva los huevos, recoge mejoras y sobrevive a las oleadas.
</div>

<button onclick="restartGame()">REINICIAR PARTIDA</button>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const W = canvas.width;
const H = canvas.height;

const $ = id => document.getElementById(id);

let keys = {};
let mouse = { x: W/2, y: H-80, down: false };

let player, enemies, bullets, eggs, drops, explosions;
let stars, friedEggs;

let score, wave, missiles, gameOver, boss;
let heat, overheated, heatTimer, fireCooldown;
let foodPoints, lastTime, animationId;

const rand = (a,b) => Math.random()*(b-a)+a;
const clamp = (v,a,b) => Math.max(a,Math.min(b,v));

function restartGame() {
    cancelAnimationFrame(animationId);

    player = {
        x: W/2,
        y: H-75,
        radius: 19,
        speed: 350,
        lives: 3,
        invulnerable: 0,
        weapon: 1
    };

    enemies = [];
    bullets = [];
    eggs = [];
    drops = [];
    explosions = [];
    friedEggs = [];

    score = 0;
    wave = 1;
    missiles = 0;
    foodPoints = 0;

    heat = 0;
    overheated = false;
    heatTimer = 0;
    fireCooldown = 0;

    boss = null;
    gameOver = false;

    stars = Array.from({length:110}, () => ({
        x: rand(0,W),
        y: rand(0,H),
        speed: rand(20,100),
        size: rand(1,3)
    }));

    spawnWave();
    lastTime = performance.now();

    updateHUD();
    animationId = requestAnimationFrame(loop);
}

function updateHUD() {
    $("lives").textContent = player.lives;
    $("score").textContent = score;
    $("weapon").textContent = player.weapon;
    $("missiles").textContent = missiles;
    $("wave").textContent = wave;

    $("heat").style.width = heat + "%";
    $("heat").style.background =
        overheated ? "#ff4141" :
        heat > 70 ? "#ffb13d" : "#43e8a4";
}

// ENEMIGOS

function spawnWave() {
    enemies = [];
    boss = null;

    if (wave % 5 === 0) {
        spawnBoss();
        return;
    }

    const rows = Math.min(2 + Math.floor(wave/2),5);
    const cols = Math.min(5 + Math.floor(wave/2),10);

    for (let r=0; r<rows; r++) {
        for (let c=0; c<cols; c++) {
            enemies.push({
                x: 95+c*(710/(cols-1 || 1)),
                y: -40-r*65,
                baseX: 95+c*(710/(cols-1 || 1)),
                radius: 19,
                phase: rand(0,Math.PI*2),
                row: r,
                type: Math.random(),
                health: 1,
                fireTimer: rand(1,3)
            });
        }
    }
}

function spawnBoss() {
    boss = {
        x: W/2,
        y: 105,
        hp: 35 + wave*5,
        maxHp: 35 + wave*5,
        timer: 0,
        phase: 0,
        radius: 58
    };
}

// DIBUJAR NAVE

function drawPlayer() {
    if (player.invulnerable > 0 &&
        Math.floor(performance.now()/100)%2===0) return;

    ctx.save();
    ctx.translate(player.x,player.y);

    // Motor
    ctx.fillStyle = "#ff8c32";
    ctx.beginPath();
    ctx.moveTo(-8,16);
    ctx.lineTo(0,35+rand(0,7));
    ctx.lineTo(8,16);
    ctx.fill();

    // Nave
    ctx.fillStyle = "#5edfff";
    ctx.beginPath();
    ctx.moveTo(0,-25);
    ctx.lineTo(23,19);
    ctx.lineTo(0,12);
    ctx.lineTo(-23,19);
    ctx.closePath();
    ctx.fill();

    ctx.strokeStyle = "#ffffff";
    ctx.lineWidth = 2;
    ctx.stroke();

    ctx.fillStyle = "#193f7c";
    ctx.beginPath();
    ctx.ellipse(0,-5,7,11,0,0,Math.PI*2);
    ctx.fill();

    ctx.restore();
}

// GALLINAS

function drawChicken(x,y,r=19) {
    ctx.save();
    ctx.translate(x,y);

    // Alas
    ctx.fillStyle = "#d9b17a";
    ctx.beginPath();
    ctx.ellipse(-r*.8,5,r*.55,r*.35,-.4,0,Math.PI*2);
    ctx.fill();

    ctx.beginPath();
    ctx.ellipse(r*.8,5,r*.55,r*.35,.4,0,Math.PI*2);
    ctx.fill();

    // Cuerpo
    ctx.fillStyle = "#fff0ce";
    ctx.beginPath();
    ctx.arc(0,0,r,0,Math.PI*2);
    ctx.fill();

    // Cresta
    ctx.fillStyle = "#ef4242";
    ctx.beginPath();
    ctx.arc(-7,-r*.85,5,0,Math.PI*2);
    ctx.arc(0,-r*1.05,5,0,Math.PI*2);
    ctx.arc(7,-r*.85,5,0,Math.PI*2);
    ctx.fill();

    // Pico
    ctx.fillStyle = "#ffad33";
    ctx.beginPath();
    ctx.moveTo(-5,0);
    ctx.lineTo(5,0);
    ctx.lineTo(0,8);
    ctx.fill();

    // Ojos
    ctx.fillStyle = "#222";
    ctx.beginPath();
    ctx.arc(-7,-5,2.5,0,Math.PI*2);
    ctx.arc(7,-5,2.5,0,Math.PI*2);
    ctx.fill();

    ctx.restore();
}

// DISPAROS

function shoot() {
    if (overheated || fireCooldown > 0) return;

    const level = player.weapon;
    const width = 5 + level*1.5;

    let angles = [0];

    if (level >= 2) angles = [-0.13,0,0.13];
    if (level >= 4) angles = [-0.28,-0.14,0,0.14,0.28];

    for (const angle of angles) {
        bullets.push({
            x: player.x,
            y: player.y-23,
            vx: Math.sin(angle)*550,
            vy: -620,
            width,
            damage: level >= 5 ? 2 : 1
        });
    }

    heat = Math.min(100,heat+3.2);
    fireCooldown = Math.max(.075,.16-level*.012);

    if (heat >= 100) {
        overheated = true;
        heatTimer = 2.5;
    }
}

// HUEVOS

function eggShoot(x,y,angle=0) {
    eggs.push({
        x,y,
        vx: Math.sin(angle)*130,
        vy: 230 + wave*12,
        radius: 9
    });
}

function drawEgg(e) {
    ctx.fillStyle = "#fff4d6";
    ctx.beginPath();
    ctx.ellipse(e.x,e.y,8,11,0,0,Math.PI*2);
    ctx.fill();

    ctx.strokeStyle = "#d7c5a0";
    ctx.stroke();
}

function drawFriedEgg(e) {
    ctx.fillStyle = "#fff2dd";
    ctx.beginPath();
    ctx.ellipse(e.x,e.y,19,11,0,0,Math.PI*2);
    ctx.fill();

    ctx.fillStyle = "#ffca35";
    ctx.beginPath();
    ctx.arc(e.x,e.y,6,0,Math.PI*2);
    ctx.fill();
}

// RECOMPENSAS

function dropItem(x,y) {
    const r = Math.random();

    let type;

    if (r < .48) type = "food";
    else if (r < .72) type = "power";
    else if (r < .87) type = "cool";
    else type = "gift";

    drops.push({x,y,type,vy:100,radius:12});
}

function drawDrop(d) {
    const colors = {
        food:"#ff9b35",
        power:"#58e8ff",
        cool:"#7bff9a",
        gift:"#f56aff"
    };

    ctx.fillStyle = colors[d.type];

    ctx.beginPath();
    ctx.arc(d.x,d.y,12,0,Math.PI*2);
    ctx.fill();

    ctx.fillStyle = "#15203c";
    ctx.font = "bold 15px Arial";
    ctx.textAlign = "center";

    ctx.fillText({
        food:"🍗",
        power:"⚛",
        cool:"❄",
        gift:"🎁"
    }[d.type],d.x,d.y+5);
}

function collectDrop(d) {
    if (d.type === "food") {
        score += 100;
        foodPoints += 1;
    }

    if (d.type === "gift") {
        score += 200;
        player.weapon = Math.min(6,player.weapon+1);
    }

    if (d.type === "power") {
        player.weapon = Math.min(6,player.weapon+1);
    }

    if (d.type === "cool") {
        heat = Math.max(0,heat-45);
        overheated = false;
        heatTimer = 0;
    }

    if (foodPoints >= 10) {
        foodPoints -= 10;
        missiles++;
    }
}

// EXPLOSIONES

function explode(x,y,color="#ffb13d") {
    for (let i=0;i<14;i++) {
        const angle = rand(0,Math.PI*2);
        const speed = rand(50,220);

        explosions.push({
            x,y,
            vx:Math.cos(angle)*speed,
            vy:Math.sin(angle)*speed,
            life:rand(.3,.8),
            color
        });
    }
}

function drawExplosions(dt) {
    for (let i=explosions.length-1;i>=0;i--) {
        const e = explosions[i];

        e.x += e.vx*dt;
        e.y += e.vy*dt;
        e.life -= dt;

        ctx.globalAlpha = Math.max(0,e.life);

        ctx.fillStyle = e.color;
        ctx.beginPath();
        ctx.arc(e.x,e.y,4,0,Math.PI*2);
        ctx.fill();

        ctx.globalAlpha = 1;

        if (e.life <= 0) explosions.splice(i,1);
    }
}

// MISIL NUCLEAR

function nuclearMissile() {
    if (missiles <= 0 || gameOver) return;

    missiles--;

    for (const e of enemies) {
        score += 150;
        explode(e.x,e.y);
        dropItem(e.x,e.y);
    }

    enemies = [];

    eggs = [];
    friedEggs = [];

    if (boss) {
        boss.hp -= boss.maxHp*.45;
        explode(boss.x,boss.y,"#70eaff");

        if (boss.hp <= 0) {
            defeatBoss();
        }
    }

    explode(player.x,player.y-180,"#6afaff");
    updateHUD();
}

// JEFE

function drawBoss() {
    if (!boss) return;

    drawChicken(boss.x,boss.y,58);

    ctx.fillStyle = "#292c43";
    ctx.fillRect(W/2-160,25,320,13);

    ctx.fillStyle = "#ff4949";
    ctx.fillRect(W/2-160,25,320*(boss.hp/boss.maxHp),13);

    ctx.strokeStyle = "white";
    ctx.strokeRect(W/2-160,25,320,13);

    ctx.fillStyle = "white";
    ctx.font = "14px Arial";
    ctx.textAlign = "center";
    ctx.fillText("JEFE GALÁCTICO",W/2,17);
}

function defeatBoss() {
    if (!boss) return;

    explode(boss.x,boss.y,"#ffce55");

    score += 2500;
    for (let i=0;i<5;i++) {
        dropItem(boss.x+rand(-70,70),boss.y+rand(-30,30));
    }

    boss = null;
    missiles++;
}

// DAÑO AL JUGADOR

function damagePlayer() {
    if (player.invulnerable > 0 || gameOver) return;

    player.lives--;
    player.invulnerable = 1.6;

    explode(player.x,player.y,"#ff7777");

    if (player.lives <= 0) {
        gameOver = true;
    }

    updateHUD();
}

// ACTUALIZACIÓN

function update(dt) {
    if (gameOver) return;

    // ESTRELLAS

    for (const s of stars) {
        s.y += s.speed*dt;

        if (s.y > H) {
            s.y = 0;
            s.x = rand(0,W);
        }
    }

    // MOVIMIENTO DEL JUGADOR

    let dx = 0, dy = 0;

    if (keys.ArrowLeft || keys.a) dx--;
    if (keys.ArrowRight || keys.d) dx++;
    if (keys.ArrowUp || keys.w) dy--;
    if (keys.ArrowDown || keys.s) dy++;

    if (dx || dy) {
        const length = Math.hypot(dx,dy);
        player.x += dx/length*player.speed*dt;
        player.y += dy/length*player.speed*dt;
    }

    if (mouse.down) {
        player.x += (mouse.x-player.x)*Math.min(1,dt*9);
        player.y += (mouse.y-player.y)*Math.min(1,dt*9);
    }

    player.x = clamp(player.x,25,W-25);
    player.y = clamp(player.y,H*.45,H-30);

    player.invulnerable = Math.max(0,player.invulnerable-dt);

    // TEMPERATURA

    fireCooldown = Math.max(0,fireCooldown-dt);

    if (overheated) {
        heatTimer -= dt;
        heat = Math.max(0,heat-35*dt);

        if (heatTimer <= 0) {
            overheated = false;
            heat = 35;
        }
    } else {
        heat = Math.max(0,heat-14*dt);

        if (keys.Space || mouse.down) shoot();
    }

    // ENEMIGOS

    const t = performance.now()/1000;

    for (let i=enemies.length-1;i>=0;i--) {
        const e = enemies[i];

        e.y += (40+wave*3)*dt;

        if (wave % 3 === 0) {
            e.x = e.baseX + Math.sin(t*2+e.phase)*85;
        } else if (wave % 3 === 2) {
            e.x = e.baseX + Math.sin(t*3+e.phase)*30;
        }

        e.fireTimer -= dt;

        if (e.fireTimer <= 0 && e.y > 0 && e.y < H-100) {
            eggShoot(e.x,e.y);
            e.fireTimer = rand(1.3,3);
        }

        if (e.y > H+30) {
            enemies.splice(i,1);
            continue;
        }

        if (Math.hypot(player.x-e.x,player.y-e.y) < 27) {
            damagePlayer();
        }
    }

    // JEFE

    if (boss) {
        boss.timer += dt;
        boss.phase += dt;

        boss.x = W/2 + Math.sin(boss.phase*1.3)*280;
        boss.y = 100 + Math.sin(boss.phase*2)*30;

        if (boss.timer > .75) {
            boss.timer = 0;

            for (let a=-2;a<=2;a++) {
                eggShoot(boss.x,boss.y+35,a*.22);
            }

            if (Math.floor(boss.phase)%4===0) {
                eggShoot(boss.x, boss.y+30,
                    (player.x-boss.x)/300);
            }
        }
    }

    // BALAS

    for (let i=bullets.length-1;i>=0;i--) {
        const b = bullets[i];

        b.x += b.vx*dt;
        b.y += b.vy*dt;

        if (b.y < -20 || b.x < -20 || b.x > W+20) {
            bullets.splice(i,1);
            continue;
        }

        let hit = false;

        for (let j=enemies.length-1;j>=0;j--) {
            const e = enemies[j];

            if (Math.hypot(b.x-e.x,b.y-e.y) < e.radius+6) {
                e.health -= b.damage;
                hit = true;

                if (e.health <= 0) {
                    explode(e.x,e.y);
                    dropItem(e.x,e.y);
                    score += 100;
                    enemies.splice(j,1);
                }

                break;
            }
        }

        if (!hit && boss &&
            Math.hypot(b.x-boss.x,b.y-boss.y) < 60) {
            boss.hp -= b.damage;
            hit = true;

            if (boss.hp <= 0) defeatBoss();
        }

        if (hit) bullets.splice(i,1);
    }

    // HUEVOS

    for (let i=eggs.length-1;i>=0;i--) {
        const e = eggs[i];

        e.x += e.vx*dt;
        e.y += e.vy*dt;

        if (Math.hypot(player.x-e.x,player.y-e.y) < 23) {
            damagePlayer();
            eggs.splice(i,1);
            continue;
        }

        if (e.y >= H-8) {
            friedEggs.push({x:e.x,y:H-10});
            eggs.splice(i,1);
        }
    }

    // RECOMPENSAS

    for (let i=drops.length-1;i>=0;i--) {
        const d = drops[i];

        d.y += d.vy*dt;

        if (Math.hypot(player.x-d.x,player.y-d.y) < 30) {
            collectDrop(d);
            drops.splice(i,1);
        } else if (d.y > H+20) {
            drops.splice(i,1);
        }
    }

    // OLEADAS

    if (!boss && enemies.length===0 && !gameOver) {
        wave++;
        spawnWave();
    }

    updateHUD();
}

// DIBUJO GENERAL

function drawBackground() {
    ctx.fillStyle = "#080d20";
    ctx.fillRect(0,0,W,H);

    for (const s of stars) {
        ctx.fillStyle = `rgba(180,210,255,${.4+s.size/4})`;
        ctx.fillRect(s.x,s.y,s.size,s.size);
    }

    ctx.fillStyle = "rgba(70,80,170,.05)";
    ctx.beginPath();
    ctx.arc(160,190,140,0,Math.PI*2);
    ctx.fill();

    ctx.beginPath();
    ctx.arc(720,400,190,0,Math.PI*2);
    ctx.fill();
}

function draw() {
    drawBackground();

    // Huevos fritos
    for (const e of friedEggs) drawFriedEgg(e);

    // Balas
    for (const b of bullets) {
        ctx.fillStyle = "#5df5ff";
        ctx.shadowBlur = 12;
        ctx.shadowColor = "#00dfff";

        ctx.fillRect(b.x-b.width/2,b.y, b.width,18);

        ctx.shadowBlur = 0;
    }

    // Huevos
    for (const e of eggs) drawEgg(e);

    // Gallinas
    for (const e of enemies) drawChicken(e.x,e.y);

    // Jefe
    drawBoss();

    // Recompensas
    for (const d of drops) drawDrop(d);

    // Nave
    drawPlayer();

    // Explosiones
    drawExplosions(0);

    if (overheated && !gameOver) {
        ctx.fillStyle = "#ff6666";
        ctx.font = "bold 19px Arial";
        ctx.textAlign = "center";
        ctx.fillText("¡ARMA SOBRECALENTADA!",W/2,H-20);
    }

    if (gameOver) {
        ctx.fillStyle = "rgba(0,0,0,.75)";
        ctx.fillRect(0,0,W,H);

        ctx.fillStyle = "#ff6565";
        ctx.textAlign = "center";
        ctx.font = "bold 48px Arial";
        ctx.fillText("GAME OVER",W/2,H/2-35);

        ctx.fillStyle = "white";
        ctx.font = "22px Arial";
        ctx.fillText("Puntuación: "+score,W/2,H/2+10);
        ctx.fillText("Oleada alcanzada: "+wave,W/2,H/2+45);

        ctx.font = "16px Arial";
        ctx.fillText("Presiona ENTER para reiniciar",W/2,H/2+90);
    }
}

// BUCLE PRINCIPAL

function loop(now) {
    const dt = Math.min((now-lastTime)/1000,.04);
    lastTime = now;

    update(dt);
    draw();

    animationId = requestAnimationFrame(loop);
}

// CONTROLES

window.addEventListener("keydown",e => {
    const k = e.key.length===1 ? e.key.toLowerCase() : e.key;
    keys[k] = true;

    if (["ArrowUp","ArrowDown","ArrowLeft","ArrowRight"," "].includes(e.key)) {
        e.preventDefault();
    }

    if (k==="m" && !e.repeat) nuclearMissile();

    if (k==="Enter" && gameOver) restartGame();
});

window.addEventListener("keyup",e => {
    const k = e.key.length===1 ? e.key.toLowerCase() : e.key;
    keys[k] = false;
});

canvas.addEventListener("mousemove",e => {
    const r = canvas.getBoundingClientRect();

    mouse.x = (e.clientX-r.left)*W/r.width;
    mouse.y = (e.clientY-r.top)*H/r.height;
});

canvas.addEventListener("mousedown",e => {
    if (e.button===0) mouse.down = true;
    if (e.button===2) nuclearMissile();
});

window.addEventListener("mouseup",e => {
    if (e.button===0) mouse.down = false;
});

canvas.addEventListener("contextmenu",e => e.preventDefault());

canvas.addEventListener("touchstart",e => {
    e.preventDefault();
    const t = e.touches[0];
    const r = canvas.getBoundingClientRect();

    mouse.x = (t.clientX-r.left)*W/r.width;
    mouse.y = (t.clientY-r.top)*H/r.height;
    mouse.down = true;
},{passive:false});

canvas.addEventListener("touchmove",e => {
    e.preventDefault();
    const t = e.touches[0];
    const r = canvas.getBoundingClientRect();

    mouse.x = (t.clientX-r.left)*W/r.width;
    mouse.y = (t.clientY-r.top)*H/r.height;
},{passive:false});

canvas.addEventListener("touchend",() => {
    mouse.down = false;
});

// INICIAR
restartGame();

</script>
</body>
</html>

```
