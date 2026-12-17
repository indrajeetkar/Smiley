# Ex07 Smiley Drawing using HTML5 Canvas
## Date:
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
        <title>HTML5 CANVAS</title>
        <style>
            canvas
            {
                border: 4px solid black;
                background-color: yellow;
            }
        </style>
    </head>
    <body>
        <canvas id="can" height="700" width="1000"></canvas>
        <script>
            var r = document.getElementById('can')
            var ctx = r.getContext('2d')
            ctx.beginPath();
            ctx.arc(500,300,170,0,2*Math.PI);
            ctx.fillStyle='green';
            ctx.strokeStyle='blue';
            ctx.lineWidth=7
            ctx.stroke();
            ctx.fill();
            ctx.beginPath();
            ctx.arc(550,250,40,0,2*Math.PI);
            ctx.fillStyle='white';
            ctx.strokeStyle='black';
             ctx.lineWidth=7
            ctx.stroke();
            ctx.fill();
            ctx.beginPath();
            ctx.arc(430,250,40,0,2*Math.PI);
            ctx.fillStyle='white';
            ctx.strokeStyle='black';
            ctx.lineWidth=7
            ctx.stroke();
            ctx.fill();
            ctx.beginPath();
            ctx.arc(430,250,20,0,2*Math.PI)
            ctx.fillStyle='black';
            ctx.fill();
            ctx.beginPath();
            ctx.arc(550,250,20,0,2*Math.PI)
            ctx.fillStyle='black';
            ctx.fill();
            ctx.beginPath();
            ctx.arc(490,330,90,0,Math.PI)
            ctx.fillStyle='red';
            ctx.strokeStyle='black';
            ctx.lineWidth=7
            ctx.fill();
            ctx.stroke();
            ctx.font= '40px Arial';
            ctx.fillStyle='blue';
            ctx.fillText('Indrajeet Kar - 26011904',230,540);

        </script>
    </body>
</html>
```


## OUTPUT
![alt text](image.png)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
