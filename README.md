# Ex.05 Complex Problem: Restaurant Website
## Date:6.12.26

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
<html>
<head>
    <link href="restwebHome.css" rel="stylesheet">
</head>
    <body>
        
        <div class="header">
        <div class="child1">
            <a href="restwebHome.html">Home</a>
        </div>
        <div class="child1">
            <a href="restwebmenu.html">Menu</a>
        </div>
        <div class="child1">
            <a href="restwebadmin.html">Admin</a>
        </div>
        <div class="child1">
            <a href="restwebcontact.html">Contact</a>
        </div>
        </div>

</head>
    <main>

        
        <section class="life">

            <div class="life-content">

                <p class="small-title">
                    THE TRUE TASTE OF
                </p>

                <h1>Ancient Tamil Nadu</h1>

                <h2>and South India</h2>

                <p class="divider">
                    
                </p>

                <p class="tagline">
                    Tradition . Culture . Authentic Flavour
                </p>

                <a href="restwebmenu.html" class="explore-btn">
                    Explore Now 
                </a>

            </div>

        </section>
        <footer>
          R.Hariharan 26007554 &copy;
        </footer>
    </main>
        
</body>
</html>
   
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Georgia, serif;
    background-color: #ebef0f;
    color: white;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}

.navbar {
    background-color: #a29a95;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px;
}

.logo { font-size: 40px; font-style: italic; }


nav {
    display: flex;
    gap: 10px;
    background-color: #fff0d5;
    padding: 8px;
    border-radius: 50px;
}

nav a {
    text-decoration: none;
    color: #401b08;
    padding: 10px;
    font-weight: bold;
    border-radius: 30px;
}


.icons { display: flex; gap: 20px; font-size: 25px; }

.life {
    height: 530px;
    background-image: url("images/hero.jpg");
    background-size: cover;
    background-position: center;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
}

