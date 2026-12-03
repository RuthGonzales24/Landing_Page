
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Form&Wood | Furniture Workshop</title>

<style>

/* RESET */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    background: #f5f6f1;
    color: #222;
    overflow-x: hidden;
}

.container {
    width: 88%;
    max-width: 1250px;
    margin: auto;
}

/* NAVIGATION */
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 28px 0;
}

.logo {
    font-size: 30px;
    font-weight: bold;
    letter-spacing: -2px;
}

.nav-links {
    display: flex;
    gap: 45px;
    font-size: 12px;
    color: #444;
}

.nav-links span,
.cart {
    cursor: default;
}

.cart {
    font-size: 22px;
}

/* HERO SECTION */
.hero {
    position: relative;
    min-height: 520px;
    padding-top: 25px;
}

/* LARGE BRAND NAME */
.hero-brand {
    font-size: clamp(70px, 13vw, 175px);
    font-weight: 500;
    letter-spacing: -10px;
    line-height: 0.9;
    white-space: nowrap;
    position: relative;
    z-index: 1;
}

.hero-subtitle {
    text-align: right;
    font-size: 24px;
    margin-top: 5px;
}

/* HERO CONTENT */
.hero-content {
    display: grid;
    grid-template-columns: 1fr 1.3fr 1fr;
    align-items: center;
    gap: 25px;
    margin-top: -20px;
    position: relative;
    z-index: 2;
}

.hero-description {
    max-width: 290px;
    font-size: 13px;
    line-height: 1.7;
    color: #555;
}

.catalog-button {
    display: block;
    background: #222;
    color: white;
    text-align: center;
    border-radius: 30px;
    padding: 14px 25px;
    margin-top: 30px;
    font-size: 13px;
    width: 100%;
}

/* MAIN CHAIR IMAGE */
.hero-chair {
    height: 370px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.hero-chair img {
    width: 100%;
    height: 100%;
    object-fit: contain;
}

/* SERVICE CARDS */
.service-cards {
    display: flex;
    gap: 15px;
    justify-content: flex-end;
}

.service-card {
    width: 150px;
    background: #222;
    padding: 8px;
    border-radius: 22px;
    color: white;
    overflow: hidden;
}

.service-card img {
    width: 100%;
    height: 120px;
    object-fit: cover;
    border-radius: 15px;
    display: block;
}

.service-card p {
    font-size: 12px;
    padding: 12px 5px 8px;
    text-align: center;
}

/* ABOUT SECTION */
.about {
    margin-top: 80px;
    padding-bottom: 80px;
}

.about-heading {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 30px;
}

.about-heading h2 {
    font-size: 36px;
    font-weight: 400;
    line-height: 1.3;
    letter-spacing: -1px;
}

.about-heading h2 span {
    color: #8b8d80;
}

.section-number {
    font-size: 20px;
    color: #777;
}

/* ABOUT GRID */
.about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 22px;
    align-items: start;
}

.about-large-image {
    height: 420px;
    border-radius: 25px;
    overflow: hidden;
}

.about-large-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.about-right {
    display: flex;
    flex-direction: column;
    gap: 25px;
}

.about-small-image {
    height: 240px;
    border-radius: 25px;
    overflow: hidden;
}

.about-small-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.about-text {
    font-size: 13px;
    line-height: 1.8;
    color: #555;
}

.about-more {
    color: #888;
    font-size: 13px;
    margin-top: 15px;
}

/* FOOTER */
footer {
    border-top: 1px solid #ddd;
    padding: 30px 0;
    display: flex;
    justify-content: space-between;
    align-items: center;
    color: #777;
    font-size: 12px;
}

/* RESPONSIVE */
@media (max-width: 900px) {

    .nav-links {
        gap: 20px;
    }

    .hero-brand {
        letter-spacing: -5px;
    }

    .hero-content {
        grid-template-columns: 1fr 1fr;
    }

    .service-cards {
        grid-column: 1 / -1;
        justify-content: center;
    }

    .hero-chair {
        height: 300px;
    }

    .about-large-image {
        height: 350px;
    }
}

