<!DOCTYPE html>
<html lang="kk">
<head>
<meta charset="UTF-8">
<title>Кім миллионер болғысы келеді?</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

<style>
body{margin:0;font-family:Arial;background:black;color:white;overflow:hidden;}
#bg3d{position:fixed;top:0;left:0;z-index:-1;}
.main{display:flex;height:100vh;}
.left{flex:3;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;}
.right{flex:1;background:rgba(0,0,40,0.9);overflow:auto;padding:10px;}
h1{color:gold;text-shadow:0 0 20px gold;}
.question{background:rgba(0,0,80,0.8);padding:20px;border-radius:20px;width:80%;animation:fade 0.5s;}
button{padding:10px;margin:5px;border-radius:20px;border:none;background:#002b5c;color:white;cursor:pointer;transition:0.3s;}
button:hover{background:gold;color:black;transform:scale(1.05);}
.active{background:gold;color:black;}
.safe{color:lightgreen;font-weight:bold;}
.timer{color:gold;font-size:20px;}
.hidden{display:none;}
.qrcode{margin-top:20px;}
@keyframes fade{from{opacity:0;transform:translateY(10px);}to{opacity:1;transform:translateY(0);}}
@media(max-width:768px){.main{flex-direction:column;}.question{width:95%;}}
</style>
</head>
<body>

<canvas id="bg3d"></canvas>

<div class="main">

<div class="left">

<h1>💰 Кім миллионер болғысы келеді?</h1>

<div id="start">
<input id="playerName" placeholder="Ойыншы аты">
<br><br>
<button onclick="startGame()">Ойынды бастау</button>
<button onclick="showAdminLogin()">👨‍🏫 Admin</button>
</div>

<div id="game" class="hidden">
<div class="timer">Уақыт: <span id="time">30</span></div>
<div class="question">
<h2 id="question"></h2>
<div id="answers"></div>
</div>
<button id="btn5050" onclick="use5050()">❌ 50/50</button>
<button id="btnHall" onclick="hallHelp()">👥 Зал көмегі</button>
<div id="qrContainer" class="qrcode hidden"></div>
</div>

<div id="adminLogin" class="hidden">
<h3>Admin кіру</h3>
<input type="password" id="adminPass">
<button onclick="loginAdmin()">Кіру</button>
</div>

<div id="adminPanel" class="hidden">
<h3>📊 Оқушылар нәтижесі</h3>
<button onclick="exportExcel()">Excel</button>
<button onclick="clearResults()">Тазалау</button>
<div id="results"></div>
</div>

</div>

<div class="right" id="moneyScale"></div>
</div>

<script>
// 3D фон
let scene=new THREE.Scene();
let camera=new THREE.PerspectiveCamera(75,window.innerWidth/window.innerHeight,0.1,1000);
let renderer=new THREE.WebGLRenderer({canvas:document.getElementById("bg3d"),alpha:true});
renderer.setSize(window.innerWidth,window.innerHeight);
let geo=new THREE.SphereGeometry(30,32,32);
let mat=new THREE.MeshBasicMaterial({color:0x001f3f,wireframe:true});
let sphere=new THREE.Mesh(geo,mat);
scene.add(sphere);
camera.position.z=40;
function animate(){requestAnimationFrame(animate);sphere.rotation.y+=0.002;renderer.render(scene,camera);}
animate();

// Ойын логикасы
let current=0,correct=0,time=30,timer,player="",safeLevel=0;
let used5050=false,usedHall=false;

const prizes=[10000,20000,30000,50000,100000,150000,200000,300000,400000,500000,600000,700000,800000,900000,1000000];

const questions=[
{q:"1. 1 байтта неше бит бар?",a:["4","8","16","32"],c:1,p:10000},
{q:"2. Компьютердің миы қалай аталады?",a:["Монитор","Процессор","Жедел жад","Қатты диск"],c:1,p:20000},
{q:"3. Ақпараттың ең кіші өлшем бірлігі?",a:["Байт","Бит","Килобайт","Мегабайт"],c:1,p:30000},
{q:"4. RAM жады не үшін қажет?",a:["Мәліметті уақытша сақтау","Мәңгі сақтау","Басып шығару","Интернетке қосылу"],c:0,p:50000},
{q:"5. 1024 байт неге тең?",a:["1 КБ","1 МБ","1 ГБ","1 ТБ"],c:0,p:100000},
{q:"6. Windows дегеніміз не?",a:["Антивирус","Операциялық жүйе","Браузер","Редактор"],c:1,p:150000},
{q:"7. CSS не үшін қолданылады?",a:["Бағдарлама жазу","Сайтты безендіру","Файл сақтау","Желі құру"],c:1,p:200000},
{q:"8. HTML қандай тіл?",a:["Бағдарламалау тілі","Белгілеу тілі","Операциялық жүйе","Мәліметтер қоры"],c:1,p:300000},
{q:"9. Процессордың негізгі қызметі?",a:["Мәліметті өңдеу","Мәлімет сақтау","Дыбыс шығару","Басып шығару"],c:0,p:400000},
{q:"10. Пернетақта қандай құрылғы?",a:["Шығару","Енгізу","Сақтау","Өңдеу"],c:1,p:500000},
{q:"11. Монитор қандай құрылғы?",a:["Енгізу","Шығару","Сақтау","Желі"],c:1,p:600000},
{q:"12. 1 МБ неге тең?",a:["1024 КБ","1000 КБ","512 КБ","2048 КБ"],c:0,p:700000},
{q:"13. Файл кеңейтімі .doc қай бағдарламаға тән?",a:["Excel","Word","Paint","PowerPoint"],c:1,p:800000},
{q:"14. Python дегеніміз не?",a:["Операциялық жүйе","Бағдарламалау тілі","Браузер","Антивирус"],c:1,p:900000},
{q:"15. Интернет қандай желі?",a:["Жергілікті","Аймақтық","Ғаламдық","Жабық"],c:2,p:1000000}
];

// Функциялар
function renderScale(){let scale=document.getElementById("moneyScale");scale.innerHTML="";for(let i=prizes.length-1;i>=0;i--){let div=document.createElement("div");div.innerText=prizes[i]+" ₸";if(i===current) div.classList.add("active");if(prizes[i]==100000||prizes[i]==1000000) div.classList.add("safe");scale.appendChild(div);}}
function startGame(){player=document.getElementById("playerName").value;if(!player) return alert("Атыңызды енгізіңіз");document.getElementById("start").classList.add("hidden");document.getElementById("game").classList.remove("hidden");renderScale();showQuestion();}
function showQuestion(){document.getElementById("qrContainer").classList.add("hidden");if(current>=questions.length){endGame(true);return;}let q=questions[current];document.getElementById("question").innerText=q.q;let ans=document.getElementById("answers");ans.innerHTML="";q.a.forEach((t,i)=>{let b=document.createElement("button");b.innerText=t;b.onclick=()=>checkAnswer(i);b.id="ans"+i;ans.appendChild(b);});renderScale();startTimer();}
function startTimer(){time=30;document.getElementById("time").innerText=time;clearInterval(timer);timer=setInterval(()=>{time--;document.getElementById("time").innerText=time;if(time<=0) endGame(false);},1000);}
function checkAnswer(i){clearInterval(timer);if(i===questions[current].c){correct++;if(prizes[current]>=100000)safeLevel=100000;if(prizes[current]>=1000000)safeLevel=1000000;current++;showQuestion();}else endGame(false);}
function use5050(){if(used5050){alert("50/50 тек бір рет қолданылады");return;}used5050=true;document.getElementById("btn5050").disabled=true;let q=questions[current],removed=0;for(let i=0;i<4;i++){if(i!==q.c && removed<2){document.getElementById("ans"+i).style.display="none";removed++;}}}
function hallHelp(){if(usedHall){alert("Зал көмегі тек бір рет қолданылады");return;}usedHall=true;document.getElementById("btnHall").disabled=true;let percent=60+Math.floor(Math.random()*30);alert("Зал таңдауы: "+percent+"% дұрыс жауап");}
function endGame(win){clearInterval(timer);document.getElementById("question").innerText=win?"🎉 "+player+" МИЛЛИОНЕР!":"❌ Ойын аяқталды!";document.getElementById("answers").innerHTML="";saveResult();generateQRCode();}
function saveResult(){let results=JSON.parse(localStorage.getItem("results")||"[]");results.push({name:player,score:correct,date:new Date().toLocaleString()});localStorage.setItem("results",JSON.stringify(results));}
function generateQRCode(){let container=document.getElementById("qrContainer");container.innerHTML="";container.classList.remove("hidden");new QRCode(container,{text:`Ойыншы: ${player}, Дұрыс жауаптар: ${correct}`,width:200,height:200});}
function exportExcel(){let results=JSON.parse(localStorage.getItem("results")||"[]");let csv="Аты,Ұпай,Күні\n";results.forEach(r=>{csv+=`${r.name},${r.score},${r.date}\n`;});let blob=new Blob([csv],{type:'text/csv'});let link=document.createElement("a");link.href=URL.createObjectURL(blob);link.download="results.csv";link.click();}
function clearResults(){localStorage.removeItem("results");loadResults();}
function showAdminLogin(){document.getElementById("adminLogin").classList.remove("hidden");}
function loginAdmin(){if(document.getElementById("adminPass").value==="6222562"){document.getElementById("adminPanel").classList.remove("hidden");loadResults();}else alert("Қате пароль");}
function loadResults(){let results=JSON.parse(localStorage.getItem("results")||"[]");results.sort((a,b)=>b.score-a.score);let div=document.getElementById("results");div.innerHTML="";results.forEach((r,i)=>{div.innerHTML+=`${i+1}. ${r.name} — ${r.score} (${r.date})<br>`;});}
</script>

</body>
</html>
