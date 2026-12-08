# Ex.05 Complex Problem: Restaurant Website
## Date:08/12/2026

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
Home.html
<html>
    <head>
        <title>Thalapathy Restaurant</title>
        <link href="home1.css" rel="stylesheet">
    </head>
    <body>  
        <div class=parent>
            <div class="box">
                <a href="home.html">Home</a>   
            </div>
            <br>
            <div class="box">
                <a href="menu.html">Menu</a> 
            </div>
            <br>
            <div class="box">
                <a href="admin.html">Admin</a>     
            </div>
            <br>
            <div class="box">
                <a href="contact.html">Contact</a> 
            </div>
       </div>
       <br><br><br><br>
       <h1>Thalapathy Restaurant</h1><br>
       <h2>WELCOME FOOD LOVERS!</h2>
       <p>
            Taste the Magic of Delicious Food!
       </p>
       <p>
            Enjoy freshly prepared dishes, amazing flavours
            and unforgettable dining experiences.
            From crispy burgers to cheesy pizzas,
            we have something special for everyone.
       </p>
       <div class=photos>
            <div class="card"> 
            <img src="image.jpg">   
            </div>
            <div class="card"> 
            <img src="image1.jpg">   
            </div>
    
    <h1>GOOD FOOD, GOOD MOOD!</h1>

        <footer>
            <p>Bavana A (26018921) </p>
        </footer>     
    
    </body>
</html>
home1.css
body 
{
  background-image: url('home3.jpg');
  margin: 0;
  background-size: cover;
  background-repeat: no-repeat; 
}
.parent {
    display: flex;
    justify-content: center;
    position:fixed;
    top:0;
    left:0;
    right:0;
    gap:10px;
    background-color: black;
    padding: 15px;
}


.box {
    width: 100px;
    height: 40px;
    border: 2px solid white;
    background-color: orange;
    text-align: center;
    padding: 10px;
    box-sizing: border-box;
    border-radius: 20px;
}
.box a {
    display: flex;
    justify-content: center;
    height: 100%;
    color: white;
    text-decoration: none;
}

.box:hover {
    background-color: red;
    
}
.card
{
margin:20px;
display: flex;
flex-direction: column;
border: 1px solid black;
background: black;  
border-radius: 20px;
padding: 5px;
text-align: center;

 }
h1
{
  text-align: center;
  font-size: 80px;
  color: black;
  margin: 0 40px;
}
h2
{
  text-align: center;
  font-size: 80px;
  color: pink;
  margin: 0 40px;
}

p
{
  font-size: 80px;
  text-align: center;
  color:white;
}
.photos
{
  display: flex;
  justify-content: center;
  gap: 80px;
  padding: 20px;
}
.photos img
{
  width: 600px;
  height: 300px;
  background-size: cover;

}
footer
{
  background: black;
  color: white;
  text-align: center;
  bottom: 0;
  left:0;
  right:0;
  width: 100%;
  position: fixed;
  font-size: 50px;
  
}
menu.html
<html>
<head>
    <title>Restaurant Menu</title>
    <link href="menu.css" rel="stylesheet">
</head>
<body>

    <div class="parent">
        <div class="box"><a href="Home.html">Home</a></div>
        <div class="box"><a href="Menu.html">Menu</a></div>
        <div class="box"><a href="admin.html">Admin</a></div>
        <div class="box"><a href="contact.html">Contact</a></div>
    </div>

    <br><br><br><br>

    <h1>OUR MENU</h1>
    <h1>DELICIOUS FOOD FOR EVERYONE!</h1>

    <div class="photos">
        <div class="card">
            <img src="menu1 (2).jpg">
            <h2>Vege Momos</h2>
            <h3>400 RS</h3>
        </div>

        <div class="card">
            <img src="menu2 (4).jpg">
            <h2>Mushroom Tikka</h2>
            <h3>800 RS</h3>
        </div>

        <div class="card">
            <img src="menu2 (6).jpg">
            <h2>Paneer Tikka</h2>
            <h3>900 RS</h3>
        </div>

        <div class="card">
            <img src="menu2 (2).jpg">
            <h2>Burger</h2>
            <h3>400 RS</h3>
        </div>

        <div class="card">
            <img src="menu2 (3).jpg">
            <h2>Loaded Fries</h2>
            <h3>300 RS</h3>
        </div>

        <div class="card">
            <img src="menu2 (5).jpg">
            <h2>Fried Chicken Spiachi</h2>
            <h3>500 RS</h3>
        </div>
    </div>

    <footer>
        <p> BAVANA A (26018921)</p>
    </footer>