@media (max-width: 600px) {

    .container {
        width: 92%;
    }

    .navbar {
        padding: 20px 0;
    }

    .logo {
        font-size: 25px;
    }

    .nav-links {
        display: none;
    }

    .hero {
        min-height: auto;
        padding-top: 35px;
    }

    .hero-brand {
        font-size: 16vw;
        letter-spacing: -5px;
    }

    .hero-subtitle {
        font-size: 17px;
    }

    .hero-content {
        grid-template-columns: 1fr;
        margin-top: 20px;
    }

    .hero-description {
        max-width: 100%;
    }

    .hero-chair {
        height: 300px;
    }

    .service-cards {
        justify-content: center;
    }

    .service-card {
        width: 45%;
        max-width: 160px;
    }

    .service-card img {
        height: 110px;
    }

    .about {
        margin-top: 60px;
    }

    .about-heading h2 {
        font-size: 28px;
    }

    .section-number {
        font-size: 14px;
    }

    .about-grid {
        grid-template-columns: 1fr;
    }

    .about-large-image {
        height: 350px;
    }

    .about-small-image {
        height: 230px;
    }

    footer {
        flex-direction: column;
        gap: 15px;
        text-align: center;
    }
}

</style>
</head>

<body>

<div class="container">

    <!-- NAVIGATION -->
    <nav class="navbar">

        <div class="logo">f&w</div>

        <div class="nav-links">
            <span>Catalog</span>
            <span>Individual order</span>
            <span>Portfolio</span>
            <span>Payment&Delivery</span>
        </div>

        <div class="cart">&#9632;</div>

    </nav>

    <!-- HERO -->
    <section class="hero">

        <h1 class="hero-brand">
            form&wood
        </h1>

        <p class="hero-subtitle">
            furniture workshop
        </p>

        <div class="hero-content">

            <!-- DESCRIPTION -->
            <div class="hero-description">

                <p>
                    Bespoke furniture made for interiors that
                    value quality, texture, and thoughtful
                    design. From concept to final detail —
                    every piece is built to last and made
                    to be lived with.
                </p>

                <span class="catalog-button">
                    Go to catalog
                </span>

            </div>

            <!-- MAIN CHAIR -->
            <div class="hero-chair">

                <img
                    src="https://images.unsplash.com/photo-1598300053653-7d9b7a4a9a7d?auto=format&fit=crop&w=1000&q=85"
                    alt="Wooden furniture chair">

            </div>

            <!-- SERVICE CARDS -->
            <div class="service-cards">

                <div class="service-card">

                    <img
                        src="https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?auto=format&fit=crop&w=500&q=85"
                        alt="Ready made furniture">

                    <p>Ready to buy &#8594;</p>

                </div>

                <div class="service-card">

                    <img
                        src="https://images.unsplash.com/photo-1601058268499-e52658b8bb88?auto=format&fit=crop&w=500&q=85"
                        alt="Custom furniture">

                    <p>Custom order &#8594;</p>

                </div>

            </div>

        </div>

    </section>

    <!-- ABOUT SECTION -->
    <section class="about">

        <div class="about-heading">

            <h2>
                <span>Elegant furniture</span><br>
                for sophisticated interiors
            </h2>

            <div class="section-number">
                01 / About us
            </div>

        </div>

        <div class="about-grid">

            <!-- LARGE INTERIOR IMAGE -->
            <div class="about-large-image">

                <img
                    src="https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?auto=format&fit=crop&w=1200&q=85"
                    alt="Elegant bedroom interior">

            </div>

            <!-- RIGHT SIDE -->
            <div class="about-right">

                <div class="about-small-image">

                    <img
                        src="https://images.unsplash.com/photo-1616627451515-cbc80e7ece35?auto=format&fit=crop&w=1200&q=85"
                        alt="Wood furniture craftsmanship">

                </div>

                <div class="about-text">

                    <p>
                        We create furniture with thoughtful
                        architecture, clean lines, and attention
                        to detail — for those who choose not
                        just interiors, but a quality of life.
                    </p>

                    <br>

                    <p>
                        We believe all furniture should feel
                        good, look strong, and last beyond trends.
                    </p>

                    <div class="about-more">
                        More about Form&Wood &#8594;
                    </div>

                </div>

            </div>

        </div>

    </section>

    <!-- FOOTER -->
    <footer>

        <p>f&w — furniture workshop</p>

        <p>Crafted with care.</p>

        <p>© 2026 Form&Wood</p>

    </footer>

</div>

</body>
</html>
