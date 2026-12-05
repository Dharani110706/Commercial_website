<<<<<<< HEAD
# Commercial_website
=======
# Ex02 Commercial Website
## Date:19/11/2026

## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM
index.html
```
<!DOCTYPE html>
<html>
<head>
    <title>SHOPIFY - Online Shopping</title>
    <link rel="stylesheet" href="style.css">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>

<body>

    <!-- Navigation Bar -->
    <header>
        <div class="logo">SHOPIFY</div>

        <nav>
            <a href="#home">Home</a>
            <a href="#products">Products</a>
            <a href="#about">About</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- Home Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <h1>Discover Your Style</h1>
            <p>Find the best products at affordable prices.</p>
            <a href="#products" class="shop-btn">Shop Now</a>
        </div>
    </section>

    <!-- Products Section -->
    <section class="products" id="products">

        <h2>Our Products</h2>
        <p class="subtitle">Explore our latest collections</p>

        <div class="product-container">

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=500" alt="Shoes">
                <h3>Sports Shoes</h3>
                <p>Comfortable and stylish shoes.</p>
                <h4>₹1,499</h4>
                <button>Add to Cart</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=500" alt="Watch">
                <h3>Smart Watch</h3>
                <p>Modern watches for everyone.</p>
                <h4>₹2,499</h4>
                <button>Add to Cart</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1548036328-c9fa89d128fa?w=500" alt="Handbag">
                <h3>Handbag</h3>
                <p>Elegant bags for daily use.</p>
                <h4>₹1,899</h4>
                <button>Add to Cart</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=500" alt="T-shirt">
                <h3>Casual T-Shirt</h3>
                <p>Trendy and comfortable outfits.</p>
                <h4>₹799</h4>
                <button>Add to Cart</button>
            </div>

        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <h2>About SHOPIFY</h2>
        <p>
            SHOPIFY is an online shopping destination that offers
            quality products at affordable prices. Our goal is to
            provide customers with a simple and enjoyable shopping experience.
        </p>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <h3>SHOPIFY</h3>
        <p>Email: shopify@example.com</p>
        <p>Contact: +91 9876543210</p>
        <p>Designed by: YOUR NAME</p>
        <p>Register Number: YOUR REGISTER NUMBER</p>
        <p class="copyright">© 2026 SHOPIFY. All Rights Reserved.</p>
    </footer>

</body>
</html>
```

style.css
```

/* General Styling */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

html {
    scroll-behavior: smooth;
}

body {
    background-color: #f5f5f5;
}

/* Navigation Bar */
header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: #172554;
    padding: 20px 8%;
    color: white;
    flex-wrap: wrap;
}

.logo {
    font-size: 28px;
    font-weight: bold;
    color: #facc15;
}

nav {
    display: flex;
    gap: 25px;
}

nav a {
    text-decoration: none;
    color: white;
    font-size: 16px;
}

nav a:hover {
    color: #facc15;
}

/* Hero Section */
.hero {
    background: linear-gradient(
        rgba(0, 0, 0, 0.5),
        rgba(0, 0, 0, 0.5)
    ),
    url("https://images.unsplash.com/photo-1441986300917-64674bd600d8?w=1200");

    background-size: cover;
    background-position: center;
    height: 400px;

    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
    color: white;
}

.hero-content h1 {
    font-size: 45px;
    margin-bottom: 15px;
}

.hero-content p {
    font-size: 18px;
    margin-bottom: 25px;
}

.shop-btn {
    background-color: #facc15;
    color: #172554;
    padding: 12px 25px;
    text-decoration: none;
    border-radius: 5px;
    font-weight: bold;
}

/* Products Section */
.products {
    padding: 50px 8%;
    text-align: center;
}

.products h2 {
    font-size: 32px;
    color: #172554;
}

.subtitle {
    margin: 12px 0 30px;
    color: #666;
}

/* Flexbox Product Container */
.product-container {
    display: flex;
    justify-content: center;
    align-items: stretch;
    flex-wrap: wrap;
    gap: 25px;
}

/* Product Cards */
.product-card {
    background-color: white;
    width: 240px;
    padding: 15px;
    border-radius: 10px;
    box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);

    display: flex;
    flex-direction: column;
    align-items: center;
}

.product-card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 8px;
}

.product-card h3 {
    margin: 15px 0 8px;
    color: #172554;
}

.product-card p {
    color: #666;
    margin-bottom: 12px;
}

.product-card h4 {
    color: #e11d48;
    font-size: 20px;
    margin-bottom: 15px;
}

.product-card button {
    background-color: #172554;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 5px;
    cursor: pointer;
}

.product-card button:hover {
    background-color: #facc15;
    color: #172554;
}

/* About Section */
.about {
    background-color: #e0e7ff;
    padding: 45px 10%;
    text-align: center;
}

.about h2 {
    color: #172554;
    margin-bottom: 15px;
}

.about p {
    line-height: 1.8;
    color: #444;
}

/* Footer */
footer {
    background-color: #172554;
    color: white;
    text-align: center;
    padding: 30px 15px;
    line-height: 2;
}

footer h3 {
    color: #facc15;
    font-size: 25px;
}

.copyright {
    margin-top: 15px;
    border-top: 1px solid #64748b;
    padding-top: 12px;
}

/* Responsive Design */
@media (max-width: 600px) {

    header {
        flex-direction: column;
        gap: 15px;
    }

    nav {
        flex-wrap: wrap;
        justify-content: center;
        gap: 15px;
    }

    .hero-content h1 {
        font-size: 30px;
    }

    .product-container {
        flex-direction: column;
        align-items: center;
    }

    .product-card {
        width: 100%;
        max-width: 320px;
    }
}
```

## OUTPUT

![Website Output](./output1.png)

![Website Output](./output2.png)

## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.
>>>>>>> 2f1482e (Initial commit)
