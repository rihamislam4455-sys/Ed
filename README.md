<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Eid Love</title>

<link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;600&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Hind Siliguri', sans-serif;}

body{
background: radial-gradient(circle at top, #000, #0a0a0a);
color:#fff;
overflow:hidden;
}

.bg{
position:fixed;
width:100%;
height:100%;
background:radial-gradient(circle, rgba(255,215,0,0.1), transparent);
animation:move 10s infinite alternate;
}

@keyframes move{
from{transform:scale(1);}
to{transform:scale(1.2);}
}

.phone{
width:360px;
height:700px;
margin:20px auto;
border-radius:40px;
background:rgba(255,255,255,0.05);
backdrop-filter: blur(20px);
border:1px solid rgba(255,215,0,0.3);
box-shadow:0 0 50px rgba(255,215,0,0.4);
position:relative;
overflow:hidden;
}

.center{
position:absolute;
top:50%;
left:50%;
transform:translate(-50%,-50%);
text-align:center;
animation:fade 1s;
}

@keyframes fade{
from{opacity:0; transform:translate(-50%,-40%);}
to{opacity:1; transform:translate(-50%,-50%);}
}

.gift{
font-size:90px;
animation:pulse 2s infinite;
}

@keyframes pulse{
50%{transform:scale(1.15);}
}

.btn{
margin-top:20px;
padding:12px 30px;
background:linear-gradient(45deg,gold,#ffd700);
color:#000;
border:none;
border-radius:30px;
font-size:18px;
cursor:pointer;
box-shadow:0 0 20px gold;
transition:0.3s;
}

.btn:hover{box-shadow:0 0 50px gold;}

.section{display:none;}

.glow{
color:gold;
text-shadow:0 0 20px gold, 0 0 40px gold;
}

.heart{
font-size:40px;
animation:beat 1s infinite;
}

@keyframes beat{
50%{transform:scale(1.3);}
}

.spark{
position:absolute;
width:5px;height:5px;
background:gold;
border-radius:50%;
animation:boom 1s linear forwards;
}

@keyframes boom{
to{
transform:translate(var(--x),var(--y));
opacity:0;
}
}

.watermark{
position:absolute;
bottom:10px;
right:10px;
font-size:12px;
opacity:0.6;
}
</style>
</head>

<body>

<div class="bg"></div>

<div class="phone">

<!-- STEP 1 -->
<div id="s1" class="center">
<div class="gift">🎁</div>
<h2>তোমার জন্য একটি ভালোবাসার সারপ্রাইজ 💖</h2>
<button class="btn" onclick="go(2)">খুলে দেখো ❤️</button>
</div>

<!-- STEP 2 -->
<div id="s2" class="center section">
<h2 id="t1"></h2>
<button class="btn" onclick="go(3)">Next 💫</button>
</div>

<!-- STEP 3 -->
<div id="s3" class="center section">
<div class="heart">💖</div>
<h3 id="t2"></h3>
<button class="btn" onclick="go(4)">Last Surprise 🎆</button>
</div>

<!-- STEP 4 -->
<div id="s4" class="center section">
<h1 class="glow">🌙 শুভ ঈদ-উল-ফিতর 🌙</h1>
<h2 id="t3"></h2>
</div>

<div class="watermark">Crafted with ❤️ by Md. Alamin</div>

</div>

<script>

// 👉 Wife name added
let name = "Nisu";

function go(n){
document.querySelectorAll('.center').forEach(x=>x.style.display='none');
document.getElementById('s'+n).style.display='block';

if(n==2){
type(`🌙 ${name}, ঈদের চাঁদ উঠেছে... আর আমার ভালোবাসা শুধু তোমার জন্য 💖`);
}

if(n==3){
document.getElementById("t2").innerHTML =
`${name}, তুমি শুধু আমার wife না...<br>
তুমি আমার সুখ, আমার শান্তি, আমার সব 💕<br>
তোমাকে ছাড়া আমার জীবন অসম্পূর্ণ ❤️`;
}

if(n==4){
document.getElementById("t3").innerHTML =
`${name}, আমি তোমাকে অনেক ভালোবাসি 💖<br>
এই ঈদ আমাদের ভালোবাসা আরও সুন্দর করে তুলুক 🌙`;

fireworks();
}
}

function type(txt){
let i=0;
let el=document.getElementById("t1");
el.innerHTML="";
let inter=setInterval(()=>{
el.innerHTML+=txt[i];
i++;
if(i>=txt.length)clearInterval(inter);
},60);
}

function fireworks(){
setInterval(()=>{
let s=document.createElement("div");
s.className="spark";

let x=Math.random()*300-150;
let y=Math.random()*300-150;

s.style.left="50%";
s.style.top="50%";
s.style.setProperty('--x',x+'px');
s.style.setProperty('--y',y+'px');

document.body.appendChild(s);
setTimeout(()=>s.remove(),1000);

},120);
}

</script>

</body>
</html>
