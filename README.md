# sizova-holdings-website
Official corporate website of SIZOVA HOLDINGS PRIVATE LIMITED
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SIZOVA HOLDINGS</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header class="header">
    <div class="logo">SIZOVA <span>HOLDINGS</span></div>
    <div class="tagline">BUILDING BUSINESSES. CREATING OPPORTUNITIES.</div>
</header>

<nav class="navbar">
    <a href="index.html">HOME</a>
    <a href="#businesses">OUR BUSINESSES</a>
    <a href="#about">ABOUT US</a>
    <a href="#contact">CONTACT</a>
</nav>

<section class="hero">
    <h1>BUILDING THE FUTURE</h1>
    <h2>THROUGH DIVERSIFIED BUSINESSES</h2>
    <p>Explore the SIZOVA HOLDINGS group of companies.</p>
    <a href="#businesses" class="btn">EXPLORE OUR BUSINESSES</a>
</section>

<section id="about" class="about">
    <h2>ABOUT SIZOVA HOLDINGS</h2>
    <p>
        SIZOVA HOLDINGS PRIVATE LIMITED is a diversified business group
        focused on developing opportunities across tourism, hospitality,
        logistics, infrastructure, marine industries, trading and services.
        We aim to deliver quality, reliability and sustainable growth
        throughout the Maldives and beyond.
    </p>
</section>

<section id="businesses" class="businesses">
    <h2>OUR BUSINESSES</h2>
    <p class="section-text">Discover our group of companies.</p>

    <div class="business-grid">

        <a class="business-card" href="journeys/index.html">
            <h3>SIZOVA JOURNEYS</h3>
            <p>Travel, tourism and destination experiences.</p>
            <span>EXPLORE →</span>
        </a>

        <a class="business-card" href="hotels/index.html">
            <h3>SIZOVA HOTELS</h3>
            <p>Hospitality, accommodation and hotel development.</p>
            <span>EXPLORE →</span>
        </a>

        <a class="business-card" href="logistics/index.html">
            <h3>SIZOVA LOGISTICS</h3>
            <p>Marine transport, cargo and logistics solutions.</p>
            <span>EXPLORE →</span>
        </a>

        <a class="business-card" href="infracorp/index.html">
            <h3>SIZOVA INFRACORP</h3>
            <p>Infrastructure, construction and development.</p>
            <span>EXPLORE →</span>
        </a>

        <a class="business-card" href="oceanic/index.html">
            <h3>SIZOVA OCEANIC</h3>
            <p>Fisheries, seafood and ocean-based industries.</p>
            <span>EXPLORE →</span>
        </a>

        <a class="business-card" href="catering/index.html">
            <h3>SIZOVA CATERING</h3>
            <p>Food services, catering and hospitality solutions.</p>
            <span>EXPLORE →</span>
        </a>

        <a class="business-card" href="tradelink/index.html">
            <h3>SIZOVA TRADELINK</h3>
            <p>General trading, supply and commercial services.</p>
            <span>EXPLORE →</span>
        </a>

    </div>
</section>

<section class="contact" id="contact">
    <h2>CONNECT WITH SIZOVA</h2>
    <p>Contact us for business opportunities, partnerships and enquiries.</p>
    <a href="https://wa.me/9607444146" class="btn">CONTACT US ON WHATSAPP</a>
    <p>Email: info@sizovaholdings.com</p>
    <p>Malé, Maldives</p>
</section>

<footer>
    <div class="footer-logo">SIZOVA HOLDINGS</div>
    <p>SIZOVA JOURNEYS | SIZOVA HOTELS | SIZOVA LOGISTICS</p>
    <p>SIZOVA INFRACORP | SIZOVA OCEANIC | SIZOVA CATERING | SIZOVA TRADELINK</p>
    <p>© 2026 SIZOVA HOLDINGS PRIVATE LIMITED. ALL RIGHTS RESERVED.</p>
</footer>

</body>
</html>
/* ==============================
   SIZOVA HOLDINGS CORPORATE SITE
   ============================== */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --blue: #1739b7;
    --dark-blue: #09183d;
    --purple: #7225bb;
    --light: #f5f7fc;
    --white: #ffffff;
    --text: #222b3b;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    color: var(--text);
    background: var(--white);
    line-height: 1.7;
}

/* HEADER */

