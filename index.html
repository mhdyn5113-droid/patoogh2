
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#3825a8">
<title>پاتوق ۲</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f2f0ff;font-family:Tahoma,Arial;color:#242044}
header{background:linear-gradient(120deg,#3020a0,#873be8);color:white;padding:28px 20px 35px;border-radius:0 0 28px 28px}
header h1{margin:0;font-size:30px}
header p{margin-bottom:0}
main{padding:18px;max-width:600px;margin:auto}
.card{background:white;border-radius:18px;padding:18px;margin:13px 0;box-shadow:0 4px 15px #3020a015}
h2{font-size:19px}
button{border:0;border-radius:12px;background:#5733c7;color:white;padding:13px 18px;font-size:15px;cursor:pointer}
input{width:100%;padding:14px;border:1px solid #ddd;border-radius:12px;margin:8px 0;font-size:15px}
.nav{position:fixed;bottom:0;left:0;right:0;background:white;display:flex;justify-content:space-around;padding:12px 3px;box-shadow:0 -3px 15px #0001}
.nav button{background:white;color:#5133b9;padding:9px 5px;font-size:12px}
.page{display:none;padding-bottom:75px}
.page.active{display:block}
.item{padding:13px;border-bottom:1px solid #eee}
.big{font-size:40px;text-align:center;padding:15px}
small{color:#777}
</style>
</head>
<body>
<header>
<h1>💜 پاتوق ۲</h1>
<p>چت، بازی، دوستی و سرگرمی</p>
</header>
<main>
<section id="home" class="page active">
<div class="card">
<h2>به پاتوق ۲ خوش آمدی! 🌹</h2>
<p>اینجا می‌تونی سرگرم بشی و با دوستانت گپ بزنی.</p>
</div>
<div class="card">
<h2>💬 گفت‌وگو</h2>
<p>وارد بخش چت شو و پیام آزمایشی خودت رو بنویس.</p>
<button onclick="show('chat')">ورود به چت</button>
</div>
<div class="card">
<h2>🎮 بازی و سرگرمی</h2>
<p>بازی حدس عدد رو امتحان کن!</p>
<button onclick="show('games')">شروع بازی</button>
</div>
<div class="card">
<h2>👤 پروفایل من</h2>
<p id="welcome">خوش اومدی دوست پاتوقی!</p>
<button onclick="show('profile')">پروفایل</button>
</div>
</section>

<section id="chat" class="page">
<div class="card">
<h2>💬 چت پاتوق</h2>
<small>نسخه آزمایشی؛ پیام‌ها فعلاً روی همین دستگاه ذخیره می‌شوند.</small>
<div id="messages"></div>
<input id="message" placeholder="پیامت رو بنویس...">
<button onclick="send()">ارسال پیام</button>
</div>
</section>

<section id="games" class="page">
<div class="card">
<h2>🎮 حدس عدد</h2>
<div class="big">🎯</div>
<p>یک عدد بین ۱ تا ۱۰ حدس بزن.</p>
<input id="guess" type="number" min="1" max="10" placeholder="عدد تو">
<button onclick="play()">حدس بزن</button>
<p id="result"></p>
<button onclick="resetGame()">بازی دوباره</button>
</div>
</section>

<section id="profile" class="page">
<div class="card">
<div class="big">👤</div>
<h2>پروفایل من</h2>
<input id="username" placeholder="نام خودت رو وارد کن">
<button onclick="saveName()">ذخیره نام</button>
<p id="savedName"></p>
</div>
</section>
</main>

<nav class="nav">
<button onclick="show('home')">🏠 خانه</button>
<button onclick="show('chat')">💬 چت</button>
<button onclick="show('games')">🎮 بازی</button>
<button onclick="show('profile')">👤 پروفایل</button>
</nav>

<script>
function show(id){
document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
document.getElementById(id).classList.add('active');
}
function send(){
let input=document.getElementById('message');
let value=input.value.trim();
if(!value)return;
let messages=JSON.parse(localStorage.getItem('patooghMessages')||'[]');
messages.push(value);
localStorage.setItem('patooghMessages',JSON.stringify(messages));
input.value='';
renderMessages();
}
function renderMessages(){
let messages=JSON.parse(localStorage.getItem('patooghMessages')||'[]');
document.getElementById('messages').innerHTML=messages.map(m=>'<div class="item">💜 '+escapeText(m)+'</div>').join('');
}
function escapeText(s){
return s.replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}
let secret=Math.floor(Math.random()*10)+1;
function play(){
let n=Number(document.getElementById('guess').value);
let r=document.getElementById('result');
if(n<1||n>10){r.textContent='یک عدد بین ۱ تا ۱۰ وارد کن.';return;}
if(n===secret){r.textContent='آفرین! برنده شدی 🎉';}
else if(n<secret){r.textContent='عدد بزرگ‌تری امتحان کن!';}
else{r.textContent='عدد کوچک‌تری امتحان کن!';}
}
function resetGame(){
secret=Math.floor(Math.random()*10)+1;
document.getElementById('guess').value='';
document.getElementById('result').textContent='بازی جدید شروع شد!';
}
function saveName(){
let name=document.getElementById('username').value.trim();
if(!name)return;
localStorage.setItem('patooghName',name);
document.getElementById('savedName').textContent='نام شما: '+escapeText(name);
document.getElementById('welcome').textContent='خوش اومدی '+name+' عزیز!';
}
renderMessages();
let oldName=localStorage.getItem('patooghName');
if(oldName){
document.getElementById('username').value=oldName;
document.getElementById('savedName').textContent='نام شما: '+escapeText(oldName);
document.getElementById('welcome').textContent='خوش اومدی '+escapeText(oldName)+' عزیز!';
}
</script>
</body>
  </html>
  
