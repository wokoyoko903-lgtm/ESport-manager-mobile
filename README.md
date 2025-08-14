# ESport-manager-mobile<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Esport Manager LoL - Mobile 1.3</title>
<style>
body { font-family: Arial, sans-serif; background-color: #121212; color: #eee; margin:0; padding-bottom:60px; }
#team-display { position: fixed; top:10px; left:10px; background: #1f1f1f; padding:10px 15px; border-radius:10px; font-weight:bold; z-index:100; font-size:16px; }
#menu { display:flex; flex-wrap:wrap; gap:8px; background:#1b1b1b; padding:10px; position:fixed; bottom:0; left:0; width:100%; overflow-x:auto; }
#menu button { padding:12px 18px; background:#333; color:#eee; border:none; cursor:pointer; border-radius:5px; font-size:14px; }
#menu button:hover { background:#555; }
#overlay { display:none; position:fixed; top:0; left:0; width:100%; height:100%; background:rgba(0,0,0,0.7); z-index:500; }
#panel { display:none; position:fixed; top:50%; left:50%; transform:translate(-50%,-50%); background:#222; padding:20px; border-radius:10px; border:2px solid #555; z-index:1000; width:90%; max-width:320px; }
#panel input[type=text] { padding:8px; width:100%; margin-bottom:10px; font-size:16px; }
#content { padding:20px 10px 80px 10px; }
.player { margin-bottom:8px; font-size:14px; }
#map { width:100%; height:250px; background:#1a1a1a; border:2px solid #555; position:relative; margin-top:20px; }
.champ { width:25px; height:25px; border-radius:50%; position:absolute; text-align:center; font-size:14px; line-height:25px; font-weight:bold; }
</style>
</head>
<body>

<div id="team-display">Aucune équipe</div>

<div id="content">
  <div id="mercatoPage" style="display:none;"></div>
  <div id="trainPage" style="display:none;"></div>
  <div id="matchPage" style="display:none;"></div>
  <div id="profilePage" style="display:none;"></div>
</div>

<div id="overlay"></div>

<div id="panel">
  <h3>Créer votre équipe</h3>
  <input type="text" id="teamName" placeholder="Nom de l'équipe">
  <div style="display:flex; flex-wrap:wrap; gap:5px; margin-bottom:10px;">
    <label><input type="radio" name="logo" value="🐉"> 🐉</label>
    <label><input type="radio" name="logo" value="🦁"> 🦁</label>
    <label><input type="radio" name="logo" value="🦅"> 🦅</label>
    <label><input type="radio" name="logo" value="🐺"> 🐺</label>
    <label><input type="radio" name="logo" value="🐱"> 🐱</label>
    <label><input type="radio" name="logo" value="🐯"> 🐯</label>
  </div>
  <button id="btnPanelCreate">Créer</button>
</div>

<div id="menu">
  <button id="btnCreate">Créer / Personnaliser équipe</button>
  <button id="btnMercato">Mercato</button>
  <button id="btnTrain">Entraînement</button>
  <button id="btnMatch">Match Classé</button>
  <button id="btnProfile">Profil</button>
</div>

<script>
let team = {name:"", logo:"", players:[], LP:0, rank:"Iron IV"};
let playersDB = [
  {name:"MidStar", role:"Mid", stats:{KDA:50, GPM:50, WPM:50}, price:500},
  {name:"TopKing", role:"Top", stats:{KDA:55, GPM:45, WPM:60}, price:550},
  {name:"BotAce", role:"Bot", stats:{KDA:60, GPM:55, WPM:40}, price:600},
  {name:"JungleGod", role:"Jungle", stats:{KDA:65, GPM:60, WPM:50}, price:650},
  {name:"SupportStar", role:"Support", stats:{KDA:40, GPM:35, WPM:70}, price:400},
];

const pages = {
  mercatoPage: document.getElementById("mercatoPage"),
  trainPage: document.getElementById("trainPage"),
  matchPage: document.getElementById("matchPage"),
  profilePage: document.getElementById("profilePage")
};
const overlay = document.getElementById("overlay");
const panel = document.getElementById("panel");
const teamDisplay = document.getElementById("team-display");

function showPage(pageId){ Object.values(pages).forEach(p=>p.style.display="none"); pages[pageId].style.display="block"; }
function updateTeamDisplay(){ teamDisplay.innerText = team.logo + " " + team.name + " | " + team.rank + " " + team.LP + " LP"; }

function initMercato(){
  let html = "<h3>Mercato</h3>";
  playersDB.forEach((p,i)=>{ html += `<div class='player'>${p.name} [${p.role}] Stats: KDA ${p.stats.KDA}, GPM ${p.stats.GPM}, WPM ${p.stats.WPM} - Prix: ${p.price} <button onclick='buyPlayer(${i})'>Acheter</button></div>`; });
  pages.mercatoPage.innerHTML = html;
}
function buyPlayer(index){ const p=playersDB[index]; if(!team.players.includes(p)){ team.players.push(p); alert(p.name+" ajouté à votre équipe !"); initTrain(); initProfile(); } else alert("Joueur déjà dans l'équipe"); }

function initTrain(){
  let html = "<h3>Entraînement</h3>";
  team.players.forEach((p,i)=>{ html += `<div class='player'>${p.name} [${p.role}] Stats: KDA ${p.stats.KDA}, GPM ${p.stats.GPM}, WPM ${p.stats.WPM} <button onclick='trainPlayer(${i})'>Entraîner</button></div>`; });
  pages.trainPage.innerHTML = html;
}
function trainPlayer(index){ const p = team.players[index]; p.stats.KDA+=5; p.stats.GPM+=5; p.stats.WPM+=5; alert(p.name+" entraîné ! Stats augmentées définitivement."); initTrain(); initProfile(); }

function initProfile(){
  let html="<h3>Profil de l'équipe</h3>"; team.players.forEach(p=>{ html+=`<div class='player'>${p.name} [${p.role}] Stats: KDA ${p.stats.KDA}, GPM ${p.stats.GPM}, WPM ${p.stats.WPM}</div>`; }); pages.profilePage.innerHTML=html;
}

function startMatch(){
  showPage("matchPage"); pages.matchPage.innerHTML="<h3>Match Classé</h3><div id='map'></div>";
  const map=document.getElementById("map"); map.innerHTML="";
  team.players.forEach((p,i)=>{ const div=document.createElement("div"); div.className="champ"; div.style.backgroundColor="cyan"; div.style.left=(10+i*40)+"px"; div.style.top=(30+i*25)+"px"; div.innerText=p.name[0]; map.appendChild(div); });
  playersDB.forEach((p,i)=>{ const div=document.createElement("div"); div.className="champ"; div.style.backgroundColor="red"; div.style.left=(map.offsetWidth-30-i*40)+"px"; div.style.top=(30+i*25)+"px"; div.innerText=p.name[0]; map.appendChild(div); });
  let t=0; const interval=setInterval(()=>{ map.childNodes.forEach((div,i)=>{ div.style.left=parseInt(div.style.left)+(i<team.players.length?2:-2)+"px"; }); t++; if(t>30){ clearInterval(interval); finishMatch(); } },500);
}
function finishMatch(){ alert("Match terminé ! LP et gains simulés."); team.LP+=25; updateTeamDisplay(); }

function bindMobileButton(id, callback){ const btn=document.getElementById(id); if(btn){ btn.addEventListener("click",callback); btn.addEventListener("touchstart",callback); } }

bindMobileButton("btnCreate", ()=>{ overlay.style.display="block"; panel.style.display="block"; });
bindMobileButton("btnPanelCreate", ()=>{ const name=document.getElementById("teamName").value; const logo=document.querySelector('input[name="logo"]:checked'); if(!name||!logo){ alert("Nom et logo obligatoires"); return; } team.name=name; team.logo=logo.value; updateTeamDisplay(); overlay.style.display="none"; panel.style.display="none"; initMercato(); initTrain(); initProfile(); });
bindMobileButton("btnMercato", ()=>showPage("mercatoPage"));
bindMobileButton("btnTrain", ()=>showPage("trainPage"));
bindMobileButton("btnProfile", ()=>showPage("profilePage"));
bindMobileButton("btnMatch", ()=>startMatch());
</script>

</body>
</html>
