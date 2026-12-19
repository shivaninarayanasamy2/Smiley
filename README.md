# Ex07 Smiley Drawing using HTML5 Canvas
## Date:19.12.2026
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
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML5 Canvas Shapes</title>

    <style>
        body {
            margin: 0;
            padding: 24px;
            background: #f3f5f9;
            font-family: Arial, sans-serif;
            color: #333;
        }

        h2 {
            margin: 0 0 36px;
            font-size: 18px;
            font-weight: normal;
        }

        .card {
            width: 480px;
            max-width: calc(100% - 32px);
            margin: auto;
            padding: 16px 36px;
            background: white;
            border: 1px solid #e2e5e9;
            border-radius: 8px;
        }

        h3 {
            margin: 0 0 5px;
            text-align: center;
            font-size: 17px;
            color: #344054;
        }

        p {
            margin: 0 0 14px;
            text-align: center;
            font-size: 10px;
            color: #666;
        }

        canvas {
            display: block;
            width: 100%;
            height: auto;
            border: 1px solid #444;
            border-radius: 4px;
            background: white;
        }

        @media (max-width: 600px) {
            body {
                padding: 16px 10px;
            }

            .card {
                padding: 14px 12px;
            }
        }
    </style>
</head>

<body>

    <h2>OUTPUT</h2>

    <div class="card">

        <h3>Drawing Shapes using HTML5 Canvas</h3>

        <p>
            Circular smiley face using arc() and
            geometric shapes in JavaScript
        </p>

        <canvas id="myCanvas"
                width="480"
                height="290">
        </canvas>

    </div>

    <script>

        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        // Smiley Face
        ctx.beginPath();
        ctx.arc(115, 137, 62, 0, 2 * Math.PI);
        ctx.fillStyle = "#ffdf35";
        ctx.fill();
        ctx.strokeStyle = "#333";
        ctx.lineWidth = 2;
        ctx.stroke();

        // Eyes
        ctx.fillStyle = "#111";

        ctx.beginPath();
        ctx.arc(93, 120, 7, 0, 2 * Math.PI);
        ctx.fill();

        ctx.beginPath();
        ctx.arc(137, 120, 7, 0, 2 * Math.PI);
        ctx.fill();

        // Smiling Mouth
        ctx.beginPath();
        ctx.arc(115, 133, 31,
                0.18 * Math.PI,
                0.82 * Math.PI);

        ctx.strokeStyle = "#111";
        ctx.lineWidth = 2.5;
        ctx.stroke();

        // Rectangle
        ctx.fillStyle = "#4a90df";
        ctx.fillRect(232, 45, 90, 60);

        ctx.strokeStyle = "#285b91";
        ctx.lineWidth = 1.5;
        ctx.strokeRect(232, 45, 90, 60);

        // Circle
        ctx.beginPath();
        ctx.arc(400, 75, 31, 0, 2 * Math.PI);

        ctx.fillStyle = "#e7777b";
        ctx.fill();

        ctx.strokeStyle = "#a8474d";
        ctx.stroke();

        // Triangle
        ctx.beginPath();
        ctx.moveTo(232, 225);
        ctx.lineTo(277, 155);
        ctx.lineTo(322, 225);
        ctx.closePath();

        ctx.fillStyle = "#63bd70";
        ctx.fill();

        ctx.strokeStyle = "#398a49";
        ctx.stroke();

        // Square
        ctx.fillStyle = "#b65bc2";
        ctx.fillRect(367, 155, 68, 68);

        ctx.strokeStyle = "#71317d";
        ctx.strokeRect(367, 155, 68, 68);

        // Labels
        ctx.fillStyle = "#555";
        ctx.font = "10px Arial";
        ctx.textAlign = "center";

        ctx.fillText("Circular Face (arc)", 115, 244);
        ctx.fillText("Rectangle", 277, 122);
        ctx.fillText("Circle", 400, 115);
        ctx.fillText("Triangle", 277, 242);
        ctx.fillText("Square", 401, 242);

    </script>

</body>
</html>

```


## OUTPUT


<img width="1912" height="967" alt="image" src="https://github.com/user-attachments/assets/90f329c6-a902-4594-91d7-76e8474fd0df" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
