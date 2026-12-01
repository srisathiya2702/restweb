# Ex.06 Complex Problem: Restaurant Website
## Date:01.12.2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
home.html
<html>
    <head>
    <title>SPICY GARDEN - Home</title>
    <link rel="stylesheet" href="home.css">
</head>
<body>
<img src="Restaurant.jpg" class="background">
<header>
    <div class="logo">SPICY GARDEN</div>
    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>
</header>
<section class="TITLE">
    <h1>SPICY GARDEN</h1>
    <h2>Good Food, Good Mood!</h2>
    <p>
        Discover the magic of Indian flavours.<br>
        Fresh ingredients, delicious recipes
        and unforgettable taste.
    </p>
</section>
<div class="quote-text">
    <p>"Every Meal Has a Story to Tell."</p>
</div>
<div class="offer-text">
    <h2>Grand Opening Special</h2>
    <p>Celebrate delicious moments with Spice Garden!</p>
    <h3>20% OFF</h3>
    <p>Enjoy our special dishes on your first visit.</p>
</div>
<h1 class="heading">WELCOME TO OUR RESTAURANT</h1>
<div class="about">
    <h2>Welcome to Spicy Garden</h2>
    <p>
        Discover a world of delicious flavours at Spicy Garden.
        From traditional Indian biryani and crispy dosa to
        tasty pizzas and sweet desserts, every dish is prepared
        with fresh ingredients and special care.
    </p>
</div>
<footer class="f">
    <p>&copy; 2026 Spicy Garden Restaurant|SRI SATHIYA - 26018933</p>
</footer>
</body>
</html>

menu.html
<html>
<head>
    <title>SPICY GARDEN - Menu</title>
    <link rel="stylesheet" href="menu.css">
</head>
<body>
<header>
    <div class="logo">SPICY GARDEN</div>
    <nav>
        <a href="home.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Team</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>
<h1 class="heading">OUR SPECIAL MENU</h1>
<div class="cards">
    <div class="card">
        <img src="briyani.jpg">
        <h2>Chicken Biryani</h2>
        <p>Rich and spicy rice</p>
        <p class="price">Rs. 220</p>
    </div>
    <div class="card">
        <img src="dosa.jpg">
        <h2>Masala Dosa</h2>
        <p>Crispy and delicious</p>
        <p class="price">Rs. 90</p>
    </div>
    <div class="card">
        <img src="pizza.jpg">
        <h2>Cheese Pizza</h2>
        <p>Loaded with cheese</p>
        <p class="price">Rs. 180</p>
    </div>
    <div class="card">
        <img src="dessert.jpg">
        <h2>Sweet Dessert</h2>
        <p>A perfect sweet ending</p>
        <p class="price">Rs. 120</p>
    </div>
    <div class="card">
        <img src="panner.jpg">
        <h2>Paneer Butter Masala</h2>
        <p>Soft paneer in creamy gravy</p>
        <p class="price">Rs. 200</p>
    </div>
    <div class="card">
        <img src="friedrice.jpg">
        <h2>Veg Fried Rice</h2>
        <p>Fresh vegetables and rice</p>
        <p class="price">Rs. 140</p>
    </div>
    <div class="card">
        <img src="noodles.jpg">
        <h2>Chicken Noodles</h2>
        <p>Delicious spicy noodles</p>
        <p class="price">Rs. 170</p>
    </div>
    <div class="card">
        <img src="sandwich.jpg">
        <h2>Grilled Sandwich</h2>
        <p>Toasted with fresh fillings</p>
        <p class="price">Rs. 100</p>
    </div>
    <div class="card">
        <img src="fries.jpg">
        <h2>French Fries</h2>
        <p>Golden and crispy fries</p>
        <p class="price">Rs. 80</p>
    </div>
    <div class="card">
        <img src="icecream.jpg">
        <h2>Chocolate Ice Cream</h2>
        <p>Rich and creamy delight</p>
        <p class="price">Rs. 90</p>
    </div>
    <div class="card">
        <img src="naan.jpg">
        <h2>Gulab Jamun</h2>
        <p>Soft and sweet traditional treat</p>
        <p class="price">Rs. 70</p>
    </div>
    <div class="card">
        <img src="juice.jpg">
        <h2>Fresh Fruit Juice</h2>
        <p>Refreshing natural juice</p>
        <p class="price">Rs. 60</p>
    </div>
