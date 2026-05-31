<h1>Gernell's Barber Studio</h1>
<p>My website is coming soon.</p>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Gernell's Barber Studio</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

body{
background:#0f0f0f;
color:white;
}

header{
padding:20px 8%;
display:flex;
justify-content:space-between;
align-items:center;
background:#111;
position:sticky;
top:0;
z-index:1000;
}

.logo{
font-size:1.6rem;
font-weight:700;
color:#d4af37;
}

nav a{
text-decoration:none;
color:white;
margin-left:20px;
transition:.3s;
}

nav a:hover{
color:#d4af37;
}

.hero{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
padding:20px;
background:linear-gradient(rgba(0,0,0,.7),rgba(0,0,0,.7)),
url('https://images.unsplash.com/photo-1622286342621-4bd786c2447c?auto=format&fit=crop&w=1200&q=80');
background-size:cover;
background-position:center;
}

.hero h1{
font-size:3.5rem;
margin-bottom:15px;
}

.hero span{
color:#d4af37;
}

.hero p{
font-size:1.1rem;
max-width:600px;
margin:auto;
margin-bottom:30px;
}

.btn{
display:inline-block;
padding:14px 32px;
background:#d4af37;
color:black;
text-decoration:none;
font-weight:600;
border-radius:50px;
}

section{
padding:80px 10%;
}

.section-title{
text-align:center;
font-size:2.5rem;
margin-bottom:50px;
color:#d4af37;
}

.services{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
}

.card{
background:#181818;
padding:30px;
border-radius:15px;
transition:.3s;
}

.card:hover{
transform:translateY(-8px);
}

.card h3{
color:#d4af37;
margin-bottom:10px;
}

.about{
text-align:center;
max-width:800px;
margin:auto;
line-height:1.8;
}

.contact{
text-align:center;
line-height:2;
font-size:1.1rem;
}

footer{
background:#111;
text-align:center;
padding:25px;
color:#999;
}

</style>
</head>

<body>

<header>
<div class="logo">💈 Gernell's Barber Studio</div>

<nav>
<a href="#services">Services</a>
<a href="#about">About</a>
<a href="#contact">Contact</a>
</nav>
</header>

<section class="hero">
<div>
<h1>Fresh Cuts.<br><span>Sharp Confidence.</span></h1>

<p>
Professional barber services with attention to detail,
clean fades, sharp lineups and modern styles.
</p>

<a class="btn" href="tel:+5927467605">
Book Now
</a>
</div>
</section>

<section id="services">

<h2 class="section-title">Services</h2>

<div class="services">

<div class="card">
<h3>Skin Fades</h3>
<p>Clean modern fades with precision finishing.</p>
</div>

<div class="card">
<h3>Haircuts</h3>
<p>Professional cuts tailored to your style.</p>
</div>

<div class="card">
<h3>Beard Grooming</h3>
<p>Sharp beard shaping and detailed lineups.</p>
</div>

<div class="card">
<h3>Kids Haircuts</h3>
<p>Fresh styles for the next generation.</p>
</div>

</div>

</section>

<section id="about">

<h2 class="section-title">About Me</h2>

<div class="about">

<p>
Welcome to Gernell's Barber Studio. My goal is simple:
give every client a fresh look, a confidence boost,
and a professional barber experience. Every cut is done
with care, precision and attention to detail.
</p>

</div>

</section>

<section id="contact">

<h2 class="section-title">Contact</h2>

<div class="contact">

<p>📞 746-7605</p>

<p>📧 gernellseecharranxx21@gmail.com</p>

<p>📍 Guyana</p>

</div>

</section>

<footer>
© 2026 Gernell's Barber Studio. All Rights Reserved.
</footer>

</body>
</html>