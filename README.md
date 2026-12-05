# Ex07 Smiley Drawing using HTML5 Canvas
## Date:5/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM:

```
<style>
    .face {
        width: 250px;
        height: 250px;
        background: yellow;
        border: 5px solid black;
        border-radius: 50%;
        position: relative;
    }

    .eye {
        width: 25px;
        height: 25px;
        background: black;
        border-radius: 50%;
        position: absolute;
        top: 70px;
    }

    .left {
        left: 60px;
    }

    .right {
        right: 60px;
    }

    .mouth {
        width: 100px;
        height: 50px;
        border-bottom: 8px solid black;
        border-radius: 50%;
        position: absolute;
        bottom: 55px;
        left: 70px;
    }
</style>
```



## OUTPUT:

<img width="1442" height="896" alt="Screenshot (246)" src="https://github.com/user-attachments/assets/cc62a8f4-3ef5-408c-a43b-989846e8e6fa" />




## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
