<!--
Project: Shaping Future Hujra (Luxury Business Website)
How to use:
1. Create a folder named: shaping-future-hujra
2. Inside it, create these files and paste the code accordingly.
3. Upload folder to GitHub or open index.html directly.
-->

<!-- ======================= index.html ======================= -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shaping Future Hujra</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="navbar">
    <div class="logo">Shaping Future Hujra</div>
    <nav>
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#pricing">Pricing</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section id="home" class="hero">
    <h1>Luxury Hujra Designs</h1>
    <p>Premium traditional spaces crafted for the modern future.</p>
    <button onclick="scrollToSection('pricing')">View Pricing</button>
  </section>

  <section id="about" class="section">
    <h2>About Us</h2>
    <p>
      Shaping Future Hujra specializes in designing and building high-quality
      luxury hujras that blend tradition with modern elegance. Our mission is
      to create comfortable, beautiful, and culturally rich gathering spaces.
    </p>
  </section>

  <section id="services" class="section dark">
    <h2>Our Services</h2>
    <div class="cards">
      <div class="card">
        <h3>Custom Hujra Design</h3>
        <p>Tailor-made luxury hujras designed to your taste.</p>
      </div>
      <div class="card">
        <h3>Interior Decoration</h3>
        <p>Premium carpets, seating, lighting, and wall finishes.</p>
      </div>
      <div class="card">
        <h3>Full Construction</h3>
        <p>From foundation to final luxury finishing.</p>
      </div>
    </div>
  </section>

  <section id="pricing" class="section">
    <h2>Hujra Packages (SAR)</h2>
    <div class="cards">
      <div class="card price">
        <h3>Basic Hujra</h3>
        <p class="amount">3,000 SAR</p>
        <ul>
          <li>Standard seating</li>
          <li>Basic lighting</li>
          <li>Simple interior</li>
        </ul>
      </div>
      <div class="card price featured">
        <h3>Premium Hujra</h3>
        <p class="amount">7,500 SAR</p>
        <ul>
          <li>Luxury seating</li>
          <li>Decor lighting</li>
          <li>Wall design</li>
        </ul>
      </div>
      <div class="card price">
        <h3>Royal Hujra</h3>
        <p class="amount">15,000 SAR</p>
        <ul>
          <li>Full luxury interior</li>
          <li>Premium carpets</li>
          <li>Custom design</li>
        </ul>
      </div>
    </div>
  </section>

  <section id="contact" class="section dark">
    <h2>Contact Us</h2>
    <form class="contact-form" onsubmit="handleSubmit(event)">
      <input type="text" placeholder="Your Name" required />
      <input type="email" placeholder="Your Email" required />
      <textarea placeholder="Your Message" required></textarea>
      <button type="submit">Send Message</button>
    </form>
    <p id="formMessage" class="form-message"></p>
  </section>

  <footer class="footer">
    <p>© 2026 Shaping Future Hujra. All rights reserved.</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>


<!-- ======================= styles.css ======================= -->
/* Create a separate file named styles.css and paste below */

body {
  margin: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: #0b0b0b;
  color: #fff;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 40px;
  background: rgba(0,0,0,0.9);
  position: sticky;
  top: 0;
}

.navbar a {
  color: gold;
  margin-left: 20px;
  text-decoration: none;
  font-weight: bold;
}

.logo {
  color: gold;
  font-size: 22px;
  font-weight: bold;
}

.hero {
  height: 90vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.8));
}

.hero h1 {
  font-size: 48px;
  color: gold;
}

.hero button {
  padding: 12px 28px;
  background: gold;
  border: none;
  font-weight: bold;
  cursor: pointer;
  margin-top: 20px;
}

.section {
  padding: 80px 40px;
  text-align: center;
}

.section.dark {
  background: #111;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 25px;
  margin-top: 40px;
}

.card {
  background: #1a1a1a;
  padding: 30px;
  border-radius: 12px;
  border: 1px solid rgba(255,215,0,0.3);
}

.card.price .amount {
  font-size: 28px;
  color: gold;
  font-weight: bold;
}

.featured {
  transform: scale(1.05);
  border: 2px solid gold;
}

.contact-form {
  max-width: 500px;
  margin: auto;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.contact-form input,
.contact-form textarea {
  padding: 12px;
  border-radius: 6px;
  border: none;
}

.contact-form button {
  padding: 12px;
  background: gold;
  border: none;
  font-weight: bold;
  cursor: pointer;
}

.footer {
  text-align: center;
  padding: 20px;
  background: #000;
  color: gold;
}

.form-message {
  margin-top: 15px;
  color: lightgreen;
}


<!-- ======================= script.js ======================= -->
// Create a separate file named script.js and paste below

function scrollToSection(id) {
  document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
}
:root {
  --bg-primary: #0d1117;
  --bg-secondary: #161b22;
  --border-color: #30363d;
  --text-primary: #e6edf3;
  --text-secondary: #7d8590;
  --accent: #238636;
  --accent-hover: #2ea043;
  --danger: #da3633;
}
function handleSubmit(event) {
  event.preventDefault();
  document.getElementById('formMessage').textContent =
    'Message sent successfully! We will contact you soon.';
  event.target.reset();
}