</div>
<footer>
    <p>© 2026 Spicy Garden Restaurant</p>
</footer>
</body>
</html>

admin.html
<html>
<head>
    <title>Our SOCIETY</title>
    <link rel="stylesheet" href="admin.css">
</head>
<body>
<img src="Restaurant.jpg" class="background">
<header>
    <div class="logo">SPICY GARDEN</div>
    <nav>
        <a href="home.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Team</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>
<h1 class="heading">MEET OUR SOCIETY</h1>
<div class="cards">
    <div class="card">
        <img src="sathya.jpeg"width ="150">
        <h2>Sri Sathiya</h2>
        <p>Restaurant Founder</p>
    </div>
    <div class="card">
        <img src="vijay.jpg">
        <h2>Vijay</h2>
        <p>Head Chef</p>
    </div>
    <div class="card">
        <img src="images.jpg">
        <h2>Keerthy</h2>
        <p>Food Supervisor</p>
    </div>
    <div class="card">
        <img src="Mamitha.jpg" width="150">
        <h2>Mamitha</h2>
        <p>Assistant chef</p>
    </div>
    <div class="card">
        <img src="dhuru.jpg">
        <h2>Dhuruv</h2>
        <p>Manager</p>
    </div>
    <div class="card">
        <img src="sivakar.jpg">
        <h2>Siva</h2>
        <p>Assistant manager</p>
    </div>
</div>
<footer>
    © 2026 Spicy Garden Restaurant
</footer>
</body>
</html>

contact.html
<html>
<head>
    <title>Contact Us</title>
   <link rel="stylesheet" href="contact.css">
</head>
<body>
<header>
    <div class="logo">SPICY GARDEN</div>
    <nav>
        <a href="home.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Team</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>
<h1 class="heading">GET IN TOUCH</h1>
<div class="contact-box">
    <h2>Visit Our Restaurant</h2>
    <p><b>Address:</b></p>
    <p>Spicy Garden Restaurant,</p>
    Main Road, Arakkonam,<br>
    Tamil Nadu, India.</p>
    <h2>Contact Details</h2>
    <p><b>Phone:</b> +91 98765 43210</p>
    <p><b>Email:</b> spicygarden@gmail.com</p>
    <p><b>Opening Hours:</b> 10 AM - 10 PM</p>
</div>
<footer>
    © 2026 Spicy Garden Restaurant | SRI SATHIYA - 26018933
</footer>
</body>
</html>

home.css
body {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    background-image: url("Restaurant.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
    font-family: Arial, sans-serif;
}
.background {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
}
header {
    background:Grey;
    padding: 22px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}
.logo {
    color:Orange;
    font-size: 30px;
    font-weight: bold;
}
nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
    font-size: 16px;
}
nav a:hover {
    color:Yellow;
}
.TITLE {
    margin: 65px 30px 25px;
}
.TITLE h1 {
    color:skyblue;
    font-size: 65px;
}
.TITLE h2 {
    font-size: 27px;
    margin: 12px 0;
}
.TITLE p {
    font-size: 19px;
}
.quote-text {
    text-align: center;
    font-size: 23px;
    font-style: italic;
    margin: 30px;
}
.offer-text {
    background:whitesmoke;
    color:aqua;
    width: 360px;
    padding: 22px;
    margin: 30px;
    text-align: center;
}
.offer-text h2 {
    margin-bottom: 12px;
}
.offer-text h3 {
    color:pink;             
    font-size: 38px;
    margin: 12px;
}
.offer-text p {
    line-height: 1.5;
}
.heading {
    text-align: center;
    color:gold;
    font-size: 35px;
    margin: 35px;
}
.about {
    background:seagreen;
    width: 700px;
    padding: 25px;
    margin: 25px auto;
}
.about h2 {
    color:blueviolet;
    margin-bottom: 12px;
}
.f {
    background:white;
    color:black;
    text-align: center;
    padding: 12px;
    margin-top: 40px;
}
@media(max-width: 600px) {
    header {
        justify-content: center;
        gap: 15px;
    }
    nav a {
        margin: 7px;
    }
    .TITLE h1 {
        font-size: 38px;
    }
    .offer-text {
        width: auto;
    }
    .about {
        margin: 20px;
    }
}