.header {
    text-align: center;
    padding: 30px 15px;
    background: white;
}

.logo {
    font-size: 38px;
    font-weight: 900;
    letter-spacing: 2px;
    color: var(--blue);
}

.logo span {
    color: var(--purple);
}

.tagline {
    font-size: 12px;
    letter-spacing: 4px;
    color: #65708b;
    margin-top: 5px;
}

/* NAVIGATION */

.navbar {
    background: var(--dark-blue);
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    padding: 15px;
    gap: 10px;
}

.navbar a {
    color: white;
    text-decoration: none;
    font-size: 13px;
    font-weight: bold;
    padding: 10px 16px;
    transition: 0.3s;
}

.navbar a:hover {
    background: var(--purple);
    border-radius: 5px;
}

/* HERO SECTION */

.hero {
    min-height: 480px;
    padding: 100px 20px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    color: white;
    background: linear-gradient(120deg, #102c8b, #6422aa);
}

.hero h1 {
    font-size: 50px;
    font-weight: 900;
    letter-spacing: 3px;
}

.hero h2 {
    font-size: 24px;
    margin: 10px 0;
    font-weight: 600;
}

.hero p {
    margin: 20px 0;
    font-size: 17px;
}

/* BUTTON */

.btn {
    display: inline-block;
    background: white;
    color: var(--blue);
    text-decoration: none;
    font-weight: bold;
    padding: 14px 28px;
    border-radius: 5px;
    margin-top: 15px;
    transition: 0.3s;
}

.btn:hover {
    background: #e7eaff;
    transform: translateY(-2px);
}

/* ABOUT */

.about {
    max-width: 1000px;
    margin: auto;
    padding: 80px 25px;
    text-align: center;
}

.about h2,
.businesses h2,
.contact h2 {
    font-size: 32px;
    color: var(--blue);
    margin-bottom: 20px;
    font-weight: 900;
}

.about p {
    font-size: 17px;
    color: #566176;
}

/* BUSINESSES */

.businesses {
    background: var(--light);
    padding: 80px 25px;
    text-align: center;
}

.section-text {
    margin-bottom: 35px;
    color: #69758c;
}

.business-grid {
    max-width: 1200px;
    margin: auto;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
}

.business-card {
    background: white;
    text-align: left;
    padding: 35px 28px;
    text-decoration: none;
    color: var(--text);
    border-radius: 10px;
    border-bottom: 4px solid var(--purple);
    box-shadow: 0 5px 20px rgba(20, 35, 80, 0.06);
    transition: 0.3s;
}

.business-card:hover {
    transform: translateY(-7px);
    box-shadow: 0 12px 30px rgba(30, 50, 110, 0.12);
}

.business-card h3 {
    color: var(--blue);
    font-size: 19px;
    margin-bottom: 12px;
    font-weight: 900;
}

.business-card p {
    color: #667086;
    min-height: 65px;
}

.business-card span {
    display: inline-block;
    color: var(--purple);
    font-size: 13px;
    font-weight: bold;
    margin-top: 18px;
}

/* CONTACT */

.contact {
    padding: 80px 20px;
    text-align: center;
    background: white;
}

.contact p {
    margin: 12px 0;
}

.contact .btn {
    background: #1b9d67;
    color: white;
}

/* FOOTER */

footer {
    background: var(--dark-blue);
    color: white;
    text-align: center;
    padding: 40px 20px;
}

.footer-logo {
    font-size: 25px;
    font-weight: 900;
    letter-spacing: 2px;
    margin-bottom: 15px;
    color: #a7b9ff;
}

footer p {
    font-size: 12px;
    color: #d3d9ed;
    margin: 8px 0;
}

/* MOBILE RESPONSIVE */

@media (max-width: 900px) {
    .business-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .hero h1 {
        font-size: 38px;
    }
}

@media (max-width: 600px) {
    .business-grid {
        grid-template-columns: 1fr;
    }

    .logo {
        font-size: 28px;
    }

    .tagline {
        letter-spacing: 2px;
        font-size: 10px;
    }

    .hero {
        padding: 75px 18px;
    }

    .hero h1 {
        font-size: 32px;
    }

    .hero h2 {
        font-size: 19px;
    }

    .about,
    .businesses,
    .contact {
        padding: 55px 20px;
    }

    .navbar a {
        font-size: 12px;
        padding: 8px;
    }
}
