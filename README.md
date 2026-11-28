<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Пакман 2.0</title>
<style>
  body { margin:0; background:#0a0a0a; display:flex; flex-direction:column;
         align-items:center; justify-content:center; height:100vh; color:#fff;
         font-family: 'Courier New', monospace; touch-action:none; }
  canvas { border:2px solid #2121de; box-shadow: 0 0 20px #2121de; }
  #score { margin:10px; font-size:20px; font-weight:bold; color:#ffcc00; }
  #btns { display:grid; grid-template-columns:repeat(3,60px); gap:8px; margin-top:15px; }
  #btns button { height:60px; font-size:24px; background:#111; color:#fff;
                 border:2px solid #2121de; border-radius:10px; cursor:pointer; }
  #btns button:active { background:#2121de; color:#000; }
</style>
</head>
<body>
<div id="score">СЧЁТ: 0</div>
<canvas id="c" width="380" height="380"></canvas>
<div id="btns">
  <span></span><button data-d="up">▲</button><span></span>
  <button data-d="left">◀</button><button data-d="down">▼</button><button data-d="right">▶</button>
</div>
<script>
const c = document.getElementById('c'), ctx = c.getContext('2d');
const T = 19;
const MAP = [
"###################",
"#........#........#",
"#.##.###.#.###.##.#",
"#o##.###.#.###.##o#",
"#.................#",
"#.##.#.#####.#.##.#",
"#....#...#...#....#",
"####.### # ###.####",
"   #.#       #.#   ",
"####.# ##-## #.####",
"    .  #   #  .    ",
"####.# ##### #.####",
"   #.#       #.#   ",
"####.# ##### #.####",
"#........#........#",
"#.##.###.#.###.##.#",
"#o.#.....P.....#.o#",
"##.#.#.#####.#.#.##",
"#....#...#...#....#",
"#.######.#.######.#",
"#.................#",
"###################"
];
const ROWS = MAP.length, COLS = MAP[0].length;
let score = 0, gameOver = false;
let pac = { x:1, y:16, dx:0, dy:0, nextDx:0, nextDy:0, mouth: 0, mouthDir: 1 };
const ghosts = [
  { x:9, y:9, color:'#ff0000', state:'chase', timer:0, homeX:9, homeY:9 },
  { x:10, y:9, color:'#ffb8ff', state:'chase', timer:0, homeX:10, homeY:9 },
  { x:9, y:9, color:'#00ffff', state:'chase', timer:0, homeX:9, homeY:9 },
];
const dots = new Set();
let frightenedTimer = 0;

for (let y=0;y<ROWS;y++) for (let x=0;x<COLS;x++) {
  if (MAP[y][x]==='.'||MAP[y][x]==='o') dots.add(x+','+y);
}

function isWall(x,y) {
  if (y<0||y>=ROWS||x<0||x>=COLS) return true;
  return MAP[y][x]==='#';
}

// АЛГОРИТМ A* (A-star) для поиска пути
function findPath(startX, startY, targetX, targetY) {
  const open = [{x:startX, y:startY, g:0, h:Math.abs(startX-targetX)+Math.abs(startY-targetY), parent:null}];
  const closed = new Set();
  
  while(open.length > 0) {
    open.sort((a,b) => (a.g+a.h) - (b.g+b.h));
    const current = open.shift();
    const key = current.x+','+current.y;
    
    if (current.x === targetX && current.y === targetY) {
      let path = [];
      let node = current;
      while(node) { path.push({x:node.x, y:node.y}); node = node.parent; }
      return path.reverse();
    }
    closed.add(key);
    
    const dirs = [[0,1],[0,-1],[1,0],[-1,0]];
    for (const [dx,dy] of dirs) {
      const nx = current.x+dx, ny = current.y+dy;
      if (isWall(nx,ny) || closed.has(nx+','+ny)) continue;
      
      const g = current.g + 1;
      const h = Math.abs(nx-targetX)+Math.abs(ny-targetY);
      const existing = open.find(o => o.x===nx && o.y===ny);
      
      if (!existing) {
        open.push({x:nx, y:ny, g, h, parent:current});
      } else if (g < existing.g) {
        existing.g = g;
        existing.parent = current;
      }
    }
  }
  return null;
}

function setDir(d) {
  if (d==='up'){pac.nextDx=0;pac.nextDy=-1;}
  if (d==='down'){pac.nextDx=0;pac.nextDy=1;}
  if (d==='left'){pac.nextDx=-1;pac.nextDy=0;}
  if (d==='right'){pac.nextDx=1;pac.nextDy=0;}
}
document.querySelectorAll('#btns button').forEach(b=>{
  b.addEventListener('click',()=>setDir(b.dataset.d));
});
let sx=0, sy=0;
c.addEventListener('touchstart',e=>{sx=e.touches[0].clientX;sy=e.touches[0].clientY;});
c.addEventListener('touchend',e=>{
  const dx=e.changedTouches[0].clientX-sx, dy=e.changedTouches[0].clientY-sy;
  if (Math.abs(dx)>Math.abs(dy)) setDir(dx>0?'right':'left');
  else setDir(dy>0?'down':'up');
});
document.addEventListener('keydown',e=>{
  const m={ArrowUp:'up',ArrowDown:'down',ArrowLeft:'left',ArrowRight:'right'};
  if (m[e.key]) { setDir(m[e.key]); e.preventDefault(); }
});
c.addEventListener('click', ()=>{ if(gameOver) location.reload(); });

function movePac(){
  if ((pac.nextDx||pac.nextDy) && !isWall(pac.x+pac.nextDx, pac.y+pac.nextDy)) {
    pac.dx=pac.nextDx; pac.dy=pac.nextDy;
  }
  if ((pac.dx||pac.dy) && !isWall(pac.x+pac.dx, pac.y+pac.dy)) {
    pac.x+=pac.dx; pac.y+=pac.dy;
  }
  // Анимация рта
  pac.mouth += 0.2 * pac.mouthDir;
  if (pac.mouth > 0.5 || pac.mouth < 0) pac.mouthDir *= -1;

  const k=pac.x+','+pac.y;
  if (dots.has(k)) { 
    dots.delete(k); 
    score+=10; 
    if (MAP[pac.y][pac.x] === 'o') {
      frightenedTimer = 150; // Режим испуга
      ghosts.forEach(g => g.state = 'frightened');
    }
  }
}

function moveGhost(g) {
  let path;
  if (g.state === 'frightened') {
    // Бежим в случайную сторону
    const dirs = [[0,1],[0,-1],[1,0],[-1,0]].filter(([dx,dy]) => !isWall(g.x+dx, g.y+dy));
    if (dirs.length > 0) {
      const [dx, dy] = dirs[Math.floor(Math.random()*dirs.length)];
      g.x += dx; g.y += dy;
    }
  } else {
    // Ищем путь к Пакману или к дому (если съели)
    path = findPath(g.x, g.y, pac.x, pac.y);
    if (path && path.length > 1) {
      g.x = path[1].x; g.y = path[1].y;
    }
  }
}

function checkCollision() {
  for (const g of ghosts) {
    if (g.x === pac.x && g.y === pac.y) {
      if (g.state === 'frightened') {
        // Съели призрака!
        score += 200;
        g.x = g.homeX; g.y = g.homeY; g.state = 'chase';
      } else {
        gameOver = true;
      }
    }
  }
}

function draw() {
  ctx.fillStyle='#000'; ctx.fillRect(0,0,c.width,c.height);
  
  // Стены
  for (let y=0;y<ROWS;y++) for (let x=0;x<COLS;x++) {
    if (MAP[y][x]==='#') { 
      ctx.fillStyle='#1a1a9e'; 
      ctx.fillRect(x*T+1,y*T+1,T-2,T-2); 
    }
  }
  
  // Точки
  for (const k of dots) {
    const [x,y]=k.split(',').map(Number);
    ctx.fillStyle = MAP[y][x]==='o' ? '#ffcc00' : '#ffb897';
    ctx.beginPath(); 
    ctx.arc(x*T+T/2, y*T+T/2, MAP[y][x]==='o' ? 4 : 2, 0, 7); 
    ctx.fill();
  }

  // Призраки
  for (const g of ghosts) {
    const isFright = g.state === 'frightened';
    // Мигание в конце испуга
    const flash = isFright && frightenedTimer < 30 && Math.floor(frightenedTimer/5)%2===0;
    
    ctx.fillStyle = isFright ? (flash ? '#fff' : '#2121de') : g.color;
    
    // Тело призрака
    ctx.beginPath(); 
    ctx.arc(g.x*T+T/2, g.y*T+T/2-2, T/2-2, Math.PI, 0); 
    ctx.fill();
    
    // Волнистый низ
    ctx.beginPath();
    ctx.moveTo(g.x*T+2, g.y*T+T/2-2);
    for(let i=0; i<3; i++) {
      ctx.lineTo(g.x*T+2 + i*5, g.y*T+T-2);
      ctx.lineTo(g.x*T+4.5 + i*5, g.y*T+T/2-2);
    }
    ctx.fill();

    // Глаза
    if (isFright) {
      ctx.fillStyle='#fff';
      ctx.fillRect(g.x*T+6, g.y*T+7, 2, 2);
      ctx.fillRect(g.x*T+11, g.y*T+7, 2, 2);
    } else {
      ctx.fillStyle='#fff';
      ctx.beginPath(); ctx.arc(g.x*T+T/2-3, g.y*T+T/2-3, 3, 0, 7); ctx.fill();
      ctx.beginPath(); ctx.arc(g.x*T+T/2+3, g.y*T+T/2-3, 3, 0, 7); ctx.fill();
      ctx.fillStyle='#000';
      ctx.beginPath(); ctx.arc(g.x*T+T/2-3, g.y*T+T/2-2, 1.5, 0, 7); ctx.fill();
      ctx.beginPath(); ctx.arc(g.x*T+T/2+3, g.y*T+T/2-2, 1.5, 0, 7); ctx.fill();
    }
  }

  // Пакман
  ctx.fillStyle='#ffcc00';
  let a = 0;
  if (pac.dx === 1) a = 0;
  else if (pac.dx === -1) a = Math.PI;
  else if (pac.dy === 1) a = Math.PI/2;
  else if (pac.dy === -1) a = -Math.PI/2;
  
  const mouthAngle = pac.mouth * 0.5;
  ctx.beginPath();
  ctx.moveTo(pac.x*T+T/2, pac.y*T+T/2);
  ctx.arc(pac.x*T+T/2, pac.y*T+T/2, T/2-1, a+mouthAngle, a+Math.PI*2-mouthAngle);
  ctx.lineTo(pac.x*T+T/2, pac.y*T+T/2);
  ctx.fill();

  // Экран Game Over
  if (gameOver) {
    ctx.fillStyle='rgba(0,0,0,0.85)';
    ctx.fillRect(0, c.height/2 - 50, c.width, 100);
    ctx.fillStyle='#ff0000';
    ctx.font='bold 28px monospace';
    ctx.textAlign='center';
    ctx.fillText('GAME OVER', c.width/2, c.height/2);
    ctx.fillStyle='#fff';
    ctx.font='14px monospace';
    ctx.fillText('Нажми на экран для рестарта', c.width/2, c.height/2 + 30);
  }
}

let tick = 0;
function loop() {
  if (!gameOver) {
    if (frightenedTimer > 0) {
      frightenedTimer--;
      if (frightenedTimer === 0) {
        ghosts.forEach(g => g.state = 'chase');
      }
    }

    tick++;
    if (tick % 10 === 0) movePac();
    if (tick % 16 === 0) {
      ghosts.forEach(moveGhost);
      checkCollision();
    }
    if (dots.size === 0) {
      gameOver = true;
      setTimeout(()=>alert('ПОБЕДА! Ты собрал всё! Учитель в шоке!'), 100);
    }
  }
  
  draw();
  document.getElementById('score').textContent = 'СЧЁТ: ' + score + (frightenedTimer > 0 ? ' [БОНУС x2]' : '');
  requestAnimationFrame(loop);
}
loop();
</script>
</body>
</html>
