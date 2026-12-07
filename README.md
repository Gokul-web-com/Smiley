# Ex07 Smiley Drawing using HTML5 Canvas
## Date:7/12/2026
## REG NO:26004714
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
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Smiley Face</title>
  <style>
    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      background: #e3f2fd;
      font-family: Arial, sans-serif;
    }
    h1 {
      color: #0d47a1;
      margin-bottom: 20px;
    }
    canvas {
      background: #ffffff;
      border: 4px solid #0d47a1;
      border-radius: 12px;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.25);
    }
  </style>
</head>
<body>
  <h1>Smiley Face using HTML5 Canvas</h1>
  <canvas id="smiley" width="400" height="400"></canvas>

  <script>
    const canvas = document.getElementById('smiley');
    const ctx = canvas.getContext('2d');

    // Face
    ctx.beginPath();
    ctx.arc(200, 200, 150, 0, Math.PI * 2);
    ctx.fillStyle = 'yellow';
    ctx.fill();
    ctx.lineWidth = 5;
    ctx.strokeStyle = 'orange';
    ctx.stroke();

    // Left eye
    ctx.beginPath();
    ctx.arc(150, 160, 20, 0, Math.PI * 2);
    ctx.fillStyle = 'black';
    ctx.fill();

    // Right eye
    ctx.beginPath();
    ctx.arc(250, 160, 20, 0, Math.PI * 2);
    ctx.fill();

    // Nose
    ctx.beginPath();
    ctx.moveTo(200, 180);
    ctx.lineTo(185, 220);
    ctx.lineTo(215, 220);
    ctx.closePath();
    ctx.fillStyle = 'orangered';
    ctx.fill();

    // Smiling mouth
    ctx.beginPath();
    ctx.arc(200, 230, 80, 0.15 * Math.PI, 0.85 * Math.PI);
    ctx.lineWidth = 8;
    ctx.strokeStyle = 'red';
    ctx.lineCap = 'round';
    ctx.stroke();
  </script>
</body>
</html>
```


## OUTPUT
![alt text](<Screenshot 2026-12-07 105901.png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