</body>
</html>
menu.css
body 
{
  background-image: url('home3.jpg');
  margin: 0;
  background-size: cover;
  background-repeat: no-repeat; 
}
.parent {
    display: flex;
    justify-content: center;
    position:fixed;
    top:0;
    left:0;
    right:0;
    gap:10px;
    background-color: black;
    padding: 15px;
}


.box {
    width: 100px;
    height: 40px;
    border: 2px solid white;
    background-color: orange;
    padding: 10px;
    box-sizing: border-box;
    border-radius: 20px;
}
.box a {
    display: flex;
    justify-content: center;
    height: 100%;
    color: white;
    text-decoration: none;
}

.box:hover {
    background-color: red;
    
}
.card
{
margin:20px;
display: flex;
flex-direction: column;
border: 1px solid black;
background: black;  
border-radius: 20px;
padding: 5px;
text-align: center;
 }
h1
{
  text-align: center;
  font-size: 100px;
  color: black;
  margin: 0 40px;
}
h2
{
  text-align: center;
  font-size: 60px;
  color: pink;
  margin: 0 40px;
}
h3
{
  text-align: center;
  font-size: 80px;
  color:white;
  margin: 0 40px;
}
p
{
  font-size: 80px;
  text-align: center;
  color:white;
}
.photos
{
  display: flex;
  justify-content: center;
  gap: 80px;
  padding: 20px;
}
.photos img
{
  width: 700px;
  height: 300px;
  background-size: cover;

}
footer
{
  background: black;
  color: white;
  text-align: center;
  bottom: 0;
  left:0;
  right:0;
  width: 100%;
  position: fixed;
  font-size: 100px;
  padding:10px;
}

admin.html
<html>
<head>
    <title>Admin Page</title>
    <link href="admin.css" rel="stylesheet">
</head>
<body>

    <div class="parent">
        <div class="box"><a href="Home.html">Home</a></div>
        <div class="box"><a href="Menu.html">Menu</a></div>
        <div class="box"><a href="admin.html">Admin</a></div>
        <div class="box"><a href="contact.html">Contact</a></div>
    </div>

    <br><br><br><br>

    <h1>ADMIN PAGE</h1>
    <div class="photos">
        <div class="card">
            <img src="image.png">
            <h2>BAVANA A</h2>
            <h3>ADMIN</h3>
        </div>
   
        <div class="card">
            <img src="img.jpg">
            <h2>VIJAY</h2>
            <h3>CEO</h3>
        </div>    
        <div class="card">
            <img src="admin3.jpg">
            <h2>SURYA</h2>
            <h3>GENERAL MANAGER</h3>
        </div>    
        <div class="card">
            <img src="admin.jpg">
            <h2>ELLE FANNING</h2>
            <h3>ASSISTANT MANAGER</h3>
        </div>    
        <div class="card">
            <img src="admin2.jpg">
            <h2>ALIA BHATT</h2>
            <h3>SALES MANAGER</h3>
        </div>    
        <div class="card">
            <img src="admin1.jpg">
            <h2>M.S.DHONI</h2>
            <h3>EXECUTIVE CHEF</h3>
        </div>    
    <footer>
       <p>Bavana A (26018921) </p>
    </footer>
