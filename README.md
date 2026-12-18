# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 18/12/2026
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
<!DOCTYPE html>
<html>
<head>
    <title>Smiley Drawing - S. Sriram</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin: 30px;
            background-color: #ffffff;
        }
        canvas {
            border: 1px solid #000000;
            background-color: #ffffff;
            margin-top: 15px;
        }
    </style>
</head>
<body>

    <h2>Smiley Drawing - S. Sriram (26019657)</h2>
    <canvas id="smileyCanvas" width="320" height="320"></canvas>

    <script>
        const canvas = document.getElementById("smileyCanvas");
        const ctx = canvas.getContext("2d");

        // Face (yellow circle)
        ctx.beginPath();
        ctx.arc(160, 160, 100, 0, Math.PI * 2);
        ctx.fillStyle = "#ffff00";
        ctx.fill();
        ctx.lineWidth = 2;
        ctx.strokeStyle = "#000000";
        ctx.stroke();

        // Left eye
        ctx.beginPath();
        ctx.ellipse(125, 130, 10, 16, 0, 0, Math.PI * 2);
        ctx.fillStyle = "#111111";
        ctx.fill();

        // Right eye
        ctx.beginPath();
        ctx.ellipse(195, 130, 10, 16, 0, 0, Math.PI * 2);
        ctx.fillStyle = "#111111";
        ctx.fill();

        // Nose (small triangle)
        ctx.beginPath();
        ctx.moveTo(160, 148);
        ctx.lineTo(148, 174);
        ctx.lineTo(172, 174);
        ctx.closePath();
        ctx.fillStyle = "#222222";
        ctx.fill();

        // Smiling mouth
        ctx.beginPath();
        ctx.arc(160, 165, 58, 0.2 * Math.PI, 0.8 * Math.PI);
        ctx.lineWidth = 4;
        ctx.strokeStyle = "#111111";
        ctx.stroke();
    </script>

</body>
</html>


## OUTPUT
<img width="2688" height="1512" alt="smiley" src="https://github.com/user-attachments/assets/a673343c-ed7b-4662-a6bd-90ba8b1f0a73" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
