

<!DOCTYPE html>

<html lang="sq">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1">

<title>UNIK BET</title>

<style>

*{box-sizing:border-box}

body{margin:0;background:#101820;color:white;font-family:Arial}

header{background:#07120f;padding:20px;text-align:center;border-bottom:3px solid #00d58a}

.logo{font-size:30px;font-weight:bold;color:#00e69a}

nav{display:flex;justify-content:center;gap:20px;padding:15px;background:#18252b}

nav a{color:white;text-decoration:none;font-weight:bold}

main{padding:15px;max-width:900px;margin:auto}

h2{color:#00e69a}

.match{background:#1c2b32;padding:17px;margin:12px 0;border-radius:10px}

.teams{font-size:17px;font-weight:bold;margin-bottom:15px}

.odds{display:flex;gap:10px}

.odds button{flex:1;background:#30434b;color:white;border:1px solid #536970;padding:13px 5px;border-radius:7px;font-weight:bold}

.odds button.selected{background:#00bd7c;color:#07120f}

#slip{background:#1c2b32;padding:18px;border-radius:10px;margin-top:25px}

input{padding:12px;width:100%;margin-top:10px;border-radius:7px;border:0}

.green{background:#00d58a;color:#06140e;padding:13px;border:0;border-radius:7px;width:100%;font-weight:bold;margin-top:12px}

footer{text-align:center;padding:25px;color:#91a5a5}

</style>

</head>

<body>

<header>

<div class="logo">UNIK BET</div>

<p>SPORTS • ODDS • LIVE</p>

</header>

<nav>

<a href="#">FUTBOLL</a>

<a href="#">LIVE</a>

<a href="#">REZULTATET</a>

<a href="#slip">BILETA IME</a>

</nav>

<main>

<h2>⚽ NDESHJET</h2>

<div id="matches"></div>

<div id="slip">

<h2>🎫 BILETA IME</h2>

<div id="selections">Zgjidh një ndeshje.</div>

<label>Shuma e simuluar (€)</label>

<input id="stake" type="number" min="0" placeholder="Vendos shumën">

<p>Koeficienti total: <b id="total">1.00</b></p>

<p>Fitimi i mundshëm: <b id="win">0.00 €</b></p>

<button class="green" onclick="clearSlip()">PASTRO BILETËN</button>

<p style="color:#9bb">Version demonstrues – pa baste ose pagesa reale.</p>

</div>

</main>

<footer>UNIK BET © 2026</footer>

<script>

const games=[

{home:"Real Madrid",away:"Barcelona",odds:[2.10,3.40,2.80]},

{home:"Inter",away:"Juventus",odds:[2.00,3.20,3.50]},

{home:"Liverpool",away:"Arsenal",odds:[2.20,3.50,2.90]},

{home:"Bayern Munich",away:"Dortmund",odds:[1.65,4.00,4.50]}

];

let selected=[];

const names=["1","X","2"];

const matches=document.getElementById("matches");

games.forEach((g,i)=>{

let d=document.createElement("div");

d.className="match";

d.innerHTML=`<div class="teams">${g.home} - ${g.away}</div>

<div class="odds">${g.odds.map((o,j)=>`<button onclick="pick(${i},${j},this)">${names[j]}<br>${o.toFixed(2)}</button>`).join("")}</div>`;

matches.appendChild(d);

});

function pick(i,j,el){

document.querySelectorAll(".match")[i].querySelectorAll("button").forEach(b=>b.classList.remove("selected"));

el.classList.add("selected");

selected=selected.filter(x=>x.i!==i);

selected.push({i,j,odd:games[i].odds[j],name:games[i].home+" - "+games[i].away,choice:names[j]});

update();

}

function update(){

document.getElementById("selections").innerHTML=selected.map(x=>`<p>${x.name}: <b>${x.choice}</b> (${x.odd.toFixed(2)})</p>`).join("")||"Zgjidh një ndeshje.";

let total=selected.reduce((a,x)=>a*x.odd,1);

document.getElementById("total").textContent=total.toFixed(2);

calculate();

}

function calculate(){

let total=selected.reduce((a,x)=>a*x.odd,1);

let stake=Number(document.getElementById("stake").value)||0;

document.getElementById("win").textContent=(stake*total).toFixed(2)+" €";

}

document.getElementById("stake").addEventListener("input",calculate);

function clearSlip(){

selected=[];

document.querySelectorAll(".match button").forEach(b=>b.classList.remove("selected"));

update();

}

</script>

</body>

</html>