.life h1 { font-size: 70px; color: #4b1608; }
.life h2 { font-size: 60px; color: #31520d; }
.small-title { font-size: 30px; font-weight: bold; }
.divider { font-size: 25px; margin: 10px; }
.tagline { font-size: 22px; margin-bottom: 20px; }

.explore-btn {
    text-decoration: none;
    background-color: #4a1004;
    color: white;
    padding: 12px 30px;
    border-radius: 30px;
}



.cards {
    display: flex;
    gap: 15px;
    padding: 15px;
    background-color: #edeae8;
}

.card {
    width: 33.33%;
    height: 230px;
    position: relative;
    overflow: hidden;
    border: 3px solid #f0c779;
}

.card img { width: 100%; height: 100%; object-fit: cover; }

.card-title {
    position: absolute;
    bottom: 0;
    width: 100%;
    text-align: center;
    padding: 10px;
    background-color: #321405;
    font-size: 22px;
}


@media (max-width: 600px) {
    .navbar, .cards { flex-direction: column; }
    nav { flex-wrap: wrap; justify-content: center; }
    .logo { font-size: 28px; }
    .life h1 { font-size: 38px; }
    .life h2 { font-size: 35px; }
    .card { width: 100%; }
}
.header {
    padding: 10px;
    background: rgba(118, 67, 14, 0.534);
    display: flex;
    position: fixed;
    width: 100%;
    justify-content: space-evenly;
    top: 0;
    border: 2px solid black;
    left: 0;
    z-index: 10;
}
    .head-child1
    {
    background-color: rgb(0, 76, 255);
    }
footer {
    bottom: 0;
    background: red;
    position: fixed;
    width: 100%;
    text-align: center;
    left: 0;
    padding: 12px 0;
}


<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Taste of Tamil - Menu</title>

    
    <link href="restwebmenu.css" rel="stylesheet">

</head>

<body>


    <div class="header">

        <div class="child1">
            <a href="restwebHome.html">Home</a>
        </div>

        <div class="child1">
            <a href="restwebmenu.html">Menu</a>
        </div>

        <div class="child1">
            <a href="restwebadmin.html">Admin</a>
        </div>

        <div class="child1">
            <a href="restwebcontact.html">Contact</a>
        </div>

    </div>


    
    <main class="tamil-foods">

        <h1 class="menu-title">
            Famous Foods of Tamil Nadu
        </h1>

        <p class="menu-subtitle">
            Explore the traditional flavours of our Tamil land
        </p>


        
        <section class="food-section">

            <h2>SPECIAL MENU</h2>


            
            <div class="food-container">


                
                <div class="food-card">

                    <img src="c1.png" alt="Chettinad Chicken">

                    <h3>Chettinad Chicken</h3>

                    <p class="place">Karaikudi</p>

                    <div class="food-item">
                        <span>Price</span>
                        <span>₹320</span>
                    </div>

                </div>


                
                <div class="food-card">

                    <img src="m1.png" alt="Mutton Biryani">

                    <h3>Mutton Biryani</h3>

                    <p class="place">Dindigul</p>

                    <div class="food-item">
                        <span>Price</span>
                        <span>₹250</span>
                    </div>

                </div>


            
                <div class="food-card">

                    <img src="j1.png" alt="Jigarthanda">

                    <h3>Jigarthanda</h3>

                    <p class="place">Madurai</p>

                    <div class="food-item">
                        <span>Price</span>
                        <span>₹100</span>
                    </div>

                </div>


                
                <div class="food-card">

                    <img src="h1.png" alt="Tirunelveli Halwa">

                    <h3>Tirunelveli Halwa</h3>

                    <p class="place">Tirunelveli</p>

                    <div class="food-item">
                        <span>Price</span>
                        <span>₹150</span>
                    </div>

                </div>


            </div>

        </section>

    </main>


    
    <footer>
       R.Hariharan 26007554 &copy;
    </footer>






</body>
</html>


body {
    margin: 0;
    padding: 0;
    background: yellow;
    font-family: Georgia;
}


.header {
    padding: 10px;
    background: rgba(118, 67, 14, 0.534);
    display: flex;
    position: fixed;
    width: 100%;
    justify-content: space-evenly;
    top: 0;
    border: 2px solid black;
    left: 0;
    z-index: 10;
}



.tamil-foods {
    padding-top: 100px;
    padding-bottom: 60px;
}

.menu-title {
    color: #1264d8;
    font-size: 40px;
}

.menu-subtitle {
    font-size: 18px;
}

.food-section h2 {
    color: white;
}


.food-container {
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    justify-content: flex-start;
    gap: 25px;
    padding: 10px 20px;
}


.food-card {
    display: flex;
    flex-direction: column;
    width: 165px;
    height: 245px;
    border: 1px solid black;
    background: beige;
    border-radius: 20px;
    padding: 8px;
    align-items: center;
    text-align: center;
}


.food-card img {
    width: 165px;
    height: 140px;
    object-fit: cover;
    border-radius: 8px;
}


.food-card h3 {
    font-size: 16px;
}

.place {
    font-size: 14px;
}

.food-item {
    display: flex;
    justify-content: space-between;
    width: 100%;
}


footer {
    bottom: 0;
    background: red;
    position: fixed;
    width: 100%;
    text-align: center;
    left: 0;
    padding: 12px 0;
}


<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Our Team - Taste of Tamil</title>

    
    <link rel="stylesheet" href="restwebadmin.CSS">

</head>

<body>

    
    <div class="header">

        <div class="child1">
            <a href="restwebHome.html">Home</a>
        </div>

        <div class="child1">
            <a href="restwebmenu.html">Menu</a>
        </div>

        <div class="child1">
            <a href="restwebadmin.html">Admin</a>
        </div>

        <div class="child1">
            <a href="restwebcontact.html">Contact</a>
        </div>

    </div>


    
    <main>

        <h1>OUR TEAM</h1>

        <p class="subtitle">
            Meet the people behind Taste of Tamil
        </p>


        
        <section class="grid">


        
            <div class="card">

                <img src="hari.jpeg" alt="Founder">

                <h3>Hariharan R</h3>

                <p>Founder</p>

                <p>CEO</p>

            </div>


            
            <div class="card">

                <img src="v1.png">

                <h3>Brand Ambassador</h3>

                <p>Brand Ambassador</p>

            </div>


            
            <div class="card">

                <img src="d1.png" alt="Head Chef">

                <h3>Head Chef</h3>

                <p>Head Chef</p>

            </div>


            
            <div class="card">

                <img src="ag1.png" alt="Managing Director">

                <h3>Managing Director</h3>

                <p>Managing Director</p>

            </div>


            
            <div class="card">

                <img src="e1.png" alt="Marketing Manager">

                <h3>Marketing Manager</h3>

                <p>Marketing Manager</p>

            </div>


            
            <div class="card">

                <img src="am1.png" alt="Senior Staff">

                <h3>Senior Staff</h3>

                <p>Senior Staff</p>

            </div>


        </section>

    </main>


    
    <footer>
         R.Hariharan 26007554 &copy;
    </footer>


</body>
</html>


body {
    margin: 0;
    padding: 0;
    background: rgb(223, 255, 44);
    font-family: Georgia;
}


.header {
    padding: 10px;
    background: rgba(118, 67, 14, 0.534);
    display: flex;
    position: fixed;
    width: 100%;
    justify-content: space-evenly;
    top: 0;
    border: 2px solid black;
    left: 0;
    z-index: 10;
}

main {
    padding-top: 90px;
    padding-bottom: 60px;
}

h1 {
    text-align: center;
    color: blue;
    font-size: 40px;
}


.grid {
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    justify-content: flex-start;
    gap: 25px;
    padding: 20px;
}


.card {
    margin: 10px;
    display: flex;
    flex-direction: column;
    width: 165px;
    height: 230px;
    border: 1px solid rgb(197, 79, 79);
    background: beige;
    border-radius: 20px;
    padding: 8px;
    align-items: center;
    text-align: center;
}

.card img {
    width: 165px;
    height: 140px;
    object-fit: cover;
    border-radius: 8px;
}


.card h3 {
    font-size: 16px;
}

.card p {
    font-size: 14px;
}


footer {
    bottom: 0;
    background: red;
    position: fixed;
    width: 100%;
    text-align: center;
    left: 0;
    padding: 12px 0;
}


<html>
<head>
    <link href="restwebHome.css" rel="stylesheet">
</head>
    <body>
        
        <div class="header">
        <div class="child1">
            <a href="restwebHome.html">Home</a>
        </div>
        <div class="child1">
            <a href="restwebmenu.html">Menu</a>
        </div>
        <div class="child1">
            <a href="restwebadmin.html">Admin</a>
        </div>
        <div class="child1">
            <a href="restwebcontact.html">Contact</a>
        </div>
        </div>
        <footer>
            R.Hariharan 26007554 &copy;
        </footer>
</head>

    <main>
    <br><br><br><br><br><br>
        <h1>CONTACT</h1>
        <br><br>

        <section class="info">

            <h2>Visit Us At:</h2>

            <p>
                Taste of Tamil<br>
                Saveetha Engineering College Area,<br>
                Chennai, Tamil Nadu,<br>
                India
            </p>
            <br><br>

            <h2>Opening Hours:</h2>

            <p>8:00 AM - 11:00 PM</p>
            <br><br>

            <h2>contact:</h2>

            <p>+91 9342529429</p>
            <br><br>

            <h2>Email ID:</h2>

            <p>tasteoftamil@gmail.com</p>

        </section>

    </main>
    </body>
</html>

.header {
    padding: 10px;
    background: rgba(118, 67, 14, 0.534);
    display: flex;
    position: fixed;
    width: 100%;
    justify-content: space-evenly;
    top: 0;
    border: 2px solid black;
    left: 0;
    z-index: 10;
    }

    .head-child1
    {
    background-color: rgb(0, 76, 255);
    }
    footer {
    bottom: 0;
    background: red;
    position: fixed;
    width: 100%;
    text-align: center;
    left: 0;
    padding: 12px 0;
    }
```



## OUTPUT:
![alt text](<Screenshot (53).png>)
![alt text](<Screenshot (54).png>)
![alt text](<Screenshot (55).png>)
![alt text](<Screenshot (56).png>)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