menu.css
body {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    background: white;
    font-family: Georgia, serif;
}
header {
    background: brown;
    padding: 22px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}
.logo {
    color: purple;
    font-size: 28px;
    font-weight: bold;
}
nav a {
    color: white;
    margin: 12px;
    text-decoration: none;
}
nav a:hover {
    color: silver;
}
.heading {
    text-align: center;
    color: greenyellow;
    padding: 40px;
    font-size: 38px;
}
.cards {
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: flex-start;
    gap: 30px;
    flex-wrap: wrap;
    padding: 30px;
}
.card {
    width: 240px;
    background: white;
    text-align: center;
    padding: 15px;
    border-radius: 20px;
    border-bottom: 5px solid blanchedalmond;
    box-shadow: 0 4px 12px gray;
}
.card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 10px;
}
.card h2 {
    color: red;
    margin: 15px 0;
}
.card p {
    margin: 10px;
}
.price {
    color: orangered;
    font-weight: bold;
}
footer {
    background: wheat;
    color: white;
    text-align: center;
    padding: 18px;
    margin-top: 35px;
}

admin.css
body{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    background: white;
    font-family: Arial, sans-serif;
}
.background {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
}
header {
    background: black;
    padding: 22px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}
.logo {
    color: sandybrown;
    font-size: 28px;
    font-weight: bold;
}
nav a {
    color: white;
    text-decoration: none;
    margin: 12px;
}
nav a:hover {
    color: yellow;
}
.heading {
    text-align: center;
    color: gainsboro;
    padding: 40px;
    font-size: 38px;
}
.cards {
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: flex-start;
    flex-wrap: wrap;
    gap: 30px;
    padding: 20px;
}
.card {
    width: 250px;
    background: white;
    text-align: center;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 4px 15px black;
}
.card img {
    width: 170px;
    height: 170px;
    object-fit: cover;
    border-radius: 50%;
    border: 5px solid whitesmoke;
}
.card h2 {
    color: green;
    margin: 15px;
}
.card p {
    color: #777;
}
footer {
    background: goldenrod;
    color: white;
    text-align: center;
    padding: 18px;
    margin-top: 35px;
}

contact.css
body {
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
    background:White;
}
header {
    background:Brown;
    padding: 22px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}
.logo {
    color:Yellow;
    font-size: 28px;
    font-weight: bold;
}
nav a {
    color:Grey;
    margin: 12px;
}
nav a:hover {
    color:Blue;
}
.heading {
    text-align: center;
    color:Red;
    padding: 40px;
    font-size: 40px;
}
.contact-box {
    width: 80%;
    margin: auto;
    padding: 35px;
    background: white;
}
.contact-box h2 {
    color:Cyan;
    margin-bottom: 10px;
}
.contact-box p {
    color:Grey;
}
footer {
    background:Brown;
    color: white;
    text-align: center;
    padding: 18px;
    margin-top: 40px;
}
```

## OUTPUT:
![alt text](<Screenshot 2026-12-01 172235.png>)

![alt text](<Screenshot 2026-12-01 172254.png>)

![alt text](<Screenshot 2026-12-01 172315.png>)

![alt text](<Screenshot 2026-12-01 172345.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
