<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For You 🌙</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display&family=Patrick+Hand&display=swap" rel="stylesheet">

<style>
body{margin:0;overflow:hidden;background:#0b0b17;font-family:'Playfair Display',serif;}

.galaxy{
position:fixed;width:200%;height:200%;top:-50%;left:-50%;
background:
radial-gradient(circle at 30% 30%, rgba(255,255,255,0.15), transparent 60%),
radial-gradient(circle at 70% 60%, rgba(138,43,226,0.2), transparent 70%),
radial-gradient(circle at 50% 80%, rgba(255,105,180,0.15), transparent 70%);
animation:moveGalaxy 80s linear infinite;z-index:-2;}

@keyframes moveGalaxy{from{transform:translate(0,0);}to{transform:translate(80px,60px);}}

.star{position:absolute;color:white;animation:twinkle 3s infinite;}
@keyframes twinkle{0%,100%{opacity:0.2;}50%{opacity:1;}}

.book{
width:340px;height:480px;position:absolute;
top:50%;left:50%;transform:translate(-50%,-50%);
perspective:2000px;}

.page{
width:100%;height:100%;position:absolute;
background:rgba(20,20,35,0.95);
backdrop-filter:blur(12px);
border-radius:15px;
box-shadow:0 0 40px rgba(255,255,255,0.05);
transform-origin:left;
transition:transform 1s ease;
padding:25px;color:#f1f1f1;}

#page1{z-index:3;}
#page2{z-index:2;}
#page3{z-index:1;}

.flipped{transform:rotateY(-180deg);}

h1,h2{text-align:center;text-shadow:0 0 15px rgba(255,255,255,0.3);}
p{text-align:center;font-family:'Patrick Hand',cursive;font-size:18px;}

button{
display:block;margin:20px auto;padding:10px 20px;
border:none;border-radius:20px;
background:linear-gradient(135deg,#6a5acd,#ff77aa);
color:white;cursor:pointer;
font-family:'Patrick Hand',cursive;
box-shadow:0 0 20px rgba(255,105,180,0.5);}

.cat{position:absolute;font-size:28px;cursor:pointer;}

#message{white-space:pre-line;font-family:'Patrick Hand',cursive;line-height:1.6;}

.heart{position:absolute;color:#ff9ae6;animation:floatUp 6s linear infinite;}
@keyframes floatUp{
0%{transform:translateY(100vh);opacity:0;}
50%{opacity:1;}
100%{transform:translateY(-10vh);opacity:0;}
}
</style>
</head>

<body>

<div class="galaxy"></div>

<audio id="flipSound" src="https://www.soundjay.com/misc/sounds/page-flip-02.mp3"></audio>
<audio id="music" loop>
<source src="https://cdn.pixabay.com/download/audio/2022/10/25/audio_946f0b7c6e.mp3">
</audio>

<div class="book">

<div class="page" id="page1">
<h1>Happy Birthday 🌙</h1>
<p>i made this for you 💌</p>
<button onclick="flipPage(1)">open</button>
</div>

<div class="page" id="page2">
<h2>catch the cats 🐱</h2>
<p id="score">score: 0</p>
<p id="time">time: 10</p>
</div>

<div class="page" id="page3">
<div id="message"></div>
</div>

</div>

<script>
for(let i=0;i<100;i++){
let star=document.createElement("div");
star.className="star";
star.innerHTML="✦";
star.style.left=Math.random()*100+"vw";
star.style.top=Math.random()*100+"vh";
star.style.fontSize=(Math.random()*8+6)+"px";
document.body.appendChild(star);
}

let flip=document.getElementById("flipSound");
let music=document.getElementById("music");

function flipPage(n){
flip.play();

if(n===1){
music.volume=0;
music.play();
let v=0;
let fade=setInterval(()=>{
if(v<0.15){v+=0.01;music.volume=v;}
else clearInterval(fade);
},200);
}

document.getElementById("page"+n).classList.add("flipped");

if(n===1) startGame();
if(n===2) setTimeout(showMessage,800);
}

let score=0,time=10,spawn;

function startGame(){
spawn=setInterval(spawnCat,700);

let timer=setInterval(()=>{
time--;
document.getElementById("time").innerText="time: "+time;

if(time<=0){
clearInterval(timer);
clearInterval(spawn);
flipPage(2);
}
},1000);
}

function spawnCat(){
let cat=document.createElement("div");
cat.className="cat";
cat.innerHTML=["🐱","🐈","🐈‍⬛"][Math.floor(Math.random()*3)];

cat.style.left=Math.random()*260+"px";
cat.style.top=Math.random()*320+"px";

cat.onclick=()=>{
score++;
document.getElementById("score").innerText="score: "+score;
cat.remove();
};

document.body.appendChild(cat);
setTimeout(()=>cat.remove(),1200);
}

function showMessage(){
let text=`Happy birthday yaa 🎂✨

Semoga hari ini penuh hal-hal baik, dan tahun ini jadi tahun yang lebih indah buat kamu.

Semoga kamu selalu sehat, bahagia, dan semua yang kamu harapkan bisa tercapai 🤍

Maaf ya aku belum sempat menjawab pesan-pesanmu sebelumnya, maaf juga karena belum bisa kasih sesuatu buat kamu.

Pokoknya semoga banyak hal baik selalu datang ke kamu, dan semoga kamu selalu bahagia 🌷`;

let i=0;
function type(){
if(i<text.length){
document.getElementById("message").innerHTML+=text.charAt(i);
i++;
setTimeout(type,25);
}
}
type();
}

setInterval(()=>{
let h=document.createElement("div");
h.className="heart";
h.innerHTML="♡";
h.style.left=Math.random()*100+"vw";
document.body.appendChild(h);
setTimeout(()=>h.remove(),6000);
},400);
</script>

</body>
</html>
