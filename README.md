# Demo-
It's a demo website 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NEYMAR'S CUTZZ</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    background:#111;
    color:#fff;
}

header{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    background:linear-gradient(rgba(0,0,0,.7),rgba(0,0,0,.7)),
    url('https://images.unsplash.com/photo-1622286342621-4bd786c2447c?auto=format&fit=crop&w=1600&q=80');
    background-size:cover;
    background-position:center;
}

header h1{
    font-size:60px;
    color:#FFD700;
}

header p{
    font-size:22px;
    margin:15px 0;
}

.btn{
    display:inline-block;
    padding:14px 30px;
    background:#FFD700;
    color:#000;
    text-decoration:none;
    border-radius:30px;
    font-weight:bold;
}

section{
    padding:70px 10%;
}

h2{
    color:#FFD700;
    text-align:center;
    margin-bottom:30px;
}

.services{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:20px;
}

.card{
    background:#1f1f1f;
    padding:25px;
    border-radius:10px;
    text-align:center;
    transition:.3s;
}

.card:hover{
    transform:translateY(-8px);
    background:#2d2d2d;
}

.contact{
    text-align:center;
    background:#181818;
}

footer{
    text-align:center;
    padding:20px;
    background:#000;
    color:#aaa;
}
</style>

</head>
<body>

<header>
<div>
<h1>NEYMAR'S CUTZZ</h1>
<p>Premium Haircut • Beard Styling • Hair Spa</p>

<a class="btn" href="tel:9345110077">Call Now</a>
</div>
</header>

<section>
<h2>Our Services</h2>

<div class="services">

<div class="card">
<h3>✂ Hair Cut</h3>
<p>Modern & Stylish Haircuts</p>
</div>

<div class="card">
<h3>🧔 Beard Styling</h3>
<p>Professional Beard Trim & Shape</p>
</div>

<div class="card">
<h3>💇 Hair Styling</h3>
<p>Trending Hairstyles</p>
</div>

<div class="card">
<h3>🧴 Hair Spa</h3>
<p>Healthy & Smooth Hair Treatment</p>
</div>

</div>
</section>

<section class="contact">

<h2>Contact Us</h2>

<p><strong>Shop Name:</strong> NEYMAR'S CUTZZ</p>
<br>

<p><strong>Address:</strong><br>
Molachur, Sunguvarchatram</p>

<br>

<p><strong>Phone:</strong><br>
<a href="tel:9345110077" style="color:#FFD700;text-decoration:none;">
9345110077
</a></p>

<br>

<a class="btn" href="https://wa.me/919345110077">
Book on WhatsApp
</a>

</section>

<footer>
© 2026 NEYMAR'S CUTZZ | All Rights Reserved
</footer>

</body>
</html>