</body>
</html>
admin.css
body 
{
  background-image: url('home3.jpg');
  margin: 0;
  background-size: cover;
  background-repeat: no-repeat; 
}
.parent
{
    display: flex;
    justify-content: center;
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    gap: 10px;
    background-color: black;
    padding: 15px;
}

.box
{
    width: 100px;
    height: 40px;
    border: 2px solid white;
    background-color: orange;
    text-align: center;
    padding: 10px;
    box-sizing: border-box;
    border-radius: 20px;
}

.box a
{
    display: flex;
    justify-content: center;
    height: 100%;
    color: white;
    text-decoration: none;
}

.box:hover
{
    background-color: red;
    
}

.card
{
    margin: 20px;
    display: flex;
    flex-direction: column;
    border: 1px solid black;
    background: black;
    border-radius: 20px;
    padding: 5px;
    text-align: center;
    width: 135px;
    color:pink;
}

h1
{
    font-size: 50px;
    color: black;
    margin: 40px;
}

.photos
{
    display: flex;
    justify-content: space-evenly;
    flex-wrap: wrap;
    gap: 15px;
    padding: 10px;
}


.photos img
{
   
  width: 100%;
  height: 180px;
  background-size: cover;
  border-radius: 12px;
}

footer
{
    background: black;
    color:white;
    text-align: center;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
}
contact.html
<html>
<head>
    <title>Contact Page</title>
    <link href="contact.css" rel="stylesheet">
</head>
<body>
    <div class="parent">
        <div class="box"><a href="Home.html">Home</a></div>
        <div class="box"><a href="Menu.html">Menu</a></div>
        <div class="box"><a href="admin.html">Admin</a></div>
        <div class="box"><a href="contact.html">Contact</a></div>
    </div>
    <br><br><br><br>
    <h1>CONTACT US</h1>
    <h2>WE ARE HAPPY TO HEAR FROM YOU!</h2>   
    <h2>GET IN TOUCH</h2>
        <p>Restaurant Name: Thalapathy Restaurant</p>
        <p>Email: Thalapathy123@gmail.com</p>
        <p>Phone:92xxx xxx09</p>
        <p>Location: Chennai, Tamil Nadu</p>
    <footer>
        <p>Bavana A (26018921)</p>
    </footer>

</body>
</html>
contact.css
body 
{
  background-image: url('home3.jpg');
  margin: 0;
  background-size: cover;
  background-repeat: no-repeat; 
}
.parent {
    display: flex;
    justify-content: center;
    position:fixed;
    top:0;
    left:0;
    right:0;
    gap:10px;
    background-color: black;
    padding: 15px;
}


.box {
    width: 100px;
    height: 40px;
    border: 2px solid white;
    background-color: orange;
    text-align: center;
    padding: 10px;
    box-sizing: border-box;
    border-radius: 20px;
}
.box a {
    display: flex;
    justify-content: center;
    height: 100%;
    color: white;
    text-decoration: none;
}

.box:hover {
    background-color: red;
}  
.card
{
margin:20px;
display: flex;
flex-direction: column;
border: 1px solid blue;
background: black;  
border-radius: 20px;
padding: 5px;
text-align: center;
 }
h1
{
  text-align: center;
  font-size: 80px;
  color: black;
  margin: 0 40px;
}
h2
{
  text-align: center;
  font-size: 80px;
  color: pink;
  margin: 0 40px;
}

p
{
  font-size: 80px;
  text-align: center;
  color:white;
}
.photos
{
  display: flex;
  justify-content: center;
  gap: 80px;
  padding: 20px;
}
.photos img
{
  width: 600px;
  height: 300px;
  background-size: cover;

}
footer
{
    background: black;
    color:white;
    text-align: center;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
}

```

## OUTPUT:
webpage
![alt text](<Screenshot (117).png>)
![alt text](<Screenshot (113).png>)
![alt text](<Screenshot (118).png>)
![alt text](<Screenshot (119).png>)
severpage
![alt text](<Screenshot (111).png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
