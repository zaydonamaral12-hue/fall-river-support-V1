# fall-river-support-V1

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fall River MA | Support Center</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');

:root{
--bg:#070c16;
--panel:#101b2c;
--blue:#168de5;
--cyan:#52c8ff;
--text:#f5f8ff;
--muted:#93a5bb;
--border:#223751;
}

*{box-sizing:border-box;margin:0;padding:0}

html{scroll-behavior:smooth}

body{
background:var(--bg);
color:var(--text);
font-family:Inter,Arial,sans-serif;
overflow-x:hidden;
}

button,a{font-family:inherit}

button{cursor:pointer}

.background{
position:fixed;
inset:0;
z-index:-2;
overflow:hidden;
background:
radial-gradient(ellipse at 75% 10%,#103c65 0%,transparent 40%),
radial-gradient(ellipse at 10% 80%,#102744 0%,transparent 40%),
#070c16;
}

.orb{
position:absolute;
width:300px;
height:300px;
border-radius:50%;
background:#168de52b;
filter:blur(85px);
animation:float 10s infinite alternate ease-in-out;
}

.orb.one{top:5%;left:60%}
.orb.two{top:60%;left:-100px;animation-delay:-5s}

@keyframes float{
to{transform:translate(70px,50px) scale(1.3)}
}

@keyframes fadeUp{
from{opacity:0;transform:translateY(25px)}
to{opacity:1;transform:translateY(0)}
}

@keyframes pulse{
0%,100%{box-shadow:0 0 0 0 #ffb52b22}
50%{box-shadow:0 0 25px 5px #ffb52b33}
}

@keyframes warningGlow{
0%,100%{border-color:#875b1b}
50%{border-color:#e7a32d}
}

@keyframes shine{
0%{transform:translateX(-120%)}
100%{transform:translateX(120%)}
}

@keyframes spin{
to{transform:rotate(360deg)}
}

header{
height:75px;
padding:0 7%;
display:flex;
justify-content:space-between;
align-items:center;
background:#091321e8;
border-bottom:1px solid var(--border);
position:sticky;
top:0;
z-index:10;
backdrop-filter:blur(15px);
}

.brand{
display:flex;
align-items:center;
gap:12px;
}

.logo{
width:42px;
height:42px;
display:grid;
place-items:center;
border-radius:10px;
background:linear-gradient(135deg,#0879d4,#55c9ff);
color:#06111f;
font-weight:900;
font-size:17px;
box-shadow:0 0 20px #168de544;
}

.brand h2{font-size:14px;letter-spacing:1px}
.brand small{display:block;font-size:9px;color:var(--muted);margin-top:5px;letter-spacing:2px}

nav{display:flex;gap:23px;align-items:center}

nav a{
color:#aabbd0;
text-decoration:none;
font-size:11px;
transition:.25s;
}

nav a:hover{color:var(--cyan)}

.nav-ticket{
background:var(--blue);
color:white!important;
padding:11px 15px;
border-radius:6px;
}

.hero{
max-width:1100px;
margin:auto;
padding:95px 25px 65px;
animation:fadeUp .8s ease both;
}

.eyebrow{
color:var(--cyan);
font-size:10px;
letter-spacing:3px;
font-weight:800;
margin-bottom:22px;
}

.hero h1{
font-size:clamp(42px,8vw,75px);
letter-spacing:-3px;
line-height:1.05;
font-weight:900;
}

.hero h1 span{color:var(--cyan)}

.hero p{
max-width:520px;
color:var(--muted);
font-size:14px;
line-height:1.9;
margin-top:23px;
}

.actions{
display:flex;
gap:12px;
flex-wrap:wrap;
margin-top:30px;
}

.btn{
border:0;
padding:15px 21px;
border-radius:7px;
font-weight:800;
font-size:11px;
transition:transform .25s,background .25s,box-shadow .25s;
}

.btn:hover{transform:translateY(-3px)}

.primary{
background:linear-gradient(110deg,#0879cf,#29a9f5);
color:white;
box-shadow:0 7px 25px #168de533;
}

.primary:hover{box-shadow:0 8px 30px #168de577}

.secondary{
background:#111f31;
border:1px solid var(--border);
color:white;
}

.container{
max-width:1100px;
padding:20px 25px 75px;
margin:auto;
}

.warning{
position:relative;
overflow:hidden;
background:linear-gradient(110deg,#211b10,#171b23);
border:1px solid #a16d24;
border-radius:11px;
padding:21px;
display:flex;
gap:17px;
align-items:flex-start;
margin-bottom:48px;
animation:warningGlow 3s infinite,pulse 3s infinite;
}

.warning:after{
content:"";
position:absolute;
top:0;
left:0;
height:100%;
width:30%;
background:linear-gradient(90deg,transparent,#ffffff0b,transparent);
animation:shine 4s infinite;
pointer-events:none;
}

.warning-icon{
font-size:25px;
flex-shrink:0;
}

.warning h3{
font-size:13px;
color:#ffc66c;
letter-spacing:1px;
margin-bottom:9px;
}

.warning p{
font-size:12px;
line-height:1.8;
color:#d5c5a7;
}

.warning strong{color:#ffd68b}

.section-heading{
margin-bottom:22px;
}

.section-heading h2{font-size:22px}
.section-heading p{font-size:12px;color:var(--muted);margin-top:8px}

.grid{
display:grid;
grid-template-columns:repeat(3,1fr);
gap:15px;
}

.card{
background:linear-gradient(145deg,#121f32,#0c1523);
border:1px solid var(--border);
border-radius:11px;
padding:23px;
transition:.3s;
cursor:pointer;
}

.card:hover{
transform:translateY(-6px);
border-color:#299fe9;
box-shadow:0 12px 35px #0005;
}

.card-icon{
width:43px;
height:43px;
display:grid;
place-items:center;
border-radius:9px;
background:#103353;
color:#64caff;
font-size:20px;
margin-bottom:18px;
}

.card h3{font-size:14px;margin-bottom:9px}
.card p{font-size:11px;color:var(--muted);line-height:1.8}
.card span{display:block;color:var(--cyan);font-size:10px;font-weight:800;margin-top:17px}

.section{margin-bottom:55px}

.faq-box{
background:var(--panel);
border:1px solid var(--border);
border-radius:11px;
padding:10px 22px;
}

details{border-bottom:1px solid var(--border)}
details:last-child{border-bottom:0}

summary{
padding:18px 0;
cursor:pointer;
list-style:none;
display:flex;
justify-content:space-between;
align-items:center;
font-size:12px;
font-weight:700;
}

summary:after{
content:"+";
color:var(--cyan);
font-size:20px;
transition:.25s;
}

details[open] summary:after{
content:"−";
transform:rotate(180deg);
}

details p{
font-size:12px;
color:var(--muted);
line-height:1.8;
padding:0 0 18px;
animation:fadeUp .25s ease;
}

.info-panel{
background:linear-gradient(120deg,#102b47,#101a2a);
border:1px solid #24517a;
border-radius:12px;
padding:27px;
display:flex;
justify-content:space-between;
align-items:center;
gap:20px;
}

.info-panel h2{font-size:19px;margin-bottom:9px}
.info-panel p{font-size:12px;color:#a8c0d8;line-height:1.8}

footer{
border-top:1px solid var(--border);
padding:27px 7%;
display:flex;
justify-content:space-between;
gap:15px;
flex-wrap:wrap;
color:#7c90a8;
font-size:10px;
}

footer strong{color:var(--cyan)}

.modal{
position:fixed;
inset:0;
background:#020711d9;
backdrop-filter:blur(9px);
z-index:30;
display:none;
align-items:center;
justify-content:center;
padding:15px;
}

.modal.active{
display:flex;
animation:fadeUp .2s ease;
}

.modal-box{
width:100%;
max-width:520px;
max-height:90vh;
overflow-y:auto;
background:#101b2c;
border:1px solid #2a4867;
border-radius:13px;
padding:25px;
box-shadow:0 20px 80px #0009;
animation:fadeUp .3s ease;
}

.modal-top{
display:flex;
justify-content:space-between;
align-items:center;
margin-bottom:10px;
}

.modal-top h2{font-size:19px}

.close{
border:0;
background:#1d2b40;
color:white;
width:34px;
height:34px;
border-radius:7px;
font-size:19px;
}

.modal-box>p{
color:var(--muted);
font-size:11px;
line-height:1.7;
margin-bottom:15px;
}

label{
display:block;
font-size:11px;
font-weight:700;
margin:15px 0 8px;
}

input,select,textarea{
width:100%;
padding:13px;
border-radius:6px;
border:1px solid #2a405b;
background:#091321;
color:white;
font-size:12px;
outline:none;
transition:.2s;
}

input:focus,select:focus,textarea:focus{
border-color:var(--cyan);
box-shadow:0 0 0 3px #52c8ff18;
}

textarea{min-height:110px;resize:vertical}

.submit{
width:100%;
margin-top:20px;
}

.success{
display:none;
text-align:center;
padding:25px 5px;
}

.success.show{display:block;animation:fadeUp .4s ease}
.success-icon{
width:60px;height:60px;
display:grid;place-items:center;
margin:0 auto 20px;
border-radius:50%;
background:#124a3b;
color:#6cf2bd;
font-size:27px;
}

.success h2{margin-bottom:12px}
.success p{font-size:12px;color:var(--muted);line-height:1.8}

@media(max-width:700px){
header{padding:0 15px}
nav{gap:12px}
nav a{font-size:9px}
.grid{grid-template-columns:1fr 1fr}
.hero{padding-top:70px}
.hero h1{letter-spacing:-1.5px}
.info-panel{align-items:flex-start;flex-direction:column}
}

@media(max-width:430px){
.grid{grid-template-columns:1fr}
.brand h2{font-size:11px}
nav{gap:9px}
nav a{font-size:8px}
}
@media(prefers-reduced-motion:reduce){
*,*:before,*:after{animation:none!important;transition:none!important;scroll-behavior:auto!important}
}
</style>
</head>

<body>

<div class="background">
<div class="orb one"></div>
<div class="orb two"></div>
</div>

<header>
<div class="brand">
<div class="logo">FR</div>
<div>
<h2>FALL RIVER MA</h2>
<small>SUPPORT CENTER</small>
</div>
</div>

<nav>
<a href="#home">HOME</a>
<a href="#services">SERVICES</a>
<a href="#faq">FAQ</a>
<button class="btn nav-ticket" onclick="openTicket()">CREATE A TICKET</button>
</nav>
</header>

<section class="hero" id="home">
<div class="eyebrow">OFFICIAL SUPPORT OPERATIONS</div>
<h1>HOW CAN WE<br><span>HELP YOU?</span></h1>
<p>
Welcome to the official Fall River MA MID STRICT Roleplay
support center. Our support portal provides a place to submit
requests, report concerns, and find important information.
</p>
<div class="actions">
<button class="btn primary" onclick="openTicket()">＋ CREATE A TICKET</button>
<a class="btn secondary" href="#services">VIEW SERVICES</a>
</div>
</section>

<main class="container">

<section class="warning">
<div class="warning-icon">⚠️</div>
<div>
<h3>IMPORTANT — PLEASE READ BEFORE OPENING A TICKET</h3>
<p>
<strong>Do not create a support ticket to request a staff position,
ask for staff promotions, or ask to become a staff member.</strong>
Staff recruitment and applications must be handled through
the official staff application process when applications are open.
<br><br>
Do not create duplicate tickets, spam the support system,
or submit false reports. Use the correct category and provide
accurate information. Abusing the ticket system may result
in moderation action.
<br><br>
Please be respectful and allow staff time to review your request.
</p>
</div>
</section>

<section class="section" id="services">
<div class="section-heading">
<h2>Support Departments</h2>
<p>Select a department to open the appropriate ticket form.</p>
</div>

<div class="grid">

<div class="card" onclick="openTicket('General Support')">
<div class="card-icon">◈</div>
<h3>General Support</h3>
<p>Questions about the server, roleplay, or community.</p>
<span>OPEN GENERAL TICKET →</span>
</div>

<div class="card" onclick="openTicket('Player Report')">
<div class="card-icon">⚑</div>
<h3>Player Reports</h3>
<p>Report a player for a possible rule violation.</p>
<span>REPORT A PLAYER →</span>
</div>

<div class="card" onclick="openTicket('Staff Report')">
<div class="card-icon">♜</div>
<h3>Staff Reports</h3>
<p>Report a concern regarding a staff interaction.</p>
<span>REPORT STAFF →</span>
</div>

<div class="card" onclick="openTicket('Ban Appeal')">
<div class="card-icon">▣</div>
<h3>Ban Appeals</h3>
<p>Request a review of a moderation decision.</p>
<span>OPEN AN APPEAL →</span>
</div>

<div class="card" onclick="openTicket('Technical Support')">
<div class="card-icon">⌘</div>
<h3>Technical Support</h3>
<p>Get help with technical or connection problems.</p>
<span>GET TECHNICAL HELP →</span>
</div>

<div class="card" onclick="openTicket('Other')">
<div class="card-icon">＋</div>
<h3>Other Requests</h3>
<p>For requests that don't fit another category.</p>
<span>OTHER REQUEST →</span>
</div>

</div>
</section>

<section class="section" id="faq">
<div class="section-heading">
<h2>Frequently Asked Questions</h2>
<p>Find answers before submitting your ticket.</p>
</div>

<div class="faq-box">

<details><summary>How do I create a support ticket?</summary>
<p>Press the Create a Ticket button, choose a category, fill out the required fields, and prepare your request.</p></details>

<details><summary>Can I create a ticket to become staff?</summary>
<p>No. Staff applications and recruitment are separate from the support ticket system. Do not use support tickets to request a staff position or promotion.</p></details>

<details><summary>Can I report another player?</summary>
<p>Yes. Select Player Reports and provide the player's username and a clear explanation of what happened.</p></details>

<details><summary>Can I report a staff member?</summary>
<p>Yes. Select Staff Reports. Include the staff member's username and relevant details.</p></details>

<details><summary>How do I appeal a ban?</summary>
<p>Select Ban Appeals and provide your Roblox username, Discord username, and an honest explanation of your appeal.</p></details>

<details><summary>How long do tickets take?</summary>
<p>Response times depend on staff availability and the number of requests waiting for review.</p></details>

<details><summary>Can I submit multiple tickets?</summary>
<p>Please avoid duplicate tickets about the same issue. Keep your request organized in one submission.</p></details>

<details><summary>What information should I include?</summary>
<p>Include usernames, the category of your issue, a clear description, and any relevant information that helps staff understand the situation.</p></details>

<details><summary>Can I close my ticket?</summary>
<p>Once the Discord ticket system is connected, ticket closure will be handled through the support system.</p></details>

<details><summary>What happens if I submit a false report?</summary>
<p>False or intentionally misleading reports may result in moderation action.</p></details>

<details><summary>Can I ask about server rules?</summary>
<p>Yes. Choose General Support if you need help understanding a server rule.</p></details>

<details><summary>Can I report a technical issue?</summary>
<p>Yes. Choose Technical Support and explain what happened, including any error messages.</p></details>

<details><summary>Will my support request be public?</summary>
<p>Do not include passwords, private information, or sensitive personal details. The final Discord ticket system should restrict access to authorized staff.</p></details>

<details><summary>Can I change my ticket category?</summary>
<p>Choose the closest matching category when creating your request. Staff can help redirect it if needed after the Discord system is connected.</p></details>

<details><summary>What if I need help with something else?</summary>
<p>Choose Other Requests and explain what assistance you need.</p></details>

</div>
</section>

<section class="section">
<div class="info-panel">
<div>
<h2>Need assistance?</h2>
<p>Choose the appropriate support department and provide<br>the information our team needs to review your request.</p>
</div>
<button class="btn primary" onclick="openTicket()">OPEN SUPPORT FORM →</button>
</div>
</section>

</main>

<footer>
<strong>FALL RIVER MA | MID STRICT ROLEPLAY</strong>
<span>OFFICIAL SUPPORT CENTER • V3.0</span>
<span>© 2026 FALL RIVER MA</span>
</footer>

<!-- TICKET POPUP -->

<div class="modal" id="ticketModal" onclick="outsideClose(event)">
<div class="modal-box">

<div class="modal-top">
<h2>🎫 Create a Ticket</h2>
<button class="close" onclick="closeTicket()">×</button>
</div>

<p>Complete the form below. Please provide accurate information.</p>

<form id="ticketForm">

<div id="ticketFields">

<label>ROBLOX USERNAME</label>
<input id="roblox" required placeholder="Enter Roblox username">

<label>DISCORD USERNAME</label>
<input id="discord" required placeholder="Enter Discord username">

<label>TICKET CATEGORY</label>
<select id="category" required>
<option value="">Select a category</option>
<option>General Support</option>
<option>Player Report</option>
<option>Staff Report</option>
<option>Ban Appeal</option>
<option>Technical Support</option>
<option>Other</option>
</select>

<label>SUBJECT</label>
<input id="subject" required placeholder="What is your request about?">

<label>REQUEST DESCRIPTION</label>
<textarea id="details" required placeholder="Explain your issue or request..."></textarea>

<button class="btn primary submit" type="submit">PREPARE MY TICKET →</button>

</div>
</form>

<div class="success" id="success">
<div class="success-icon">✓</div>
<h2>Request Prepared!</h2>
<p>Your request has been downloaded as a text file.<br><br>
<strong>It has not been sent to Discord yet.</strong><br>
The Discord ticket connection still needs to be configured.</p>
<button class="btn secondary" style="margin-top:20px" onclick="closeTicket()">CLOSE</button>
</div>

</div>
</div>

<script>
const modal=document.getElementById("ticketModal");
const category=document.getElementById("category");

function openTicket(selected){
document.getElementById("ticketFields").style.display="block";
document.getElementById("success").classList.remove("show");
document.getElementById("ticketForm").reset();

if(selected) category.value=selected;

modal.classList.add("active");
document.body.style.overflow="hidden";
}

function closeTicket(){
modal.classList.remove("active");
document.body.style.overflow="";
}

function outsideClose(e){
if(e.target===modal)closeTicket();
}

document.addEventListener("keydown",function(e){
if(e.key==="Escape")closeTicket();
});

document.getElementById("ticketForm").addEventListener("submit",function(e){
e.preventDefault();

const values={
roblox:document.getElementById("roblox").value.trim(),
discord:document.getElementById("discord").value.trim(),
category:category.value,
subject:document.getElementById("subject").value.trim(),
details:document.getElementById("details").value.trim()
};

const content=[
"FALL RIVER MA - SUPPORT REQUEST",
"-------------------------------",
"Roblox Username: "+values.roblox,
"Discord Username: "+values.discord,
"Category: "+values.category,
"Subject: "+values.subject,
"Description: "+values.details,
"-------------------------------",
"Prepared through Fall River Support V3"
].join("\n");

const blob=new Blob([content],{type:"text/plain"});
const url=URL.createObjectURL(blob);
const link=document.createElement("a");

link.href=url;
link.download="Fall-River-Support-Request.txt";
link.click();

setTimeout(()=>URL.revokeObjectURL(url),1000);

document.getElementById("ticketFields").style.display="none";
document.getElementById("success").classList.add("show");
});
</script>

</body>
</html>
