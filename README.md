<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Product Landing Page</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <nav class="navbar">
      <h1 class="logo">TECHGEAR.</h1>
      <ul class="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">about</a></li>
        <li><a href="#gaming-products">Product</a></li>
        <li><a href="#features">features</a></li>
        <li><a href="#buy">Contact</a></li>
      </ul>
      <a href="#buy" class="btn">Buy Now</a>
    </nav>
  </header>
  <section id="home" class="hero">
    <div class="hero-content">
      <h2>Discover the Future of Innovation</h2>
      <p>Experience unmatched performance, design, and comfort — all in one revolutionary product.</p>
      <p><b>GAMING MOUSE</b> is a precision-engineered tool that transforms every click into power, blending speed, style, and smart technology to redefine how gamers play.</p>
      <a href="#gaming-products" class="btn">Shop Now</a>
    </div>
    <div class="hero-image">
      
      <img src="mouse1.png.png" alt="Product Image" height="370px" />
    </div>
  </section>
<section id="about" class="about">
  <div class="about-content">
    <div class="about-text">
      <h2>Hundreds of Clients <span>Trust Our Company</span></h2>
      <p>
        We’ve helped countless businesses transform their ideas into reality.
        From innovative design to seamless performance — our reputation is built on excellence.
        
      </p>
      <a href="mailto:harnoor1313kaur30@gmail.com" class="btn">Hire Us Now</a>
    </div>

    <div class="about-logos">
      <div class="logo-box">A gaming mouse-where speeds meet precision and every click conqueres world 🔥
</div>
      <div class="logo-box">It aims to deliver precision, comfort, and performance for gamers seeking reliability and speed in every click.
</div>
      <div class="logo-box"><h4>BRANDS</h4>Logitech G502 HERO<br>SteelSeries Rival 105<br>Razer Cobra Wired<br>Corsair Optical</div>
      <div class="logo-box">Razer gaming mouse expresses speed, precision,and style built for true gamers.</div>
      <div class="logo-box">Razer gaming mouse innovates with advanced optical switches for ultra-fast precision.
</div>
    </div>
  </div>
</section>
  <section id="features" class="features">
    <h2 id="best">Key Features</h2>
    <div class="feature-box">
      <div class="feature">
        <h3>💡 Sleek Design</h3>
        <p>Engineered with aesthetics and comfort in mind for long-term usability.</p>
      </div>
      <div class="feature">
        <h3>⚡ Ultra Performance</h3>
        <p>Lightning-fast speed and top-tier precision with every use.</p>
      </div>
      <div class="feature">
        <h3>🔋 Long Battery</h3>
        <p>Enjoy endless hours of power with smart battery management.</p>
      </div>
    </div>
  </section>
  <section id="gaming-products" class="product-section">
  <h2 class="product-title">Our Gaming Mouse Collection</h2>

  <div class="product-grid">

    <div class="product-card">
      <img src="rezer.png" alt="RazerX Mouse" class="product-img">
      <h3 class="product-name">RazerX Pro</h3>
      <p class="product-price">₹1999.99</p>
    </div>

    <div class="product-card">
      <img src="logi.jpg.png" alt="LogiTech G502" class="product-img">
      <h3 class="product-name">LogiTech G502</h3>
      <p class="product-price">₹1571</p>
    </div>

    <div class="product-card">
      <img src="hyper.png" alt="HyperX Pulsefire" class="product-img">
      <h3 class="product-name">HyperX Pulsefire</h3>
      <p class="product-price">₹3999</p>
    </div>

    <div class="product-card">
      <img src="steel.png" alt="SteelSeries Rival 650" class="product-img">
      <h3 class="product-name">SteelSeries Rival 650</h3>
      <p class="product-price">₹2412</p>
    </div>

  </div>
</section>
  <section id="buy" class="cta">
    <h2>Ready to Upgrade?</h2>
    <p>Order now and enjoy free shipping + 24/7 support.</p>
    <a href="#" class="btn">Get Yours Today</a>
    <div class="mouse-container">
      <img src="buy.png" alt="Gaming Mouse" height="150px">
      
  </div>
  </section>
  <footer>
    <div id="heading5">
   <a href="mailto:harnoor1313kaur30@gmail.com"><i class="envelop"></i>Email id:harnoor1313kaur30@gmail.com</i></a>
  </div>
    <p>© 2025 techgear. All rights reserved.</p>
    </footer>
  
</body>
</html>

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Poppins", sans-serif;
}
header {
  background: #111;
  color: #fff;
  padding: 15px 0;
  position: sticky;
  top: 0;
  z-index: 1000;
}

