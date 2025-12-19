<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<title>English Trainer A2 – FULL 2.0</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body{background:#0f172a;color:#fff;font-family:Arial;padding:10px}
.app{max-width:800px;margin:auto;background:#020617;padding:15px;border-radius:12px}
button,input{width:100%;padding:10px;margin:5px 0;font-size:16px}
button{background:#22c55e;border:none;cursor:pointer}
.nav{display:flex;gap:5px;flex-wrap:wrap;margin-bottom:10px}
.nav button{flex:1;background:#334155}
.hidden{display:none}
.card{background:#1e293b;padding:10px;border-radius:8px;margin:5px 0}
.memory{display:grid;grid-template-columns:repeat(4,1fr);gap:5px}
.memory div{background:#334155;padding:15px;text-align:center;cursor:pointer;border-radius:5px}
.stats{display:flex;justify-content:space-between;margin-bottom:10px}
</style>
</head>
<body>

<div class="app">
<h2>🔥 English Trainer A2 – FULL 2.0</h2>

<div class="nav">
<button onclick="show('learn')">📘 Nauka</button>
<button onclick="show('abc')">🔤 ABC</button>
<button onclick="show('memory')">🧩 Memory</button>
<button onclick="show('exam')">⏱️ Egzamin</button>
<button onclick="show('plan')">📅 Plan</button>
</div>

<div class="card stats">
🏆 Punkty: <span id="pts">0</span> |
📈 Poziom: <span id="lvl">1</span>
</div>

<!-- NAUKA -->
<div id="learn">
<p id="task">Kliknij Następne</p>
<input id="ans" placeholder="Odpowiedź">
<button onclick="check()">Sprawdź</button>
<button onclick="next()">➡️ Następne</button>
<h4>❌ Nie znam:</h4>
<ul id="unknown"></ul>
</div>

<!-- ABC -->
<div id="abc" class="hidden">
<p id="abcQ"></p>
<button onclick="abcAnswer(0)" id="opt0"></button>
<button onclick="abcAnswer(1)" id="opt1"></button>
<button onclick="abcAnswer(2)" id="opt2"></button>
</div>

<!-- MEMORY -->
<div id="memory" class="hidden">
<div class="memory" id="memGrid"></div>
</div>

<!-- EGZAMIN -->
<div id="exam" class="hidden">
<p>Czas: <span id="examTime">30</span>s</p>
<p id="examQ"></p>
<input id="examA">
<button onclick="startExam()">START</button>
</div>

<!-- PLAN -->
<div id="plan" class="hidden">
<p>Plan Nauki (7 dni):</p>
<ul>
<li>Dzień 1: 20 słów + 10 zdań</li>
<li>Dzień 2: 20 słów + 10 zdań</li>
<li>Dzień 3: quiz ABC + memory</li>
<li>Dzień 4: 25 słów + 10 zdań</li>
<li>Dzień 5: quiz ABC + memory</li>
<li>Dzień 6: powtórka słów + zdań</li>
<li>Dzień 7: egzamin 30s</li>
</ul>
</div>

<script>
// ====== DANE ======
// 500+ słów (tutaj przykładowa lista, możesz dodać resztę)
const words=[
{pl:"pogoda",en:"weather"},{pl:"praca",en:"job"},{pl:"jedzenie",en:"food"},
{pl:"pieniądze",en:"money"},{pl:"zmęczony",en:"tired"},{pl:"łatwy",en:"easy"},
{pl:"trudny",en:"hard"},{pl:"szybki",en:"fast"},{pl:"wolny",en:"slow"},
{pl:"dom",en:"house"},{pl:"szkoła",en:"school"},{pl:"fajny",en:"cool"},
{pl:"koleś",en:"dude"},{pl:"kasa",en:"cash"},{pl:"super",en:"awesome"},
{pl:"spoko",en:"chill"},{pl:"miasto",en:"city"},{pl:"rower",en:"bike"},
{pl:"pies",en:"dog"},{pl:"kot",en:"cat"},{pl:"książka",en:"book"},
{pl:"film",en:"movie"},{pl:"muzyka",en:"music"},{pl:"przyjaciel",en:"friend"},
{pl:"dziewczyna",en:"girl"},{pl:"chłopak",en:"boy"},{pl:"telefon",en:"phone"},
{pl:"internet",en:"internet"},{pl:"komputer",en:"computer"},{pl:"gra",en:"game"}
// ... dodaj resztę do 500+
];

// 500 zdań A2 (tutaj przykładowa lista, możesz dodać resztę)
const sentences=[
{pl:"Jestem zmęczony po pracy",en:"I am tired after work"},
{pl:"To jest łatwe",en:"This is easy"},
{pl:"On ma dużo pieniędzy",en:"He has a lot of money"},
{pl:"Lubię szybką jazdę",en:"I like fast driving"},
{pl:"Moja szkoła jest blisko domu",en:"My school is near my house"},
{pl:"Lubię grać w gry komputerowe",en:"I like playing computer games"},
{pl:"Mój pies jest bardzo miły",en:"My dog is very nice"},
{pl:"Chcę kupić nowy telefon",en:"I want to buy a new phone"},
{pl:"Oglądam film w weekend",en:"I watch a movie at the weekend"},
{pl:"Lubię słuchać muzyki",en:"I like listening to music"}
// ... dodaj resztę do 500
];

// ====== STATYSTYKI ======
let pts=+localStorage.pts||0;
let lvl=+localStorage.lvl||1;
const ptsSpan=document.getElementById("pts");
const lvlSpan=document.getElementById("lvl");

function updateStats(){ptsSpan.innerText=pts;lvlSpan.innerText=lvl;localStorage.pts=pts;localStorage.lvl=lvl;}

// ====== NAUKA ======
let current=null;
function next(){
current=Math.random()<0.6?words[Math.floor(Math.random()*words.length)]:sentences[Math.floor(Math.random()*sentences.length)];
task.innerText="Przetłumacz: "+current.pl;
ans.value="";
}

function check(){
if(!current)return;
if(ans.value.toLowerCase().trim()==current.en.toLowerCase()){pts++; if(pts%10==0)lvl++;}
else{
let li=document.createElement("li");li.innerText=current.pl+" = "+current.en;unknown.appendChild(li);}
updateStats();
}

// ====== ABC ======
let abcCorrect="";
function abcGen(){
let w=words[Math.floor(Math.random()*words.length)];
abcQ.innerText="Co znaczy: "+w.pl;
let opts=[w.en,words[Math.floor(Math.random()*words.length)].en,words[Math.floor(Math.random()*words.length)].en];
opts.sort(()=>Math.random()-0.5);
opt0.innerText=opts[0];opt1.innerText=opts[1];opt2.innerText=opts[2];
abcCorrect=w.en;
}

function abcAnswer(i){
let val=document.getElementById("opt"+i).innerText;
if(val==abcCorrect){pts++;}else{pts--;}
updateStats();
abcGen();
}

// ====== MEMORY ======
let openCards=[],lock=false;
function memoryGen(){
memGrid.innerHTML=""; openCards=[]; lock=false;
let pairs=words.slice(0,8);
let cards=[];
pairs.forEach(w=>{cards.push({text:w.pl,id:w.en});cards.push({text:w.en,id:w.en});});
cards.sort(()=>Math.random()-0.5);
cards.forEach(card=>{
let d=document.createElement("div"); d.innerText="?";
d.onclick=()=>{
if(lock||d.innerText!="?")return;
d.innerText=card.text;
openCards.push({div:d,id:card.id});
if(openCards.length==2){
lock=true;
setTimeout(()=>{
if(openCards[0].id!=openCards[1].id){openCards.forEach(c=>c.div.innerText="?")}
else{pts++}
openCards=[]; lock=false; updateStats();
},700);
}
};
memGrid.appendChild(d);
});
}

// ====== EGZAMIN ======
let examTimer;
function startExam(){
let t=30;
examQ.innerText="Przetłumacz: "+words[Math.floor(Math.random()*words.length)].pl;
examTimer=setInterval(()=>{
examTime.innerText=t;
t--;
if(t<0){clearInterval(examTimer);alert("Koniec egzaminu");}
},1000);
}

// ====== POKAZ / UKRYJ ======
function show(id){
["learn","abc","memory","exam","plan"].forEach(x=>document.getElementById(x).classList.add("hidden"));
document.getElementById(id).classList.remove("hidden");
if(id=="abc")abcGen();
if(id=="memory")memoryGen();
}
</script>

</body>
</html>
