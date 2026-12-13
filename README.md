
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hey Nasimaaa ❤️</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;display:grid;place-items:center;
 background:linear-gradient(135deg,#260d2c,#9b356a);
 font-family:Arial,sans-serif;color:white;padding:20px;
}
.card{
 max-width:420px;width:100%;text-align:center;
 padding:30px 22px;border-radius:25px;
 background:#ffffff18;border:1px solid #ffffff40;
 box-shadow:0 15px 40px #0005;
}
h1{color:#ffc3df;font-size:36px}
p{font-size:17px;line-height:1.7}
button{
 border:0;border-radius:30px;padding:13px 20px;
 margin:7px;background:#ffc1dd;color:#45152f;
 font-weight:bold;font-size:16px;cursor:pointer;
}
#reply{color:#ffd1e5;font-size:20px;margin-top:20px}
.hidden{display:none}
</style>
</head>
<body>
<div class="card">
 <div style="font-size:55px">🧸💗</div>
 <h1>Hey Nasimaaa!</h1>
 <h2>Ek complaint hai 😂</h2>

 <p>
 Tum bina permission smile chura leti ho! 😒<br>
 Tumse baat karke mood achha ho jata hai! 😂<br>
 Aur ab phone check karne ki aadat lag gayi hai! 📱
 </p>

 <h2>Ab compensation kaun dega? 🤣</h2>

 <button onclick="yes()">Main dungi ❤️</button>
 <button onclick="no()">Bilkul nahi 😜</button>

 <div id="reply"></div>

 <div id="extra" class="hidden">
  <h2>Case solved! 😎💕</h2>
  <p>Compensation mein ek cute si smile chahiye! 😁</p>
  <p>Waise tum thodi dangerous ho...
  Hasa-hasa kar aadat laga deti ho! 😂❤️</p>
  <div style="font-size:35px">💗🌸✨</div>
 </div>
</div>

<script>
function yes(){
 document.getElementById("reply").innerHTML=
 "Deal accepted! 😂❤️";
 document.getElementById("extra").classList.remove("hidden");
}
function no(){
 document.getElementById("reply").innerHTML=
 "Objection rejected! Smile toh deni padegi! 🤣💕";
}
</script>
</body>
</html>
