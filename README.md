# Ex.06 Complex Problem: Restaurant Website
## Date:29/11/2026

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
home.html
```

<html>
    <head>
        <title>HOME</title>
        <link href="home.css" rel="stylesheet">
    </head>

    <body>
        <div class="header">
            <div class="nav">
                <a href="home.html">HOME</a>
                <a href="menu.html">MENU</a>
                <a href="admin.html">ADMIN</a>
                <a href="contact.html">CONTACT</a>
            </div>
        </div>

        <div class="shopname">THE OLIVE TABLE</div>

        <div class="lilcontent">
            <div>
                <h2>Fresh flavours, warm moments</h2>
            </div>
            <div>
                Enjoy delicious food made with fresh ingredients
                and served with love.
            </div>
        </div>

        <div class="order">
            <a href="menu.html">EXPLORE MENU</a>
        </div>

        <div class="footer">
            &copy; 2026 THE OLIVE TABLE. All Rights Reserved.
        </div>
    </body>
</html>

```
home.css
```

html {
    width: 100%;
    height: 100%;
    background-image: url("cafe.jpg");
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}

body {
    margin: 0;
}

.header {
    width: 100%;
    height: 80px;
    border: 2px dotted rgba(0, 0, 0, 0);
}

.nav {
    position: fixed;
    width: 800px;
    height: 60px;
    border: 1px solid rgba(0, 0, 0, 0);
    margin-top: 10px;
    margin-left: 360px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    display: flex;
}

.nav a {
    margin: 20px;
    font-size: 20px;
    margin-left: 85px;
    color: #263d2b;
    text-decoration: none;
    font-weight: bold;
}

.shopname {
    width: 100%;
    height: 130px;
    border: 1px solid rgba(0, 0, 0, 0);
    text-align: center;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    font-weight: 700;
    font-size: 85px;
    margin-top: 130px;
    background-color: rgba(238, 235, 215, 0.65);
    color: #263d2b;
    display: flex;
    align-items: center;
    justify-content: center;
    box-sizing: border-box;
}

.lilcontent {
    width: 100%;
    height: 150px;
    border: 1px solid rgba(0, 0, 0, 0);
    text-align: center;
    font-size: 25px;
    background-color: rgba(238, 235, 215, 0.65);
    color: #354b38;
    box-sizing: border-box;
    padding-top: 1px;
}

.lilcontent h2 {
    margin-top: 10px;
    margin-bottom: 15px;
}

.order {
    margin-top: 90px;
    text-align: center;
    font-size: 35px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    border: 1px solid rgba(0, 0, 0, 0);
    width: 280px;
    margin-left: auto;
    margin-right: auto;
}

.order a {
    color: #263d2b;
    background-color: #e9e5ce;
    padding: 12px;
    text-decoration: none;
}

.footer {
    position: fixed;
    bottom: 0;
    left: 0;
    height: 25px;
    width: 100%;
    border: 1px solid rgba(0, 0, 0, 0);
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    font-weight: 700;
    font-size: 18px;
    margin: 5px;
    text-align: center;
    background-color: rgba(238, 235, 215, 0.75);
    color: #263d2b;
}

```
menu.html
```
<html>
    <head>
        <title>MENU</title>
        <link href="menu.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
            <div class="nav">
                <a href="home.html">HOME</a>
                <a href="menu.html">MENU</a>
                <a href="admin.html">ADMIN</a>
                <a href="contact.html">CONTACT</a>
            </div>
        </div>
        <div class="title">
            OUR SPECIALITIES
        </div>
        <div class="items">
            <div class="item1">
                <div class="img1">
                    <img src="creamy-pasta.png" alt="Creamy Pasta">
                </div>
                <div class="name">Creamy Pasta</div>
            </div>
            <div class="item2">
                <div class="img1">
                    <img src="veg-sandwich.png" alt="Veg Sandwich">
                </div>
                <div class="name">Veg Sandwich</div>
            </div>
            <div class="item3">
                <div class="img1">
                    <img src="fresh-salad.png" alt="Fresh Salad">
                </div>
                <div class="name">Fresh Salad</div>
            </div>
            <div class="item4">
                <div class="img1">
                    <img src="cold-coffee.png" alt="Cold Coffee">
                </div>
                <div class="name">Cold Coffee</div>
            </div>
            <div class="item5">
                <div class="img1">
                    <img src="cheesecake.png" alt="Cheesecake">
                </div>
                <div class="name">Cheesecake</div>
            </div>
            <div class="item6">
                <div class="img1">
                    <img src="garden-pizza.png" alt="Garden Pizza">
                </div>
                <div class="name">Garden Pizza</div>
            </div>
        </div>
        <div class="footer">
            &copy; 2026 THE OLIVE TABLE. All Rights Reserved.
        </div>
    </body>
</html>

```
menu.css
```

body {
    margin: 0;
    background-color: #eeebd7;
    background-image: url("cafe.jpg");
    background-size: cover;
    background-attachment: fixed;
    background-repeat: no-repeat;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, sans-serif;
}

.header {
    width: 100%;
    height: 80px;
}

.nav {
    position: fixed;
    width: 800px;
    height: 60px;
    margin-top: 10px;
    margin-left: 360px;
    display: flex;
}

.nav a {
    margin: 20px;
    margin-left: 85px;
    font-size: 20px;
    color: #263d2b;
    text-decoration: none;
    font-weight: bold;
}

.title {
    width: 100%;
    margin-top: 30px;
    text-align: center;
    font-size: 45px;
    font-weight: bold;
    color: #263d2b;
    background-color: rgba(238, 235, 215, 0.8);
}

.items {
    width: 100%;
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    margin-top: 35px;
}

.item1, .item2, .item3, .item4, .item5, .item6 {
    width: 260px;
    height: 280px;
    margin: 20px;
    text-align: center;
    background-color: rgba(238, 235, 215, 0.9);
    border: 2px solid #77866b;
}

.img1 {
    width: 230px;
    height: 210px;
    margin: 15px auto;
}

.img1 img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.name {
    font-size: 23px;
    font-weight: bold;
    color: #263d2b;
}

.footer {
    width: 100%;
    margin-top: 30px;
    padding: 10px 0;
    text-align: center;
    font-size: 18px;
    font-weight: bold;
    color: #263d2b;
    background-color: rgba(238, 235, 215, 0.85);
}

```
admin.html
```
<html>
    <head>
        <title>ADMIN</title>
        <link href="admin.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
            <div class="nav">
                <a href="home.html">HOME</a>
                <a href="menu.html">MENU</a>
                <a href="admin.html">ADMIN</a>
                <a href="contact.html">CONTACT</a>
            </div>
        </div>
        <div class="title">
            MEET OUR TEAM
        </div>
        <div class="items">
            <div class="item1">
                <div class="img1">
                    <img src="staff1.png" alt="Restaurant Manager">
                </div>
                <h3>JOSEPH VIJAY</h3>
                <p>Restaurant Manager</p>
            </div>
            <div class="item2">
                <div class="img1">
                    <img src="staff2.png" alt="Head Chef">
                </div>
                <h3>SAMANTHA</h3>
                <p>Head Chef</p>
            </div>
            <div class="item3">
                <div class="img1">
                    <img src="staff3.png" alt="Assistant Chef">
                </div>
                  <h3>DHURV VIKRAM</h3>
                <p>Assistant Chef</p>                            
            </div>
            <div class="item4">
                <div class="img1">
                    <img src="staff4.png" alt="Customer Service">
                </div>
                <h3>PRIYADHARSHAN</h3>
                <p>Customer Service</p>
            </div>
        </div>
        <div class="footer">
            &copy; 2026 THE OLIVE TABLE. All Rights Reserved.
        </div>
    </body>
</html>

```
admin.css
```

body {
    margin: 0;
    background-color: #eeebd7;
    background-image: url("cafe.jpg");
    background-size: cover;
    background-attachment: fixed;
    background-repeat: no-repeat;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, sans-serif;
}

.header {
    width: 100%;
    height: 80px;
}

.nav {
    position: fixed;
    width: 800px;
    height: 60px;
    margin-top: 10px;
    margin-left: 360px;
    display: flex;
}

.nav a {
    margin: 20px;
    margin-left: 85px;
    font-size: 20px;
    color: #263d2b;
    text-decoration: none;
    font-weight: bold;
}

.title {
    width: 100%;
    margin-top: 30px;
    text-align: center;
    font-size: 45px;
    font-weight: bold;
    color: #263d2b;
    background-color: rgba(238, 235, 215, 0.8);
}

.items {
    width: 100%;
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    margin-top: 40px;
}

.item1, .item2, .item3, .item4 {
    width: 250px;
    height: 330px;
    margin: 20px;
    text-align: center;
    background-color: rgba(238, 235, 215, 0.9);
    border: 2px solid #77866b;
}

.img1 {
    width: 210px;
    height: 220px;
    margin: 15px auto;
}

.img1 img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.items h3 {
    color: #263d2b;
    font-size: 23px;
    margin: 5px;
}

.items p {
    color: #52664d;
    font-size: 18px;
    margin: 5px;
}

.footer {
    width: 100%;
    margin-top: 25px;
    padding: 10px 0;
    text-align: center;
    font-size: 18px;
    font-weight: bold;
    color: #263d2b;
    background-color: rgba(238, 235, 215, 0.85);
}

```
contact.html
```
<html>
    <head>
        <title>CONTACT</title>
        <link href="contact.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
            <div class="nav">
                <a href="home.html">HOME</a>
                <a href="menu.html">MENU</a>
                <a href="admin.html">ADMIN</a>
                <a href="contact.html">CONTACT</a>
            </div>
        </div>
        <div class="mainbox">
            <div class="box1">
                <div class="title">GET IN TOUCH</div>
                <div class="detail">
                    <div class="content">
                        <h3>Address</h3>
                        <p>Chennai, Tamil Nadu, India</p>
                    </div>
                    <div class="content">
                        <h3>Phone</h3>
                        <p>+91 98765 43210</p>
                    </div>
                    <div class="content">
                        <h3>Email</h3>
                        <p>olivetable@example.com</p>
                    </div>
                </div>
            </div>
            <div class="box2">
                <div class="head2">VISIT THE OLIVE TABLE</div>
                <div class="content2">
                    <p>
                        We would love to welcome you!
                        Visit us and enjoy fresh food,
                        peaceful surroundings and
                        wonderful flavours.
                    </p>
                    <h3>OPENING HOURS</h3>
                    <p>Monday - Sunday</p>
                    <p>10:00 AM - 10:00 PM</p>
                </div>
            </div>
        </div>
        <div class="footer">
            &copy; 2026 THE OLIVE TABLE. All Rights Reserved.
        </div>
    </body>
</html>

```
conatct.css
```

body {
    margin: 0;
    background-color: #eeebd7;
    background-image: url("cafe.jpg");
    background-size: cover;
    background-attachment: fixed;
    background-repeat: no-repeat;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, sans-serif;
}

.header {
    width: 100%;
    height: 80px;
}

.nav {
    position: fixed;
    width: 800px;
    height: 60px;
    margin-top: 10px;
    margin-left: 360px;
    display: flex;
}

.nav a {
    margin: 20px;
    margin-left: 85px;
    font-size: 20px;
    color: #263d2b;
    text-decoration: none;
    font-weight: bold;
}

.mainbox {
    width: 100%;
    display: flex;
    justify-content: center;
    margin-top: 100px;
}

.box1 {
    width: 400px;
    height: 400px;
    margin: 20px;
    background-color: rgba(238, 235, 215, 0.9);
    border: 2px solid #77866b;
}

.box2 {
    width: 400px;
    height: 400px;
    margin: 20px;
    background-color: rgba(238, 235, 215, 0.9);
    border: 2px solid #77866b;
}

.detail {
    width: 100%;
    margin-top: 20px;
}

.title {
    width: 100%;
    margin-top: 20px;
    text-align: center;
    font-size: 30px;
    font-weight: bold;
    color: #263d2b;
}

.content {
    margin: 25px;
    color: #354b38;
    font-size: 18px;
}

.head2 {
    width: 100%;
    margin-top: 25px;
    text-align: center;
    font-size: 28px;
    font-weight: bold;
    color: #263d2b;
}

.content2 {
    margin: 35px;
    text-align: center;
    font-size: 19px;
    color: #354b38;
}

.footer {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    padding: 10px 0;
    text-align: center;
    font-size: 18px;
    font-weight: bold;
    color: #263d2b;
    background-color: rgba(238, 235, 215, 0.85);
}

```



## OUTPUT:
![alt text](<Screenshot (448).png>) 
![alt text](<Screenshot (445).png>) 
![alt text](<Screenshot (446).png>)
 ![alt text](<Screenshot (447).png>)


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
