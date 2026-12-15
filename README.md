# MJONY-AI
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MJONY AI</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#080b14;color:#fff;
 font-family:Arial,sans-serif;min-height:100vh;
}
header{
 padding:20px;display:flex;align-items:center;
 justify-content:space-between;border-bottom:1px solid #242b3d;
}
.logo{font-size:24px;font-weight:bold;color:#72a7ff}
.pro{background:#202c48;padding:9px 15px;border-radius:20px}
main{max-width:700px;margin:auto;padding:25px 18px}
.hero{text-align:center;padding:55px 5px 35px}
.orb{
 width:105px;height:105px;border-radius:50%;margin:auto auto 25px;
 background:radial-gradient(circle at 35% 30%,#fff,#63a5ff 25%,#5538ce 65%,#10152c);
 box-shadow:0 0 45px #426cff88;
}
h1{font-size:34px;margin:10px}
.sub{color:#9ba8c2}
.chat{
 min-height:180px;border:1px solid #28334c;
 border-radius:20px;padding:18px;background:#111725;
}
.msg{color:#dce6ff;line-height:1.6}
.inputbox{
 display:flex;gap:9px;margin-top:15px;
 background:#151d2d;padding:10px;border-radius:17px;
 border:1px solid #34415c;
}
input{
 flex:1;min-width:0;background:transparent;border:0;
 outline:0;color:white;font-size:16px;
}
button{
 border:0;border-radius:12px;padding:12px 15px;
 background:#527dff;color:white;font-weight:bold;
}
.tools{display:flex;flex-wrap:wrap;gap:10px;margin-top:20px}
.tools button{background:#19243a;border:1px solid #303e5c}
footer{text-align:center;color:#71809e;padding:30px;font-size:12px}
</style>
</head>
<body>
<header>
 <div class="logo">✦ MJONY AI</div>
 <div class="pro">FREE</div>
</header>
<main>
 <section class="hero">
  <div class="orb"></div>
  <h1>স্বাগতম MJONY AI</h1>
  <p class="sub">তোমার স্মার্ট AI সহকারী</p>
 </section>
 <section class="chat" id="chat">
  <div class="msg"><b>MJONY AI</b><br>
  আসসালামু আলাইকুম! আমি MJONY AI। কীভাবে সাহায্য করতে পারি?</div>
 </section>
 <div class="inputbox">
  <input id="message" placeholder="এখানে লিখুন...">
  <button onclick="send()">➤</button>
 </div>
 <div class="tools">
  <button onclick="quick('আমাকে পড়াশোনায় সাহায্য করো')">📚 Study</button>
  <button onclick="quick('এটি অনুবাদ করো')">🌐 Translate</button>
  <button onclick="quick('একটি লেখা তৈরি করো')">✍️ Writing</button>
  <button onclick="voice()">🎙️ Voice</button>
 </div>
</main>
<footer>MJONY AI · Your Smart Assistant</footer>
<script>
function send(){
 let input=document.getElementById('message');
 let value=input.value.trim();
 if(!value)return;
 let chat=document.getElementById('chat');
 chat.innerHTML += '<p class="msg"><b>তুমি:</b><br>'+escapeHTML(value)+'</p>';
 chat.innerHTML += '<p class="msg"><b>MJONY AI:</b><br>এটি এখন ডেমো সংস্করণ। আসল AI সংযোগ করলে আমি উত্তর দিতে পারব।</p>';
 input.value='';
}
function escapeHTML(s){
 return s.replace(/[&<>"']/g,c=>({
 '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'
 }[c]));
}
function quick(s){
 document.getElementById('message').value=s;
}
function voice(){
 alert('Voice সুবিধা পরবর্তী সংস্করণে যুক্ত করা হবে।');
}
</script>
</body>
</html>
