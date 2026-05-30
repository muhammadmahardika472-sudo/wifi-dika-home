<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dika_Home Premium WiFi</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    overflow:hidden;
    background:linear-gradient(-45deg,#0f172a,#1e40af,#2563eb,#06b6d4);
    background-size:400% 400%;
    animation:bgMove 12s ease infinite;
}

@keyframes bgMove{
    0%{background-position:0% 50%;}
    50%{background-position:100% 50%;}
    100%{background-position:0% 50%;}
}

.circle{
    position:absolute;
    border-radius:50%;
    background:rgba(255,255,255,0.15);
    animation:float 8s infinite ease-in-out;
}

.c1{
    width:200px;
    height:200px;
    top:10%;
    left:10%;
}

.c2{
    width:300px;
    height:300px;
    bottom:-100px;
    right:-50px;
}

@keyframes float{
    50%{
        transform:translateY(-25px);
    }
}

.card{
    width:90%;
    max-width:430px;
    padding:35px;
    border-radius:30px;
    background:rgba(255,255,255,0.12);
    backdrop-filter:blur(18px);
    border:1px solid rgba(255,255,255,0.2);
    box-shadow:0 25px 50px rgba(0,0,0,0.35);
    text-align:center;
    color:white;
    z-index:1;
}

.logo{
    font-size:75px;
    margin-bottom:10px;
    animation:pulse 2s infinite;
}

@keyframes pulse{
    50%{
        transform:scale(1.08);
    }
}

h1{
    font-size:30px;
}

.subtitle{
    opacity:.8;
    margin-bottom:20px;
}

.clock{
    font-size:30px;
    font-weight:700;
    margin:15px 0;
    color:#fff;
}

input{
    width:100%;
    padding:14px;
    margin-top:12px;
    border:none;
    border-radius:14px;
    background:rgba(255,255,255,0.15);
    color:white;
    outline:none;
    font-size:15px;
}

input::placeholder{
    color:rgba(255,255,255,.7);
}

button{
    width:100%;
    margin-top:18px;
    padding:14px;
    border:none;
    border-radius:14px;
    background:linear-gradient(135deg,#38bdf8,#2563eb);
    color:white;
    font-size:16px;
    font-weight:600;
    cursor:pointer;
    transition:.3s;
}

button:hover{
    transform:translateY(-3px);
}

.info{
    margin-top:20px;
    padding:12px;
    border-radius:12px;
    background:rgba(255,255,255,.1);
}

.footer{
    margin-top:20px;
    font-size:12px;
    opacity:.7;
}
</style>
</head>
<body>

<div class="circle c1"></div>
<div class="circle c2"></div>

<div class="card">

<div class="logo">📶</div>

<h1>Dika_Home</h1>
<p class="subtitle">Premium WiFi Experience</p>

<div class="clock" id="clock">00:00:00</div>

<input type="text" placeholder="Nama Pengguna">

<input type="password" placeholder="Masukkan Password">

<button onclick="masukWifi()">
Masuk ke Jaringan
</button>

<div class="info">
🚀 Kecepatan Hingga 100 Mbps
</div>

<div class="footer">
© 2026 Dika_Home Premium Network
</div>

</div>

<script>
function updateClock(){
    const now = new Date();
    document.getElementById("clock").innerHTML =
    now.toLocaleTimeString("id-ID");
}
setInterval(updateClock,1000);
updateClock();

function masukWifi(){
    alert("Selamat Datang di Dika_Home Premium WiFi");
}
</script>

</body>
</html>
