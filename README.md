<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Пакман</title>
<style>
  body { margin:0; background:#000; display:flex; flex-direction:column;
         align-items:center; justify-content:center; height:100vh; color:#fff;
         font-family:sans-serif; touch-action:none; }
  canvas { border:2px solid #2121de; }
  #score { margin:8px; font-size:18px; }
  #btns { display:grid; grid-template-columns:repeat(3,60px); gap:6px; margin-top:10px; }
  #btns button { height:60px; font-size:22px; background:#2121de; color:#fff;
                 border:none; border-radius:8px; }
  #btns button:active { background:#ffcc00; color:#000; }
</style>
</head>
<body>
<div id="score">Счёт: 0</div>
<canvas id="c" width="380" height="380"></canvas>
<div id="btns">
  <span></span><button data-d="up">▲</button><span></span>
  <button data-d="left">◀</button><button data-d="down">▼</button><button data-d="right">▶</button>
</div>
<script>
const c = document.getElementById('c'), ctx = c.getContext('2d');
const T = 19; // размер клетки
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
let score = 0;
let gameOver = false;
let pac = { x:1, y:16, dx:0, dy:0, nextDx:0, nextDy:0 };
const ghosts = [
  { x:9, y:9, dx:1, dy:0, color:'#ff0000' },
  { x:10, y:9, dx:-1, dy:0, color:'#ffb8ff' },
  { x:9, y:9, dx:0, dy:1, color:'#00ffff' },
];
const dots = new Set();
for (let y=0;y<ROWS;y++) for (let x=0;x<COLS;x++) {
  if (MAP[y][x]==='.'||MAP[y][x]==='o') dots.add(x+','+y);
}
function isWall(x,y) {
  if (y<0||y>=ROWS||x<0||x>=COLS) return true;
  return MAP[y][x]==='#';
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
// свайпы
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
// перезапуск по клику на экран
c.addEventListener('click', ()=>{ if(gameOver) location.reload(); });

function canMove(o,dx,dy){ return !isWall(o.x+dx,o.y+dy); }
function wrap(o){ o.x=(o.x+COLS)%COLS; o.y=(o.y+ROWS)%ROWS; }
function movePac(){
  if ((pac.nextDx||pac.nextDy) && canMove(pac,pac.nextDx,pac.nextDy)) {
    pac.dx=pac.nextDx; pac.dy=pac.nextDy;
  }
  if ((pac.dx||pac.dy) && !canMove(pac,pac.dx,pac.dy)) { pac.dx=0; pac.dy=0; }
  pac.x+=pac.dx; pac.y+=pac.dy; wrap(pac);
  const k=pac.x+','+pac.y;
  if (dots.has(k)) { dots.delete(k); score+=10; }
}
function moveGhost(g){
  const opts=[];
  const dirs=[[1,0],[-1,0],[0,1],[0,-1]];
  for (const [dx,dy] of dirs) {
    if (!isWall(g.x+dx,g.y+dy)) opts.push([dx,dy]);
  }
  let best=null, bestD=Infinity;
  for (const [dx,dy] of opts) {
    const d=Math.abs(g.x+dx-pac.x)+Math.abs(g.y+dy-pac.y);
    if (d<bestD) { bestD=d; best=[dx,dy]; }
  }
  if (best) { g.dx=best[0]; g.dy=best[1]; }
  g.x+=g.dx; g.y+=g.dy; wrap(g);
}
function checkCollision(){
  for (const g of ghosts) {
    if (g.x === pac.x && g.y === pac.y) {
      gameOver = true;
    }
  }
}
function draw(){
  ctx.fillStyle='#000'; ctx.fillRect(0,0,c.width,c.height);
  // Стены
  for (let y=0;y<ROWS;y++) for (let x=0;x<COLS;x++) {
    if (MAP[y][x]==='#') { ctx.fillStyle='#2121de'; ctx.fillRect(x*T,y*T,T,T); }
  }
  // Точки
  ctx.fillStyle='#ffb897';
  for (const k of dots) {
    const [x,y]=k.split(',').map(Number);
    ctx.beginPath(); ctx.arc(x*T+T/2,y*T+T/2,2,0,7); ctx.fill();
  }
  // Призраки
  for (const g of ghosts) {
    // Тело
    ctx.fillStyle=g.color;
    ctx.beginPath(); ctx.arc(g.x*T+T/2,g.y*T+T/2-2,T/2-2,Math.PI,0); ctx.fill();
    ctx.fillRect(g.x*T+2,g.y*T+T/2-2,T-4,T/2);
    // Глаза (белые)
    ctx.fillStyle='#fff';
    ctx.beginPath(); ctx.arc(g.x*T+T/2-3, g.y*T+T/2-3, 3, 0, 7); ctx.fill();
    ctx.beginPath(); ctx.arc(g.x*T+T/2+3, g.y*T+T/2-3, 3, 0, 7); ctx.fill();
    // Зрачки (черные, смотрят по направлению движения)
    ctx.fillStyle='#000';
    let px = g.dx * 1.5, py = g.dy * 1.5;
    ctx.beginPath(); ctx.arc(g.x*T+T/2-3+px, g.y*T+T/2-3+py, 1.5, 0, 7); ctx.fill();
    ctx.beginPath(); ctx.arc(g.x*T+T/2+3+px, g.y*T+T/2-3+py, 1.5, 0, 7); ctx.fill();
  }
  // Пакман
  ctx.fillStyle='#ffcc00';
  const a=(pac.dx||pac.dy)?Math.atan2(pac.dy,pac.dx):0;
  ctx.beginPath();
  ctx.moveTo(pac.x*T+T/2,pac.y*T+T/2);
  ctx.arc(pac.x*T+T/2,pac.y*T+T/2,T/2-1,a+0.4,a+Math.PI*2-0.4);
  ctx.fill();

  // Экран Game Over
  if (gameOver) {
    ctx.fillStyle='rgba(0,0,0,0.8)';
    ctx.fillRect(0, c.height/2 - 40, c.width, 80);
    ctx.fillStyle='#ff0000';
    ctx.font='bold 30px sans-serif';
    ctx.textAlign='center';
    ctx.fillText('GAME OVER', c.width/2, c.height/2);
    ctx.fillStyle='#fff';
    ctx.font='16px sans-serif';
    ctx.fillText('Нажми на экран, чтобы начать заново', c.width/2, c.height/2 + 25);
  }
}
let tick=0;
function loop(){
  if (!gameOver) {
    tick++;
    // Движение Пакмана: каждый 10-й кадр (медленнее)
    if (tick % 10 === 0) movePac();
    // Движение призраков: каждый 16-й кадр (еще медленнее)
    if (tick % 16 === 0) {
      ghosts.forEach(moveGhost);
      checkCollision(); // Проверка на смерть
    }
    // Проверка на победу
    if (dots.size === 0 && !gameOver) {
      gameOver = true;
      setTimeout(()=>alert('ПОБЕДА! Ты собрал все точки!'), 100);
    }
  }
  
  draw();
  document.getElementById('score').textContent='Счёт: '+score;
  requestAnimationFrame(loop);
}
loop();
</script>
</body>
</html>
