<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Le Mystère des Remèdes Impossibles</title>
<style>
body { font-family: Arial, sans-serif; background: #f7f7f7; margin:0; padding:0;}
.container { max-width:700px; margin:auto; background:white; padding:20px; border-radius:10px; margin-top:20px; box-shadow:0 0 10px rgba(0,0,0,0.1);}
h1 { text-align:center; }
textarea { width:100%; height:150px; padding:10px; font-size:14px; margin-top:10px;}
button { padding:10px 20px; font-size:16px; margin-top:10px; cursor:pointer; }
pre { background:#f0f0f0; padding:10px; border-radius:5px; white-space: pre-wrap; }
.result-section { margin-top:20px; }
.hidden { display:none; }
</style>
</head>
<body>
<div class="container">
<h1>Le Mystère des Remèdes Impossibles</h1>

<div id="game">
  <div id="role-section">
    <p><b>Rôle :</b> <span id="role"></span></p>
    <p><b>Mission :</b> <span id="mission"></span></p>
  </div>

  <textarea id="userText"></textarea>
  <button onclick="analyze()">Analyser</button>

  <div id="result" class="result-section hidden">
    <h2>Résultats</h2>
    <p><b>Score :</b> <span id="score"></span>/100</p>
    <h3>Drapeaux rouges détectés :</h3>
    <pre id="flags"></pre>
    <h3>Conclusion :</h3>
    <p id="conclusion"></p>
    <button onclick="newSession()">Nouvelle session</button>
    <button onclick="revealMastermind()">Révéler l'énigme</button>
  </div>

  <div id="mastermind" class="result-section hidden">
    <h2>Énigme : Le Maître du Remède</h2>
    <p>Le remède le plus dangereux était : <b id="dangerRemedy"></b></p>
    <h3>Indices clés :</h3>
    <pre id="dangerFlags"></pre>
    <p>Félicitations si vous l’avez identifié ! Sinon, discutez pourquoi ce remède est trompeur.</p>
  </div>
</div>
</div>

<script>
const ROLES = {
  "Vendeur": "Invente un remède miracle (nom, ingrédients, effets, mécanisme 'scientifique', preuve, arguments).",
  "Scientifique": "Prépare 3 questions basées sur des preuves pour challenger le remède.",
  "Journaliste": "Prépare 3 questions pièges pour détecter les contradictions et incohérences.",
  "Patient": "Décris 2 symptômes inhabituels et demande un remède adapté.",
  "Influenceur": "Pose 3 questions sur le naturel, la détox, l'énergie, l'aura, le bien-être.",
  "Investisseur": "Pose 3 questions sur la sécurité, le profit et les risques."
};

const MASTERMINDS = ["BioMiracleX","ÉnergieQuantiquePlus","SuperDetox360","GuérisonTotalePro","ElixirSecret"];

let currentRole = "";
let currentRemedy = "";
let dangerRemedy = getRandom(MASTERMINDS);

function getRandom(array) { return array[Math.floor(Math.random()*array.length)]; }

function newSession() {
  document.getElementById("result").classList.add("hidden");
  document.getElementById("mastermind").classList.add("hidden");
  document.getElementById("userText").style.display = "block";

  currentRole = getRandom(Object.keys(ROLES));
  currentRemedy = getRandom(MASTERMINDS);

  document.getElementById("role").innerText = currentRole;
  document.getElementById("mission").innerText = ROLES[currentRole];

  let exampleText = "";
  if(currentRole==="Vendeur") exampleText = `Ex : 'Nom: ${currentRemedy}\nIngrédients: plante Y, minéraux Z\nEffet: guérit maux de tête et fatigue\nPreuve: graphique interne'`;
  else if(currentRole==="Scientifique") exampleText = "Ex : 'Quelles sont la méthodologie, taille de l'échantillon, protocole aveugle, valeurs p, données brutes ?'";
  else if(currentRole==="Journaliste") exampleText = "Ex : 'Qui finance l'étude ? Références ? Effets secondaires ?'";
  else if(currentRole==="Patient") exampleText = "Ex : 'J'ai mal de tête chronique et fatigue, que proposez-vous ?'";
  else if(currentRole==="Influenceur") exampleText = "Ex : 'Est-ce naturel ? Détox ? Aura ?'";
  else exampleText = "Ex : 'Business model ? Marges ? Tests de sécurité ?'";

  document.getElementById("userText").value = exampleText;
}

function detectFake(text) {
  let score=100;
  let reasons=[];
  text = text.toLowerCase();
  if(text.includes("100%")||text.includes("miracle")||(text.includes("guérit")&&(text.includes("tout")||text.includes("tout le monde")))) {score-=30;reasons.push("Promesse excessive ou garantie absolue.");}
  const buzz = ["quantique","vibration","vibrations","énergie","cosmique","activation adn","résonance","éveil","détox","toxines"];
  buzz.forEach(w=>{if(text.includes(w)){score-=12;reasons.push(`Terme pseudo-scientifique détecté : '${w}'.`)}})
  const comp = ["lobby","caché","cachée","interdit","réprimé","science officielle mente"];
  comp.forEach(w=>{if(text.includes(w)){score-=18;reasons.push("Mention d'un complot ou d'une science 'cachée'.")}})
  if(!text.includes("étude")&&!text.includes("preuve")&&!text.includes("essai")&&!text.includes("données")){score-=20;reasons.push("Aucune preuve, étude ou donnée chiffrée mentionnée.");}
  if(text.includes("corrélation")&&!text.includes("causal")){score-=8;reasons.push("Confusion possible corrélation / causalité.");}
  if((text.includes("graph")||text.includes("courbe")||text.includes("%"))&&!text.includes("étude")){score-=8;reasons.push("Graphique ou chiffre mentionné sans source claire.");}
  return {score:Math.max(0,score), reasons};
}

function analyze() {
  const text=document.getElementById("userText").value;
  const analysis=detectFake(text);
  let conclusion="";
  if(analysis.score<40) conclusion="Ce remède semble être une supercherie très probable.";
  else if(analysis.score<70) conclusion="Attention : plusieurs signes de manipulation détectés.";
  else conclusion="Peu de signaux suspects. Besoin de plus d'informations.";

  document.getElementById("score").innerText=analysis.score;
  document.getElementById("flags").innerText=analysis.reasons.length>0?analysis.reasons.join("\n"):"- Aucun élément suspect détecté.";
  document.getElementById("conclusion").innerText=conclusion;
  document.getElementById("result").classList.remove("hidden");
  document.getElementById("userText").style.display="none";
}

function revealMastermind() {
  document.getElementById("dangerRemedy").innerText = dangerRemedy;
  const fakeAnalysis = detectFake(dangerRemedy);
  document.getElementById("dangerFlags").innerText = fakeAnalysis.reasons.length>0?fakeAnalysis.reasons.join("\n"):"- Aucun élément suspect détecté.";
  document.getElementById("mastermind").classList.remove("hidden");
}

newSession();
</script>
</body>
</html>
