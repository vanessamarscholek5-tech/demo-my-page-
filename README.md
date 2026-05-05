# demo-my-page-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vanessa Marscholek</title>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

html{
  scroll-behavior:smooth;
}

body{
  font-family: Arial, sans-serif;
  background:#faf8ff;
  color:#222;
  line-height:1.6;
}

nav{
  position:fixed;
  width:100%;
  top:0;
  background:white;
  padding:20px 40px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  border-bottom:1px solid #eee;
}

nav ul{
  display:flex;
  list-style:none;
  gap:20px;
}

nav a{
  text-decoration:none;
  color:#7a4dff;
}

.logo{
  font-weight:bold;
  font-size:20px;
}

section{
  padding:100px 40px;
}

.hero{
  min-height:100vh;
  display:flex;
  flex-direction:column;
  justify-content:center;
}

.hero h1{
  font-size:4rem;
  margin-bottom:20px;
}

.hero p{
  max-width:600px;
  font-size:1.2rem;
}

.button{
  display:inline-block;
  margin-top:20px;
  padding:12px 24px;
  background:#7a4dff;
  color:white;
  text-decoration:none;
  border-radius:8px;
}

.gallery-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:20px;
  margin-top:30px;
}

.gallery-grid img{
  width:100%;
  border-radius:10px;
}

.about{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:40px;
  align-items:center;
}

.about img{
  width:100%;
  border-radius:20px;
}

.contact a{
  color:#7a4dff;
  font-size:20px;
}

footer{
  padding:40px;
  text-align:center;
  border-top:1px solid #eee;
}

footer a{
  margin:0 10px;
  color:#7a4dff;
  text-decoration:none;
}

@media(max-width:768px){
  nav{
    flex-direction:column;
    gap:20px;
  }

  nav ul{
    flex-direction:column;
    text-align:center;
  }

  .hero h1{
    font-size:2.5rem;
  }

  .about{
    grid-template-columns:1fr;
  }
}
</style>
</head>
<body>

<nav>
  <div class="logo">Vanessa Marscholek</div>
  <ul>
    <li><a href="#home">Home</a></li>
    <li><a href="#gallery">Gallery</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<section class="hero" id="home">
  <h1>Vanessa Marscholek</h1>
  <p>
    Figurative paintings exploring identity, self-determination and female freedom.
  </p>
  <a href="#gallery" class="button">View Portfolio</a>
</section>

<section id="gallery">
  <h2>Gallery</h2>

  <div class="gallery-grid">
    <img src="art1.jpg" alt="">
    <img src="art2.jpg" alt="">
    <img src="art3.jpg" alt="">
    <img src="art4.jpg" alt="">
  </div>
</section>

<section id="about">
  <div class="about">
    <img src="about.jpg" alt="Vanessa Marscholek">

    <div>
      <h2>About</h2>

      <p>
        Vanessa Marscholek lives and works in Hamburg. Since 2023, she has been studying Art Therapy (B.A.) at the Medical School Hamburg, Campus Arts and Social Change.
      </p>

      <br>

      <p>
        Her figurative paintings explore identity, self-determination, and female freedom.
      </p>

      <br>

      <h3>Selected exhibitions</h3>

      <p>10/2024 – Habibi Atelier, Hamburg</p>
      <p>07/2025 – FemArt, Hamburg</p>
      <p>09/2025 – HAAM, Hamburg</p>
      <p>11/2025 – Habibi Atelier, Hamburg</p>
      <p>01/2026 – 07/2026 – Kulturbunker Bonn</p>
    </div>
  </div>
</section>

<section class="contact" id="contact">
  <h2>Contact</h2>

  <p>Instagram:</p>

  <a href="https://www.instagram.com/vanessamarscholek/" target="_blank">
    @vanessamarscholek
  </a>
</section>

<footer>
  <a href="#">Impressum</a>
  <a href="#">Datenschutz</a>
</footer>

</body>
</html>
