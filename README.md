# Ex07 Smiley Drawing using HTML5 Canvas
## Date:7-12-26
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

## PROGRAM
```
<html>
    <head>
        <title>
            smile
        </title>
       
    </head>
    <body>
        <canvas align="center"   id="canva" width="600px" height="500px" style="border: 2px solid red; ">

        </canvas>
    </body>
     <script>
         var c=document.getElementById("canva");
         var Ctx=c.getContext("2d");
         Ctx.beginPath();
         Ctx.arc(300,250,100,0,2*Math.PI);
         Ctx.lineWidth=5;
         Ctx.fillStyle="yellow";
         Ctx.fill();
         Ctx.stroke();
         Ctx.beginPath();
         Ctx.arc(300,250,70,0,Math.PI)
         Ctx.lineWidth=5;
         Ctx.stroke();
         Ctx.beginPath();
         Ctx.arc(250,200,10,0,2*Math.PI);
         Ctx.lineWidth=5;
         Ctx.fillStyle="yellow";
         Ctx.fill();
         Ctx.stroke();
         Ctx.beginPath();
         Ctx.arc(350,200,10,0,2*Math.PI);
         Ctx.lineWidth=5;
         Ctx.fillStyle="yellow";
         Ctx.fill();
         Ctx.stroke();
         Ctx.fill();
         Ctx.stroke();
         Ctx.font="30px Arial";
         Ctx.fillText("Nethaji Samaran J 26015547",130,400);

        </script>
</html>
```


## OUTPUT
server
![alt text](<Screenshot 2026-12-07 161252-1.png>)
web
![alt text](<Screenshot 2026-12-07 161233-1.png>)
## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.