.navbar {
  width: 90%;
  margin: auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  font-size: 1.9em;
  font-weight: 600;
  color: rgb(122, 213, 32);
}

.nav-links {
  list-style: none;
  display: flex;
  gap: 25px;
  font-size: 20px;
}

.nav-links a {
  text-decoration: none;
  color: #fff;
  font-weight: 500;
  transition: color 0.3s;
}

.nav-links a:hover {
  color:rgb(122, 213, 32);
}

.btn {
  background:rgb(122, 213, 32);
  color:black;
  padding: 10px 20px;
  border-radius: 25px;
  text-decoration: none;
  font-weight: 600;
  transition: 0.3s;
}

.btn:hover {
  background: rgb(138, 189, 87);
}

.hero {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  background: linear-gradient(to right, #000000, #000000);
  color: #fff;
  padding: 80px 5%;
  
}

.hero-content {
  flex: 1;
  min-width: 300px;
  padding: 20px;
}

.hero-content h2 {
  font-size: 2.5em;
  margin-bottom: 15px;
}

.hero-content p {
  color: #ccc;
  font-size: 1.1em;
  margin-bottom: 25px;
}

.hero-image {
  flex: 1;
  min-width: 300px;
  text-align: center;
  height: 400px;
}

.hero-image img {
  max-width: 90%;
  border-radius: 70px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.4);
}

/* Features */
.features {
  background: #f9f9f9;
  padding: 80px 20px;
  text-align: center;
  height: 490px;
}

.features h2 {
  font-size: 2.5em;
  margin-bottom: 30px;
}

.feature-box {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 30px;
}

.feature {
  background: #f4e5e5;
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
  width: 280px;
  transition: transform 0.3s;
}

.feature:hover {
  transform: translateY(-5px);
}
@media(max-width:768px){
  .feature-box{
    flex-direction: column;
    grid-template-columns:repeat(3,1fr);
  }
}
.product-section {
  background: #000;
  color: #fff;
  text-align: center;
  padding: 60px 20px;
  font-family: "Poppins", sans-serif;
}

.product-title {
  color: rgb(157, 249, 65);
  font-size: 2.1em;
  margin-bottom: 40px;
  text-shadow: 0 0 15px #daece4;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 30px;
  justify-items: center;
}

.product-card {
  background: rgba(20, 20, 20, 0.9);
  border-radius: 15px;
  padding: 20px;
  transition: transform 0.3s, box-shadow 0.3s;
  width: 220px;
}

.product-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 0 25px #32d219e6;
}

.product-img {
  width: 100%;
  height: auto;
  border-radius: 10px;
  margin-bottom: 15px;
}
.product-name {
  color:rgb(157, 249, 65);
  font-size: 1.2em;
  margin: 10px 0;
}
.product-price {
  font-size: 1.1em;
  color: #ccc;
  margin-top: 5px;
}

.cta {
  background:rgb(157, 249, 65);
  color: #111;
  text-align: center;
  padding: 60px 20px;
}

.cta .btn {
  background: #111;
  color: #fff;
  line-height: 5;
}

.cta .btn:hover {
  background: #222;
}
footer {
  background: #fff;
  color: #111;
  text-align: center;
  padding: 20px 0;
}
footer.heading5{
  text-align: left;
}
@media (max-width: 768px) {
  .feature-box,
  .product-container {
    flex-direction: column;
  }
  .navbar ul {
    display: none;
  }
  .hero {
    flex-direction: column;
    text-align: center;
  }
}
.about {
  background: linear-gradient(rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0.8)),
              url('https://images.unsplash.com/photo-1581090700227-1e37b190418e?auto=format&fit=crop&w=1600&q=80');
  background-size: cover;
  background-position: center;
  color: #fff;
  padding: 80px 6%;
  height: 500px;
}

.about-content {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 50px;
}

.about-text {
  flex: 1;
  min-width: 300px;
}

.about-text h2 {
  font-size: 2em;
  line-height: 1.3;
  margin-bottom: 20px;
}

.about-text span {
  color: rgb(157, 249, 65);
}

.about-text p {
  color: #ccc;
  margin-bottom: 25px;
  max-width: 450px;
}

.about-logos {
  flex: 1;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 20px;
}

.logo-box {
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.1);
  text-align: center;
  padding: 25px 10px;
  border-radius: 10px;
  font-weight: 500;
  transition: 0.3s ease;
}

.logo-box:hover {
  background: rgba(0, 255, 136, 0.15);
  transform: translateY(-5px);
}

@media (max-width: 768px) {
  .about-content {
    flex-direction: column;
    text-align: center;
  }
  .about-logos {
    grid-template-columns: repeat(2 , 1fr);
    grid-template-rows: repeat(3,1fr);
  }
}


