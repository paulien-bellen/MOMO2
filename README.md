
<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<meta name="theme-color" content="#f5f6fa">
<title>Momo Mobile</title>

<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{
 margin:0;background:#e9edf3;min-height:100vh;
 display:flex;align-items:center;justify-content:center;
 font-family:Arial,sans-serif;color:#252b3b
}
.device{
 width:min(96vw,520px);aspect-ratio:1;
 background:#fff;border-radius:34%;
 display:flex;align-items:center;justify-content:center;
 box-shadow:0 15px 40px #0003;position:relative
}
.screen{
 width:78%;height:78%;border:7px solid #252b3b;
 border-radius:50%;overflow:hidden;background:#f5f7fb;
 position:relative
}
#view{
 height:100%;overflow-y:auto;padding:17px;
 scrollbar-width:none;touch-action:pan-y
}
#view::-webkit-scrollbar{display:none}
.top{display:flex;justify-content:space-between;font-size:11px}
.clock{text-align:center;font-size:36px;font-weight:bold;margin-top:12px}
.date{text-align:center;font-size:11px;margin:4px 0 12px}
.face{text-align:center;font-size:35px;margin:8px}
h1{font-size:20px;margin:9px 0}
h2{font-size:15px;margin:9px 0}
p{font-size:12px;line-height:1.45}
.tiles{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.tile,.card{
 border:0;background:white;border-radius:15px;padding:11px;
 box-shadow:0 2px 8px #0001;color:inherit
}
.tile{font-size:12px;min-height:65px}
.tile span{display:block;font-size:22px;margin-bottom:5px}
button{font-family:inherit;cursor:pointer}
.back{border:0;border-radius:20px;padding:8px 13px;background:#e2e8f3;margin:8px 0}
.action{border:0;border-radius:20px;padding:10px 15px;background:#657fe7;color:white;margin:5px 0}
input,textarea{
 width:100%;padding:10px;border:1px solid #d5dbea;
 border-radius:12px;margin:5px 0;font:inherit
}
.chat{padding:10px;background:white;border-radius:12px;margin:7px 0;font-size:12px;overflow-wrap:anywhere}
.mic{
 display:block;margin:10px auto;width:55px;height:55px;
 border:0;border-radius:50%;background:#657fe7;color:white;font-size:23px
}
.small{text-align:center;font-size:10px;color:#7a8292}
.setting{display:flex;align-items:center;justify-content:space-between;gap:8px}
#screen.night{background:#171d2d;color:white}
#screen.night .tile,#screen.night .card,#screen.night .chat{background:#293249;color:white}
#screen.night input{background:#293249;color:white}
#screen.night .back{background:#39445d;color:white}
</style>
</head>

<body>
<div class="device">
 <div class="screen" id="screen">
  <div id="view"></div>
 </div>
</div>

<script>
const view=document.getElementById("view");
const screen=document.getElementById("screen");

let page="home";
let previousPage="home";
let recognition=null;
let listening=false;
let agenda=JSON.parse(localStorage.getItem("momo-agenda")||"[]");

function clock(){
 return new Date().toLocaleTimeString("nl-BE",{hour:"2-digit",minute:"2-digit"});
}
function date(){
 return new Date().toLocaleDateString("nl-BE",{
  weekday:"long",day:"numeric",month:"long"
 });
}
function header(){
 return `<div class="top"><b>⭐ MOMO</b><span>${clock()} · 🔋</span></div>`;
}
function back(){
 return `<button class="back" onclick="goBack()">← Terug</button>`;
}
function goBack(){show(previousPage);}
function show(next){
 if(next!==page)previousPage=page;
 page=next;
 if(next==="home")home();
 if(next==="assistant")assistant();
 if(next==="agenda")agendaPage();
 if(next==="weather")weather();
 if(next==="settings")settings();
 if(next==="notifications")notifications();
 if(next==="sleep")sleep();
 view.scrollTop=0;
}

function home(){
 view.innerHTML=`
 ${header()}
 <div class="clock">${clock()}</div>
 <div class="date">${date()}</div>
 <div class="face">◕‿◕</div>
 <h1 style="text-align:center">Hallo! Ik ben Momo.</h1>
 <p style="text-align:center">Wat zullen we doen?</p>
 <div class="tiles">
  <button class="tile" onclick="show('assistant')"><span>🎙️</span>Praat met Momo</button>
  <button class="tile" onclick="show('weather')"><span>🌤️</span>Weer</button>
  <button class="tile" onclick="show('agenda')"><span>📅</span>Agenda</button>
  <button class="tile" onclick="show('notifications')"><span>🔔</span>Meldingen</button>
  <button class="tile" onclick="show('settings')"><span>⚙️</span>Instellingen</button>
  <button class="tile" onclick="show('sleep')"><span>🌙</span>Slaapstand</button>
 </div>`;
}

function assistant(){
 view.innerHTML=`
 ${header()}${back()}
 <h1>💬 Praat met Momo</h1>
 <div class="face">◕ᴗ◕</div>
 <div id="messages">
  <div class="chat">Momo: Hallo! Druk op de microfoon en vertel me iets.</div>
 </div>
 <input id="question" placeholder="Typ hier je bericht..." enterkeyhint="send">
 <button class="action" onclick="send()">Versturen</button>
 <button class="mic" id="mic" onclick="toggleMic()">🎙️</button>
 <p id="micStatus" class="small">Druk om te beginnen met praten.</p>
 <p class="small">Je microfoon wordt alleen gestart wanneer je op de knop drukt.</p>`;
 document.getElementById("question").addEventListener("keydown",e=>{
  if(e.key==="Enter")send();
 });
}

function addMessage(name,text){
 const box=document.getElementById("messages");
 if(!box)return;
 const item=document.createElement("div");
 item.className="chat";
 item.textContent=name+": "+text;
 box.appendChild(item);
 view.scrollTop=view.scrollHeight;
}

function send(){
 const input=document.getElementById("question");
 if(!input)return;
 const q=input.value.trim();
 if(!q)return;
 input.value="";
 addMessage("Jij",q);
 const answer=reply(q);
 setTimeout(()=>{
  addMessage("Momo",answer);
  speak(answer);
 },350);
}

function reply(q){
 q=q.toLowerCase();
 if(q.includes("hallo")||q.includes("hoi"))return "Hallo! Leuk dat je met me praat.";
 if(q.includes("hoe laat")||q.includes("tijd"))return "Het is nu "+clock()+".";
 if(q.includes("datum")||q.includes("welke dag"))return "Vandaag is het "+date()+".";
 if(q.includes("wie ben je")||q.includes("jouw naam"))return "Ik ben Momo, jouw persoonlijke assistent.";
 if(q.includes("weer"))return "Je kunt het actuele weer bekijken op mijn weerpagina.";
 if(q.includes("agenda")||q.includes("herinnering"))return "Je kunt herinneringen bewaren in mijn agendamenu.";
 if(q.includes("bedankt"))return "Graag gedaan!";
 if(q.includes("grap"))return "Waarom neemt een computer een jas mee? Omdat hij graag opwarmt!";
 return "Ik heb je gehoord! Mijn echte AI-verbinding moet nog worden toegevoegd. Voorlopig kan ik eenvoudige vragen beantwoorden.";
}

/* Nederlandse spraakuitvoer */
function speak(text){
 if(!("speechSynthesis" in window))return;
 window.speechSynthesis.cancel();
 const u=new SpeechSynthesisUtterance(text);
 u.lang="nl-NL";
 u.rate=0.88;
 u.pitch=1;
 u.volume=0.85;
 const voices=window.speechSynthesis.getVoices();
 const voice=voices.find(v=>v.lang.toLowerCase().startsWith("nl"));
 if(voice)u.voice=voice;
 window.speechSynthesis.speak(u);
}

/* Microfoon: starten na aanraken van de knop */
function toggleMic(){
 const status=document.getElementById("micStatus");
 const button=document.getElementById("mic");
 if(!status||!button)return;

 if(!window.isSecureContext){
  status.textContent="Open Momo via een HTTPS-webpagina om de microfoon te gebruiken.";
  return;
 }

 const SpeechAPI=window.SpeechRecognition||window.webkitSpeechRecognition;
 if(!SpeechAPI){
  status.textContent="Spraakherkenning niet beschikbaar. Probeer Chrome op Android.";
  return;
 }
 if(listening&&recognition){
  recognition.stop();
  return;
 }

 recognition=new SpeechAPI();
 recognition.lang="nl-BE";
 recognition.continuous=false;
 recognition.interimResults=false;

 recognition.onstart=()=>{
  listening=true;
  button.textContent="⏹️";
  status.textContent="Momo luistert...";
 };
 recognition.onresult=e=>{
  const words=e.results[0][0].transcript;
  const input=document.getElementById("question");
  if(input){
   input.value=words;
   send();
  }
 };
 recognition.onerror=e=>{
  const errors={
   "not-allowed":"Geef Chrome toestemming voor je microfoon.",
   "no-speech":"Ik hoorde niets. Probeer opnieuw.",
   "network":"Er is een netwerkprobleem.",
   "audio-capture":"Ik kan geen microfoon vinden."
  };
  status.textContent=errors[e.error]||"Microfoonfout: "+e.error;
 };
 recognition.onend=()=>{
  listening=false;
  button.textContent="🎙️";
 };
 try{recognition.start();}
 catch(e){status.textContent="Probeer opnieuw op de microfoon te drukken.";}
}

/* Agenda op de telefoon bewaren */
function agendaPage(){
 view.innerHTML=`
 ${header()}${back()}
 <h1>📅 Mijn agenda</h1>
 <div class="card">
  <h2>Nieuwe herinnering</h2>
  <input id="eventText" placeholder="Wat moet ik onthouden?">
  <input id="eventDate" type="datetime-local">
  <button class="action" onclick="addEvent()">Bewaren</button>
 </div>
 <h2>Mijn herinneringen</h2>
 <div id="events"></div>`;
 renderEvents();
}
function addEvent(){
 const text=document.getElementById("eventText").value.trim();
 const dateValue=document.getElementById("eventDate").value;
 if(!text){alert("Vul een herinnering in.");return;}
 agenda.push({text,date:dateValue});
 localStorage.setItem("momo-agenda",JSON.stringify(agenda));
 agendaPage();
}
function renderEvents(){
 const box=document.getElementById("events");
 if(!box)return;
 box.innerHTML="";
 if(!agenda.length){box.textContent="Nog geen herinneringen.";return;}
 agenda.forEach((item,index)=>{
  const card=document.createElement("div");
  card.className="card";
  const title=document.createElement("b");
  title.textContent=item.text;
  const when=document.createElement("p");
  when.textContent=item.date?new Date(item.date).toLocaleString("nl-BE"):"Geen tijd ingesteld";
  const remove=document.createElement("button");
  remove.className="back";
  remove.textContent="Verwijderen";
  remove.onclick=()=>{
   agenda.splice(index,1);
   localStorage.setItem("momo-agenda",JSON.stringify(agenda));
   agendaPage();
  };
  card.append(title,when,remove);
  box.appendChild(card);
 });
}

/* Echt weer via Open-Meteo en telefoonlocatie */
async function weather(){
 view.innerHTML=`
 ${header()}${back()}
 <h1>🌤️ Het weer</h1>
 <div class="card" id="weatherBox">
  <p>Vraag toestemming voor je locatie om het weer op te halen.</p>
  <button class="action" onclick="loadWeather()">Mijn weer ophalen</button>
 </div>`;
}
async function loadWeather(){
 const box=document.getElementById("weatherBox");
 if(!navigator.geolocation){
  box.textContent="Locatie wordt niet ondersteund.";
  return;
 }
 box.textContent="Je locatie en het weer worden opgehaald...";
 navigator.geolocation.getCurrentPosition(async pos=>{
  try{
   const lat=pos.coords.latitude;
   const lon=pos.coords.longitude;
   const url=`https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current=temperature_2m,apparent_temperature,relative_humidity_2m,weather_code&timezone=auto`;
   const response=await fetch(url);
   if(!response.ok)throw new Error("Weer niet beschikbaar");
   const data=await response.json();
   const w=data.current;
   box.innerHTML="";
   const title=document.createElement("h2");
   title.textContent="Actueel weer";
   const info=document.createElement("p");
   info.textContent=`Temperatuur: ${w.temperature_2m} °C`;
   const feels=document.createElement("p");
   feels.textContent=`Gevoelstemperatuur: ${w.apparent_temperature} °C`;
   const humidity=document.createElement("p");
   humidity.textContent=`Luchtvochtigheid: ${w.relative_humidity_2m}%`;
   box.append(title,info,feels,humidity);
  }catch(e){box.textContent="Het weer kon niet worden opgehaald. Controleer je internetverbinding.";}
 },()=>{
  box.textContent="Locatietoestemming geweigerd. Geef de browser toestemming en probeer opnieuw.";
 });
}

/* Overige schermen */
function notifications(){
 view.innerHTML=`
 ${header()}${back()}
 <h1>🔔 Meldingen</h1>
 <div class="card">
 <p>Je telefoonmeldingen zijn nog niet gekoppeld.</p>
 <p>Deze webpagina kan niet zomaar je WhatsApp-berichten of oproepen uitlezen.</p>
 </div>`;
}
function settings(){
 view.innerHTML=`
 ${header()}${back()}
 <h1>⚙️ Instellingen</h1>
 <div class="card">
  <h2>🌙 Nachtmodus</h2>
  <button class="action" onclick="screen.classList.toggle('night')">Aan / uit</button>
 </div>
 <div class="card">
  <h2>🔊 Stem testen</h2>
  <button class="action" onclick="speak('Hallo! Ik ben Momo. Ik praat Nederlands.')">Test mijn stem</button>
 </div>
 <div class="card">
  <h2>📱 Over Momo</h2>
  <p>Momo Mobile - telefoonversie.</p>
  <p>Je agenda wordt lokaal op dit toestel bewaard.</p>
 </div>`;
}
function sleep(){
 view.innerHTML=`
 <div style="text-align:center;padding-top:35%">
 <div style="font-size:40px">🌙</div>
 <h1>Slaap lekker!</h1>
 <p>Tik op het scherm om Momo wakker te maken.</p>
 </div>`;
 screen.onclick=()=>{
  screen.onclick=null;
  show("home");
 };
}

setInterval(()=>{
 const top=document.querySelector(".top");
 const clockElement=document.querySelector(".clock");
 if(top)top.innerHTML="<b>⭐ MOMO</b><span>"+clock()+" · 🔋</span>";
 if(clockElement)clockElement.textContent=clock();
},1000);

home();
</script>
</body>
</html># MOMO
